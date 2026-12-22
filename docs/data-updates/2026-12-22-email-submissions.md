# 2026-12-22 邮件收录与数据更新审核

- 核验与更新日期：2026-12-22（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的 8 封 Gmail 邮件（均位于 `helloqhq123@gmail.com`），包含 2 封 Promvia AI 更新沟通线程（12 月 16 日旧线程跟进 + 12 月 22 日新域名/定价/首页请求线程）、4 封有效新工具收录申请（其中 2 封归于友链标签下但内容为标准工具提交，均按提交审核处理，不新增友情链接）以及 1 封属于 `go2-ai.com`（AI Brief）的友情链接更新邮件。完成查重、官网与法律页核验、双语录入、交叉引用同步更新、全量校验构建测试及本地预览检查后，按来信语言（英文）回复处理结果。
- 边界：本轮只更新本地源码数据、构建产物、轮次记录与经验库，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未创建广告、联盟或友情链接关系；未修改 `data/pages.json` 固定法律文案或其测试指纹；未将提交者个人邮箱写入公开目录或文档。`PicMa Studio`（`go2-ai.com` 友链更新）不在 `ggeo.ai` 仓库范围内，暂未修改亦未代为回复。

## 邮件一：Promvia AI 资料更新（`promvia-ai`）

- 来源邮件：英文来信，`Update for the Promvia AI listing (new domain, pricing, homepage)`。
- 官网核验（2026-12-22，经 `ego-browser` 访问 `https://promvia.app/`、`https://promvia.ai/`、`https://promvia.ai/pricing`、`https://promvia.ai/pricing?billing=year`、`https://promvia.ai/imprint`、`https://promvia.ai/privacy`、`https://promvia.ai/terms` 及折叠 FAQ）：
  - **域名迁移**：`https://promvia.app/` 已跳转至 `https://promvia.ai/`，更新 `website` 与全部 `sources`/`sourceUrls`。
  - **定价变化**：免费工作区方案已改为 **Free 30-day plan**（€0，自注册起 30 天内有效，每站限一次、免绑卡；到期暂停检查、数据保留；关闭摘要邮件亦会停止周检；另保留 4 项免注册独立免费工具）。原 `Lite`（€19/月）已下线移除。`Starter`（€49/月或 €529/年，不含增值税）、`Pro`（€199/月或 €2,149/年）、`Agency`（€499/月或 €5,389/年）、扩展包（+50 问题 €79/月、+5 站点 €59/月）与单次 €9 报告均保持有效，€9 报告抵扣范围改为 30 天内升级 Starter。
  - **运营主体**：`/imprint` 明确由荷兰注册个体经营主体 **Atlaven**（KvK `42199783`，VAT `NL005577908B87`，Cuijk，Netherlands）运营，并补入 `sources`。
  - **首页展示请求**：按本站规则，首页每分类仅展示 `featuredOrder` 最小的前 6 个编辑精选条目；保留 `promvia-ai` 现有 `category: "ai-visibility"` 与 `featuredOrder: 93`，不因来信请求插队调整排序，已在回复中诚实说明其可在详情页、分类页、站内搜索及 `sitemap.xml` 中正常发现。
- **交叉引用同步更新**：全库检索 `promvia.app` 命中 4 条比较引用——`operato-ai`、`miaowa-geo`、`citepatch` 与 `geo-tracker-ai`。已仅更新这 4 条记录中的 Promvia 官网/定价 URL（迁至 `https://promvia.ai/` 与 `https://promvia.ai/pricing`）、`selectionNotes[0]` 中已过时的长期免费/Lite €19 表述（及 `geo-tracker-ai` 对 Gemini 扩展的准确口径）和 `selectionNotes[0].verifiedAt: "2026-12-22"`，未刷新其各自的基础核验日期。全库剩余 `promvia.app` 数量为 `0`。

## 邮件二：Lexicon SEO 收录审核（`lexicon-seo`）

