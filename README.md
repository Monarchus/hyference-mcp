# hyference-mcp 

<img width="100" height="100" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/61096a73-1fca-404a-9b91-edbecfe27db2" />
<img width="400" height="100" alt="Wordmark alb" src="https://github.com/user-attachments/assets/0e07558a-6180-4dd0-9c68-29de13b05535" />


Official MCP Server &amp; OpenAPI connector for Hyference AI Video Studio
# Hyference MCP Server & Developer API

[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-orange.svg)](https://modelcontextprotocol.io)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-blue.svg)](https://hyference.com/api/public/v1/openapi.json)
[![Website](https://img.shields.io/badge/Website-hyference.com-fe6006.svg)](https://hyference.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Official Model Context Protocol (MCP) server and REST OpenAPI connector for **[Hyference](https://hyference.com)** — the unified generative AI video studio.

Connect your AI assistants (Claude Desktop, Cursor, Windsurf, ChatGPT Actions) directly to state-of-the-art video models like **Wan 2.2 Turbo**, **Hailuo 2.3**, **Veo 3.1**, **Kling 3.0 / 4.0**, **Minimax**, and **Seedance 2.5 Pro**, with strict financial safeguards and real-time price quotes.

---

## Highlights

- 🔒 **Zero-Risk Pricing Flow:** Mandatory pre-quote check (`quote_render`) before any render is reserved. No surprises or accidental charges.
- ⚡ **Multi-Engine Video:** Switch between Wan, Hailuo, Veo, Kling, and Seedance using a single unified schema.
- 🔑 **Secure Authentication:** Token-based personal API keys generated in your developer dashboard.
- 📁 **Cloud Library Retrieval:** Inspect your personal creations, characters, and saved assets directly from chat.

---

## Quickstart: Claude Desktop

Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "hyference": {
      "url": "https://hyference.com/mcp"
    }
  }
}


