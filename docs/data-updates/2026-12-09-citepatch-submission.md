# 2026-12-09 邮件收录审核（CitePatch）

- 核验与更新日期：2026-12-09（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的 Gmail 收录申请邮件（`CitePatch`，来信为英文，申请收录至 `AI Visibility` 分类）。完成机械查重、官网公开核验、风险筛查、双语录入、全量校验构建测试及本地预览检查后，按来信语言（英文）在原 Gmail 线程回复处理结果。
- 边界：本轮只更新本地源码数据、构建产物、轮次记录与经验库，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未创建广告、联盟或友情链接关系，未修改 `data/pages.json` 固定法律文案或其测试指纹，未将提交者联系邮箱写入公开目录或文档。

## 收录审核与核验结论（CitePatch）

- 查重结果：写入前基线 288 个工具（最大 `featuredOrder: 288`），覆盖 `published`、`draft`、`hidden` 全表；`normalizeWebsite("https://citepatch.com/") === "citepatch.com"` 及名称／slug 检查均无命中。写入后全表 289 个工具无重复。
- 官网核验（2026-12-09，通过 `ego-browser` 访问公开页面及折叠 FAQ / JSON-LD）：
  - **主体与合规**：`https://citepatch.com/en/legal/terms/` 与 `https://citepatch.com/en/legal/privacy/` 明确运营主体为西班牙巴塞罗那 **CitePatch S.L.**（数据托管于欧盟，由 Stripe 结算）；提供 Security、DPA、Terms（2026-08-21 生效，适用西班牙法律）、Privacy（2026-11-13 更新）及 Acceptable Use 页面，明确不保证排名或 AI 引用且不允许客户内容用于训练第三方模型；条款与隐私页均注明尚未经过外部律师审查。未发现欺诈、恶意下载或滥用迹象。
  - **定位与功能**：面向营销、SEO 与增长团队的 GEO 监测与修改工作流平台，归入 `ai-visibility` 主要分类。包含 Visibility Monitor（按引擎独立监测品牌提及、原始回答文本与引用来源）、Vera GEO 代理与行动方案（将缺口生成可审阅的 GitHub/GitLab/Bitbucket 拉取请求、WordPress/Contentful/Wix 草稿、外联草稿或离线补丁包，并支持上线后复测）、Brand Truth 事实核查、Prompt Explorer、情感倾向分析、ChatGPT 与 Google AI Mode 的 AI Shopping 商品卡片监测，以及支持 OAuth 2.1（含只读端点）的 MCP 服务器与 GSC/GA4/Cloudflare/Slack 集成。
  - **平台覆盖与采集差异**：覆盖 ChatGPT、Gemini、Perplexity、Claude、Microsoft Copilot、Google AI Overviews 与 Google AI Mode 共 7 个界面（其中前 4 个为直接查询，后 3 个为浏览器采集）；但 Pro `Connect` 套餐不含 Claude（仅 6 引擎），Autopilot `Grow` 套餐仅测 4 引擎（ChatGPT、Gemini、Perplexity、Google AI Mode）。
  - **定价（EUR 欧元计价，不含税）**：
    - **CitePatch Pro**（月付，切换至 Annual 后显示 75 折折算月价）：`Connect` €19/月（年付折算 €14/月，1 项目、30 提示词、6 引擎不含 Claude、含 MCP 与诊断发现但不含 Vera 与信用额度）、`Starter` €79/月（年付折算 €59/月，不限域名、30 提示词、全 7 引擎、1,000 AI 额度、3 席位、含 Vera 与 PR/CMS 补丁）、`Growth` €249/月（年付折算 €187/月，100 提示词、3,000 额度）、`Scale` €599+/月（年付折算 €449+/月，需联系销售，200 提示词、10,000 额度）。Connect 与 Starter 含 7 天免绑卡试用（到期转为只读，数据保留 30 天）。
    - **CitePatch Autopilot**（独立计费，未用过试用时提供 3 天绑卡试用）：`Grow` €25/月（€300/年，30 篇/月，发布前 24 小时否决期，4 引擎 + Search Console）与 `Scale` €143/月（€1,716/年，120 篇/月，全 7 引擎）。首期 90 天退款保证仅依据连续授权的 Search Console 点击/展示数据判定。
    - 另有免注册初步免费审计与独立网页检查工具（`robots.txt`、`llms.txt` 等）；因无长期免费订阅档，按规则标为 `pricing: "Paid"`。
  - **选型对比**：`selectionNotes` 使用 `alternativeSlug: "promvia-ai"`，并保留 `https://promvia.app/` 与 `https://promvia.app/pricing` 为双边对比依据。
