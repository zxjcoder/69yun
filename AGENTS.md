# AGENTS.md

## Cursor Cloud specific instructions

### 项目简介
`am-check-in` 是一个单文件（`_worker.js`）的机场自动签到脚本，同一份代码可运行于 GitHub Actions、Cloudflare Workers 和 Cloudflare Pages 三种环境。无独立后端/数据库，核心逻辑是向第三方机场 API 发起「登录 → 签到 → （可选）Telegram 通知」。配置全部通过环境变量传入（`JC_TYPE`、`DOMAIN`、`USERNAME`、`PASSWORD`、可选 `TOKEN`/`TG_TOKEN`/`TG_ID`），详见 `README.md`。

### 依赖与运行
- 唯一依赖是 `node-fetch`，由启动更新脚本的 `npm install` 安装。仓库刻意不保留 lockfile。
- 无 lint 配置、无自动化测试框架（不要假设存在 `npm test`/`npm run lint`）。
- 运行命令见 `package.json`：`npm start` 即 `node _worker.js`。

### 重要 gotcha：Node 版本影响自动运行行为
`_worker.js` 用 `typeof globalThis.fetch === "undefined"` 判断是否为「旧版 Node」环境。**只有在没有全局 `fetch` 时（Node < 18）**，脚本才会动态导入 `node-fetch` 并立即调用一次 `handler.scheduled()` 执行签到（GitHub Actions CI 固定用 Node 16，因此那里会真正跑签到）。

本 VM 使用 Node 18+（当前 v22），已内置全局 `fetch`，所以直接 `node _worker.js` / `npm start` **不会**执行签到，只会打印「已使用内置 fetch」后退出。要在现代 Node 上端到端触发签到逻辑，需导入默认导出后手动调用 handler，例如：

```js
import handler from './_worker.js';
const env = { JC_TYPE: '69yun69', DOMAIN: 'http://127.0.0.1:8787', USERNAME: '...', PASSWORD: '...' };
await handler.scheduled(null, env);        // 模拟 cron 定时签到
// 或 await handler.fetch(new Request('https://x/<TOKEN>'), env);  // 模拟 Cloudflare 手动签到路由
```

### 本地端到端测试
真实签到需要真实机场账号（`DOMAIN`/`USERNAME`/`PASSWORD`）指向线上机场；本环境无凭据。可用本地 mock HTTP 服务器模拟 `69yun69` 类型接口来验证核心流程：`POST /auth/login` 返回 `{ret:1}` 并带 `Set-Cookie`，`POST /user/checkin` 返回 `{ret:1,msg:"..."}`，把 `DOMAIN` 指向该 mock 即可跑通登录+签到。
