<div align="center">
  <a href="https://hyference.com">
  <img width="100" height="100" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" />
  <img width="400" height="100" alt="Wordmark alb" src="https://github.com/user-attachments/assets/42a37549-1f37-43ed-b578-aa96c228493a" />

  </a>
  <p><strong>Official MCP Server & OpenAPI connector for Hyference AI Video Studio</strong></p>
</div>

#  Hyference MCP Server & Developer API

[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-FE6006?style=flat-square)](https://modelcontextprotocol.io)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-424650?style=flat-square)](https://hyference.com/api/public/v1/openapi.json)
[![Website](https://img.shields.io/badge/Website-hyference.com-2C2F35?style=flat-square)](https://hyference.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-363A42?style=flat-square)](LICENSE)

Official Model Context Protocol (MCP) server and REST OpenAPI connector for [Hyference](https://hyference.com) — the unified generative AI video studio.

Connect your AI assistants (Claude Desktop, Cursor, Windsurf, ChatGPT Actions) directly to state-of-the-art video models like **Wan 2.2 Turbo**, **Hailuo 2.3**, **Veo 3.1**, **Kling 3.0 / 4.0**, **Minimax**, and **Seedance 2.5 Pro**, with strict financial safeguards and real-time price quotes.

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> Highlights

- 🔒 **Zero-Risk Pricing Flow:** Mandatory pre-quote check (`quote_render`) before any render is reserved. No surprises or accidental charges.
- ⚡ **Multi-Engine Video:** Switch between Wan, Hailuo, Veo, Kling, and Seedance using a single unified schema.
- 🔑 **Secure Authentication:** Token-based personal API keys generated in your developer dashboard.
- 📁 **Cloud Library Retrieval:** Inspect your personal creations, characters, and saved assets directly from chat.

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> Quickstart: Claude Desktop

Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "hyference": {
      "url": "https://hyference.com/mcp"
    }
  }
}
```

Restart Claude Desktop, and the Hyference tools will appear in your assistant toolbar.

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> Core MCP Tools

The Hyference MCP server provides 7 core tools:

| Tool | Purpose | Cost |
| :--- | :--- | :--- |
| `list_models` | List all available video models, resolutions, supported durations, and base rates. | Free |
| `quote_render` | Get an exact, binding price quote for a prompt, model, resolution, and duration before spending anything. | Free |
| `get_balance` | Check current prepaid wallet balance and available credits. | Free |
| `create_video` | Reserve and start a real video render using an approved quote ID and prompt. | Charges wallet |
| `get_render` | Poll status, progress percentage, and retrieve final MP4 download URLs. | Free |
| `list_my_renders` | Paginated history of your generated video clips and render metadata. | Free |
| `list_library` | Access your saved media, uploaded character references, and project assets. | Free |

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> Recommended Workflow (Zero-Surprise Pricing)

Hyference enforces an explicit approval pattern so LLM assistants never spend funds autonomously without user confirmation:

```text
1. Discover    ──▶  list_models()
2. Quote       ──▶  quote_render(model, duration, resolution)
3. Confirm     ──▶  Assistant asks user: "This render costs $0.18. Proceed?"
4. Execute     ──▶  create_video(quote_id, prompt)
5. Poll        ──▶  get_render(render_id) ──▶ Download MP4
```

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> Available Video Engines

Through a single API integration, access the industry's leading generative models:

* **Wan 2.2 Turbo** (Fast iteration, cinematic realism)
* **Hailuo 2.3 / Minimax** (Complex character acting and narrative flow)
* **Google Veo 3.1** (High-fidelity 1080p outputs)
* **Kling 3.0 / 4.0** (Dynamic motion and precise physical simulations)
* **BytePlus Seedance 2.5 Pro** (Production-grade motion consistency)

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> REST OpenAPI & ChatGPT Actions

For platforms that do not use MCP, Hyference exposes a standard OpenAPI 3.1 specification compatible with Custom GPTs and custom HTTP clients:

* **OpenAPI Schema URL:** `https://hyference.com/api/public/v1/openapi.json`
* **Base API URL:** `https://hyference.com/api/public/v1`
* **Authentication:** `Authorization: Bearer <YOUR_API_KEY>`

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> Python Example

```python
import requests
import time

API_KEY = "hyf_live_your_key_here"
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}
BASE_URL = "https://hyference.com/api/public/v1"

# 1. Get an exact quote
quote = requests.post(f"{BASE_URL}/quote", headers=HEADERS, json={
    "model": "wan-2.2",
    "duration": 5,
    "resolution": "720p"
}).json()

print(f"Render cost: ${quote['price_usd']:.2f}")

# 2. Trigger video generation
render = requests.post(f"{BASE_URL}/renders", headers=HEADERS, json={
    "prompt": "Cinematic slow motion shot of an astronaut walking in neon rain, 4k",
    "quote_id": quote["id"]
}).json()

# 3. Poll until completed
render_id = render["id"]
while True:
    status = requests.get(f"{BASE_URL}/renders/{render_id}", headers=HEADERS).json()
    if status["status"] == "completed":
        print(f"Video ready: {status['video_url']}")
        break
    time.sleep(3)
```

---

##  <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" />  Endpoints & Resources

| Resource | URL |
| :--- | :--- |
| **Studio Web App** | [hyference.com/studio](https://hyference.com/studio) |
| **Developer Settings & API Keys** | [hyference.com/developers](https://hyference.com/developers) |
| **Model Registry & Pricing** | [hyference.com/models](https://hyference.com/models) |
| **MCP Server Endpoint** | `https://hyference.com/mcp` |
| **OpenAPI Specification** | `https://hyference.com/api/public/v1/openapi.json` |

---

## <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" /> License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

 <img width="25" height="25" alt="logo_contur_negru_gros_50_curat" src="https://github.com/user-attachments/assets/d7491aeb-6eb9-4767-b781-cccd19422e69" />
  <img width="100" height="25" alt="Wordmark alb" src="https://github.com/user-attachments/assets/42a37549-1f37-43ed-b578-aa96c228493a" /> 
