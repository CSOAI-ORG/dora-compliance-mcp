<!-- mcp-name: io.github.CSOAI-ORG/dora-compliance-mcp -->

> Verification is free and public: signed measurement cards and live verification at **https://councilof.ai** — measurement, not certification.

# Dora Compliance MCP

[![MEOK AI Labs](https://img.shields.io/badge/MEOK-AI%20Labs-667eea)](https://meok.ai)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PyPI](https://img.shields.io/badge/PyPI-Install-3775a9)](https://pypi.org/project/dora_compliance_mcp/)

> DORA (Regulation EU 2022/2554) compliance MCP for financial entities

DORA (Regulation EU 2022/2554) compliance MCP for financial entities. ICT risk, incident classification, reporting workflows. MIT

---

## 🚀 Quick Start

```bash
# Install via pip
pip install dora_compliance_mcp

# Or install via Smithery
npx -y @smithery/cli@latest install dora-compliance-mcp --client claude
```

## ⚡ Pay-per-call (PAYG) — no subscription

This MCP supports universal pay-per-call billing across the MEOK compliance fleet:

```bash
# One-time setup
export MEOK_PAYG_KEY="your_topup_token"

# Every tool call now deducts £0.05 from your balance.
# When balance hits zero, the tool returns a top-up URL.
# Works across all 7 MEOK compliance MCPs with the same token.
```

- **No subscription** — top up once, deduct per call.
- **£0.05/call default** (configurable via `MEOK_PAYG_RATE_GBP`).
- **USDC on Base L2 accepted** — set `MEOK_X402_RECEIVER` and pay via stablecoin.
- **Backward-compatible** — when `MEOK_PAYG_KEY` is unset, behaviour is unchanged.

## ✨ Features

- MCP protocol compliant
- Easy installation
- Well-documented API
- Production-ready
- Active maintenance

## 📖 Documentation

- [Full Documentation](https://docs.councilof.ai/dora-compliance-mcp)
- [API Reference](https://councilof.ai/api-docs)
- [EU AI Act Compliance Guide](https://councilof.ai)

## 🛡️ Compliance

This MCP server is built with **EU AI Act compliance** built-in:

- ✅ Article 9 — Risk Management System
- ✅ Article 13 — Transparency & Instructions for Use
- ✅ Article 15 — Bias Detection & Testing
- ✅ Article 26 — FRIA Support (where applicable)
- ✅ Article 50 — AI Content Watermarking (where applicable)

Need help getting compliant? **[Book a free 15-min diagnostic →](mailto:nicholas@councilof.ai?subject=Compliance%20diagnostic)**

## 🏢 Enterprise

Need custom development, SLA guarantees, or white-label deployment?

## 🤝 Part of the MEOK Ecosystem

This server is part of the **[Council of AI](https://councilof.ai)** ecosystem — 26 PyPI packages · ~public measurement tools.

| Domain | Purpose |
|--------|---------|
| [councilof.ai](https://councilof.ai) | EU AI Act compliance marketplace |
| [safetyof.ai](https://safetyof.ai) | AI safety & monitoring |
| [councilof.ai](https://councilof.ai) | Sovereign AI platform |
| [cobolbridge.ai](https://cobolbridge.ai) | Legacy modernization |

## 📜 License

MIT © [CSOAI-ORG](https://github.com/CSOAI-ORG)

---

<p align="center">
  <sub>Built with 💜 by <a href="https://councilof.ai">Council of AI</a> · UK Companies House 16939677</sub>
</p>

## Configuration

Add to your `claude_desktop_config.json` (Claude Desktop) or your MCP client config:

```json
{
  "mcpServers": {
    "dora-compliance-mcp": {
      "command": "uvx",
      "args": ["dora-compliance-mcp"]
    }
  }
}
```

Or: `pip install dora-compliance-mcp` then run the `dora-compliance-mcp` command (stdio transport).

## Examples

Once configured, ask your assistant, for example:
- "Use `classify_entity` to …"
- "Use `list_pillars` to …"
- "Use `audit_pillar` to …"

## Optional evidence export

For an ICT supplier review, inspect the available records and their dates before ordering an export for your evidence file.

1. [Preview the Council of AI records for free](https://councilof.ai/api/evidence-bundle?obligation=dora). Check the scope, card dates and gaps.
2. [Request a live x402 quote for the OSCAL bundle](https://councilof.ai/api/evidence-bundle?obligation=dora&bundle=1). An unpaid GET returns HTTP 402. Opening the link does not transfer funds.
3. If the records are useful, review the amount, recipient and network in the challenge. Only retry with an authorised x402 client after approving the payment. [Buyer guide](https://councilof.ai/x402-buyer-guide.html)

The export is a separate Council of AI service. It assembles existing evidence and does not certify compliance or validate credentials. No purchase is required to use this repository.
