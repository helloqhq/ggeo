# 2026-12-23 邮件收录与数据更新审核

- 核验与更新日期：2026-12-23（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的 2 封 Gmail 邮件（均位于 `helloqhq123@gmail.com`）：
  1. `Geordy`（`https://geordy.ai/`）的新工具收录申请（英文来信）；
  2. `CiraRank`（`cirarank`）的配额条款修正复核请求（英文来信）。
  完成查重、官网与法律页核验、双语录入／局部更新、全量校验构建测试及本地预览检查后，按来信语言（英文）在原线程回复处理结果。
- 边界：本轮仅更新本地源码数据、构建产物、轮次记录与经验库，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未创建广告、联盟或友情链接关系；未修改 `data/pages.json` 固定法律文案或其测试指纹；未将提交者个人邮箱写入公开目录或轮次记录。

## 邮件一：Geordy 收录审核（`geordy`）

- 来源邮件：英文来信，`ggeo.ai tool submission: Geordy`（申请分类 `AI Visibility`）。
- 查重：全表 311 条（含 `draft`/`hidden`）机械查重无命中（`normalizeWebsite("https://geordy.ai/") === "geordy.ai"`，无重复 slug 或名称）。
- 官网核验（2026-12-23，经 `ego-browser` 真实访问 `/`、`/pricing`（含切换 `Monthly` 与 `Yearly · save 20%`），并同源分批抓取 `/ai-ready-pages`、`/formats`、`/ai-agents`、`/bot-analytics`、`/ai-answers`、`/features`、`/about`、`/terms`、`/privacy`、`/methodology`、`/wordpress`、`/mcp-server`、`/docs/files-and-api`，全部返回 HTTP 200）：
  - **运营主体与合规**：由以色列注册公司 **Sorezki Ltd.**（Company ID: `514594985`，2003 年成立，2024 年发布 Geordy）运营。服务条款（2026-12-21 生效，14 天首笔付费退款政策，已使用可能按比例折算）、隐私政策（2025-04-01 生效，GDPR 对齐，列出 Cloudflare/PostHog/OpenAI/Paddle 子处理商及 DPO 邮箱 `tech@geordy.ai`）与测量方法论页完整透明，无合规疑点。
  - **核心能力**：为网站每个页面生成并托管 8 种同步更新的 AI 可读格式（页面级 Markdown、JSON-LD、YAML、Open Graph JSON；全站级 `llms.txt`、RSS、Manifest、`humans.txt`，删除页面返回 `410 Gone`）；为已验证站点发布 `ai-catalog.json` 与只读 MCP 服务，另提供免费免密钥公共诊断 MCP（`https://geordy.ai/mcp`）；记录 27 种 AI/搜索爬虫对托管文件的访问日志（90 天明细 + CSV）；定期追踪 Google AI Mode、Perplexity 与 ChatGPT 回答中的网站链接引用；提供任意平台标签接入与免费 WordPress 插件。
  - **定价（USD，Paddle 结算，以色列客户另加 18% VAT；年付省 20%）**：
    - `Free`：`$0/月`（免绑卡，1 站、5 页、2 题、月更、Bot Analytics、已验证站点 MCP/目录、打开报告时约每 30 天检测最多 2 个 Google AI Mode 问题）；新账号含免绑卡 7 天 Pro 试用（试用期间回答追踪仍限 2 个 Google AI Mode 问题；到期转回 Free，超出部分暂停保留 90 天）。
    - `Pro`：`$49/月`（年付 `$468/年` 折合 `$39/月`；3 站、500 页、15 题、周更 + 每日 10 页、自定义子域）。
    - `Business`：`$149/月`（年付 `$1,428/年` 折合 `$119/月`；10 站、5,000 页、60 题、每日 100 页、API）。
    - `Agency`：`$399/月`（年付 `$3,828/年` 折合 `$319/月`；40 站，额外站点按需 `$5/月`/站、25,000 页、150 题、每日 500 页、API）。
    - 限时促销：2026-12-23 观察到圣诞限时 5 折活动（首 3 个月或年付首年，圣诞节截止），已注明属临时促销而非标准价。
  - **透明局限（源自官方方法论与定价表）**：回答追踪仅覆盖 Google AI Mode、Perplexity 与 ChatGPT（不含 Claude/Gemini），付费档 ChatGPT 仅每月检测一次，仅统计带域名/子域链接的引用（不计纯文本品牌提及）；Bot Analytics 仅统计对 Geordy 托管文件/目录/MCP 的请求（不涵盖主站原始 HTML 访问），不存储 IP 且仅凭 User-Agent 识别爬虫；站点只读 MCP 需完成域名验证且当前须手动添加到助手客户端。
