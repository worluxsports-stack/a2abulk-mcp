# A2ABulk MCP — 分发仓库交接单（HANDOFF）

- **最后更新**：2026-12-19 18:50（UTC+8，**正式记录 OpenAI Plugins 目录挂起决策**：已完成 `a2abulk-wholesale-plugin-v1.3.0.zip` 打包并实测 `platform.openai.com/plugins`；因 OpenAI 开发者实名认证（Persona）强制要求官方开放国家/地区证件或当地注册公司，中国大陆身份证/护照不支持且强试有封号风险，经老板确认挂起至具备合规海外主体后再 1 分钟提交；官方 MCP Registry `v1.3.0`、Glama、A2A Registry、awesome-remote-mcp-servers 已全部在线；接续 `16:45` `0abc6e6`）
- **主分支**：`main`（公开仓库 `https://github.com/worluxsports-stack/a2abulk-mcp`）
- **当前发布版本**：`v1.3.0`（Release：`https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.3.0`）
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
| **Official MCP Registry**（官方总注册表） | **已上线激活（`v1.3.0`）** | `https://registry.modelcontextprotocol.io/v0.1/servers?search=a2abulk`（`io.github.worluxsports-stack/a2abulk-mcp` `v1.3.0`，`status: active`，`isLatest: true`，图标已迁至 `media.worlux.com`） |
| **Glama MCP Connectors & Servers** | **已官方认领 · 100% 满配 · 4.0/5 A** | `https://glama.ai/mcp/connectors/io.github.worluxsports-stack/a2abulk-mcp`（**Ownership verified / Profile 100% / Healthy / 4.0/5 A / 6/6 工具全部通过 Claude `title` + `annotations` 绿标校验**；已上传 Logo、`E-commerce & Retail` / `Logistics & Shipping` / `ERP Systems` 三分类、Publisher 与 Support 全满配） |
| **punkpeye/awesome-remote-mcp-servers**（5,824 Stars） | **已正式合并上线** | `https://github.com/punkpeye/awesome-remote-mcp-servers/pull/8636`（**MERGED** at `2026-12-16 07:37 UTC+8`，已永久收录至 `E-Commerce` 类目） |
| **A2A Registry**（Google A2A 开放注册表） | **已免费上线激活** | `https://www.a2a-registry.org/agent/com.a2abulk.a2abulk_wholesale_procurement_agent`（自动扫描 A2A v1.0 `agent.json`，全部 3 项技能公开可查） |
| **Google Merchant Center 免费商品流** | **6/6 配置完成 · 20/20 审核中** | Account **A2ABulk**（ID `5935267891` · 数据源 `10804737101` · `https://a2abulk.com/feeds/google-merchant.xml`）；`a2abulk.com` 已验证认领、美向运费/退货政策均生效、官方数字类目 `178` 与 `adult`/`unisex` 已刷入，**`Needs attention: 0`、`Not approved: 0`、`Under review: 20/20`**（等 ≤3 工作日初始审核放量） |
| **GitHub 公开仓库 + v1.3.0 Release** | **已上线** | `https://github.com/worluxsports-stack/a2abulk-mcp/releases/tag/v1.3.0` |
| **ai-boost/awesome-a2a**（722 Stars） | **合规新 PR `#389` 待合并** | 原 `#377` 因协议升级前返 `-32601` 关闭；2026-12-19 实测 `/a2a` v1.0 `SendMessage` 返 `HTTP 200` + `TASK_STATE_COMPLETED`（164 Lot），已重开新 PR `https://github.com/ai-boost/awesome-a2a/pull/389` |
| **remote-mcp.com / `jaw9c/awesome-remote-mcp-servers`**（1,245 Stars） | **已止损（仓库批量关单）** | `#4198` 与同期 8/8 外部 PR 于 2026-12-16 均被维护者零评论关闭（仅留头部大厂），不再重提 |
| **mcp.so（`chatmcp/mcpso`）** | **免费队列待收录** | `https://github.com/chatmcp/mcpso/issues/9915` |
| **mcpservers.org**（`wong2/awesome-mcp-servers`，4,428 Stars） | **已过校验待审核** | 已通过 `https://mcpservers.org/submit` 自动核验提交（预计 ≤2 周通知 `wholesale@a2abulk.com`） |
| **ChatGPT / Codex Plugins 目录（`platform.openai.com/plugins`）** | **提交包已就绪 · 主动挂起（待海外主体）** | 旧版 `/gpts/editor` 已彻底下线为只读；新版免费目录 `platform.openai.com/plugins` 要求上传标准 Agent Plugins 1.0 `.zip` 且**前置强制 Persona 开发者实名认证**（`Individual` 或 `Business`，均仅支持 OpenAI 开放国家/地区证件或当地注册公司，**中国大陆身份证/护照不支持且强试有封号风险**）。最新 `v1.3.0` 源码已落入 [openai-plugin/](../openai-plugin/) 并完成本地打包验证，挂起待有合规海外主体（美/新/英公司或受支持地区证件）后 1 分钟上传提审 |
| **PulseMCP** | **官方已暂停手工提交** | 官网指引“发到 Official MCP Registry 后自动抓取”——前置条件已满足 |
| **Smithery（`smithery.ai`）** | **平台已关停自助上架** | 并入 Arcade 后已于 2026-10-31 永久停用自助上架与 CLI |

---

## 二、妥协与未补齐清单

1. **OpenAI Plugins 目录（`platform.openai.com/plugins`）已主动合规挂起**：2026-12-19 实测登录 `pjx765592@live.com` 点击上传时，OpenAI 强制弹窗要求完成 Persona 开发者实名认证（`Individual` / `Business` 均仅支持 OpenAI 开放国家/地区证件，**严禁拿中国大陆身份证/护照强试以免封号**）。最新 `v1.3.0` 源码已在 [openai-plugin/](../openai-plugin/) 就绪，待具备海外合规公司主体或受支持地区身份后一键上传提审。
2. **Claude 官方目录（`claude.ai/directory/manage`）按老板决策暂缓**：因需付费 Pro（`$20/月`，且人工审核周期可能超 30 天），待店铺与 Hub 数据进一步完善后再开启提审；独立隐私页 `https://a2abulk.com/privacy` 与 6/6 MCP 工具 `annotations` 均已提前就绪。
3. **GMC `20 / 20` 商品处于 Google 标准初始审核期（≤3 工作日）**，全站零报警项；后续 Hub 每补齐一批 `<= $1,500` `instant_checkout` 实测箱规商品将按 24h 定时源自动入流。
4. **3 个社区免费目录/PR 处于正常审稿排队期**：`ai-boost#389`（2026-12-19 合规重提）、`mcpso#9915`、`mcpservers.org`（`jaw9c#4198` 已确认属仓库收紧白名单批量关单，正式止损）。
