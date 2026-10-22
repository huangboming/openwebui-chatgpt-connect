# ChatGPT Connect for Open WebUI

Use your **ChatGPT subscription** in Open WebUI through OpenAI's official [**Sign in with ChatGPT**](https://developers.openai.com/siwc) flow.

It connects your ChatGPT plan directly to Open WebUI—supporting streaming chat, vision, native document uploads, OpenAI web search, Open WebUI Tools, and configurable reasoning effort, all managed from a built-in admin page.

[Download the latest release](https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest) · [Changelog](CHANGELOG.md) · [简体中文](README.zh-CN.md)

## Requirements

- Open WebUI **0.11.4 or later** (running with a single worker)
- Admin access to Open WebUI
- A ChatGPT account eligible for [plan usage in other apps](https://developers.openai.com/siwc/token-sharing-open-source)
- SSH access from your computer to the Open WebUI host

Each Open WebUI instance connects to one ChatGPT account. You only need an SSH tunnel during initial sign-in; after that, your session is saved and refreshed automatically.

## Setup

### 1. Install the connector Function

1. In the Open WebUI admin panel, go to [**Functions**](https://docs.openwebui.com/features/extensibility/plugin/functions/).
2. Click **Import From Link** and paste:

   ```text
   https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest/download/openwebui_chatgpt_connect.py
   ```

   *(Alternatively, download `openwebui_chatgpt_connect.py` from the [latest release](https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest) and paste it into a new Function.)*
3. Save and enable the Function, then open its **Valves** and configure:

| Valve | Value |
| --- | --- |
| `INTERNAL_API_KEY` | A random secret (at least 32 characters). You'll reuse this in step 3. |
| `SSH_TARGET` | SSH target for your Open WebUI host (e.g., `user@example.com` or an alias from `~/.ssh/config`). |
| `CALLBACK_PORT` | An available local port on your computer (default: `1455`). |

You can generate a key with:

```sh
openssl rand -hex 32
```

### 2. Sign in with ChatGPT

Open `/siwc/admin` on your Open WebUI instance:

```text
https://your-open-webui.example/siwc/admin
```

1. Copy the SSH tunnel command shown on the page and run it in a terminal on your computer.
   - **Running in Docker?** If you SSH into the Docker host rather than the container, change the remote port in the tunnel command to your published host port (for example, if you run `-p 3000:8080`, change `:127.0.0.1:8080` to `:127.0.0.1:3000`). Keep the local `CALLBACK_PORT` as-is.
2. Click **Continue with ChatGPT** and complete sign-in in your browser.
3. Once `/siwc/admin` shows your connected account, press `Ctrl+C` in your terminal to close the SSH tunnel.

### 3. Add the Open WebUI connection

Under **Set Up Open WebUI connection** on `/siwc/admin`, copy the endpoint URL and add a [Responses connection](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-open-responses/#step-1-add-or-edit-a-connection) in Open WebUI's admin settings:

| Setting | Value |
| --- | --- |
| URL | Copy from `/siwc/admin` |
| API type | `Responses` |
| API key | Your `INTERNAL_API_KEY` |

Leave **Responses API stateful mode** turned off (the default).

### 4. Select models

All available models are enabled by default. On `/siwc/admin`, check the models you want to expose in Open WebUI and click **Save changes**.

Anyone granted access to these models in Open WebUI will share the connected ChatGPT account's usage allowance. You can control who can use them via Open WebUI's model permissions—existing permissions, custom model names, parameters, and avatars are preserved across saves.

### 5. Install the companion Filter (recommended)

To use multi-turn tool calling, native web search, and direct document uploads, install the companion Filter:

1. In **Functions**, click **Import From Link** and paste:

   ```text
   https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest/download/chatgpt_responses_history.py
   ```

2. Save and enable the Filter, then turn on **Global**. It only affects `ChatGPT/` models from this connector.
3. Visit `/api/models?refresh=true` on your Open WebUI instance and reload the page.
4. To use tools or web search, make sure streaming is enabled and **Function Calling** is set to **Native**.

## Usage

Pick any `ChatGPT/` model in the chat selector to start a conversation. Requests count toward [your ChatGPT plan's allowance](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites) or credits balance. You can check your remaining quota anytime in [ChatGPT usage settings](https://chatgpt.com/settings/usage).

### Images and documents

- **Images:** Attach PNG, JPEG, WEBP, or non-animated GIF images directly in the chat composer with any [vision-capable model](https://developers.openai.com/api/docs/guides/images-vision#analyze-images).
- **Documents:** With the companion Filter enabled, uploaded files (PDF, Word, PowerPoint, Excel, CSV, plain text, etc.) are sent directly to the model in their original form rather than through Open WebUI's RAG pipeline, and stay in context for follow-up turns. Use PDF when layout or embedded visuals matter. Total document size per request is capped at 50 MB (subject to Open WebUI's own upload limits). Open WebUI Knowledge bases continue to use standard RAG retrieval.

### Reasoning effort and thinking summaries

Models that emit [reasoning summaries](https://developers.openai.com/api/docs/guides/reasoning#reasoning-summaries) display their thought process in collapsible thinking blocks. For models with adjustable reasoning, set **Reasoning Effort** under **Advanced Parameters** in the chat settings.

### Tools

Enable [Open WebUI Tools](https://docs.openwebui.com/features/extensibility/plugin/tools/) in a chat to let the model call external functions. Open WebUI handles tool execution, permissions, and user confirmations, while the companion Filter preserves reasoning state across multi-step tool calls.

### Native web search

With the companion Filter installed, `ChatGPT/` models can use OpenAI's built-in web search and page reading—no third-party search API key or extra Tool required:

1. Enable **Web Search** in Open WebUI's admin settings, and ensure it is allowed for both the user and the model.
2. Toggle on **Web Search** in the chat composer.

When the switch is on, the model decides when to search the web or open URLs you share. Live progress and sources appear in Open WebUI's citations panel: sources actually cited in the answer are linked inline, while additional pages found during search are listed as **Search result**. Other model providers in Open WebUI keep their normal web search behavior.

### Managing your account

Visit `/siwc/admin` at any time to change enabled models or manage your session:

- **Usage** opens your ChatGPT usage dashboard.
- **Sign out** clears the local session on your Open WebUI host.
- **Security settings** opens [ChatGPT security settings](https://chatgpt.com/settings/security), where you can revoke the app under **Login connections**.

## Updating

Download `openwebui_chatgpt_connect.py` (and `chatgpt_responses_history.py`, if installed) from the [latest release](https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest), replace the code in your existing Open WebUI Functions, and save.

Updates take effect immediately without signing you out. Afterward, visit `/api/models?refresh=true` and reload Open WebUI.

## Troubleshooting

- **Sign-in hangs or fails to complete:** Make sure the SSH tunnel command is still running and `CALLBACK_PORT` isn't in use on your computer. Cancel the attempt on `/siwc/admin` and try again.
- **Models don't show up:** Check that the `Responses` connection is enabled in Open WebUI settings, click **Save changes** on `/siwc/admin`, and reload the page.
- **Uploaded documents aren't read natively:** Confirm the companion Filter is enabled with **Global** turned on, refresh `/api/models?refresh=true`, and verify the files are under 50 MB total. If a model rejects a file format, try converting it to PDF.
- **Tool calls fail after the first turn:** Make sure the companion Filter is enabled with **Global** on, refresh `/api/models?refresh=true`, and start a new chat with **Native** function calling and streaming enabled.
- **Web search isn't working:** Verify that Web Search is enabled in Open WebUI admin settings, permitted for your user account and model, and both Functions are up to date. Use the built-in **Web Search** toggle in the composer rather than a separate search Tool.
- **Usage limit reached:** Check [ChatGPT usage settings](https://chatgpt.com/settings/usage) to see your plan or app quota.
- **Callback logging warning on `/siwc/admin`:** Add `siwc/oauth/callback` to Open WebUI's `AUDIT_EXCLUDED_PATHS` environment variable and restart Open WebUI before signing in.

## License

Licensed under the [Apache License 2.0](LICENSE).