- 查重：全表 306 条无命中（`normalizeWebsite("https://lexiconseo.com/") === "lexiconseo.com"`，无重复 slug/名称）。
- 官网核验（2026-12-22，访问 `/`、`/pricing/`、`/docs/mcp/`、`/about/`、`/privacy/`、`/terms/`）：美国特拉华州 **Lexicon Technologies LLC**（Wilmington, DE）运营。提供只读 90+ 项技术 SEO 与 AI 可见度审计、robots.txt/llms.txt 爬虫检查、付费四引擎（ChatGPT、Claude、Gemini、Perplexity）引用采样、GSC/Bing 集成、浏览器本地爬虫日志分析、Asana/Basecamp/Webhook 与 WordPress 双重确认草稿，以及 MCP 服务（API 密钥与 OAuth 2.0，30/60/120 次/分钟）。
- 定价（USD）：Free `$0/月`（1 次/月、50 页，不含 AI 引用、MCP、GSC/Bing 与周检）；Starter `$29/月`（年付 `$290`）；Professional `$79/月`（年付 `$790`）；Business `$199/月`（年付 `$1,990`）；Enterprise 定制；超额钱包 `$25/$100/$500`。标为 `Freemium`。
- 录入：`geo-audit`、`featuredOrder: 307`、`alternativeSlug: "geoready"`、`platforms: ["ChatGPT", "Claude", "Gemini", "Perplexity"]`、`status: "published"`。

## 邮件三：Amarkos 收录审核（`amarkos`）

- 查重：全表 306 条无命中。
- 官网核验（2026-12-22，访问 `/ai-search`、`/pricing`、`/mcp`、`/terms`、`/privacy`、`/refunds`）：印度诺伊达运营主体（T3 A-1401, NXOne, Noida 201301）。整合每周四引擎（ChatGPT、Claude、Gemini、Perplexity，另含 Google AI Overviews 指引）实时联网引用追踪、Search Console 只读流量排序诊断、自动化外链外联（第三方外链费在用户预算内经人工审批后直接支付）以及免密钥 MCP 工具（`https://amarkos.com/mcp`）。
- 定价（USD，不含税，Razorpay 结账；年付省 17%）：提供独立免费网页与 MCP 工具（无长期免费持续监测套餐）；Solo `$79/站/月`（年付 `$790`）、Growth `$149/站/月`（年付 `$1,490`）、Agency `$119/站/月`（年付 `$1,190`，5–50 站）。标为 `Freemium`，在 `limitations` 中如实披露第三方外链费另计且不适用退款、以及团队需自行对照搜索引擎反垃圾政策评估付费链接风险。
- 录入：`citations`、`featuredOrder: 308`、`alternativeSlug: "cognizo"`、`platforms: ["ChatGPT", "Claude", "Gemini", "Perplexity", "Google AI Overviews"]`、`status: "published"`。

## 邮件四：Promvia AI 旧线程跟进（`info@atlaven.com`，2026-12-16）

- 主题：`Promvia AI: four outdated facts on our directory page`（线程 `FMfcgzQjhKTNDhTPDCgfRPmLThtwNhJK`）。
- 内容核实：该线程 12 月 2 日四项更新已于此前完成；12 月 16 日跟进说明免费版改为 30 天免费方案、Lite €19/月下线、€9 报告抵扣仅限 Starter、付费版无试用，并建议将价格枚举由 `Freemium` 改为 `Free trial`。上述价格事实已在本轮 `promvia-ai` 更新中全部同步；关于枚举标签，本站固定枚举仅支持 `Free`/`Freemium`/`Paid`/`Contact Sales`/`Unknown`（无 `Free trial`），且 Promvia 官网仍提供 4 项免注册独立免费工具，因此保留 `Freemium` 并在 `pricingDetails` 与 `limitations` 中明确标注 30 天工作区限制与付费版无试用。
- 异常与修复：首次批读 Gmail 线程时因 SPA 切 `hash` 后 DOM 未刷新完成，该线程被误读为 Amarkos 的重复来信，导致先误发一封针对 Amarkos 的回复；立即发现后，已在该线程发送正式致歉与更正回复（核对 `subj` 与 `sender` 双重匹配并确认 `Message sent`）。

## 邮件五：Orima Website Check 收录审核（`orima-website-check`）

- 标签为 `friend link/ggeo.ai`，但内容为工具收录申请，按提交审核流程处理，不新增友情链接。
- 查重：全表 306 条无命中。
- 官网核验（2026-12-22，经 `ego-browser` 读取 `/ai-readiness-check/` 与 `/` 及折叠 FAQ/JSON-LD，另经 `curl` 读取 `/imprint.html` 与 `/privacy.html`，均返回 HTTP 200）：德国慕尼黑 **Maximilian Braun** 运营（§ 5 DDG 法律声明与 2026-12-18 更新的 GDPR 隐私政策完整可读）。单页首页免注册免费技术快照，检查 AI 爬虫可达性、Google 索引/规范/标题/主标题、速度与移动端、HTTPS/隐私基础、链接图片与邮件认证记录；不含品牌提及、引用频率或持续追踪。母产品 Orima（Ori）仍处开发与受限企业试点阶段。
- 录入：`geo-audit`、`pricing: "Free"`、`featuredOrder: 309`、`alternativeSlug: "geoready"`、`platforms: []`、`status: "published"`。

