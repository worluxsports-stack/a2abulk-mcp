# A2ABulk MCP — 分发仓库交接单（HANDOFF）

- **最后更新**：2026-12-16 06:14（UTC+8）
- **主分支**：`main`（公开仓库 `https://github.com/worluxsports-stack/a2abulk-mcp`）
- **当前发布版本**：`v1.2.0`（Release：`https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.2.0`）
- **线上远程 MCP 端点**：`https://a2abulk.com/mcp`（Streamable HTTP `2025-03-26`，免 API Key 即可发现、查箱规、比价与锁报价）

---

## 一、已完成升级与真实全渠道发布记录（2026-12-16 Wave 1 + Wave 2）

### 1. 清单升级到最新货盘口径（`5f26b21` / Tag `v1.2.0`）
- 彻底清理 `12-13` 初版残留的过时 `60 SKUs` 硬编码，对齐线上实时库（`82` 个在售整箱 Lot / `1,502` 条 1:1 活跃变体），统一表述为 **`80+ Live Ready-to-Ship Master-Carton Lots (1,500+ 1:1 Variants)`**，补齐新上架的 **滑雪镜、头盔（滑雪/骑行/MTB/儿童）、防风保暖滑雪手套**、1:1 `hub_variant_id` 变体选择、多渠道 4PX（海派 DDP / 美森 12 天 / LCL / 空派 / 快递 / FOB / EXW）实时比价、全局混箱购物车 + 分港装箱单、PayPal/卡 `<= $1,500` 直付与 WorldFirst USD/EUR SEPA 锁汇，以及集团母站 `https://worlux.com`。
- 升级 [server.json](../server.json) 至最新官方 Schema `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`（`description` 严格 `<= 100` 字符、补齐 R2 正式图标与 `title`），通过官方 `mcp-publisher v1.8.33 validate` 校验。
- 新增 [.github/workflows/publish-mcp-registry.yml](../.github/workflows/publish-mcp-registry.yml)（GitHub OIDC `id-token: write` 自动认证发布，后续每次打 `v*` tag 自动同步至官方 MCP Registry）。
- 更新 GitHub 仓库简介与 10 个核心发现标签（`mcp`、`mcp-server`、`remote-mcp`、`model-context-protocol`、`streamable-http`、`b2b`、`wholesale`、`supply-chain`、`ecommerce`、`a2a`），创建正式 `v1.2.0` Release。

### 2. 外部平台真实发布与提交台账（Wave 1 + Wave 2，零付费，全部实测有据）

| 平台 | 状态 | 真实凭证 URL / 结论 |
| :--- | :---: | :--- |
| **Official MCP Registry**（官方总注册表） | **已上线激活** | `https://registry.modelcontextprotocol.io/v0.1/servers?search=a2abulk`（`io.github.worluxsports-stack/a2abulk-mcp` `v1.2.0`，`status: active`，GitHub Actions Run `49611378725`） |
| **Glama MCP Connectors & Servers** | **已自动上线 · A 级** | `https://glama.ai/mcp/connectors/io.github.worluxsports-stack/a2abulk-mcp` & `https://glama.ai/mcp/servers/worluxsports-stack/a2abulk-mcp`（**Healthy / 100% 在线 / TDQS Grade A 3.9/5.0 / 6/6 工具全可见**；官网 `a2abulk.com/developers` 已挂回链徽章） |
| **A2A Registry**（Google A2A 开放注册表） | **已免费上线激活** | `https://www.a2a-registry.org/agent/com.a2abulk.a2abulk_wholesale_procurement_agent`（自动扫描 A2A v1.0 `agent.json`，全部 3 项技能公开可查） |
| **GitHub 公开仓库 + v1.2.0 Release** | **已上线** | `https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.2.0` |
| **punkpeye/awesome-remote-mcp-servers**（5,824 Stars） | **已提 PR 待合并** | `https://github.com/punkpeye/awesome-remote-mcp-servers/pull/8636`（`E-Commerce` 类目，附 Glama A 级徽章与 `a2abulk.com/developers` 回链） |
| **ai-boost/awesome-a2a**（722 Stars） | **已提 PR 待合并** | `https://github.com/ai-boost/awesome-a2a/pull/377`（`Platforms & Integrated Solutions`） |
| **remote-mcp.com / `jaw9c/awesome-remote-mcp-servers`**（1,245 Stars） | **已提 PR 待合并** | `https://github.com/jaw9c/awesome-remote-mcp-servers/pull/4198` |
| **mcp.so（`chatmcp/mcpso`）** | **已免费提交待收录** | `https://github.com/chatmcp/mcpso/issues/9915`（走官方免费 GitHub 社区队列） |
| **mcpservers.org**（`wong2/awesome-mcp-servers`，4,428 Stars） | **已免费提交待审核** | 已通过 `https://mcpservers.org/submit` 自动核验提交（预计 2 周内审核并通知 `wholesale@a2abulk.com`） |
| **Google Merchant Center 免费商品流** | **Feed 已上线，待开户绑定** | `https://a2abulk.com/feeds/google-merchant.xml`（30 条直购变体）& `?scope=all`（1,501 条全库）已上线 `HTTP 200`；`worluxsports@gmail.com` 尚未创建 Merchant Center 账号，需老板在 `merchants.google.com/signup` 开户后填入 Feed URL |
| **ChatGPT GPT Store（Custom GPT）** | **OpenAPI 已就绪，待人工过码发布** | `https://a2abulk.com/openapi.json`（OpenAPI `3.1.0` `v1.2.0`）与 `https://a2abulk.com/policies` 已就绪；当前会话 `/gpts/editor` 出现只读态与 Cloudflare Turnstile 人机验证，未越界绕过，需老板手动粘贴配置发布 |
| **PulseMCP** | **官方已暂停手工提交** | 官网指引“发到 Official MCP Registry 后自动抓取”——前置条件已满足 |
| **Smithery（`smithery.ai`）** | **平台已关停自助上架** | 并入 Arcade 后已于 2026-10-31 永久停用自助上架与 CLI |

---

## 二、妥协与未补齐清单

1. **Google Merchant Center 开户需老板实名/手机号认证一次**：`worluxsports@gmail.com` 当前无 Merchant Center 账号，无法代填企业税务与手机验证；开户完成后直接填 `https://a2abulk.com/feeds/google-merchant.xml` 即可实现每日自动同步。
2. **ChatGPT GPT Store 触发只读/Cloudflare 人机验证**：未越界代过验证码，需老板在正常 ChatGPT 网页打开 `https://chatgpt.com/gpts/editor` 粘贴现成发布包（30 秒完成）。
3. **Glama 与 A2A Registry 目前为 `Unclaimed`（未认领但已公开可用）**：后续如需修改介绍或在 A2A Registry 打 DNS 认证标，老板可自行用 GitHub 登录认领。
4. **5 个免费社区目录/PR 处于正常审稿排队期**：`punkpeye#8636`、`ai-boost#377`、`jaw9c#4198`、`mcpso#9915`、`mcpservers.org`。