- **分类决定**：来信申请 `AI Visibility`，鉴于 Geordy 在官网首页、关于页与定价页均明确将其核心定位区别于纯监测工具——主打生成、托管并同步 8 种 AI 可读页面/站点格式与只读 MCP 目录，按本站分类体系归入更精准的 **`content-geo`**，并通过 `tags`（`llms.txt`、`AI crawler analytics`、`MCP`）与 `platforms` 覆盖其爬虫分析与回答追踪能力，在回复邮件中向团队说明。
- **录入**：`slug: "geordy"`、`category: "content-geo"`、`pricing: "Freemium"`、`featuredOrder: 312`、`alternativeSlug: "dualmark"`、`platforms: ["Google AI Mode", "Perplexity", "ChatGPT"]`、`status: "published"`、`verifiedAt: "2026-12-23"`。

## 邮件二：CiraRank 配额条款复核（`cirarank`）

- 来源邮件：英文来信，`Tool submission — CiraRank for AI Visibility`（`hello@cirarank.com`），表示已修正 `https://cirarank.com/terms` 配额以匹配定价页（Free Sandbox 60 / Growth 1,000 / Agency 6,000 / Scale 25,000，年付月度配额相同），请求复核。
- 交叉引用检查：全库无其他工具引用 `cirarank`。
- 官网复核（2026-12-23，经 `ego-browser` 访问 `/terms`、`/privacy`、`/pricing`）：
  - **已确认修正**：`https://cirarank.com/terms` 第 2 节现已与 `/pricing` 顶部套餐卡片及算例完全一致，明确 Free Sandbox 60、Growth 1,000、Agency 6,000、Scale 25,000 次/月 AI 检查，且月付/年付月度配额相同。
  - **发现残留与未变项**：
    1. `https://cirarank.com/pricing` 页面中下方的 `Feature-by-Feature Capability Matrix (Dec 2026)` 表格中，`Monthly AI Checks (1 question × 1 engine)` 一行仍残留旧数字 **`15 / 600 / 3,000 / 10,000`**；
    2. `/terms`（仍标 Effective Date: December 7, 2026）与 `/privacy`（Updated December 14, 2026）仍仅列 `CiraRank` 品牌与 `hello@cirarank.com`，未披露注册法人实体名称。
- **更新策略**：仅局部更新 `cirarank` 的 `pricingDetails[0]`、`pricingDetails[1]` 与 `limitations[0]` 的中英描述、摘要与 `verifiedAt: "2026-12-23"`，保留未变更的基础 `verifiedAt`、`useCases`、`limitations[1]` 与 `selectionNotes` 的原核验日 `2026-12-22`；将 `data/site.json` 的 `updatedAt` 同步推进至 `"2026-12-23"`。在回复邮件中告知已更新配额，并友好提示定价页功能对比矩阵中残留的旧数字行以便其彻底清理。

## 验证、构建、测试与预览检查

