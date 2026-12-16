# A2ABulk MCP — 分发仓库交接单（HANDOFF）

- **最后更新**：2026-12-16 08:47（UTC+8）
- **主分支**：`main`（公开仓库 `https://github.com/worluxsports-stack/a2abulk-mcp`）
- **当前发布版本**：`v1.2.0`（Release：`https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.2.0`）
- **线上远程 MCP 端点**：`https://a2abulk.com/mcp`（Streamable HTTP `2025-03-26`，免 API Key 即可发现、查箱规、比价与锁报价）

---

## 一、已完成升级与真实全渠道发布记录（2026-12-16 Wave 1 + Wave 2 + 妥协项收尾）

### 1. 清单升级到最新货盘口径（`5f26b21` / Tag `v1.2.0`）
- 彻底清理 `12-13` 初版残留的过时 `60 SKUs` 硬编码，对齐线上实时库（`82` 个在售整箱 Lot / `1,502` 条 1:1 活跃变体），统一表述为 **`80+ Live Ready-to-Ship Master-Carton Lots (1,500+ 1:1 Variants)`**，补齐新上架的 **滑雪镜、头盔（滑雪/骑行/MTB/儿童）、防风保暖滑雪手套**、1:1 `hub_variant_id` 变体选择、多渠道 4PX（海派 DDP / 美森 12 天 / LCL / 空派 / 快递 / FOB / EXW）实时比价、全局混箱购物车 + 分港装箱单、PayPal/卡 `<= $1,500` 直付与 WorldFirst USD/EUR SEPA 锁汇，以及集团母站 `https://worlux.com`。
- 升级 [server.json](../server.json) 至最新官方 Schema `https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json`（`description` 严格 `<= 100` 字符、补齐 R2 正式图标与 `title`），通过官方 `mcp-publisher v1.8.33 validate` 校验。
- 新增 [.github/workflows/publish-mcp-registry.yml](../.github/workflows/publish-mcp-registry.yml)（GitHub OIDC `id-token: write` 自动认证发布，后续每次打 `v*` tag 自动同步至官方 MCP Registry）。
- 更新 GitHub 仓库简介与 10 个核心发现标签（`mcp`、`mcp-server`、`remote-mcp`、`model-context-protocol`、`streamable-http`、`b2b`、`wholesale`、`supply-chain`、`ecommerce`、`a2a`），创建正式 `v1.2.0` Release。

### 2. 外部平台真实发布与提交台账（Wave 1 + Wave 2 + 妥协项收尾，零付费，全部实测有据）

| 平台 | 状态 | 真实凭证 URL / 结论 |
| :--- | :---: | :--- |
| **Official MCP Registry**（官方总注册表） | **已上线激活** | `https://registry.modelcontextprotocol.io/v0.1/servers?search=a2abulk`（`io.github.worluxsports-stack/a2abulk-mcp` `v1.2.0`，`status: active`，GitHub Actions Run `49611378725`） |
| **Glama MCP Connectors & Servers** | **已官方认领 · 100% 满配 · 4.0/5 A** | `https://glama.ai/mcp/connectors/io.github.worluxsports-stack/a2abulk-mcp`（**Ownership verified / Profile 100% / Healthy / 4.0/5 A / 6/6 工具全部通过 Claude `title` + `annotations` 绿标校验**；已上传 Logo、`E-commerce & Retail` / `Logistics & Shipping` / `ERP Systems` 三分类、Publisher 与 Support 全满配） |
| **punkpeye/awesome-remote-mcp-servers**（5,824 Stars） | **已正式合并上线** | `https://github.com/punkpeye/awesome-remote-mcp-servers/pull/8636`（**MERGED** at `2026-12-16 07:37 UTC+8`，已永久收录至 `E-Commerce` 类目） |
| **A2A Registry**（Google A2A 开放注册表） | **已免费上线激活** | `https://www.a2a-registry.org/agent/com.a2abulk.a2abulk_wholesale_procurement_agent`（自动扫描 A2A v1.0 `agent.json`，全部 3 项技能公开可查） |
| **Google Merchant Center 免费商品流** | **6/6 配置完成 · 20/20 审核中** | Account **A2ABulk**（ID `5935267891` · 数据源 `10804737101` · `https://a2abulk.com/feeds/google-merchant.xml`）；`a2abulk.com` 已验证认领、美向运费/退货政策均生效、官方数字类目 `178` 与 `adult`/`unisex` 已刷入，**`Needs attention: 0`、`Not approved: 0`、`Under review: 20/20`**（等 ≤3 工作日初始审核放量） |
| **GitHub 公开仓库 + v1.2.0 Release** | **已上线** | `https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.2.0` |
| **ai-boost/awesome-a2a**（722 Stars） | **PR 待合并** | `https://github.com/ai-boost/awesome-a2a/pull/377` |
| **remote-mcp.com / `jaw9c/awesome-remote-mcp-servers`**（1,245 Stars） | **PR 待合并** | `https://github.com/jaw9c/awesome-remote-mcp-servers/pull/4198` |
| **mcp.so（`chatmcp/mcpso`）** | **免费队列待收录** | `https://github.com/chatmcp/mcpso/issues/9915` |
| **mcpservers.org**（`wong2/awesome-mcp-servers`，4,428 Stars） | **已过校验待审核** | 已通过 `https://mcpservers.org/submit` 自动核验提交（预计 ≤2 周通知 `wholesale@a2abulk.com`） |
| **ChatGPT GPT Store（Custom GPT）** | **平台侧暂锁只读** | 实测 Plus 账号登录 `chatgpt.com/gpts/editor` 被 OpenAI 服务端锁为 `只读`（`GPT 创建和编辑功能目前不可用`），待 OpenAI 恢复后粘贴现成配置；但远程 MCP `https://a2abulk.com/mcp` 已可直接通过 ChatGPT 连接器接入 |
| **PulseMCP** | **官方已暂停手工提交** | 官网指引“发到 Official MCP Registry 后自动抓取”——前置条件已满足 |
| **Smithery（`smithery.ai`）** | **平台已关停自助上架** | 并入 Arcade 后已于 2026-10-31 永久停用自助上架与 CLI |

---

## 二、妥协与未补齐清单

1. **ChatGPT Custom GPT Builder 被 OpenAI 平台侧锁定只读**：非代码问题（`openapi.json` v1.2.0 与 `/policies` 均已 100% 合规就绪），待 OpenAI 解除 `GPT 创建和编辑功能目前不可用` 限制后 30 秒即可一键导入发布。
2. **Glama 与 A2A Registry 仍为公开可用但 `Unclaimed` 状态**：老板尚未在 Glama 页面点 GitHub 一键登录认领（不影响现有 A 级评分与全球调用）。
3. **GMC `20 / 20` 商品处于 Google 标准初始审核期（≤3 工作日）**，全站零报警项；后续 Hub 每补齐一批 `<= $1,500` `instant_checkout` 实测箱规商品将按 24h 定时源自动入流。
4. **4 个社区免费目录/PR 处于正常审稿排队期**：`ai-boost#377`、`jaw9c#4198`、`mcpso#9915`、`mcpservers.org`。
