# 2026-12-02 邮件数据更新（Promvia AI）与收录审核（Operato AI）

- 核验与更新日期：2026-12-02（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的两封 Gmail 邮件——（1）Promvia AI 资料更新来信（英文，报告目录中 4 项过时信息及新增方案）；（2）Operato AI 工具收录申请（英文，归于友链标签下但内容为标准工具提交，按提交审核流程处理，不新增友情链接）。完成机械查重、官网公开核验、风险筛查、双语更新与录入、全量校验构建测试及本地预览后，按各自来信语言回复处理结果。
- 边界：本轮只更新本地源码数据、构建产物、轮次记录与经验库，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未创建广告、联盟或友情链接关系，未修改 `data/pages.json` 固定法律文案或其测试指纹，未将提交者个人邮箱写入公开目录或文档。

## 邮件一：Promvia AI 数据更新

- 核验来源：`https://promvia.app/`（标注 Updated 2 Dec 2026）与 `https://promvia.app/pricing`（标注 Last updated 1 Dec 2026）。
- 逐项核实与更新（`slug: "promvia-ai"`，`featuredOrder: 93`）：
  1. **默认 AI 助手数量**：由 6 个更正为 **5 个默认助手**（ChatGPT、Perplexity、Claude、Google AI Overviews、Google AI Mode）；Gemini 在 Starter 每周追踪，在 Pro 与 Agency 为可选；Grok 在付费套餐（Starter、Pro、Agency）可选；Lite 固定 3 个助手且不可自选。
  2. **Free 套餐复查频率**：自 2026-12-01 起，首次检查覆盖 5 个默认助手各一次，此后 **Perplexity 改为每周自动检查一次**（原为每月），加上验证网站所有权后每日 1 次手动 Perplexity 检查；站点自动检查仍为每月一次（手动每日最多 3 次）。月度摘要邮件连续 3 封未登录则暂停周检（关闭摘要邮件亦停止）。
  3. **Pro / Agency 日检与周检分布**：Pro（€199/月或 €2,149/年，不含 VAT）与 Agency（€499/月或 €5,389/年，不含 VAT）为 **Perplexity、Google AI Overviews、Google AI Mode 每日检查**，**ChatGPT 与 Claude 每周深度检查**（原条目误将 Gemini 列入 Pro 日检）。
  4. **新增 Lite 套餐与单次报告**：
     - **Lite**：€19/月或 €205/年（9 折，不含 VAT），1 网站、15 个追踪问题，固定 3 引擎（ChatGPT、Perplexity、Google AI Overviews）周检，每月约 126 次总检查额度（至少 51 次手动），含每月站点检查、15 页深扫与免代码修复（WordPress、Cloudflare、Shopify 结构化数据），不含自选引擎、趋势检查、团队席位、AI 辅导、API/MCP、白标、扩展包或加油包。
     - **One-time AI visibility report**：€9 一次性付费（不含 VAT），6 引擎测 15 题并输出 PDF；每站每 30 天限购 1 份，30 天内升级 Lite 或 Starter 可从首期账单抵扣。
  5. 同步按官网最新 FAQ 更新月度总检查额度及手动保底次数（Starter 约 278/75、Pro 约 939/100、Agency 约 2,317/218），并将 `verifiedAt`（基础资料与本次修改的 `pricingDetails`、`limitations[1..2]`、`selectionNotes[0]`）推进至 `2026-12-02`；未改动的 `useCases` 与 `limitations[0]` 保留原核验日期 `2026-11-16`。

## 邮件二：Operato AI 收录审核

- 查重结果：写入前基线 236 个工具（最大 `featuredOrder: 236`），覆盖 `published`、`draft`、`hidden` 全表；`normalizeWebsite("https://operato-ai.com/") === "operato-ai.com"` 及名称／slug 检查均无命中。写入后全表 237 个工具无重复。
- 官网核验（2026-12-02，通过真实浏览器访问）：
  - **主体与定位**：`https://operato-ai.com/`、`https://operato-ai.com/about`、`https://operato-ai.com/privacy`（2026-11-29 更新）与 `https://operato-ai.com/terms`（2026-11-22 更新）明确由以色列个体经营者 Sarah Rolland（Osek Patur）以 Operato AI 名义运营，面向英语与法语市场中小企业提供每周 AI 品牌曝光监测，并通过 Paddle.com 担任交易代理收款；网页声明与 OpenAI Operator 无关。归入 `ai-visibility` 主要分类。
  - **功能与引擎**：覆盖 ChatGPT、Gemini、Perplexity、Claude、Google AI Overviews、Google AI Mode（明确不追踪 Microsoft Copilot，因无公开回答接口）；含免注册单次 AI 就绪度评分（可下载 `robots.txt` 与 `llms.txt`）、竞品声量排名与引用来源统计、可选 `My writer agent`（每周 1 篇草稿推送至 WordPress 或 Webflow，结合只读 Google Search Console 收录追踪）、一行无 Cookie 的 AI 来访计数代码、只读 Claude 连接器及 ChatGPT Ads 投放追踪。
  - **定价（USD，仅按月计费）**：Solo `$9/月`（1 品牌、10 题、4 引擎：Google AI Overviews、AI Mode、Gemini、Perplexity；ChatGPT、Claude、写作代理各 `+$10/月`；单人限一次绑卡试用）；Mini `$39/月`（1 品牌、20 题、全 6 引擎、无试用；写作代理 `+$10/月`）；Starter `$99/月`（定价页显示首月半价促销；1 品牌、50 题、全 6 引擎、不限席位、每月多 1 次额外扫描、含写作代理、无试用）。按规则记为 `pricing: "Paid"`。
  - **限制与对比**：已写入每周单次采样波动、Solo 不含 ChatGPT/Claude、试用仅限 Solo 且需绑卡、限 1 品牌周检、草稿集成仅支持 WordPress/Webflow、退订后数据保留 400 天等边界；`selectionNotes` 使用 `alternativeSlug: "promvia-ai"`，并保留 `promvia.app/` 与 `promvia.app/pricing` 为双边对比依据。
  - **风险筛查**：隐私政策、服务条款、退款政策（2026-09-17）、DPA 与安全页均完整可读，未发现欺诈、恶意下载或滥用迹象。
