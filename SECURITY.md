# Security policy

## Supported versions

Until v1.0, only the latest release gets security fixes.

| Version | Supported |
|---------|-----------|
| Latest 0.x release | Yes |
| Older releases | No |

## Report a vulnerability

Don't open a public issue, discussion, or pull request for a security problem.

1. Go to the [Security tab](https://github.com/trakfolio-ai/trakfolio/security) of the repository.
2. Click **Report a vulnerability**.
3. Describe the problem, the affected version, and the steps to reproduce it. A proof of concept helps.

If you can't use GitHub, email <!-- TODO: security contact address -->.

## What happens next

| Step | Target time |
|------|-------------|
| We confirm that we received your report | 3 working days |
| We tell you whether we accept the report | 10 working days |
| We release a fix or publish a plan | 30 days for high and critical severity |

We credit you in the advisory unless you ask us not to. TrakFolio AI is a volunteer project and pays no bug bounty.

## Scope

These areas are in scope:

- Authentication, sessions, and personal access tokens
- One user reading or changing another user's data on a shared instance
- Exposure of stored API keys or of the master key
- A connector that can place orders, withdraw funds, or write to a real account
- The MCP server exposing data or actions beyond its read-only tools
- A third-party MCP server or its tool output escaping the per-tool permissions
- Prompt injection that leaks data or triggers a tool call without approval
- Wrong money calculations that a crafted input can cause

These areas are out of scope:

- An agent that gives a poor or wrong explanation, unless the answer is financial advice. Report advice as a normal bug.
- Problems that need access to the host, the database, or the master key
- Problems in third-party MCP servers, exchanges, or model providers. Report them to their owners.
- Missing hardening on an instance that runs the `local` profile on a public network. The `local` profile is for one person on one machine.
- Denial of service through volume alone

## Safe harbor

We won't take legal action against research that follows this policy. Test only against your own instance. Don't access other people's data, and give us a reasonable time to fix a problem before you disclose it.

## Hardening your instance

These settings matter most when you run TrakFolio AI on a server:

- Use the `hosted` profile. It turns off local admin login, Swagger UI, and `stdio` MCP servers, and it requires HTTPS.
- Keep `TRAKFOLIO_MASTER_KEY` out of the image and out of version control. Use a secret manager or a file that only the service user can read.
- Expose only the application port. Keep the management port on an internal network.
- Create read-only API keys at your exchanges.
- Leave third-party MCP tools on `ask` until you trust them.
