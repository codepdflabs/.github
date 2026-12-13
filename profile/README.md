# CodePDF Labs

**[CodePDF](https://codepdf.dev)** is a 100% client-side visual PDF template designer and multi-engine code generator. Design layouts visually on a real canvas, bind dynamic JSON data models, preview PDFs live in the browser, and export clean, MIT-owned runnable code for **23 PDF libraries across 8 runtimes** — with zero accounts, zero tracking, and zero server uploads.

[Open Visual Studio](https://codepdf.dev/editor) · [Browse 100+ Templates](https://codepdf.dev/templates) · [Supported Libraries](https://codepdf.dev/tech) · [MCP Server Docs](https://codepdf.dev/mcp) · [Report Issue / Request Feature](https://github.com/codepdflabs/feedback/issues/new/choose)

---

## Core Repositories

| Repository | Description |
| :--- | :--- |
| [**`feedback`**](https://github.com/codepdflabs/feedback) | Public issue tracker & community discussions — bug reports, feature requests, new PDF libraries, templates, and MCP/Skill feedback |
| [**`codepdf-mcp`**](https://github.com/codepdflabs/codepdf-mcp) | Remote Streamable HTTP MCP server (`https://mcp.codepdf.dev`), official MCP Registry manifest (`dev.codepdf/codepdf`), and client configs |
| [**`codepdf-skills`**](https://github.com/codepdflabs/codepdf-skills) | Official CodePDF Agent Skills (`SKILL.md`), references, and zero-dependency CLI for AI coding agents |

## AI IDE Plugins & Extensions

| Platform | Repository |
| :--- | :--- |
| **Claude Code** | [`codepdf-claude-plugin`](https://github.com/codepdflabs/codepdf-claude-plugin) |
| **Cursor** | [`codepdf-cursor-plugin`](https://github.com/codepdflabs/codepdf-cursor-plugin) |
| **OpenAI Codex** | [`codepdf-codex-plugin`](https://github.com/codepdflabs/codepdf-codex-plugin) |
| **Google Antigravity** | [`codepdf-antigravity-plugin`](https://github.com/codepdflabs/codepdf-antigravity-plugin) |
| **Gemini CLI** | [`codepdf-gemini-extension`](https://github.com/codepdflabs/codepdf-gemini-extension) |
| **VS Code / GitHub Copilot** | [`codepdf-vscode`](https://github.com/codepdflabs/codepdf-vscode) |
| **ChatGPT (Custom GPT & Apps SDK)** | [`codepdf-chatgpt-app`](https://github.com/codepdflabs/codepdf-chatgpt-app) |
| **OpenCode** | [`opencode-codepdf`](https://github.com/codepdflabs/opencode-codepdf) |
| **Pi Coding Agent** | [`pi-codepdf`](https://github.com/codepdflabs/pi-codepdf) |

---

## Quick MCP Setup

Connect any MCP-compatible AI host directly to **`https://mcp.codepdf.dev`** (no API key required):

```bash
# Claude Code
claude mcp add --transport http codepdf https://mcp.codepdf.dev

# Gemini CLI
gemini extensions install https://github.com/codepdflabs/codepdf-gemini-extension

# Universal Agent Skill (Claude, Cursor, Codex, Copilot, Gemini, etc.)
npx skills add codepdflabs/codepdf-skills
```

## Supported Runtimes (23 PDF Libraries)

- **Node.js / Browser:** `@react-pdf/renderer`, `pdf-lib`, `jsPDF`, `pdfmake`, `PDFKit`, `Puppeteer`, `Playwright`, `HTML / Print CSS`
- **Python:** `ReportLab`, `WeasyPrint`, `fpdf2`, `xhtml2pdf`
- **PHP:** `Dompdf`, `TCPDF`, `FPDF`
- **Rust:** `printpdf`, `lopdf`, `pdf-writer`
- **Go:** `gpdf`, `gofpdf`
- **C# / .NET:** `QuestPDF`
- **Java:** `Apache PDFBox`
- **Ruby:** `Prawn`
