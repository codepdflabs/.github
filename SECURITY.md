# Security Policy

## Reporting a Vulnerability

We take security seriously across **[CodePDF](https://codepdf.dev)**, our remote MCP server (`https://mcp.codepdf.dev`), zero-knowledge encrypted sharing (`/share`), and all public plugins and skills under `@codepdflabs`.

**Please do not report security vulnerabilities through public GitHub issues or discussions.**

Instead, please report them privately using one of these channels:
- **Email:** `support@codepdf.dev` with the subject `[Security] <short summary>`
- **GitHub Private Vulnerability Reporting:** Use the **Security → Advisories → Report a vulnerability** flow on the relevant repository when enabled.

Please include:
- A clear description of the vulnerability and its potential impact
- Minimal steps to reproduce or a proof of concept
- Any suggested fix or mitigation (optional)

We aim to acknowledge reports within **48 hours** and coordinate disclosure responsibly once a fix is deployed.

## Scope & Privacy Notes

- CodePDF Visual Studio runs 100% client-side in your browser; templates are never uploaded unless you explicitly opt in to encrypted sharing.
- Never share real customer secrets, API keys, or encrypted share passcodes in public issue reports.
