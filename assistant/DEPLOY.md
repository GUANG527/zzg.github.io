# AI 技术展示与对话助手

GitHub Pages 发布静态展示，Cloudflare Worker 执行站内检索、范围判定及模型调用。浏览器通过 HTTPS 接收 SSE 文本流。助手检索由对外展示版生成的材料，链接可以回到相应项目或能力节点。

## 首次发布

1. 将本目录的 `index.html`、`assistant/`、`.github/workflows/publish.yml`、`.gitignore` 和本说明放到目标 GitHub 仓库的根目录。
2. 在 Cloudflare 账户中开通 Workers 的 `workers.dev` 子域，准备该账户的 Workers 部署 API Token 和 Account ID。
3. 在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中，添加 `CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID` 和 `DEEPSEEK_API_KEY`。部署时，DeepSeek 密钥写入 Worker 的加密运行时密钥。
4. 在仓库的 **Settings → Pages** 选择 **GitHub Actions**。在 **Actions** 中运行「发布技术展示与 AI 助手」。工作流先部署 Worker 并用一条站内问题验证真实流式回答，再发布静态首页。
5. 打开工作流产出的 Pages 地址，发送一条项目问题和一条材料外问题。项目问题应逐段显示正文并给出站内链接，材料外问题应在范围判定后结束。

源站浏览器域名按 `https://guang527.github.io` 配置。如果使用自定义域名，需要同步修改 Worker 的允许来源。

如果 Worker 已用 Wrangler 登录部署，可将它的 `https://…workers.dev` 根地址保存为仓库 Actions 变量 `PORTFOLIO_WORKER_URL`。发布工作流会复用该 Worker，先核验其健康状态与真实流式回答，再部署 Pages。Worker 的运行时 Secret 由 Cloudflare 管理。

## 更新与恢复

修改私有工程中的 Markdown 后，重建工程版并运行 `生成展示版.py`，它会同步生成本目录的 `index.html` 和 `assistant/knowledge.json`。将产物更新到 GitHub 仓库，再运行发布工作流。展示材料、构建输出和聊天请求均使用同一发布版本。

回退时将 GitHub Pages 发布源恢复到先前成功的静态版本。需要停用助手接口时，可在 Cloudflare 管理后台停用 Worker 或移除其模型密钥。

## 技术依据

- 本地技术库的 4.2.14 用于核对检索粒度和无答案测试，4.4.11 用于核对 UTF-8 分片、流式错误和完成标记。站点语料来自当前公开展示，初版用文本检索和答前判定，后续根据误拒和漏召回情况评估向量检索。
- GitHub Pages 承载静态 HTML，GitHub Actions Secrets 提供部署阶段的凭据。[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) · [Actions Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- Cloudflare Workers 保存运行时密钥，并对公开提问入口限流。[Workers Secrets](https://developers.cloudflare.com/workers/configuration/secrets/) · [Rate Limit Binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)
- DeepSeek Chat Completions 开启流式输出，服务端限制每次回答最多 1500 token。请求模型使用 `deepseek-v4-flash`。按官方模型文档，这个旧名称当前实际路由到 V4.1 Flash。[DeepSeek 模型说明](https://api-docs.deepseek.com/quick_start/pricing/) · [Chat Completions](https://api-docs.deepseek.com/api/create-chat-completion/)