## 邮件六：CiraRank 收录审核（`cirarank`）

- 标签为 `friend link/ggeo.ai`，按提交审核流程处理，不新增友情链接。
- 查重：全表 306 条无命中。
- 官网核验（2026-12-22，读取中英版 `/`、`/pricing`、`/about`、`/terms`、`/privacy`）：5 引擎监测（ChatGPT Search、Google AI Overviews & AI Mode、Perplexity、Gemini、Claude）、无限免费席位、月度安全封顶、`/llms.txt` 扫描、Query Fan-Out、白标报告门户 `/report/{slug}` 与 3x 重复稳定校验。Creem 为商户记录，首次订阅 14 天内且用量低于 25% 可申请全额退款。
- **官方资料差异与缺口**：定价页显示月度检查额度为 `60 / 1,000 / 6,000 / 25,000` 次，而 2026-12-07 生效的 `/terms` 列为 `15 / 600 / 3,000 / 10,000` 次；且法律页仅列 CiraRank 品牌与邮箱 `hello@cirarank.com`，未披露注册法人实体名称。已在 `pricingDetails`、`limitations` 与回复邮件中如实记录并提示。
- 定价（USD，年付省 20%）：Free Sandbox `$0/月`（1 站）、Growth `$39/月`（年付 `$372`）、Agency `$129/月`（年付 `$1,236`，25 站）、Scale `$299/月`（年付 `$2,868`，100 站）。标为 `Freemium`。
- 录入：`ai-visibility`、`featuredOrder: 310`、`alternativeSlug: "geo-tracker-ai"`、`platforms: ["ChatGPT", "Google AI Overviews", "Google AI Mode", "Perplexity", "Gemini", "Claude"]`、`status: "published"`。

## 邮件七：PicMa Studio 友链更新（非本站范围）

- 主题：`Free Link Exchange Proposal – PicMa Studio`（同时带 `friend link/ggeo.ai` 与 `friend link/go2-ai.com` 标签）。
- 核实：正文面向 `AI Brief Team`（`go2-ai.com`），请求将 PicMa Studio 友情链接更新为 `https://picma.ai/?source=externallink`。`ggeo.ai` 的 `data/site.json`（`partnerLinks`）中无 PicMa Studio。
- 处理：不在 `ggeo.ai` 仓库范围，暂不修改本站配置、暂不代为回复，留待用户在 `go2-ai.com` 项目处理或指示是否回复。

## 邮件八：AppliedAgents AI Visibility Checker 收录审核（`appliedagents-ai-visibility-checker`）

- 查重：全表 306 条无命中。
- 官网核验（2026-12-22，读取 `/ai-visibility-checker/`、`/privacy.html`、`/terms.html`、`/about/`、`/services/ai-search-optimisation/`）：澳大利亚悉尼 **Flourish Ventures Holdings Pty Ltd**（ABN `81 643 999 642`，创始人 Jackson Dong）运营。面向本地商家的免费单次检查器，通过带联网搜索的 OpenAI API 提出 6 个本地客户问题（1 个品牌查询 + 5 个服务与地区问题），输出 4 领域 32 项公开评分与 29 项不计分逐页明细。评分免费免留邮，完整报告免费需留姓名与邮箱（30 天有效链接，未勾选不发营销邮件）。
- 分类决定：来信申请 `AI Visibility`，鉴于核心表单与 32 项评分高度聚焦本地商家、服务地区、电话一致性、Google 评论与地图链接，按本站分类约定归入更精准的 **`local-geo`**，并在回复中说明。
- 录入：`local-geo`、`pricing: "Free"`、`featuredOrder: 311`、`alternativeSlug: "brightlocal-ai-visibility"`、`platforms: ["ChatGPT"]`、`status: "published"`。

## 验证、构建、测试与预览检查