- 录入变更：`data/tools.json` 尾部新增 `citepatch`（`status: "published"`，`category: "ai-visibility"`，`pricing: "Paid"`，`featuredOrder: 289`，`verifiedAt: "2026-12-09"`，`sponsored: false`，`logo: null`，11 条官方与对比来源）；`data/site.json` 的 `updatedAt` 推进至 `2026-12-09`。

## 验证、构建、测试与预览检查

- 双语文本检查：对 `citepatch` 中文字段执行繁体专用字符、反引号与英文词检查，繁体专用字与反引号命中均为 0，英文词仅保留产品名、套餐名、平台名与协议/格式缩写。
- `npm run validate`：通过，`Data valid: { tools: 289, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 648 HTML pages; 289 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：首次沙盒内 24/25 通过，`tests/site.test.mjs:340` 因回环监听受限报 `EPERM 127.0.0.1:4329`；放开回环监听重跑后 25/25 全部通过（含固定法律文案指纹校验）。
- 本地预览检查（`http://127.0.0.1:4321/`，检查后已关闭预览进程）：
  - `/en/tools/citepatch/` 与 `/zh/tools/citepatch/`：均为单一 H1、8 个规范栏目顺序正确、单张三列对比表（`CitePatch` 对 `Promvia AI`）、无失效锚点、唯一核验日期 `2026-12-09`、替代工具内链正常；桌面端（1188px）与移动端（390×844）均无整页横向溢出，移动端对比表在 `.selection-table-wrap` 内横向滚动（`720 / 352`）。
  - `/en/category/ai-visibility/` 与 `/zh/category/ai-visibility/`（共 116 个工具链接）：均已渲染 `CitePatch` 卡片与标签。
  - 站内搜索：英文搜索 `CitePatch` 与 `OAuth 2.1 MCP server`、中文搜索 `CitePatch` 与 `购物商品卡片排名` 均命中对应详情页。
  - `/sitemap.xml` 与 `/assets/directory.json`：均已包含 `citepatch`。

## 失败与阻碍处理

1. **沙盒内禁止执行 `ego-browser` 与本地回环测试**：`ego-browser` 与 `tests/site.test.mjs:340`（`127.0.0.1:4329`）在沙盒内分别报权限拒绝与 `EPERM`，放开沙盒后均正常执行并通过。

## 邮件回复

- 按来信语言（英文）在原 Gmail 线程回复处理结果，说明已完成核验与本地目录收录（`ai-visibility` 分类、`citepatch` 详情页与本地校验构建），将在下次站点发布时公开上线（未在部署前承诺已公开上线）。

## 复盘与经验库

- 更新 **L-09**（命中 14 次，2026-12-09）：继续沿用 `Network.setBypassServiceWorker` 读取与回复 Gmail 线程，并在同一空间以 `p2` 完成 CitePatch 官网核验与本地预览多端检查。
- 更新 **L-12**（命中 10 次，2026-12-09）：在 CitePatch 定价页点击 `Annual save 25%` 按钮读取年付折算价（€14/€59/€187/€449），同时核对表格内引擎图标 `title`/`alt` 属性确认 `Connect` 不含 Claude。
- 更新 **L-21**（命中 4 次，2026-12-09）：严格按“读信→查重→核验→落盘数据与记录→校验测试与本地预览→回复”执行，在数据、记录与本地预览全通过后再发送英文回信。
- 更新 **L-23**（命中 4 次，2026-12-09）：结合首页、定价页与 Visibility Monitor 页的 `textContent` 及 FAQ JSON-LD 核验试用到期转只读、7 引擎与采集方式细节。
- 本轮未新增经验条目，未发现规则冲突，无新增规则修订建议。
