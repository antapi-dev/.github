# AntAPI

**Domain, network, web, document, and speech APIs for applications and AI agents — under one pay-as-you-go USD balance.**

[Website](https://antapi.dev) · [Console](https://app.antapi.dev) · [Documentation](https://antapi.dev/docs) · [MCP Server](https://antapi.dev/mcp) · [Pricing](https://antapi.dev/pricing) · [Free Tools](https://antapi.dev/tools) · [llms.txt](https://antapi.dev/llms.txt)

---

## APIs & Tools

One API key or browser OAuth grant gives access to 9 API products over **HTTP**, **CLI**, and **Streamable HTTP MCP** — with **$2.00 permanent free balance** on verified signup (no credit card or monthly subscription required).

| Category | Products | Highlights |
| --- | --- | --- |
| **Domain & Network** *(Self-Operated)* | `whois` · `dns` · `ssl` · `ip` · `domain` | Live RDAP/WHOIS & async batches with webhooks, DNS records & email security (`SPF`/`DMARC`/`DKIM`/`MTA-STS`/`BIMI`), TLS certificate chain & multi-IP inspection, IP/ASN/CDN/Tor enrichment, and composite Domain Intelligence profiles |
| **Web, Document & Speech** | `web` · `ocr` · `asr` · `tts` | Public web search & clean Markdown extraction, PDF/Office/image OCR, speech-to-text transcription, and WAV text-to-speech synthesis |

---

## Connect in 1 Minute

### Hosted MCP Server (Streamable HTTP)

Zero local installation. Supports browser **OAuth 2.1** (project- & scope-bound) or project API keys.

```bash
# Claude Code
claude mcp add --transport http antapi https://api.antapi.dev/mcp
```

```json
{
  "mcpServers": {
    "antapi": {
      "url": "https://api.antapi.dev/mcp"
    }
  }
}
```

### Official Go CLI

Prebuilt five-platform binaries (`macOS` / `Linux` / `Windows`) with structured JSON output and explicit idempotency controls:

```bash
git clone https://github.com/antapi-dev/antapi-cli.git
cd antapi-cli
go install ./cmd/antapi

antapi setup
antapi whois lookup example.com --json
```

---

## Public Repositories

| Repository | Description |
| --- | --- |
| [`antapi-dev/antapi-cli`](https://github.com/antapi-dev/antapi-cli) | Official Go CLI for terminal workflows, scripts, and CI/CD pipelines |
| [`antapi-dev/antapi-mcp`](https://github.com/antapi-dev/antapi-mcp) | Documentation and MCP Registry metadata (`dev.antapi/mcp`) for the hosted Streamable HTTP MCP server |

---

## Free No-Login Web Tools

Try our self-operated engines directly in the browser with shareable permalinks and generated cURL / CLI / MCP snippets:

- [WHOIS & RDAP Lookup](https://antapi.dev/tools/whois)
- [DNS Record Lookup](https://antapi.dev/tools/dns)
- [Email Security Check (SPF / DMARC / DKIM / MTA-STS / BIMI)](https://antapi.dev/tools/email-security)
- [SSL / TLS Certificate Checker](https://antapi.dev/tools/ssl-checker)
- [IP & Domain Geolocation / ASN Lookup](https://antapi.dev/tools/ip-lookup)

---

## Contact

- Website: [https://antapi.dev](https://antapi.dev)
- Console: [https://app.antapi.dev](https://app.antapi.dev)
- Email: `hello@antapi.dev`
- X: [@deepzz02](https://x.com/deepzz02)
