# FutureCraft

[English](#english) · [简体中文](#简体中文) · [MIT License](LICENSE)

## English

FutureCraft is a career-exploration prototype with a React web interface, a separate Express API, and native iOS sources. This repository also contains an Expo Gaokao study app and its serverless API code. These are different entry points, not one interchangeable app.

### Open the web interface locally

Use Node.js 22.12 or later on the 22.x line, or Node.js 24. Installing dependencies can require network access.

```bash
git clone https://github.com/shengdabai/Futurecraft.git
cd Futurecraft
npm ci --ignore-scripts
npm run dev -- --host 127.0.0.1 --port 3000 --strictPort
```

Open <http://127.0.0.1:3000/> to view the **Soul Scan** form and switch languages. You can inspect the opening interface without an account or a provider key. **Do not submit the form expecting an offline result.** Submit, job simulation, skill tree, and tutor actions need working API responses. The bundled tests supply mock responses, not a browsable offline demo. The Life Sim interface requests a video **script**, not a rendered video.

For a frontend-only build, run `npm exec -- vite build`. The built-in `npm run build` also installs dependencies in `api/`. Neither command starts an API or deploys anything.

### Choose the right app and API

| Entry | Scope and limits |
| --- | --- |
| [Web career prototype](App.tsx) | Soul Scan, career paths, job simulation, skill tree, tutor and life script interface. These are exploratory exercises, not validated career or salary predictions. |
| [Express backend](backend/README.md) | The local Vite server proxies same-origin `/api/*` to port 8080 and strips `/api`. The Express career routes need server configuration and a valid bearer token. The current web entry does not include sign-in or token provisioning. |
| [Vercel handler](api/index.ts) | The root [routing configuration](vercel.json) sends `/api/*` to this handler. It has in-memory demo auth and returns 503 for career AI routes. This route is not the Express API. |
| [Gaokao serverless code](api/ai/index.ts) and [Expo app](高考复习-mobile/README.md) | Separate study, notes and tutor code. A matching API is needed for login and syncing. The Gaokao handlers are not exposed by the root Vercel catch-all configuration as written. |
| [Native iOS source](FutureCraftiOS/APP_STORE_CHECKLIST.md) | Swift sources and an Xcode setup checklist. A ready-made Xcode project is not included. Source and checklist do not establish App Store availability, Apple sign-in or StoreKit readiness. |

Provider keys stay on the server. The Express career routes use Gemini and may send the information typed into the form or tutor to the provider. The Gaokao AI handler can send study inputs or images to Gemini. Its optional GetNote retrieval uses `GETNOTES_URL` and `GETNOTES_TOKEN` when both are set. Keep tokens and webhook URLs out of browser settings and Git. Use synthetic inputs when testing. If a webhook was previously exposed in a clone or fork, rotate it.

This README gives a local entry point. The maintainer website in the repository metadata is not a FutureCraft demo. No public hosted demo is confirmed here.

### Verify without provider credentials

From the repository root, after installing root dependencies:

```bash
npm ci --prefix api --ignore-scripts
npm run typecheck
npm test
```

[Root tests](tests/) use fixtures for career screens and API responses. The iOS session test uses `swiftc` where available, a local mock server and test storage, not an Apple account or a simulator. For [Express backend tests](backend/package.json), run `npm ci` and `npm test` from `backend/`. The backend tests need the native `better-sqlite3` binding. If there is no prebuilt binary for your Node.js version and platform, its installation needs a working local compiler toolchain. These checks do not verify real provider calls, private account flows, mobile builds, speech playback or deployments.

## 简体中文

FutureCraft 是一个职业探索原型。仓库里有 React 网页、独立 Express API 和原生 iOS 源码。另有一套高考学习 Expo 应用及 Serverless API，不能把两套入口混用。

### 先在本机打开网页

使用 Node.js 22.12+（22.x）或 Node.js 24。从仓库根目录按[本机启动命令](#open-the-web-interface-locally)安装并运行，在浏览器打开 <http://127.0.0.1:3000/>。无需账户或模型密钥就能查看「灵魂扫描」表单和切换语言。**提交表单后需要 API 响应，普通启动没有离线生成模式。** 职业模拟、技能树和导师可用离线测试中的模拟响应验证。人生模拟的输出是视频脚本，不是成片。

- [职业网页](App.tsx)通过本机 Vite 将 `/api/*` 转发到 8080，去掉 `/api` 前缀。[Express API](backend/README.md)需配置服务、供应商和有效 Bearer Token。当前网页未接登录与发放 Token 的入口。
- 根目录的 [Vercel 路由配置](vercel.json)指向 [Demo handler](api/index.ts)。它只提供内存演示认证，职业 AI 路由返回 503，不能替代 Express 服务。
- [高考 Expo 应用](高考复习-mobile/README.md)和[高考 AI API](api/ai/index.ts)属于另一条链路。登录、同步与在线辅导需要配套部署，根 Vercel 路由并未把请求分发到这些独立处理器。
- [原生 iOS 源码](FutureCraftiOS/APP_STORE_CHECKLIST.md)需按清单配置 Xcode，本仓未提供开箱即用的 Xcode 工程。源码和清单不能证明已经上架，也不能证明 Apple 登录或内购通过验收。

模型密钥只配置在服务端。职业功能可能把表单内容和对话发给 Gemini。高考 AI 处理器可能把学习内容或图片发给 Gemini，且仅当服务端同时配置了 `GETNOTES_URL` 和 `GETNOTES_TOKEN` 时才启用 GetNote 检索。不要把密钥或 Webhook URL 写进前端或 Git。测试请用虚构资料，曾经暴露的 Webhook 应轮换。

仓库元数据中的维护者官网不是本项目演示。按[离线验证命令](#verify-without-provider-credentials)跑测试时不需要真实账号或模型密钥。测试不能代替真实语音、移动端构建或生产部署验收。

## References · 相关项目

Built by **Tony Sheng**. [GitHub profile](https://github.com/shengdabai)

- [gaokao-600](https://github.com/shengdabai/gaokao-600)
- [gaokao-study-materials](https://github.com/shengdabai/gaokao-study-materials)
- [chinese-mission](https://github.com/shengdabai/chinese-mission)

## License · 许可证

Released under the [MIT License](LICENSE).
