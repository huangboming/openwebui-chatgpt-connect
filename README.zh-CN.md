# ChatGPT Connect for Open WebUI

通过 OpenAI 官方的 [**Sign in with ChatGPT**](https://developers.openai.com/siwc) 流程，直接在 Open WebUI 中使用你的 **ChatGPT 订阅**。

无需按量付费的 API Key，登录即可调用 ChatGPT 订阅内的模型，支持流式对话、图片识别、原文件直传、OpenAI 原生联网搜索、Open WebUI 工具调用（Tools）以及推理强度（Reasoning Effort）调节，并提供专属后台页面管理账号与模型。

[下载最新版本](https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest) · [安装与使用教程（博客）](https://huangboming.com/posts/using-chatgpt-subscription-in-open-webui/) · [更新日志](CHANGELOG.md) · [English](README.md)

## 环境要求

- Open WebUI **0.11.4 或更高版本**（单 worker 模式运行）
- Open WebUI 管理员权限
- 支持[在第三方应用中使用套餐额度](https://developers.openai.com/siwc/token-sharing-open-source)的 ChatGPT 账号
- 从本地电脑到 Open WebUI 服务器的 SSH 访问权限

每个 Open WebUI 实例绑定一个 ChatGPT 账号。仅在首次登录时需要通过 SSH 隧道完成授权，之后登录态会自动保存并在日常使用中自动续期。

## 安装与配置

图文步骤可参考博客文章：[在 Open WebUI 中使用 ChatGPT 订阅](https://huangboming.com/posts/using-chatgpt-subscription-in-open-webui/)。

### 1. 安装连接器 Function

1. 进入 Open WebUI 管理后台的 [**Functions**](https://docs.openwebui.com/features/extensibility/plugin/functions/) 页面。
2. 点击 **Import From Link**，粘贴以下链接导入：

   ```text
   https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest/download/openwebui_chatgpt_connect.py
   ```

   *（也可以从 [Release 页面](https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest)下载 `openwebui_chatgpt_connect.py`，手动新建 Function 并粘贴代码。）*
3. 保存并启用该 Function，然后点开它的 **Valves** 配置以下参数：

| 参数 | 说明 |
| --- | --- |
| `INTERNAL_API_KEY` | 至少 32 位的随机密钥，第 3 步配置连接时还会用到。 |
| `SSH_TARGET` | Open WebUI 所在主机的 SSH 地址，如 `user@example.com` 或 `~/.ssh/config` 中的主机别名。 |
| `CALLBACK_PORT` | 本地电脑上的空闲端口，默认为 `1455`。 |

可以用以下命令快速生成密钥：

```sh
openssl rand -hex 32
```

### 2. 登录 ChatGPT 账号

在浏览器中访问 Open WebUI 实例的 `/siwc/admin` 页面：

```text
https://your-open-webui.example/siwc/admin
```

1. 复制页面上生成的 SSH 隧道命令，在**本地电脑**的终端中运行。
   - **Docker 部署注意：** 如果 SSH 登录的是宿主机而非容器内部，请把命令里的远程端口改成宿主机实际映射出来的端口（例如容器启动参数为 `-p 3000:8080`，就把命令中的 `:127.0.0.1:8080` 改为 `:127.0.0.1:3000`），本地 `CALLBACK_PORT` 不用改。
2. 点击页面上的 **Continue with ChatGPT**，在浏览器中完成登录授权。
3. 页面显示已连接的账号信息后，即可在终端按 `Ctrl+C` 关掉 SSH 隧道。

### 3. 添加 Open WebUI 模型连接

在 `/siwc/admin` 页面的 **Set Up Open WebUI connection** 区域复制接口地址，然后到 Open WebUI 管理后台添加一个新的 [Responses 连接](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-open-responses/#step-1-add-or-edit-a-connection)：

| 配置项 | 值 |
| --- | --- |
| URL | 粘贴从 `/siwc/admin` 复制的地址 |
| API type | `Responses` |
| API key | 第 1 步设置的 `INTERNAL_API_KEY` |

注意保持 **Responses API stateful mode** 为关闭状态（默认关闭）。

### 4. 选择要启用的模型

默认会全选所有可用模型。在 `/siwc/admin` 页面勾选你希望在列表里显示的模型，点击 **Save changes** 保存即可。

Open WebUI 中所有拥有这些模型访问权限的用户，都会共享所绑定 ChatGPT 账号的套餐额度。你可以通过 Open WebUI 自带的模型权限功能分配使用范围；你对模型设置的权限、自定义名称、参数和头像在重新保存模型列表时都会保留。

### 5. 安装配套 Filter（推荐）

如果需要多轮工具调用、原生联网搜索或直接上传文档，请一并安装配套的 Filter：

1. 在 **Functions** 页面点击 **Import From Link**，粘贴：

   ```text
   https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest/download/chatgpt_responses_history.py
   ```

2. 保存并启用该 Filter，同时打开 **Global**（全局）开关。它会自动识别并仅对本插件提供的 `ChatGPT/` 模型生效，不影响其他模型。
3. 访问一次 Open WebUI 的 `/api/models?refresh=true` 刷新模型缓存，然后刷新浏览器页面。
4. 使用工具调用或联网搜索时，请确保开启流式输出（Streaming），并将模型的 **Function Calling** 设为 **Native**。

## 功能与日常使用

在模型列表中选择带有 `ChatGPT/` 前缀的模型即可开始对话。对话消耗的是[你 ChatGPT 套餐](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites)自带的额度或账户余额，可用模型和调用上限取决于你的订阅等级或工作区设置。你可以随时在 [ChatGPT 用量设置](https://chatgpt.com/settings/usage)中查看消耗情况。

### 图片与文档上传

- **图片识别：** 使用支持[视觉能力](https://developers.openai.com/api/docs/guides/images-vision#analyze-images)的模型时，可直接在输入框上传 PNG、JPEG、WEBP 或静态 GIF 图片，并在多轮对话中持续追问。
- **原文件直传：** 启用配套 Filter 后，上传的 PDF、Word、PPT、Excel、CSV 或纯文本等文件会以原始文件形式直接传给模型（绕过 Open WebUI 默认的 RAG 切片检索），并在后续对话中保持上下文。如果需要保留页面排版或文档内嵌图表，建议优先上传 PDF。单次请求上传的文档总大小上限为 50 MB（同时受 Open WebUI 自身上传大小限制）。Open WebUI 的知识库（Knowledge bases）功能不受影响，仍走原有的检索流程。

### 思考过程与推理强度

当模型返回[推理摘要（Reasoning Summaries）](https://developers.openai.com/api/docs/guides/reasoning#reasoning-summaries)时，界面会自动展示可折叠的思考过程。对于支持调节推理深度的模型，可以在对话的 **Advanced Parameters**（高级参数）中设置 **Reasoning Effort**。

### 工具调用（Tools）

在聊天框中启用所需的 [Open WebUI Tools](https://docs.openwebui.com/features/extensibility/plugin/tools/)，模型即可在对话中调用外部工具。工具的权限控制、执行与弹窗确认均由 Open WebUI 负责，配套 Filter 则负责在多步工具调用之间维护模型的推理上下文。

### 原生联网搜索（Web Search）

启用配套 Filter 后，`ChatGPT/` 模型可以直接使用 OpenAI 内置的联网搜索和网页阅读能力，无需额外配置第三方搜索引擎 API Key，也不用安装单独的联网工具：

1. 在 Open WebUI 管理后台开启全局 **Web Search**，并确认当前用户和目标模型均已开放联网搜索权限。
2. 在聊天输入框点亮 **Web Search**（联网搜索）开关。

开启后，模型会根据问题自行决定是否检索网络，或直接读取你在对话中发出的公开网页链接。搜索进度和参考来源会实时显示在 Open WebUI 的引用面板中：正文中实际引用的网页会生成内联角标，仅检索但未直接引用的链接则会标记为 **Search result**。其他渠道接入的模型仍保持原有的搜索方式。

### 账号管理

随时访问 `/siwc/admin` 调整可用模型或管理登录状态：

- **Usage**：跳转到 ChatGPT 官方用量统计页面。
- **Sign out**：退出当前 Open WebUI 实例上的登录会话。
- **Security settings**：跳转到 [ChatGPT 安全设置](https://chatgpt.com/settings/security)，可在 **Login connections** 中彻底移除应用授权。

## 版本更新

从 [Release 页面](https://github.com/huangboming/openwebui-chatgpt-connect/releases/latest)下载最新的 `openwebui_chatgpt_connect.py`（如果装了配套 Filter，也一并下载 `chatgpt_responses_history.py`），替换 Open WebUI 现有 Function 中的代码并保存。

更新保存后立即生效，原有的 ChatGPT 登录状态不会丢失。最后访问一次 `/api/models?refresh=true` 并刷新页面即可。

## 常见问题排查

- **卡在登录界面无法完成授权：** 检查本地终端里的 SSH 隧道命令是否还在运行，以及本地 `CALLBACK_PORT` 端口是否被占用。可在 `/siwc/admin` 页面取消当前登录再试一次。
- **聊天界面看不到模型：** 检查 Open WebUI 设置里的 `Responses` 连接是否已启用，去 `/siwc/admin` 点击一次 **Save changes**，然后刷新页面。
- **上传文档没有原样传给模型：** 检查配套 Filter 是否已启用且开启了 **Global**，访问 `/api/models?refresh=true` 刷新缓存，并确认单次文档总大小未超过 50 MB。若模型不支持某种文档格式，可转为 PDF 后重试。
- **工具调用在第一轮之后报错或中断：** 确认配套 Filter 已启用且开启 **Global**，访问 `/api/models?refresh=true` 刷新模型配置，并在新对话中确保开启了流式输出（Streaming）且 **Function Calling** 设为 **Native**。
- **无法使用联网搜索：** 确认 Open WebUI 管理后台、当前用户权限以及目标模型设置中均已允许 Web Search，且两个 Function 均已更新到最新版本。请直接使用输入框自带的联网开关，不要混用独立的联网搜索 Tool。
- **提示达到用量上限：** 前往 [ChatGPT 用量设置](https://chatgpt.com/settings/usage)查看你的订阅套餐余额或第三方应用调用限额。
- **登录页面提示回调日志警告（Callback logging warning）：** 在 Open WebUI 的环境变量 `AUDIT_EXCLUDED_PATHS` 中加入 `siwc/oauth/callback`，重启 Open WebUI 后再登录。

## 许可证

基于 [Apache License 2.0](LICENSE) 许可证开源。
