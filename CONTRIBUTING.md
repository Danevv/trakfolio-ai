# Contributing to TrakFolio AI

Thank you for helping. This guide covers the setup, the rules every change must follow, and how to open a pull request.

By taking part, you agree to follow the [code of conduct](CODE_OF_CONDUCT.md). To report a security problem, follow [SECURITY.md](SECURITY.md) instead of opening an issue.

## Set up your environment

You need:

- JDK 27
- Docker, for the Testcontainers tests and the local PostgreSQL
- Git

The Maven Wrapper downloads Maven, so you don't need to install it.

1. Fork the repository and clone your fork.
2. Build and run all tests:

	```bash
	./mvnw verify
	```

	The first run downloads dependencies and container images, so it takes a few minutes.

3. Start the application with the `local` profile:

	```bash
	./mvnw -pl trakfolio-app spring-boot:run -Dspring-boot.run.profiles=local
	```

## Find something to work on

- Issues labelled [`good first issue`](https://github.com/trakfolio-ai/trakfolio/labels/good%20first%20issue) are scoped for a first pull request.
- New exchange connectors, market-data providers, and CSV presets are the most welcome contributions. Follow [Add an exchange connector](docs/guides/add-connector.md).
- For a larger change, open an issue first and describe your idea. This saves you from building something that conflicts with work in progress.

## Rules for every change

### Module boundaries

TrakFolio AI is one application split into modules. `./mvnw verify` runs the Spring Modulith and ArchUnit tests that check the boundaries.

- A module uses another module only through that module's public API package.
- `agents` and `mcp` read domain data through public APIs and never write to `portfolio` directly.
- If a boundary test fails, change your design. Don't change the test.

### Money and quantities

Money bugs are the worst bugs in this project. Every change that touches money or quantities follows these rules:

- Use `BigDecimal` or `MonetaryAmount`. Never use `double` or `float`. An ArchUnit rule fails the build if you do.
- Create a `BigDecimal` from a `String` or with `BigDecimal.valueOf`. Never use `new BigDecimal(double)`.
- Round only for display and settlement, with `RoundingMode.HALF_EVEN` and the scale of the currency. Never round intermediate results.
- Compare with `compareTo`, not `equals`. `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` is `false`.
- Store every timestamp as a UTC `Instant`.
- Add a test with values you calculated by hand. For calculation logic, add a jqwik property test too.

### Connectors

- A connector only reads. The connector interface has no method that places orders or moves funds, and pull requests that add one are closed.
- Imports must be idempotent. Use the exchange's transaction ID as the dedupe key.
- Test against recorded responses with WireMock. Tests never call a real exchange.
- Remove account IDs, balances, and other personal data from recorded responses and CSV samples.

### AI agents

- An agent never gives financial advice. It doesn't recommend buying, selling, or holding, and it doesn't rank or pick securities or predict prices.
- If you change an agent, its prompt, or its tools, run the refusal test suite and the prompt-injection test suite. Both run in `./mvnw verify`.
- A new tool must be read-only, or it must require user approval for each call.

### Secrets

- Never commit a secret, not even a test key. CI runs `gitleaks` on every pull request.
- Every new setting gets an entry in `deploy/.env.example` with a comment.
- Never log an API key, token, or password.

### Code style

- Format your code with `./mvnw spotless:apply` before you commit.
- Use records for data carriers and `Optional` instead of returning `null`.
- Write tests with JUnit 5. Use Testcontainers for database tests.

## Commit and sign off

Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
feat(connectors): add Kraken trade import
fix(valuation): use HALF_EVEN for money-weighted return
```

Sign off every commit to confirm the [Developer Certificate of Origin](https://developercertificate.org/):

```bash
git commit -s -m "feat(connectors): add Kraken trade import"
```

The sign-off states that you wrote the change or have the right to submit it under the Apache License 2.0. A check fails pull requests with unsigned commits.

## Open a pull request

1. Create a branch from `main`.
2. Make your change, with tests.
3. Run `./mvnw verify` and fix every failure.
4. Push your branch and open a pull request against `main`.
5. Fill in the pull request template.

A maintainer reviews pull requests within about a week. Small pull requests get reviewed faster.

## Record architecture decisions

A change to the module layout, the money model, the security model, or a core library needs an architecture decision record. Copy `docs/adr/template.md`, number it, and add it to your pull request.
