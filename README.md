# Caomei API — Quickstart & Tool Guides

> Official Console: **https://caomei-api.com/**
> Looking for official Plus / Pro membership top-up instead? Visit **https://vip.caomei-api.com/**

---

## 1. Get your API key

1. Sign up at **https://caomei-api.com/register**
2. Go to **Dashboard → API Keys → Create key**
3. (Optional) Redeem your `$1` trial code at **Dashboard → Redeem** (or contact live support on the site)

| Item | Value |
|---|---|
| Anthropic-compatible base URL | `https://caomei-api.com` |
| OpenAI-compatible base URL | `https://caomei-api.com/v1` |
| Auth header | `Authorization: Bearer sk-...` or `x-api-key: sk-...` |
| Payment / Top-up | Alipay & WeChat Pay (instant auto top-up); International users: **USDT (TRC20 / Base / ERC20)** via `4818917@gmail.com` or live chat for instant redeem codes |

---

## 2. Claude Code

**macOS / Linux**

```bash
export ANTHROPIC_BASE_URL="https://caomei-api.com"
export ANTHROPIC_AUTH_TOKEN="sk-your-key"
claude
```

Make it permanent: add those two lines to `~/.zshrc` or `~/.bashrc`.

**Or via `~/.claude/settings.json`**

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://caomei-api.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-your-key"
  }
}
```

**Windows (PowerShell)**

```powershell
setx ANTHROPIC_BASE_URL "https://caomei-api.com"
setx ANTHROPIC_AUTH_TOKEN "sk-your-key"
# reopen PowerShell, then run: claude
```

> Tip: If Claude Code prompts you to sign in with a browser account, run `claude /logout` first so it picks up `ANTHROPIC_AUTH_TOKEN`.

---

## 3. Codex CLI

`~/.codex/config.toml`

```toml
model = "gpt-5"
model_provider = "caomei"

[model_providers.caomei]
name = "Caomei API"
base_url = "https://caomei-api.com/v1"
env_key = "CAOMEI_API_KEY"
wire_api = "responses"       # change to "chat" if using standard chat completions
```

```bash
export CAOMEI_API_KEY="sk-your-key"
codex
```

---

## 4. Cline / Roo Code (VS Code)

1. Open Cline / Roo Code settings → **API Provider: Anthropic**
2. Tick **Use custom base URL** → `https://caomei-api.com`
3. **API Key**: `sk-your-key`
4. **Model**: `claude-sonnet-4-5` (or any model enabled in your Caomei API console)

Alternative (for GPT / Gemini models): select **OpenAI Compatible**, set Base URL to `https://caomei-api.com/v1`, and enter the exact model ID from the dashboard.

---

## 5. Cursor

1. **Settings → Models → API Keys**
2. Enable **OpenAI API Key** and paste `sk-your-key`
3. Enable **Override OpenAI Base URL** → `https://caomei-api.com/v1`
4. Click **Verify**, then add model names (e.g. `claude-sonnet-4-5`) under **Models → Add model**

> Note: Cursor's Tab/Agent features may require a Cursor plan for routing, while Chat / Custom API models run directly through your Caomei API key.

---

## 6. Cherry Studio / Open WebUI / LobeChat

| App | Where | Settings |
|---|---|---|
| Cherry Studio | Settings → Model Provider → Add → Anthropic or OpenAI | API Host `https://caomei-api.com`, paste Key, add models |
| Open WebUI | Admin → Settings → Connections → OpenAI API | URL `https://caomei-api.com/v1`, Key `sk-your-key` |
| LobeChat | Settings → Language Model → OpenAI / Anthropic | Proxy URL `https://caomei-api.com/v1` (or `https://caomei-api.com` for Anthropic), Key |

---

## 7. SDK Examples

**Python — OpenAI SDK**

```python
from openai import OpenAI

client = OpenAI(base_url="https://caomei-api.com/v1", api_key="sk-your-key")
r = client.chat.completions.create(
    model="claude-sonnet-4-5",
    messages=[{"role": "user", "content": "Hello!"}],
    stream=True,
)
for chunk in r:
    print(chunk.choices[0].delta.content or "", end="")
```

**Python — Anthropic SDK**

```python
import anthropic

client = anthropic.Anthropic(base_url="https://caomei-api.com", api_key="sk-your-key")
msg = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(msg.content[0].text)
```

**Node.js**

```js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://caomei-api.com/v1", apiKey: "sk-your-key" });
const r = await client.chat.completions.create({
  model: "claude-sonnet-4-5",
  messages: [{ role: "user", "content": "Hello!" }],
});
console.log(r.choices[0].message.content);
```

**LangChain**

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    base_url="https://caomei-api.com/v1",
    api_key="sk-your-key",
    model="claude-sonnet-4-5",
)
```

---

## 8. Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Invalid or revoked key | Re-copy the key from https://caomei-api.com/ and check for extra spaces |
| `402` / `insufficient balance` | Out of credit | Top up or redeem a trial code in the console |
| `404 model not found` | Model ID typo or group mismatch | Copy the exact model ID shown in the dashboard |
| `429 Too Many Requests` | Key burst limit reached | Retry with exponential backoff or contact support to raise concurrency |
| Works in cURL, fails in client | Base URL `/v1` mismatch | Anthropic protocol uses `https://caomei-api.com` (no `/v1`); OpenAI protocol uses `https://caomei-api.com/v1` |

Need help? Use the live support chat on **https://caomei-api.com/** or email **4818917@gmail.com**.

---

## 9. Live Channel Health & Model Authenticity

- **Transparent Low Rates**: Flagship channels priced at **10%–17% of official list rates** (up to **83%–90% savings** on Gemini, GPT & Claude).
- **30-Day Probe Uptime**: Continuously monitored (Claude 96.81%, GPT 97.28%, Gemini 95.74%).
- **Verified Frontier Models**: Tested with third-party model fingerprint detector (`Ikaleio/lm-detector`) — zero model substitution or downgrading.

### 30-Day Channel Availability & Pricing Tiers
![30-Day Channel Monitoring](docs/assets/channel-uptime-30d.jpg)

### Model Fingerprint Verification (`Ikaleio/lm-detector`)
![Model Fingerprint Verification](docs/assets/fingerprint-verification.jpg)
