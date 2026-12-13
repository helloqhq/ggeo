# 2026-12-13 邮件收录审核（GEO Tracker AI 与 NotFair Google AI Traffic Calculator）

- 核验与更新日期：2026-12-13（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的两封 Gmail 收录申请邮件（均归于友链标签下，内容为标准工具提交，按提交审核流程处理，不新增友情链接）——（1）`GEO Tracker AI`（英文来信，申请收录至 `AI Visibility` 分类）；（2）`NotFair Google AI Traffic Calculator`（英文来信，申请收录至 `AI Traffic` 分类）。完成机械查重、官网公开核验、风险筛查、双语录入、全量校验构建测试及本地预览检查后，分别按来信语言（英文）在原 Gmail 线程回复处理结果。
- 边界：本轮只更新本地源码数据、构建产物、轮次记录与经验库，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未创建广告、联盟或友情链接关系，未修改 `data/pages.json` 固定法律文案或其测试指纹，未将提交者个人邮箱写入公开目录或文档。

## 邮件一：GEO Tracker AI 收录审核

- 查重结果：写入前基线 304 个工具（最大 `featuredOrder: 304`），覆盖 `published`、`draft`、`hidden` 全表；`normalizeWebsite("https://geotrackerai.com/") === "geotrackerai.com"` 及名称／slug（`geo-tracker-ai`）检查均无命中。
- 官网核验（2026-12-13，通过 `ego-browser` 访问 `https://geotrackerai.com/`、`/pricing?compare=all`、`/methodology`、`/integrations`、`/grader`、`/about`、`/privacy`、`/terms`、`/refund-policy` 及折叠 FAQ）：
  - **主体与合规**：`/terms`（v2026-12-12，适用捷克法律）与 `/privacy`（v2026-08-31）明确运营主体为捷克个体经营者 **Ing. Petra Vlčková**（OSVČ，IČO `10881263`，Zdice，非捷克 VAT 纳税人）；提供 `/refund-policy`（v2026-06-15，首期付费享 30 天退款保证并保留欧盟/英国 14 天法定冷静期权益）、`/dpa` 与 `/subprocessors`。未发现欺诈、恶意下载或滥用迹象。
  - **定位与功能**：归入 `ai-visibility` 主要分类。提供按周监测（高阶可配置每日高优先问题）的买家问题曝光监测、原始回答与引用页面留存、公开权重与公式的 0–100 分 GEO Score、竞品声量与失分分析、仅生成人工审阅草稿不自动代发的引用外联工作流（规避已归档或锁定来源）、16 类 AI 爬虫可抓取性监测、只读 OAuth 2.1 MCP 服务器（`mcp:read`，支持 ChatGPT、Claude、Codex 与 Claude Code），以及免绑卡免费快照工具 `/grader`。
  - **平台覆盖与限制**：支持 ChatGPT、Perplexity、Google AI Mode、Gemini 与 Google AI Overviews（不监测 Microsoft Copilot 与 Claude）；引擎随套餐阶梯解锁（Free 仅 Perplexity，Starter 含 ChatGPT 与 Perplexity，Pro 增加 Google AI Mode 与 Gemini，Business 与 Scale 增加 Google AI Overviews）。监测通过 DataForSEO 与 Perplexity Sonar/Agent API 在未登录个人会话外运行，Gemini 请求不强制联网搜索，当前所有套餐均仅追踪 1 个域名。
  - **定价（USD 美元计价，另加适用税费；切换 Annual 为预付 10 个月费用省 17%）**：`Free` `$0/月`（免绑卡，每周 1 个 Perplexity 问题、每周 5 次手动检查）；`Starter` `$39/月`（年付折合 `$32.50/月`，`$390/年`）；`Pro` `$129/月`（年付折合 `$107.50/月`，`$1,290/年`，首次订阅可选绑卡 14 天试用）；`Business` `$349/月`（年付折合 `$290.83/月`，`$3,490/年`）；`Scale` `$899/月`（年付折合 `$749.17/月`，`$8,990/年`）。因具备永久免费工作区档位，标为 `pricing: "Freemium"`。
  - **选型对比**：`selectionNotes` 使用 `alternativeSlug: "promvia-ai"`，并保留 `https://promvia.app/` 与 `https://promvia.app/pricing` 为双边对比依据。
- 录入变更：`data/tools.json` 尾部追加 `geo-tracker-ai`（`status: "published"`，`category: "ai-visibility"`，`pricing: "Freemium"`，`featuredOrder: 305`，`verifiedAt: "2026-12-13"`，`sponsored: false`，`logo: null`，9 条官方与对比来源）。

## 邮件二：NotFair Google AI Traffic Calculator 收录审核