- 录入变更：`data/tools.json` 新增 `operato-ai`（`status: "published"`，`category: "ai-visibility"`，`pricing: "Paid"`，`featuredOrder: 237`，`verifiedAt: "2026-12-02"`，`sponsored: false`，`logo: null`，9 条官方来源）；`data/site.json` 的 `updatedAt` 推进至 `2026-12-02`。

## 验证、构建、测试与预览检查

- 双语文本检查：对 `promvia-ai` 与 `operato-ai` 中文字段执行繁体专用字符扫描与英文词检查，繁体专用字命中均为 `[]`，英文词仅保留产品名、套餐名、平台名、文件名与协议/税制缩写。
- `npm run validate`：通过，`Data valid: { tools: 237, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 544 HTML pages; 237 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：首次沙盒内 24/25 通过，`tests/site.test.mjs:340` 因回环端口监听受限报 `EPERM 127.0.0.1:4329`；放开回环监听重跑后 25/25 全部通过（含固定法律文案指纹校验）。
- 本地预览检查（`http://127.0.0.1:4321/`，检查后已关闭预览进程）：
  - `/en/tools/promvia-ai/`、`/zh/tools/promvia-ai/`、`/en/tools/operato-ai/`、`/zh/tools/operato-ai/`：均为单一 H1、8 个规范栏目顺序正确、单张三列对比表、无失效锚点、唯一核验日期 `2026-12-02`、替代工具内链正常；桌面端与移动端（390×844）无整页横向溢出，表格在 `.selection-table-wrap` 内横向滚动（`720 / 352`）。
  - `/en/category/ai-visibility/` 与 `/zh/category/ai-visibility/`（共 57 个工具）：均包含 `Promvia AI` 与 `Operato AI`。
  - 站内搜索：英文搜索 `Operato AI`、中文搜索 `Operato AI` 与 `单次 AI 可见性报告` 均命中对应详情页。
  - `/sitemap.xml` 与 `/assets/directory.json`（237 个工具）：均已包含 `operato-ai`。

## 失败与阻碍处理

1. **`curl` 访问 `operato-ai.com` 超时**：使用 `curl --max-time 15` 发生连接超时（15 秒无响应），按经验库 L-08 改用 `ego-browser` 真实浏览器访问后正常加载全部公开页面与 JSON-LD。
2. **沙盒回环监听限制**：`npm test` 首次运行在本地 HTTP 测试报 `EPERM 127.0.0.1:4329`，放开回环监听重跑后 25/25 通过。

## 邮件回复

- 按两封来信语言（英文）分别在原 Gmail 线程回复处理结果，说明本地目录数据更新／新增已完成核验与本地验证并将在下次站点发布时上线。

## 复盘与经验库

- 更新 **L-08**（命中 6 次，2026-12-02）：补充站点对 `curl` 连接超时时同样适用转由 `ego-browser` 真实浏览器读取。
- 更新 **L-09**（命中 11 次，2026-12-02）：本轮通过 `Network.setBypassServiceWorker` 稳定读取与回复 Gmail，并在同一空间用第二标签页完成官网核验与本地预览检查。
- 更新 **L-21**（命中 3 次，2026-12-02）：延续“读信→查重→核验→落盘数据与记录→验证与预览→回复”顺序，处理更新邮件与收录申请各一封。
- 更新 **L-23**（命中 3 次，2026-12-02）：在 Operato AI 官网通过 `<details>` 与 FAQ JSON-LD 核对折叠问答全文。
- 规则修订建议（已按用户确认实施）：针对命中 3 次的 L-21 与 L-23，已在 `skills/ggeo-data-update/SKILL.md` 补充两项检查点——（1）核验含折叠 FAQ 的官网页面时检查 DOM `textContent`、完整页面源或 FAQ JSON-LD，避免仅凭 `innerText` 遗漏关键限制；（2）邮件收录／更新审核回信前须完成数据落盘、轮次记录、校验测试与本地预览，不在部署上线前承诺已公开上线。本轮无新增规则冲突。
