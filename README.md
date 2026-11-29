<p align="center">
  <img width="150" height="150" alt="TrakfolioAI Logo" src="https://github.com/user-attachments/assets/c26f9483-2137-4d5e-82e7-cae794062094" />
</p>
<h1 align="center">TrakFolio AI</h1>
<p align="center"><em>Track your portfolio. Understand every number.</em></p>

<p align="center">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache-2.0"></a>
<a href="https://openjdk.org/projects/jdk/27/"><img src="https://img.shields.io/badge/Java-27-orange" alt="Java 27"></a>
<a href="https://spring.io/projects/spring-boot"><img src="https://img.shields.io/badge/Spring_Boot-4.x-6DB33F" alt="Spring Boot 4"></a>
<a href="https://github.com/trakfolio-ai/trakfolio/actions/workflows/ci.yml"><img src="https://github.com/trakfolio-ai/trakfolio/actions/workflows/ci.yml/badge.svg" alt="Build status"></a>
<a href="https://codecov.io/gh/trakfolio-ai/trakfolio"><img src="https://codecov.io/gh/trakfolio-ai/trakfolio/branch/main/graph/badge.svg" alt="Coverage"></a>
<a href="https://securityscorecards.dev/viewer/?uri=github.com/trakfolio-ai/trakfolio"><img src="https://api.securityscorecards.dev/projects/github.com/trakfolio-ai/trakfolio/badge" alt="OpenSSF Scorecard"></a>
</p>

**TrakFolio AI is an open-source, self-hosted backend for learning to invest. It tracks your real portfolio and gives you AI agents that explain *why* things happen, never *what to buy*.** It imports holdings read-only from exchanges and CSV files, pulls market data with your own API keys, and works with any MCP client, including Claude Desktop and Claude Code.

> [!WARNING]
> **TrakFolio AI is educational software. It gives no financial advice of any kind.** Read the [disclaimer](DISCLAIMER.md) before you use it with real data.

<!-- TODO: record docs/assets/demo.gif. Claude Desktop asks the TrakFolio AI MCP server to explain the volatility of the demo portfolio. -->
<p align="center"><img src="docs/assets/demo.gif" width="720" alt="Claude Desktop explains the volatility of a demo portfolio through the TrakFolio AI MCP server"></p>

## Table of contents

