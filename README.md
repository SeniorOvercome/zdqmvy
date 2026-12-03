> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# D-01 · Market & Quant Cockpit

D-01 is a set of plugins for the DeepSeek Harness: one watches the market, the other executes a trading plan by the book. Both live in a single draggable split screen, and the read-side plus paper decisions are exposed to outside AI through MCP.

Everything runs locally, built on the Node standard library with no third-party dependencies and no build step. Keys, paper ledgers and review data never leave your machine.

<img width="1200" height="800" alt="96e100f3-73b1-4957-a470-dcc8ee1dab97" src="https://github.com/user-attachments/assets/a263ef15-f947-438e-b286-4d8267bfa6d3" />
<img width="1200" height="800" alt="50927c2c-be90-40d4-8e56-12c85f51e3f4" src="https://github.com/user-attachments/assets/5760de86-026f-4997-a117-45a7ced44596" />

---

## Installation

The `package.json` at the repo root is the bundle manifest (`dsh.bundle`). Hand the repo URL to DSH's plugin manager and it installs.

**Option 1: GitHub URL (recommended)**

In DSH, go to **Plugins** → **Add plugin** → paste:

```
https://github.com/AeolusJack/d01-suite
```

You can also just tell the Agent: install the D-01 bundle from `https://github.com/AeolusJack/d01-suite` and enable it.

Once installed, the left sidebar gets a single entry, **D-01 Cockpit · 量化**. Clicking it opens the split market + quant screen; the top bar switches between five views: 驾驶舱 / 行情 / 量化 / 研究 / 智能体.

**Post-install check**

1. The left sidebar has exactly one entry, **D-01 Cockpit · 量化**;
2. The split defaults to market on the left and quant on the right, the seam drags, and the top shows run status and data freshness;
3. The version badge in the top-right corner shows the installed version and prompts when you fall behind.

If you only want one of the panels, install from a git subdirectory instead: `git+https://github.com/AeolusJack/d01-suite.git#path:/packages/market-radar` (swap in `packages/d01-quant` for the quant panel).

**Option 2: local directory**

In the plugin manager, choose **Add plugin** → select this repo's root. DSH installs it as a link, so source edits need no reinstall. Best when you're modifying the code yourself.

**Environment**

- DSH 1.x (Web GUI)
- Node 18+; the MCP control plane needs Node ≥ 22.5 (it depends on `node:sqlite`)
- Neither sub-package has npm dependencies, so no `pnpm install` needed
- If Binance / Eastmoney / Sina are unreachable, you'll need a local proxy — see "Network and proxy" at the end

---

## What you get

### Cockpit

Market and quant sit side by side: charts on the left, order entry on the right. The seam in the middle drags and the ratio is remembered; on narrow screens it falls back to stacked panes. The top bar always shows this run's status (state + equity) and data freshness (how many sources are stale). Above the market chart runs a thin strip with the current live entry signal, including direction and strength — no page-hopping to hunt for it.

### D-01 Market

Three tabs — A-shares, crypto, futures. Data is fetched only when a tab is opened, refreshes every 30 seconds, and pauses when you navigate away.

- **A-shares**: indices, sector heatmap (leaders inside each cell), advance/decline distribution, main-force capital, gainers / net-inflow leaderboards, limit-up ladder, leading concepts, move attribution.
- **Crypto**: majors, candles (15m/1h/4h/1d), fear & greed, market-cap structure, market breadth, top 20 by market cap, movers.
- **Futures**: equal-weight composite index of 14 US-stock contracts, market outlook, sector strength, full-market contract quotes (including annualized funding rate), anomaly monitoring, single-symbol trajectory forecast (entry / stop / target / reward-to-risk / size per 10k U).

### D-01 Quant

First declare this round's four boundaries: take profit at what level, stop out at what level, how long to run, how many trades maximum. Press start and the engine runs; at the boundary it stops itself and writes a review.

