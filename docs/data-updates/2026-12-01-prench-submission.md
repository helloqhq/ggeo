# 2026-12-01 收录邮件提交的 PRENCH

- 核验与更新日期：2026-12-01（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的 Gmail 收录申请（`connect@prench.app` 于 2026-12-01 来信提交 PRENCH，英文），按项目约定完成机械查重、官网核验、风险筛查、双语录入、本地验证与预览检查，并按来信语言（英文）回复处理结果。
- 边界：本轮只更新本地源码数据、构建产物与记录文档，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未提交第三方表单，未创建广告、联盟或友情链接关系，未修改 `data/pages.json` 固定法律文案或其测试指纹。

## 来信与查重

- 来信主题：`ggeo.ai listing submission: PRENCH`（语言：英文）；申报名称 `PRENCH`，网址 `https://prench.app`，申报分类 `AI Visibility`。
- 机械查重：写入前基线 227 个工具（最大 `featuredOrder: 227`），覆盖 `published`、`draft`、`hidden` 全表；`normalizeWebsite("https://prench.app") === "prench.app"` 及名称／slug／开发商关键字（`prench`、`techprompt`）检查均无命中。
- 写入后复查：228 个工具，新增 slug 为 `prench`、`featuredOrder: 228`，全表无重复。

## 官网核验与风险筛查

全部公开事实核验自 `prench.app` 与 `app.prench.app` 公开页面（2026-12-01）：

- **身份与运营主体**：`https://prench.app/`、`https://prench.app/about`、`https://prench.app/contact`、`https://prench.app/terms` 均明确开发与运营方为 TechPrompt Universe（579, Sector 31, Faridabad – 121003, India），申诉负责人（Grievance Officer）Ms Deepak，公开邮箱 `connect@prench.app`，电话 `+91 8447922230`。
- **产品与 GEO 相关性**：`https://prench.app/how-it-works`、`https://prench.app/what-we-measure`、`https://prench.app/opportunity-map` 与 `https://app.prench.app/check` 证实其核心能力为 AI 曝光评估——读取公开网页（或无官网手动录入）生成企业画像草稿并由商家确认，生成可编辑非品牌买家发现问题，观测 AI 回答中的企业曝光、提及、引用与反复出现的其他实体，输出可保存并导出 PDF 的基线报告与四类机会地图（Strengthen / Build / Expand / Compete），并支持手动上传 GSC（XLSX/CSV）与 GA4 报告快照 CSV 作对照。归入 `ai-visibility` 主要分类。
- **关键差异（来信 vs 官网）**：来信称可检查 ChatGPT、Gemini 和 Perplexity，但 `https://prench.app/faq`（折叠 FAQ 原文）与 `https://app.prench.app/privacy` 明确说明当前仅使用 **Google Gemini** 执行 AI 曝光观测，且 FAQ 明确声明结果不代表 ChatGPT、Claude 或其他 AI 系统的可见性。按项目规则以官网公开证据为准，`platforms` 仅录入 `["Gemini"]`，并在 `limitations` 写明该边界；回复邮件中同步告知申请人。
- **定价与额度**：`https://prench.app/pricing`、`https://prench.app/how-credits-work`、`https://prench.app/terms`、`https://prench.app/refund-and-cancellation-policy` 与 `https://app.prench.app/privacy` 显示：
  - 免费入口为一次性终身额度（2026-11-13 00:00 IST 起创建的合格账号终身 5 份成功免费报告；规划中对应一次性 50 永久积分、每份完整报告 10 积分、不自动补充；早期豁免账号 200 终身积分），按规则不标为 `Free` 或 `Freemium`，价格模式记为 `Paid`。
  - 规划中的预付积分包无月度订阅与自动续费，以 INR（含适用 GST）计价：200 积分 ₹2,000（20 份报告）、1,000 积分 ₹6,500（100 份，省 35%）、2,000 积分 ₹11,000（200 份，省 45%），自人工激活起有效期 1 年；当前标注 Coming Soon 尚未开售。现行 PRENCH Professional 付费价格未公开，由管理员人工审核并提供付款链接；专业咨询协助服务另行报价。
- **条款、隐私与风险**：服务条款与退款取消政策（生效日 2026-12-01）完整可读，官网多处明确声明不保证 AI 推荐、排名或商业转化；未发现仿冒、欺诈、恶意下载或滥用迹象。信息缺口：营销站 `https://prench.app/privacy` 当前仅为边界占位说明，完整数据处理披露位于应用端 `https://app.prench.app/privacy`（披露 Cloudflare 托管/Turnstile、D1 存储、Gemini 处理、Google OAuth 仅身份信息、未保存运行第 37 天可清理、自助删除与长期保留规则尚未上线，删除请求需邮件联系 `connect@prench.app`）。上述限制均已如实写入 `limitations`。
- **对比依据**：`selectionNotes` 保留 1 条（`alternativeSlug: "checkaivisibility"`），并于 2026-12-01 复核 `https://checkaivisibility.app/pricing` 以支持双方对比。