- 查重结果：写入前全表 304 个工具中 `normalizeWebsite("https://notfair.co/free-tools/google-ai-traffic-calculator") === "notfair.co/free-tools/google-ai-traffic-calculator"` 及名称／slug（`notfair-google-ai-traffic-calculator`）检查均无命中。
- 官网核验（2026-12-13，通过 `ego-browser` 访问 `https://notfair.co/free-tools/google-ai-traffic-calculator` 并实测表单交互，同时核对 `/about`、`/free-tools`、`/pricing`、`/privacy`、`/terms` 与 `/docs/platforms/search-console`）：
  - **主体与合规**：`/about` 披露由联合创始人 Tong Chen（陈彤）与 Yuting Zhong（钟雨婷）运营；`/privacy`（2026-09-07 生效）与 `/terms` 完整可读，并声明遵循 Google API Services User Data Policy 有限使用要求；该计算器工具本身在浏览器本地完成计算，无需注册登录或 Google OAuth 授权。未发现欺诈、恶意下载或滥用迹象。
  - **定位与功能**：归入 `ai-traffic` 主要分类。针对 Google Search Console 自 2026 年 5 月 18 日起提供的合并版生成式 AI 表现报告（AI Overviews 与 AI Mode），由用户输入全部网页结果与生成式 AI 的点击和展示汇总，在不重复累加子集点击的前提下即时计算 AI 点击占比、AI 展示占比、AI 点击率与整体网页点击率；另附文档说明可通过 NotFair 独立托管的 Search Console MCP 连接器（`search_console_runScript`）自动拉取 `overall` 与 `generativeAi` 两口径数据。
  - **定价与边界**：该计算器页面完全免费（`$0 USD`，免登录免授权），标为 `pricing: "Free"`；在 `pricingDetails` 与 `limitations` 中明确区分计算器本身免费免登录与 NotFair 另行提供的托管 MCP 平台套餐（免费版含 7 天无限访问后每月 300 次操作，Growth 为 `$99/月` 或 `$950/年`），并写明计算器仅支持手动输入 GSC 资源级图表汇总、仅覆盖合并版 Google AI Overviews 与 AI Mode 数据、不包含 ChatGPT 或 Perplexity 引荐及单条引用次数。
  - **平台与选型对比**：`platforms` 记为 `["Google AI Overviews", "Google AI Mode"]`；`selectionNotes` 使用 `alternativeSlug: "microsoft-clarity-ai-visibility"`，对比免装代码的 GSC 汇总占比拆算与基于站点脚本/日志的爬虫和 AI 助手引荐监测差异，并保留微软官方 Clarity 文档为双边依据。
- 录入变更：`data/tools.json` 尾部追加 `notfair-google-ai-traffic-calculator`（`status: "published"`，`category: "ai-traffic"`，`pricing: "Free"`，`featuredOrder: 306`，`verifiedAt: "2026-12-13"`，`sponsored: false`，`logo: null`，6 条官方与对比来源）；`data/site.json` 的 `updatedAt` 推进至 `2026-12-13`。

## 验证、构建、测试与预览检查

- 双语文本检查：对两条新增记录中文字段执行繁体专用字、反引号与残留标记扫描，繁体专用字与残留标记均为 `[]`，英文词仅保留产品名、套餐名、平台名与协议/字段标识。
- `npm run validate`：通过，`Data valid: { tools: 306, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 682 HTML pages; 306 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：**25/25 全部通过**（含 `tests/legal-pages.test.mjs` 固定法律文案指纹校验与本地回环服务器测试）。
- 本地预览检查（`http://127.0.0.1:4328/`，检查后已关闭预览进程）：
  - `/en/tools/geo-tracker-ai/`、`/zh/tools/geo-tracker-ai/`、`/en/tools/notfair-google-ai-traffic-calculator/`、`/zh/tools/notfair-google-ai-traffic-calculator/`：均为单一 H1、8 个规范栏目顺序正确、单张三列对比表（真实工具名表头）、0 个失效来源锚点（50 处与 25 处行内编号均有效）、唯一核验日期 `2026-12-13`、替代工具内链有效；桌面端（1335px）与移动端（390×844）均无整页横向溢出，移动端表格在 `.selection-table-wrap` 内横向滚动（`720 / 352`）。
  - `/en/category/ai-visibility/` 与 `/zh/category/ai-visibility/`（118 个工具链接）均包含 `GEO Tracker AI`；`/en/category/ai-traffic/` 与 `/zh/category/ai-traffic/`（76 个工具链接）均包含 `NotFair Google AI Traffic Calculator`。
  - 站内搜索：中英文分别检索 `GEO Tracker AI`、`14-day Outcome Loop`、`14 天效果回测`、`NotFair Google AI Traffic Calculator`、`Generative AI CTR` 与 `AI 点击率与整体网页点击率` 共 8 组查询，全部命中目标详情页。
  - `/sitemap.xml` 与 `/assets/directory.json`（306 个工具）：均已包含两条新增工具。

## 失败与阻碍处理

- 本轮校验、构建、测试与本地预览均一次通过，无未解决阻碍。

## 邮件回复

- 分别按两封来信语言（英文）在各自原 Gmail 线程回复处理结果，说明已完成核验与本地目录收录（注明各自所属分类、slug 路径及本地校验构建状态，并明确将在下次站点发布时公开上线，不在部署前承诺已公开上线）。

## 复盘与经验库

- 更新 `skills/ggeo-data-update/references/lessons.md` 中本轮实际命中并沿用的 **L-09**、**L-12**、**L-15**、**L-16**、**L-17**、**L-19**、**L-21**、**L-23** 命中次数与最近日期（`2026-12-13`）。
- 本轮未新增经验条目，未发现规则冲突，无新增规则修订建议。