- **Execution**: target-driven contract trading. Positions, equity, progress, signals and the trade log all live on the panel; the stop banner names exactly which boundary fired.
- **Trailing stop**: at 1R of open profit the stop moves to breakeven; past 1.6R it trails at 0.8R. On by default, configurable or switchable off.
- **Risk monitoring**: halts only when several bad signals appear at once; a single breach freezes new positions for 45 minutes.
- **Market brain**: once running, it fires passively on an interval and can only turn four knobs (entry threshold, pause new positions, trailing-stop tightness, per-symbol net-score nudge). It can't touch size or leverage, and every judgement is written to disk for audit.
- **Position lifecycle**: exceeding the configured maximum holding time first sends an IM notification (through whatever channel you've wired up — WeChat, Feishu, Telegram, etc.), giving you a window to intervene manually; without intervention it force-closes at expiry.
- **Research lab**: one data fetch runs the backtest forward and reverse, compared side by side; threshold parameter sweeps are supported too.
- **Cost**: every close records a fixed-point breakdown of round-trip fees, slippage and funding — no hiding behind gross P&L.

### AI takeover (MCP)

`packages/d01-quant/mcp/server.js` is a stdio MCP server that exposes the quant engine's read surface, compute surface and control surface to outside AI (Claude Code, DSH, and others).

- **Read surface**: capabilities, status, snapshot, history, brain reports, strategies, portfolio, risk guardrails, context, events
- **Pure compute**: backtest, parameter sweep, signal transform, cost estimate, paper replay
- **Control surface**: request/renew/release takeover, submit brain reports, submit/read decisions, claim tasks, query/cancel jobs
- **Notes**: append research notes

27 tools. Start it with:

```bash
node packages/d01-quant/mcp/server.js
```

Tools are named `mcp__d01-quant__<tool>`. Takeover runs through a lease state machine of `native → 待批准 (pending approval) → 活跃 (active) → 暂停 (paused)` and always requires human approval. Decision submissions pass a deterministic risk gate, `live` environments are rejected outright, and a model's self-reported confidence buys no risk budget. See [`packages/d01-quant/mcp/README.md`](packages/d01-quant/mcp/README.md) for the security boundaries.

---

## Support & community

If this is useful to you, a Star is welcome. For questions or strategy talk, join the Feishu group.

- **GitHub**: https://github.com/AeolusJack/d01-suite
- **Feishu group** (scan to join):

![飞书交流群](docs/images/feishu-group.png)

- **Sponsorship** (USDT on-chain, BEP20, 0.1 USDT minimum):

```
网络：BNB Smart Chain (BEP20)
地址：0xfE309e458bbd7227b41197Ea4Aa2E8BF8aEfb50F
```

![BiyaPay USDT](docs/images/biyapay-usdt.png)

---


## Versions & updates

- The version number lives in the root `package.json`; releases are tagged `vX.Y.Z`, and history is in [CHANGELOG.md](CHANGELOG.md).
- The badge in the panel's top-right shows your local installed version, the latest GitHub commit and that commit's version number; an "update" button appears when you fall behind.
- Updates go through the DSH plugin manager's `updateBundle`, the same path as a manual update there. The first update pins the install from tracking a branch to a specific commit.
- Rollback: pin the spec to the target commit, e.g. `git+https://github.com/AeolusJack/d01-suite.git#<full commit>`.

---

## Design notes

**The dashboard is ordered by how you read the market, not by data source.** Sector strength → leader positioning → capital direction → sentiment level → attribution sentence. Every block shares one visual language (red for up, green for down, sector heatmap, horizontal capital bars, hand-drawn SVG).
**归因是算出来的。** 多空倾向分是加权截断值（−100…100），每个数字都出自同一份快照，图和解说不会对不上。公式见 [`packages/market-radar/docs/DETAIL.md`](packages/market-radar/docs/DETAIL.md)。

**量化的边界写进产品。** 一轮先声明四条边界，到点自动停机、写复盘、给下一轮建议；风险监控只在多个坏信号同时出现时停机。

**数据可信度优先。** 币圈行情 `Binance → OKX → Gate` 三级兜底，每个源独立熔断器（连续失败 5 次熔断 60 秒），断线时回上一份可用快照并标 `stale`；涨幅榜过滤微盘噪音，普涨日宁可不列，也不拿「跌最少的」凑数。

---

## 网络与代理

Node 的 `fetch` 不读系统代理，插件自带探测：`MARKET_RADAR_PROXY` → `HTTPS_PROXY` → `ALL_PROXY` → `127.0.0.1:7897 / 7890 / 10809`。直连失败会自动改走代理并记住选择，`/market-radar/api/health` 能看到代理状态。

- `api.binance.com` 部分地区返回 451，行情统一走 `data-api.binance.vision`
- 没有代理也能用：先代理、再试直连，失败信息同时带两条链路的错误
- 上游短暂挂掉不会白屏：成功后落盘缓存 6 小时，失败返回 `200 + stale` 并标注年龄
- 东方财富需要 `Referer`，新浪需要 `Referer` + GB18030，Host 侧已处理

完整源清单见 [`docs/DATA-SOURCES.md`](docs/DATA-SOURCES.md)。

---

## 目录结构

```
d01-suite/
├── package.json               # 组合包清单：dsh.bundle.patch + dsh.client
├── cordis.patch.yml           # 三行插件：d01-suite / market-radar / quant
├── host.js                    # 裸行宿主：让 dsh.client 进入浏览器图谱
├── client.js                  # 浏览器包（生成物，不要手改）
├── scripts/bundle-client.mjs  # 生成器 + --check
├── icon.svg  locale/{zh,en}.json
├── README.md / README.en.md / CHANGELOG.md / LICENSE
├── compatibility-matrix.json  # DSH/Node/上游 commit 兼容矩阵
├── docs/                      # ARCHITECTURE / DATA-SOURCES / STRATEGY-AUTHORING / PROGRESS / SPEC-GAPS
├── tests/                     # 177 项回归测试
└── packages/
    ├── cockpit/               # 驾驶舱 Client 源（双屏 + 信号条 + 研究 + 智能体 + 关于）
    ├── market-radar/          # 面板「D-01 行情」
    │   ├── index.js           #   Host：路由/缓存/聚合/归因/熔断
    │   ├── source-state.js    #   每源熔断器
    │   ├── equity.js / macro.js / update.js / net.js
    │   └── client.js          #   Client 源
    └── d01-quant/             # 面板「D-01 量化」
        ├── index.js           #   Host：/d01/api/* 路由
        ├── assets/            #   飞书群 / 赞助二维码
        ├── client.js          #   Client 源
        ├── mcp/               #   MCP stdio 服务器（27 工具）
        └── quant/             #   引擎模块
            ├── engine.js / paper.js / risk.js / execution.js / archive.js
            ├── session.js / config.js / paths.js / runtime-lock.js
            ├── strategies.js / user.js / library.js / notes.js / export.js / importer.js
            ├── backtest.js / paper-run.js / signal-transform.js / lifecycle.js / holding-policy.js
            ├── cost.js / control.js / agent-db.js / agent-control.js / decision.js
            ├── dataset.js / providers.js / venue.js / venue-okx.js / llm.js / context.js
            └── ...
```

运行时状态在用户主目录 `~/.dsh/d01-quant/state/`（可用 `D01_STATE_DIR` 改），不在插件目录里，升级或重装不会丢密钥、纸面账本和正在跑的一轮。归档目录（默认状态目录下 `archive/`）统一放历史、笔记、策略源码和导出结果。

---

## 开发

- Host 侧没有构建：改 `packages/*/index.js` 后重载插件行；
- 浏览器侧共用一个产物：改 `packages/<pkg>/client.js` → `node scripts/bundle-client.mjs` → 等 Client HMR 更新；
- 自检：`npm run check`（bundle --check + node --check）+ `npm test`（177 项）；
- 调试接口（只读、匿名）：`/market-radar/api/health|caps`、`/d01/api/health|snapshot|session|execution|catalog|archive|about|caps`；
- 发版：改 `package.json` 的 `version` + 写 `CHANGELOG.md` → 提交 → `git tag vX.Y.Z && git push --tags` → GitHub 按标签写发布说明。

---

## 边界与免责

- 行情来自公开接口，只读，不碰任何账号、持仓或登录态，也不需要 API key。
- 量化实盘下单用你自己的交易所密钥，风险和合规责任由使用者承担。密钥只需要合约交易权限，不要开提现。
- 归因和预测是规则化因子加权，不做统计拟合、不含新闻财报，给的是当下多空力量的相对位置和风控参数，不是收益承诺，也不构成投资建议。
- Pre-IPO 合约（OPENAI / ANTHROPIC / OURA / MOONSHOT）没有公开股票对照，基差和费率更容易失真。
- 东财涨停池只在交易日有当日数据，节假日返回上一交易日。

## License

[MIT](LICENSE) © 2026 AeolusJack

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