## 录入变更

- `data/tools.json`：新增 `prench`（`status: "published"`，`category: "ai-visibility"`，`pricing: "Paid"`，`platforms: ["Gemini"]`，`featuredOrder: 228`，`verifiedAt: "2026-12-01"`，`sponsored: false`，`logo: null`，11 条官方来源）。
- `data/site.json`：`updatedAt` 由 `2026-11-29` 推进至 `2026-12-01`。
- `data/pages.json` 与 `tests/legal-pages.test.mjs`：未改动。

## 验证、构建、测试与预览检查

- 中文脚本复核：`prench` 中文字段无繁体专用字符，英文仅保留产品名、平台名、文件格式、币种与官方邮箱等专有名词。
- `npm run validate`：通过，`Data valid: { tools: 228, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 526 HTML pages; 228 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：首次在沙盒内执行 24/25 通过，回环 HTTP 测试遇 `EPERM 127.0.0.1:4329`；放开回环网络监听重跑后 25/25 全部通过（含固定法律文案指纹检查）。
- 本地预览（`http://127.0.0.1:4321/`，检查完毕后已关闭预览进程）：
  - `/en/tools/prench/` 与 `/zh/tools/prench/`：单一 H1（`PRENCH`）、8 个规范栏目顺序正确、单张三列对比表（`PRENCH` vs `CheckAIVisibility`）、69 处行内来源编号无失效锚点、替代工具内链正常、唯一核验日期 `2026-12-01`。
  - 桌面端（1668px）与移动端（390×844）均无整页横向溢出，移动端 `.selection-table-wrap` 容器内正常横向滚动（`720 / 352`）。
  - `/en/category/ai-visibility/` 与 `/zh/category/ai-visibility/`（共 56 个工具）均包含 PRENCH 卡片。
  - 站内搜索：`PRENCH`（中英）、`Opportunity Map`（英）、`机会地图`（中）均命中 `/tools/prench/`。
  - `/sitemap.xml` 与 `/assets/directory.json`（228 个工具）均已包含 `prench`。

## 失败与阻碍处理

1. **Gmail SPA 同步请求持续 60 秒超时**：Ego Lite 中 Gmail 页面已注册离线 Service Worker（`https://mail.google.com/mail/u/0/`），导致 `/sync/u/0/i/*` 均在 60 秒处返回 `status: 0`，而同机 Node 请求可在 1.5 秒返回响应。通过 `page.cdp("Network.setBypassServiceWorker", { bypass: true })` 绕过当前会话 Service Worker 后立即恢复加载，未清理任何 Cookie 或存储。
2. **沙盒回环端口限制**：`npm test` 中本地 HTTP 检查报 `connect EPERM 127.0.0.1:4329`，按项目约定放开本地回环监听后 25/25 通过。

## 邮件回复

- 按来信语言（英文）在原 Gmail 线程回复 `connect@prench.app`：说明 PRENCH 已完成编辑核验并加入下一次站点更新的目录数据（`AI Visibility` 分类，预计详情页 `/en/tools/prench/` 与 `/zh/tools/prench/`），未宣称已线上发布；同时透明说明目录条目以官网 FAQ 与隐私说明为准，当前记录支持引擎为 Google Gemini（待官网公开更新其他引擎支持后可随时来信更新），且已注明一次性免费额度与即将推出的 INR 预付积分包状态。

## 复盘与经验库

- 更新 **L-09**（命中 9 次，2026-12-01）：补充 Gmail 离线 Service Worker 导致 `/sync/` 60 秒超时时，可用 `page.cdp("Network.setBypassServiceWorker", { bypass: true })` 恢复。
- 更新 **L-21**（命中 2 次，2026-12-01）：严格按“读信→查重→核验→落盘数据与记录→验证与预览→回复”执行。
- 更新 **L-23**（命中 2 次，2026-12-01）：读取 `prench.app/faq` 的 `textContent`／FAQ JSON-LD 识别出折叠答案中的关键引擎边界（仅 Google Gemini）。
- 规则修订建议（未实施，待用户确认）：L-21 与 L-23 均已命中 ≥2 次，建议在 `skills/ggeo-data-update/SKILL.md` 中补充两项明确检查点——（1）邮件收录审核回复前须完成数据写入、轮次记录、校验测试与预览检查，不在部署前承诺已上线；（2）核验含折叠 FAQ 的官网页面时，检查 `textContent` 或完整源而非仅依赖 `innerText`。