- Diff 复核：`edit_file` 精准局部编辑 `data/tools.json`（`+291/-39` 行）与 `data/site.json`（`+1/-1` 行），`git status --short` 仅含上述两文件，既有条目排版零破坏；`data/pages.json` 固定法律文案零改动。
- 双语质量扫描：`geordy` 与 `cirarank` 的 `selectionNotes` 均为 1 条，`tags` 均为 3/3，0 反引号、0 引用编号残留、0 繁体专用字、全量打印中文 ASCII 词项人工复核无普通英文词混排。
- `npm run validate`：通过，`Data valid: { tools: 312, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 694 HTML pages; 312 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：**25/25 全部通过**（含固定法律文案 SHA-256 指纹与本地回环静态服务器测试）。
- 本地预览（`http://127.0.0.1:4332/`，检查完成后已关闭预览标签页与后台服务进程）：
  - 4 个详情页（`geordy`、`cirarank` 中英）：单一 H1、8 栏目顺序完整、单张三列对比表（`Geordy` vs `Dualmark`，`CiraRank` vs `GEO Tracker AI`）、0 失效来源锚点（35 / 42 处全有效）、唯一 `Last checked` / `最近核验` 日期 `2026-12-23`、桌面与移动端（390×844）均无整页横向溢出（对比表容器 `720/352` 内部滚动）。
  - 分类页：`/en/category/content-geo/`、`/zh/category/content-geo/` 均含 `geordy`；`/en/category/ai-visibility/`、`/zh/category/ai-visibility/` 均含 `cirarank`。
  - 聚合标签页：`/en/tags/llms-txt/`、`/en/tags/ai-crawlers/`、`/en/tags/mcp/`、`/zh/tags/mcp/` 均含 `geordy`。
  - 站内搜索：7 组中英名称与索引字段原词查询（`Geordy`、`ai-catalog.json`、`27 种 AI 爬虫`、`CiraRank`、`60 monthly AI checks`、`每月 60 次全五引擎`）全部命中。
  - `/sitemap.xml` 与 `/assets/directory.json`（312 条）：包含中英 `geordy` 详情链接与更新后的 `cirarank` 摘要。

## 失败与阻碍处理

- `geordy.ai/` 与 `geordy.ai/pricing` 的 `page.goto` 在 25 秒内未触发完整 `load`（慢子资源），但 `navigation committed` 且完整 DOM、按钮与 JSON-LD 均已就绪；按 L-09 直接继续提取，未盲目重试。
- 单次 `page.evaluate` 内串行循环 14 个同源 `fetch` 触发 15 秒 `PageEvaluationTimeoutError`；改为按 6–7 页分批 `Promise.all` + `AbortSignal.timeout(8000)` 并发提取后，11 秒内 13 个页面全部返回 200。
- `npm test` 在默认沙盒内第 25 项本地回环连接 `127.0.0.1:4329` 报 `EPERM`；放行后 25/25 全部通过。

## 邮件回复

- 按来信语言（英文）在各自 Gmail 原线程（分别由独立标签页 `p1`、`p2` 隔离，回复前逐一断言 `h2.hP` 主题与 `.gD[email]` 发件人匹配）回复：
  - Geordy 线程：告知已完成官方核验并收录至 `Content GEO` 分类（slug `geordy`，路径 `/en/tools/geordy/` 与 `/zh/tools/geordy/`），说明基于其托管 AI 可读文件与 MCP 核心能力归入 `Content GEO`（同时在标签与平台元数据中保留爬虫分析与三引擎回答追踪），并说明将在下次站点发布时上线。
  - CiraRank 线程：告知已复核 `https://cirarank.com/terms` 并更新目录中的四档月度 AI 检查额度（60 / 1,000 / 6,000 / 25,000），同时友好指出 `https://cirarank.com/pricing` 下方 `Feature-by-Feature Capability Matrix` 表格仍残留旧的 `15 / 600 / 3,000 / 10,000` 行及法律页法人实体标注现状，并说明更新将在下次站点发布时生效。

## 复盘与经验库

- 更新 `skills/ggeo-data-update/references/lessons.md` 中本轮实际命中的 **L-09**（补充同源多页抓取避免单次 `evaluate` 串行循环触发 15 秒超时，改为分批 `Promise.all`）、**L-12**（补充 CiraRank 定价页顶部卡片与下方功能矩阵表未同步复现案例，及 Geordy 默认年付+圣诞限时 5 折）、**L-14**、**L-15**、**L-16**、**L-17**、**L-19**、**L-21**、**L-29**（命中 2 次，独立标签页隔离多封邮件）。
- 规则修订建议（需用户确认后实施）：
  1. 建议在 `skills/ggeo-data-update/SKILL.md` 的「核验和录入」补充：核验定价页（含厂商来信要求复核更新时）除顶部套餐卡片与条款页外，还须同步核对同页下方的功能对比矩阵，防止卡片与表格残留不同配额或价格口径（L-12 已命中 12 次，SoRank 与 CiraRank 均出现同页不同区域冲突）。
  2. 延续 2026-12-22 建议（L-29 已命中 2 次）：在邮件处理规范中明确多封邮件优先分标签页读取，且回复发送前须双重断言 DOM 主题与发件人邮箱匹配。
