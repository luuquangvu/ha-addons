# Google Gemini for Home Assistant

[![Home Assistant App](https://img.shields.io/badge/Home%20Assistant-Add--on-blue?style=for-the-badge&logo=home-assistant)](https://github.com/luuquangvu/ha-addons)

**🇺🇸 English | [🇻🇳 Tiếng Việt](README.vi.md)**

Integrate Google's state-of-the-art Gemini AI directly into your Home Assistant ecosystem. This App provides an OpenAI-compatible and Gemini-native v1 API bridge, empowering Home Assistant Assist, conversation agents, and automation scripts with advanced generative AI capabilities without requiring a Google Cloud API key.

> [!NOTE]
> This App utilizes a specialized fork of [Gemini-FastAPI](https://github.com/luuquangvu/Gemini-FastAPI) optimized for seamless Home Assistant integration and rapid updates.

---

## Technical Features

- **OpenAI-Compatible and Gemini-Native APIs**: Seamlessly integrates with any Home Assistant component or third-party client supporting the OpenAI API standard, and also exposes the stable Gemini v1 endpoints used by Google's Gen AI SDKs.
- **Dynamic Model Discovery**: Models are discovered from each Gemini account at startup and names come from Google. Call `GET /v1/models` to see what your accounts can serve; avoid hardcoding model names since they change as new models are released.
- **Cookie-Based Authentication**: Access Gemini via standard browser session cookies, bypassing complex Google Cloud Project configurations.
- **Conversation Context**: Supports multi-turn dialogue with memory, enabling more natural interactions for smart home control.
- **Google Search Grounding**: Leverages real-time web information for accurate response generation.
- **Multimodal Capabilities**: Native support for processing text, images, audio, and file attachments in automations; generated images, videos, and audio are stored and returned as links.
- **Multi-Account Support**: Add multiple Gemini accounts to spread requests across them and reduce rate limits.
- **Home Assistant Optimized**: Designed for local execution with simple configuration from the App's **Configuration** tab.

---

## Security and Privacy Considerations

- **Authentication Method**: This App uses browser cookies to authenticate with Google Gemini services. Be aware that this may violate Google's Terms of Service, which could result in account restrictions.
- **Recommended Practice**: It is strongly advised to use a **dedicated secondary Google account** for this integration to safeguard your primary account data.

---

## Installation and Configuration

> [!WARNING]
> **Use Firefox to extract cookies.** Recent versions of Chromium-based browsers (Chrome, Edge, Brave, etc.) use "Device Bound Session Credentials", which improves security but causes cookies to remain valid for only a few hours and prevents them from being renewed. Extract the `Cookie` header using **Firefox** for stable, longer-lived sessions.

### Step 1: App Installation

1. Add the [**luuquangvu/ha-addons**](https://github.com/luuquangvu/ha-addons) repository to your Home Assistant App Store.
2. Locate and install **Gemini FastAPI**.
3. Enter the Gemini `Cookie` header in the **Configuration** tab before using the App as a conversation agent.

### Step 2: Extract the Authentication Cookie Header (Firefox)

1. Open a **Private Window** in **Firefox** (recommended; see the warning above).
2. Log in to [https://gemini.google.com](https://gemini.google.com) with your secondary Google account.
3. Open **Developer Tools** (F12 or Right-click > Inspect).
4. Open the **Network** tab and reload the page.
5. Select any request to `gemini.google.com`, then under **Request Headers** copy the entire raw `Cookie` value (`name=value; name2=value2; ...`).
   - Do **not** copy only the values of individual cookie keys, and do **not** copy only the cookie names shown in examples. The App takes the entire raw `Cookie` header value.
   - It must include `__Secure-1PSID`; the live `processSession` transport also needs `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID`, and the rest of the signed-in cookie set (`SID`, `HSID`, `SSID`, `APISID`, `OSID`, ...) for request signing and BotGuard.
6. **Close the Firefox private window immediately** after copying. If the signed-in window stays open, Google can rotate cookies such as `__Secure-1PSIDTS` in the background, making the copied header stale and causing authentication errors.

> [!IMPORTANT]
> Enable [Gemini Apps activity](https://myactivity.google.com/product/gemini) for the Google account to ensure stable conversation persistence. Without it, a transient error, TLS session restart, or server reboot can cause Google to expire the conversation metadata, making the model lose the context of your multi-turn conversations.

### Step 3: App Configuration

1. Open the **Gemini FastAPI** App and go to the **Configuration** tab.
2. Under **Gemini accounts**, paste the entire raw `Cookie` header into the first account:
   - **Cookie header** (required to sign in): the whole `Cookie` value, which must include `__Secure-1PSID`, `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID`, and the rest of the signed-in cookie set.
3. **(Optional)** To use more than one Google account, click **Add** under **Gemini accounts** and enter the header for the next account.
4. **(Recommended)** Secure your API endpoint by entering an **API key**.
5. Leave the other options at their defaults unless you need to troubleshoot.
6. Click **Save**.

> [!NOTE]
> A Cookie header that does not name `__Secure-1PSID` is rejected with a clear error. If no account is configured at all, the App starts in **guest mode**: it can answer text prompts, but it has no conversation history, no file uploads, and no model choice. Refreshed cookies are stored in the App's `/data/cache` directory and persisted with its `/data` storage.

<!-- MD028/no-blanks-blockquote: Blank line inside blockquote -->

> [!IMPORTANT]
> Configuration is managed only from the **Configuration** tab. The App uses the upstream default `config/config.yaml` shipped inside its image and no longer creates, copies, or merges a configuration file in `/homeassistant/gemini-fastapi/config`. Only the options listed below are configurable; all other upstream settings use their defaults. On the first start after updating, the App removes the old `/homeassistant/gemini-fastapi/config` folder and moves the old `/homeassistant/gemini-fastapi/data` into its own `/data` storage. If no account is configured yet, the App starts in guest mode: enter your cookies and API key in the Configuration tab and restart it. `/homeassistant` is still mounted for this one-time migration and will be removed in a future release. If the folder is unavailable, the App still starts and retries the migration on a later start.

### Step 4: Deployment

1. Return to the Gemini FastAPI App page and click **Start**.
2. Review the **Log** tab to verify successful service initialization.

### Configuration Options

| Option      | Default           | Description                                                                                                                                                                |
| ----------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `api_key`   | empty             | Optional token that API clients must send. Leave empty to disable authentication.                                                                                          |
| `log_level` | `info`            | App logging level: `debug`, `info`, `warning`, or `error`.                                                                                                                 |
| `clients`   | one empty account | List of Gemini accounts. Each entry needs a Cookie header and can set an optional client ID, proxy, and Google account index. With no account, the App runs in guest mode. |

#### Gemini Account Fields

| Field      | Description                                                                                                                                                                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`       | Optional. Leave empty to derive a stable ID from `__Secure-1PSID` inside the header. Set an explicit ID if you want a readable name or need to pin an account.                                                                                                  |
| `cookies`  | **Required to sign in.** The entire raw `Cookie` header from a signed-in `gemini.google.com` session; it must include `__Secure-1PSID`, `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID`, and the rest of the signed-in cookie set. Leave empty for a guest. |
| `proxy`    | Optional proxy for this account, for example `socks5://127.0.0.1:1080`. Leave empty for a direct connection.                                                                                                                                                    |
| `authuser` | Optional Google account index (`0`, `1`, `2`, ...) when the signed-in browser session has multiple Google accounts. Leave empty to let the upstream library use its default (the first account, `0`). Only non-negative integers are allowed.                   |

### API Surfaces and Model Names

The App serves both OpenAI-compatible endpoints for Home Assistant and the stable Gemini-native v1 endpoints used by Google's Gen AI SDKs. OpenAI clients authenticate with `Authorization: Bearer <api_key>`; Gemini-native clients can use `x-goog-api-key` or the `key=` query parameter.

Model names are discovered from each configured Gemini account at startup and are not fixed by this App. Use `GET /v1/models` to list the models your accounts can actually serve, then use one of those returned names in requests. Names come from Google and change as new models are released, so avoid hardcoding old model names.

### Multiple Gemini Accounts

Each entry under **Gemini accounts** is applied as a separate upstream Gemini client. Requests are distributed across all configured accounts, which reduces per-account rate limits.

- The `cookies` header must include `__Secure-1PSID`, `__Secure-1PSIDTS`, `SAPISID` / `__Secure-1PAPISID`, and the rest of the signed-in cookie set; a header that names no account is rejected with a clear error. An empty entry is a guest.
- If no account is configured, the App starts in guest mode without reusing cookies cached for a previous account. Guest sessions can answer text prompts, but they have no conversation history, no file uploads, and no model choice.
- Upstream initializes accounts one at a time, so each additional account adds a startup delay of up to 30 seconds.
- Automatically generated client IDs are derived from `__Secure-1PSID` inside the header, so adding, removing, or reordering accounts does not reassign existing conversation history. Rotating `__Secure-1PSIDTS` keeps the ID; rotating `__Secure-1PSID` changes it, so set an explicit `id` if you need history to survive that.
- Set an explicit `id` if you want a readable name or need to pin an account across cookie changes.
- If you are upgrading and want to continue a conversation stored under an old client ID (for example `client-id-1`), set that `id` explicitly on the account.
- Use a different **Proxy URL** per account when the accounts should connect through different proxies.

---

## Home Assistant Integration

To utilize Gemini as a conversation agent, we recommend the [**Local OpenAI LLM**](https://github.com/luuquangvu/hass_local_openai_llm) integration.

1. **Install the Integration**:
   - **Marketplace (Recommended, Home Assistant 2026.11 or newer)**:
     [![Open Local OpenAI LLM in the Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=luuquangvu&repository=hass_local_openai_llm&category=integration)

     Local OpenAI LLM is a fork and **not listed** in the Marketplace catalog. Click the badge above to add it automatically, or in Home Assistant go to **Settings > Marketplace** and choose **Add from link**, then paste `https://github.com/luuquangvu/hass_local_openai_llm`. Select **Local OpenAI LLM** from the added repository and click **Install**. The Marketplace is built into Home Assistant 2026.11.0 and later; no separate HACS installation or restart is needed.

   - **HACS (Legacy, Home Assistant 2026.10.x or earlier)**:
     [![Add Local OpenAI LLM to HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=luuquangvu&repository=hass_local_openai_llm&category=integration)

     Local OpenAI LLM is **not in the default HACS catalog**. Make sure [HACS](https://hacs.xyz/) is installed, open **HACS > Integrations**, open the three-dot menu, and choose **Custom repositories**. Add `https://github.com/luuquangvu/hass_local_openai_llm` with category **Integration**, then search for **Local OpenAI LLM**, click **Download**, and restart Home Assistant.
2. **Add the Integration**: Navigate to **Settings > Devices & Services** and search for "Local OpenAI LLM".
3. **Connection Settings**:
   - **Base URL**: `http://YOUR_HA_IP:8000/v1` (or `http://127.0.0.1:8000/v1` if running on the same host)
   - **API Key**: The `api_key` from the App's **Configuration** tab.

---

## Containerized Deployment (Docker)

### Docker Compose

```yaml
services:
  gemini-fastapi:
    image: ghcr.io/luuquangvu/gemini-fastapi:latest
    container_name: gemini-fastapi
    restart: unless-stopped
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
      - ./cache:/app/cache
    environment:
      - "TZ=Asia/Ho_Chi_Minh"
      - "CONFIG_SERVER__API_KEY=your-api-key"
      - "CONFIG_GEMINI__CLIENTS__0__ID=main-client"
      - "CONFIG_GEMINI__CLIENTS__0__COOKIES=__Secure-1PSID=...; __Secure-1PSIDTS=...; SAPISID=...; __Secure-1PAPISID=...; SID=...; HSID=...; SSID=...; APISID=...; OSID=..."
      - "GEMINI_COOKIE_PATH=/app/cache"
```

### Docker CLI

```bash
docker run -d --name gemini-fastapi \
  -p 8000:8000 \
  -v ./data:/app/data \
  -v ./cache:/app/cache \
  -e "CONFIG_SERVER__API_KEY=your-api-key" \
  -e "CONFIG_GEMINI__CLIENTS__0__ID=main-client" \
  -e "CONFIG_GEMINI__CLIENTS__0__COOKIES=__Secure-1PSID=...; __Secure-1PSIDTS=...; SAPISID=...; __Secure-1PAPISID=...; SID=...; HSID=...; SSID=...; APISID=...; OSID=..." \
  -e "GEMINI_COOKIE_PATH=/app/cache" \
  ghcr.io/luuquangvu/gemini-fastapi:latest
```

> [!TIP]
> For multiple Gemini accounts, repeat the client variables with contiguous indexes: `CONFIG_GEMINI__CLIENTS__0__...`, `CONFIG_GEMINI__CLIENTS__1__...`, and so on.
>
> The `COOKIES` value must be the ENTIRE raw `Cookie` header (`name=value; name2=value2; ...`) copied from a signed-in request, not only individual cookie values or the keys shown in the examples.

---

## Troubleshooting

- **Authentication Failure**: If the log indicates initialization failure, your session cookies may have expired. Repeat the extraction process in **Firefox** (see the warning at the top of [Installation and Configuration](#installation-and-configuration)) and paste a fresh `Cookie` header; it must include `__Secure-1PSID` plus the rest of the signed-in set.
- **Guest Mode**: If no account is configured, or Google no longer accepts its header, the App runs in guest mode with text prompts only. Enter a fresh `Cookie` header in the **Configuration** tab to enable conversation history, file uploads, and model selection.
- **Connection Issues**: Verify that port `8000` is accessible and the `api_key` option matches your Home Assistant configuration.
- **Session Stability**: If cookies expire frequently, extract them with Firefox instead of a Chromium-based browser; see the warning at the top of [Installation and Configuration](#installation-and-configuration).

---

## Credits

- Based on the [Gemini-FastAPI](https://github.com/luuquangvu/Gemini-FastAPI) fork of [Nativu5/Gemini-FastAPI](https://github.com/Nativu5/Gemini-FastAPI), powered by the [HanaokaYuzu/Gemini-API](https://github.com/HanaokaYuzu/Gemini-API) project and its [luuquangvu/Gemini-API](https://github.com/luuquangvu/Gemini-API) fork.
