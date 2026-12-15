# A2ABulk MCP — 分发仓库交接单（HANDOFF）

- **最后更新**：2026-12-16 02:26（UTC+8）
- **主分支**：`main`（公开仓库 `https://github.com/worluxsports-stack/a2abulk-mcp`）
- **当前发布版本**：`v1.2.0`（Release：`https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.2.0`）
- **线上远程 MCP 端点**：`https://a2abulk.com/mcp`（Streamable HTTP `2025-03-26`，免 API Key 即可发现、查箱规、比价与锁报价）

---

## 一、已完成升级与真实全渠道发布记录（2026-12-16）

### 1. 清单升级到最新货盘口径（`5f26b21` / Tag `v1.2.0`）
- 彻底清理 `12-13` 初版残留的过时 `60 SKUs` 硬编码，对齐线上实时库（`82` 个在售整箱 Lot / `1,502` 条 1:1 活跃变体），统一表述为 **`80+ Live Ready-to-Ship Master-Carton Lots (1,500+ 1:1 Variants)`**，补齐新上架的 **滑雪镜、头盔（滑雪/骑行/MTB/儿童）、防风保暖滑雪手套**、1:1 `hub_variant_id` 变体选择、多渠道 4PX（海派 DDP / 美森 12 天 / LCL / 空派 / 快递 / FOB / EXW）实时比价、全局混箱购物车 + 分港装箱单、PayPal/卡 `<= $1,500` 直付与 WorldFirst USD/EUR SEPA 锁汇，以及集团母站 `https://worlux.com`。
- 升级 [server.json](../server.json) 至最新官方 Schema `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`（`description` 严格 `<= 100` 字符、补齐 R2 正式图标与 `title`），通过官方 `mcp-publisher v1.8.33 validate` 校验。
- 新增 [.github/workflows/publish-mcp-registry.yml](../.github/workflows/publish-mcp-registry.yml)（GitHub OIDC `id-token: write` 自动认证发布，后续每次打 `v*` tag 自动同步至官方 MCP Registry）。
- 更新 GitHub 仓库简介与 10 个核心发现标签（`mcp`、`mcp-server`、`remote-mcp`、`model-context-protocol`、`streamable-http`、`b2b`、`wholesale`、`supply-chain`、`ecommerce`、`a2a`），创建正式 `v1.2.0` Release。

### 2. 外部平台真实发布与提交台账（零付费，全部实测有据）

| 平台 | 状态 | 真实凭证 URL / 结论 |
| :--- | :---: | :--- |
| **Official MCP Registry**（官方总注册表） | **已上线激活** | `https://registry.modelcontextprotocol.io/v0.1/servers?search=a2abulk`（`io.github.worluxsports-stack/a2abulk-mcp` `v1.2.0`，`status: active`，GitHub Actions Run `49611378725`） |
| **GitHub 公开仓库 + v1.2.0 Release** | **已上线** | `https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.2.0` |
| **mcp.so（`chatmcp/mcpso`）** | **已免费提交待收录** | `https://github.com/chatmcp/mcpso/issues/9915`（绕过 $69 网页加急费，走官方免费 GitHub 社区提交通道） |
| **mcpservers.org**（`wong2/awesome-mcp-servers` 官方入口） | **已免费提交待审核** | 通过 `https://mcpservers.org/submit` 提交成功（已自动核验通过官方 MCP Registry ID，预计 2 周内审核并邮件通知 `wholesale@a2abulk.com`） |
| **remote-mcp.com / `jaw9c/awesome-remote-mcp-servers`** | **已提 PR 待合并** | `https://github.com/jaw9c/awesome-remote-mcp-servers/pull/4198`（`Add A2ABulk Wholesale (E-Commerce)`） |
| **PulseMCP** | **官方已暂停手工提交** | `https://www.pulsemcp.com/submit` 全局暂停人工提报，官方明确指引“发到 Official MCP Registry 后自动抓取”——前置条件已满足 |
| **Glama（`glama.ai/mcp/connectors`）** | **待同步或人工登录认领** | 刚发官方 Registry 尚未自动抓取；手工 `Add Server` 需人工登录 Glama（注册含人机验证未越界代操作），直达入口：`https://glama.ai/sign-in?returnPath=%2Fmcp%2Fconnectors` |
| **Smithery（`smithery.ai`）** | **平台已关停自助上架** | Smithery 并入 Arcade 后已于 2026-10-31 永久关停自助发布与 CLI（`/new` 返回 404），仅保留只读精选目录 |

---

## 二、妥协与未补齐清单

1. **Glama 认领与 `punkpeye/awesome-remote-mcp-servers`（5,810 Stars）PR 待解锁**：`punkpeye/awesome-remote-mcp-servers` 硬性要求 Glama Connector 页面已上线且在官网（如 `a2abulk.com/developers`）挂回链徽章；等 Glama 自动抓到 `io.github.worluxsports-stack/a2abulk-mcp`（或您 10 秒用 GitHub 登录 Glama 点一次 `Add Server`）后，再补挂徽章并提交该 PR。
2. **三个社区目录处于正常审稿排队期**：`mcp.so`（Issue `#9915`）、`mcpservers.org`（预计 ≤2 周，通知发至 `wholesale@a2abulk.com`）、`remote-mcp.com`（PR `#4198`）均已走免费通道提交，后续需关注 GitHub / 邮箱审核通知。
3. **Smithery 平台已永久关停自助发布**：仓库中保留 [smithery.yaml](../smithery.yaml) 仅作历史兼容，不再作为有效分发渠道。
4. **ChatGPT GPT Store / Google Merchant Center 本轮未触发**：本轮优先打通免费高权重 MCP 官方总库与核心社区目录；如需把 `openapi.json` 打包成 ChatGPT GPT Store 公开助手或接 GMC 免费商品流，可另起一轮推进。