- Diff 精简复核：首次整文件序列化 `data/tools.json` 触发了既有紧凑排版的无关 diff（3,067 行），已回退并改为仅替换 `promvia-ai` 块、精准字符串替换 4 条交叉引用块并在尾部追加 5 条新记录，最终 `git diff --stat data/tools.json` 仅 `1103 insertions(+), 99 deletions(-)`，无无关条目改动。
- 残留与双语扫描：全库剩余 `promvia.app` 计数 `0`；严格检查无繁体专用字、无反引号、无 HTML/引用编号残留；10 条受影响记录 `selectionNotes` 均保持为 1 条。
- `npm run validate`：通过，`Data valid: { tools: 311, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 692 HTML pages; 311 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：**25/25 全部通过**（含固定法律文案指纹校验与本地回环测试）。
- 本地预览（`http://127.0.0.1:4331/`，检查后已关闭预览标签与进程）：
  - 6 个工具（`promvia-ai`、`lexicon-seo`、`amarkos`、`orima-website-check`、`cirarank`、`appliedagents-ai-visibility-checker`）中英共 12 个详情页全部通过：单一 H1、单张三列对比表（真实工具名表头）、0 失效来源锚点、唯一核验日期 `2026-12-22`、0 处 `promvia.app` 残留、桌面端与移动端（390×844）无整页横向溢出（表格容器 `720/352` 内部滚动）。
  - 分类页 `ai-visibility`、`geo-audit`、`citations`、`local-geo`（中英）均包含对应新工具。
  - 站内搜索：13 组中英名称与索引字段原词查询中，初查 `zh:"白标报告门户"` 命中 L-19（仅存于 `summary`），改用 `useCases.description` 原词 `"白标报告链接"` 后命中 `cirarank`。
  - `/sitemap.xml` 与 `/assets/directory.json`（311 条）：均包含 5 个新增工具且 `promvia-ai.website` 已更新为 `https://promvia.ai`。

## 失败与阻碍处理

- `orima.tech/imprint.html`、`/privacy.html`、`/mcp.html` 在 `ego-browser` 连续导航中出现 `ERR_HTTP_RESPONSE_CODE_FAILURE`（可能受并发或慢响应影响）；按 L-07/L-10 改用带 Chrome UA 与间隔的 `curl --max-time 25` 读取，成功获得 `/imprint.html`（200，1,501 B）与 `/privacy.html`（200，9,922 B）正文。
- `data/tools.json` 整文件重序列化破坏了尾部既有条目的紧凑排版；立即恢复并改为精准块级替换＋尾部追加。
- 双语扫描正则误纳简繁通用字产生误报（同 L-16），收窄验证后确认 0 真实繁体字。

## 邮件回复

- 按来信语言（英文）在 Gmail 原线程逐封回复邮件 1–6 与邮件 8（共 7 个线程，含对线程 4 误发消息的致歉与更正回复），告知本地核验、收录/更新路径、分类与差异提示（如 Promvia 首页 Top 6 编辑排序说明、`Freemium` 枚举说明、CiraRank 配额差异与法人主体缺失提示、AppliedAgents 归入 `Local GEO` 说明），并明确将在下次站点发布时公开上线，不在部署前承诺已上线。邮件 7（`go2-ai.com` PicMa Studio）未代为回复，已交由用户确认。

## 复盘与经验库

- 更新 `skills/ggeo-data-update/references/lessons.md` 中本轮实际命中的 **L-07**、**L-09**、**L-10**、**L-15**、**L-16**、**L-17**、**L-19**、**L-21**、**L-23** 命中次数与最近日期（`2026-12-22`），并新增 **L-28**（修改已有工具域名或核心套餐时同步扫描并更新其他工具的交叉引用）与 **L-29**（Gmail SPA 切 `hash` 后须校验主题与发件人，避免陈旧 DOM 串线误读或误发）。
- 规则修订建议：
  1. 建议在 `skills/ggeo-data-update/SKILL.md` 的「核验和录入」补充：更新已有工具域名、价格或下线套餐时，先全库检索该工具旧域名及 slug 在其他工具 `sources`/`selectionNotes` 中的交叉引用并一并核对更新（需用户确认后实施）。
  2. 建议在 `skills/ggeo-data-update/SKILL.md` 或后续邮件操作规范中强调：SPA 邮件客户端批量读取和回复前必须同时断言目标线程主题与发件人邮箱（需用户确认后实施）。