- [Why TrakFolio AI](#why-trakfolio-ai)
- [Features](#features)
- [Quickstart](#quickstart)
- [Connect an AI model](#connect-an-ai-model)
- [Use TrakFolio AI from Claude](#use-trakfolio-ai-from-claude)
- [Run on your own server](#run-on-your-own-server)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [AI agents](#ai-agents)
- [Connect your own MCP servers](#connect-your-own-mcp-servers)
- [Integrations](#integrations)
- [Security](#security)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Academic background](#academic-background)
- [License](#license)

## Why TrakFolio AI

- **For developers.** A Java 27 and Spring Boot 4 codebase, split into modules whose boundaries the tests enforce. Add a new exchange or data provider through a plugin interface. TrakFolio AI is both an MCP server and an MCP client.
- **For self-hosters.** One command starts it. Your portfolio, your API keys, and your AI conversations stay on your machine, unless you choose a hosted AI model.
- **For learners.** Lessons on investing basics, investor psychology, and wealth management, plus a paper-trading sandbox with simulated money. A web UI for learners is on the [roadmap](#roadmap). Until then, use the lessons through the API or an MCP client.

## Features

**Track**
- Accounts, holdings, transactions, and cost basis across stocks, ETFs, and crypto
- Performance (time-weighted and money-weighted return), allocation, and risk metrics
- Exact money math: `BigDecimal` and JSR 354 everywhere, never floating point

**Learn**
- Lessons on investing basics, investor psychology, and wealth management, with quizzes and progress tracking
- Paper trading with simulated orders. No order ever reaches a real account.

**Ask**
- AI agents that explain metrics and concepts using your own data
- Any model you choose: an open model on your own hardware, or a hosted model with your own key
- An audit log of every agent and tool call

**Connect**
- Read-only imports from exchanges and CSV files. You decide which connectors to turn on.
- Market data from the providers you choose, with your own API keys
- An MCP server for Claude Desktop, Claude Code, and other MCP clients
- An MCP client that calls third-party MCP servers you register, with per-tool permissions

## Quickstart

You need Docker 24 or later with Compose v2.

1. Clone the repository and create your configuration file:

	```bash
	git clone https://github.com/trakfolio-ai/trakfolio.git
	cd trakfolio
	cp deploy/.env.example deploy/.env
	```

2. Generate a master key and put it in `deploy/.env` as `TRAKFOLIO_MASTER_KEY`:

	```bash
	openssl rand -base64 32
	```

	TrakFolio AI uses this key to encrypt the API keys you store. If you lose it, you must enter your API keys again.

3. Start TrakFolio AI and PostgreSQL:

	```bash
	docker compose -f deploy/compose.local.yml up -d
	```

4. Read the admin password that TrakFolio AI generated on its first start:

	```bash
	docker compose -f deploy/compose.local.yml logs trakfolio | grep "admin password"
	```

5. Open the API explorer at <http://localhost:8080/swagger-ui.html> and sign in as `admin`.

The instance starts with a demo portfolio and the `demo` market-data provider, so everything works without any API key. To use real data, add your own keys for the [connectors and providers](#integrations) you want.

### Run from source

You need JDK 27 and Docker. The Maven Wrapper downloads Maven for you, and Spring Boot starts PostgreSQL through Docker Compose.

```bash
./mvnw -pl trakfolio-app spring-boot:run -Dspring-boot.run.profiles=local
```

## Connect an AI model

TrakFolio AI ships with no default model. Until you connect one, everything works except the agents.

You can connect two kinds of model:

- **An open model on your own hardware.** Ollama, LM Studio, vLLM, or any server with an OpenAI-compatible API. No data leaves your network.
- **A hosted model with your own key.** Anthropic, OpenAI, Google, Mistral, or another provider that Spring AI supports.

To run Ollama next to TrakFolio AI, start Compose with the `ai-local` profile:

```bash
docker compose -f deploy/compose.local.yml --profile ai-local up -d
```

Each user connects a model in their own settings. The admin decides which providers are allowed with `TRAKFOLIO_AI_ALLOWED_PROVIDERS`. See the [AI models guide](docs/guides/ai-models.md) for the settings of each provider.

## Use TrakFolio AI from Claude

TrakFolio AI runs an MCP server at `http://localhost:8080/mcp`. Its tools are read-only.
<!-- TODO: confirm the endpoint path and the full tool list against the backend. -->

| Tool | What it returns |
|------|-----------------|
| `get_portfolio_summary` | Holdings, value, and allocation of a portfolio |
| `explain_metric` | An explanation of a metric, computed on your portfolio |
| `get_lesson` | The content of a lesson |

First, create a personal access token for your user. See [the MCP guide](docs/guides/mcp-server.md).
<!-- TODO: link the real token endpoint or setting. -->

To add the server to **Claude Code**, run:

```bash
claude mcp add --transport http trakfolio http://localhost:8080/mcp --header "Authorization: Bearer <your-token>"
```

To add the server to **Claude Desktop**, see [the MCP guide](docs/guides/mcp-server.md) for the configuration file entry.

## Run on your own server

You can run one TrakFolio AI instance for several people, such as your family or a study group. Each person signs in through your identity provider and sees only their own data. Nobody runs a public TrakFolio AI service. Each instance belongs to whoever operates it.

In short:

1. Put a reverse proxy with TLS in front of TrakFolio AI.
2. Use the `hosted` profile and connect an OIDC identity provider, such as Keycloak, Authentik, or Google.
3. Start with `deploy/compose.hosted.yml`, or install the Helm chart in `deploy/helm/trakfolio` on Kubernetes.

The `hosted` profile turns off local admin login and Swagger UI, turns off `stdio` MCP servers, and requires HTTPS. The full guide is [Run TrakFolio AI on your own server](docs/deploy/hosted.md).

## Configuration

TrakFolio AI reads its configuration from environment variables. [`deploy/.env.example`](deploy/.env.example) lists all of them. These are the ones you are most likely to change:

| Variable | Purpose | Default |
|----------|---------|---------|
| `TRAKFOLIO_MASTER_KEY` | Encrypts stored API keys. Required. | none |
| `SPRING_PROFILES_ACTIVE` | `local` for one user, `hosted` for a server | `local` |
| `SPRING_DATASOURCE_URL` | PostgreSQL connection | set in the Compose file |
| `TRAKFOLIO_AI_ALLOWED_PROVIDERS` | AI providers that users may connect | empty (agents off) |
| `TRAKFOLIO_CONNECTORS_ENABLED` | Connectors that users may turn on | all |
| `TRAKFOLIO_OIDC_ISSUER_URI` | Your identity provider, `hosted` only | none |

TrakFolio AI never ships shared API keys. Each user brings their own keys for exchanges, market data, and AI models, and TrakFolio AI stores them encrypted.

## Architecture

TrakFolio AI is a modular monolith: one Spring Boot application, split into modules. Connectors and market data bring data in, the domain modules own it, and agents see it only through a guarded tool registry.

```mermaid
flowchart LR
  U[Developer, Claude Desktop, or Claude Code] -->|HTTPS| API[REST API]
  U -.->|MCP| MCPS[MCP server]
  API --> P[portfolio]
  API --> L[learning]
  API --> S[sandbox]
  API --> A[agents]
  P --> V[valuation]
  V --> MD[marketdata]
  MD -->|your keys| EXT1[(Market data APIs)]
  C[connectors] -->|read-only keys| EXT2[(Exchanges)]
  C -->|events| P
  A -->|your model| LLM[(Open or hosted LLM)]
  A --> TR[Tool registry]
  MCPS --> TR
  TR --> P & V & L & MD
  TR -->|MCP client| M1[(Third-party MCP servers)]
```

<!-- TODO: align this table with the real module names. -->
| Module | Owns |
|--------|------|
| `identity` | Users, roles, local login, OIDC |
| `portfolio` | Accounts, holdings, transactions, cost basis |
| `valuation` | Performance, allocation, risk metrics |
| `marketdata` | Quotes, candles, FX rates, provider plugins |
| `connectors` | Read-only imports from exchanges and CSV files |
| `learning` | Lessons, quizzes, progress |
| `sandbox` | Paper trading |
| `agents` | Agents, tool registry, guardrails, audit log |
| `mcp` | MCP server and MCP client |
| `vault` | Encryption of stored keys |

Architecture decisions are recorded in [`docs/adr/`](docs/adr/).

## AI agents

The agents explain concepts and compute metrics on your data. They refuse to give advice. They never tell you to buy, sell, or hold. They never rank or pick securities, and they never predict prices. A test suite checks these refusals on every build.

What leaves your machine depends on the model you connect:

| Feature | Data sent to the model provider | To keep it local |
|---------|--------------------------------|------------------|
| Explain a metric | The metric value and your question | Connect an open model on your own hardware |
| Portfolio questions | Holdings and values. No account IDs. | Connect an open model on your own hardware |
| Lessons | The lesson text and your question | Connect an open model on your own hardware |
<!-- TODO: verify this table against what the agents actually send. -->

You can read the audit log of your own agent and tool calls through the API.

## Connect your own MCP servers

Agents can call tools on third-party MCP servers that you register in `config/mcp-servers.yml`:

```yaml
trakfolio:
  mcp:
    servers:
      - name: sec-filings
        transport: streamable-http
        url: https://mcp.example.com/sec
        auth:
          type: bearer
          token-env: SEC_MCP_TOKEN
```

TrakFolio AI treats every third-party server as untrusted:

- Each tool starts as `ask`. You approve each call until you set the tool to `allow`.
- If a server changes a tool's name, description, or schema, the tool is disabled until you approve it again.
- Tool output is marked as untrusted data, so agents don't follow instructions inside it.
- Your exchange keys and AI keys are never sent to a third-party server.
- The `hosted` profile allows only HTTPS servers. The `local` profile allows `stdio` servers only for commands on the admin's allowlist.

The full trust model is in [Connect third-party MCP servers](docs/guides/mcp-servers.md).

## Integrations

You decide which connectors and providers to turn on. Each one uses your own API key.

> [!IMPORTANT]
> Create **read-only** API keys at your exchange. TrakFolio AI refuses keys that can trade or withdraw, where the exchange reports a key's permissions.

<!-- TODO: set each status to "Available" or "Planned" against the backend. -->

**Market data**

| Provider | Covers | Key needed | Status |
|----------|--------|------------|--------|
| Alpha Vantage | Stocks, FX, crypto, fundamentals | Yes, free tier | TODO |
| Finnhub | Stocks, quotes, news | Yes, free tier | TODO |
| Twelve Data | Stocks, ETFs, FX, crypto | Yes, free tier | TODO |
| CoinGecko | Crypto prices | Yes, free demo key | TODO |
| Yahoo Finance | Stocks, ETFs, FX, crypto | No. Unofficial and off by default. | TODO |
| ECB reference rates | FX rates | No | TODO |

Yahoo Finance has no official API. The community provider can break without notice, and you are responsible for following Yahoo's terms.

**Exchanges**

| Exchange | Imports | Status |
|----------|---------|--------|
| Binance | Balances, trades, deposits, withdrawals | TODO |
| Coinbase | Balances, trades, deposits, withdrawals | TODO |
| Kraken | Balances, trades, deposits, withdrawals | TODO |
| OKX | Balances, trades, deposits, withdrawals | TODO |
| Bybit | Balances, trades, deposits, withdrawals | TODO |

**CSV import**

A generic importer works with any CSV file: you map the columns once and reuse the mapping. Presets exist for common broker and exchange exports. See [Import a CSV file](docs/guides/csv-import.md) for the preset list.

To add a connector or a provider, follow [Add an exchange connector](docs/guides/add-connector.md).

## Security

- Stored API keys are encrypted with a master key that only you hold.
- Connectors only read. TrakFolio AI can't place an order on a real account.
- Third-party MCP servers are untrusted and need your approval per tool.
- On a shared server, each user sees only their own data.

To report a vulnerability, follow [SECURITY.md](SECURITY.md). Don't open a public issue.

## Roadmap

<!-- TODO: link the GitHub Project board. -->
- More exchange connectors, market-data providers, and CSV presets
- A registration flow for third-party MCP servers
- A web UI for learners

The full plan is on the [project board](https://github.com/orgs/trakfolio-ai/projects/1).

## Contributing

Contributions are welcome, and new connectors are the easiest place to start. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the setup, the rules for money code, and the sign-off requirement. Issues labelled [`good first issue`](https://github.com/trakfolio-ai/trakfolio/labels/good%20first%20issue) are scoped for a first PR.

## Academic background

TrakFolio AI started as a master's thesis. <!-- TODO: university and year, if you want them named. -->

## License

TrakFolio AI is licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for third-party attributions.
