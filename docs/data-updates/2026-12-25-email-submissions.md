# 2026-12-25 邮件收录与数据更新审核

- 核验与更新日期：2026-12-25（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的 3 封 Gmail 邮件（均位于 `helloqhq123@gmail.com`）：
  1. `Geordy`（`geordy`）的局部描述微调请求（英文来信）；
  2. `Agent Brennan GEO Lab`（`https://agentbrennan.com/geo-evidence-lab/`）的新工具收录建议（英文来信）；
  3. `RankRush`（`https://rankrush.ai/`）的新工具收录申请（英文来信）。
  完成查重、官网与法务条款核验、双语录入／局部更新、校验构建测试及本地预览检查后，按来信语言（英文）在各原线程核对主题与发件人并回复处理结果。
- 边界：本轮仅更新本地源码数据、构建产物、轮次记录与经验库，未自行提交／推送 Git 或部署线上站点；未注册账号、未购买套餐、未创建广告、联盟或友情链接关系；未修改 `data/pages.json` 固定法律文案或其测试指纹；未将提交者个人邮箱写入公开目录或轮次记录。

## 邮件一：Geordy 数据微调（`geordy`）

- 来源邮件：英文来信，`ggeo.ai tool submission: Geordy`（确认双语已上线且认可 `Content GEO` 分类，请求移除关于独立公共诊断 MCP 服务 `geordy.ai/mcp` 的描述）。
- 交叉引用检查：全库无其他工具引用 `geordy` 或 `geordy.ai/mcp`；`geordy` 记录中仅 `features[1]`（中英）提及 `https://geordy.ai/mcp`，`sources` 中包含专用于该诊断服务的 `https://geordy.ai/mcp-server`（未被任何 `sourceUrls` 引用）。
- 修改：
  - 将 `features.en[1]` 与 `features.zh[1]` 收敛为仅描述为已验证域名生成的专属 `ai-catalog.json` 与只读 MCP 服务，移除独立诊断 MCP（`geordy.ai/mcp`）句段；
  - 从 `sources` 移除 `https://geordy.ai/mcp-server`；
  - 保留原有基础与详情 `verifiedAt: "2026-12-23"`，未刷新未复核事实的核验日。
- 结果：全库检索 `geordy.ai/mcp` 命中为 0；详情页与 `/assets/directory.json` 均不再含该句段。

## 邮件二：Agent Brennan GEO Lab 收录审核（`agent-brennan-geo-lab`）

- 来源邮件：英文来信，`GEO tool suggestion: Agent Brennan GEO Lab`（建议分类 `GEO Audit`）。
- 查重：全表 312 条（含 `draft`/`hidden`）机械查重无命中（`agentbrennan.com/geo-evidence-lab/` 与 `agent-brennan-mcp.onrender.com/platform` 均无重复 slug、名称或域名）。
- 官网核验（2026-12-25，经 `ego-browser` 访问 `agentbrennan.com` 的 `/geo-evidence-lab/`、`/privacy/`、`/product-truth/`、`/agent-brennan-geo-install/`、`/about/`、`/trust-centre/`、`/geo-research-library/`、`/audit-terms/`、`/refunds/`、`/contact/` 及 Render 工作台 `agent-brennan-mcp.onrender.com/platform`、`/pro`、`/geo-terms`、`/platform/benchmark`、`/platform/research/geo-confidence-protocol`，另复核落地页所链的 `agent-brennan-geo-elite-free.onrender.com/geo-terms`）：
  - **运营主体与合规**：英国代理商 **LB Marketing**（Hook, Hampshire / Ash Vale, Surrey；联系邮箱 `info@agentbrennan.com`）运营；隐私声明（2026-12-23 更新）明确 Render 法兰克福托管、OpenAI/Tavily/Exa/TinyFish 数据处理商、Google API Services User Data Policy Limited Use 合规及英国 ICO 申诉途径；Trust Centre（2026-12-20 更新）与研究协议完整透明。
  - **核心能力**：免费网页 GEO 就绪度审计与真实买家问题实时搜索采样（未测项标为未测量而非零分）；将普通网页搜索来源链接与独立 API 回答（启用时经 Groq 网页搜索或 Exa Answer 返回）分开展示；支持可选登录的私有项目历史、同题基线对比、浏览器端 JSON/HTML 导出及视容量而定的约每周复查；支持浏览器会话内只读接入 Google Search Console；已上架 ChatGPT 应用（v2.4.13，19 项只读工具），并提供公共 Streamable HTTP MCP 端点供 Claude 与 VS Code/Copilot 手动配置。
  - **定价（`Freemium`）**：免费工作台、ChatGPT 应用与远程 MCP 端点无安装费（共享研究容量、无自动超额扣费）；可选 **Pro** WordPress 插件标价 **£19.99 GBP/月**（每计费月 20 次检查，续费重置；在订会员可按 **£5.99 GBP/10 次**加购结转，SEO 修复预览不扣次数），但截至 2026-12-25 官方 `/pro` 页标明仍为安装预览阶段，**暂未开放新订阅与付费检查**。
  - **平台与局限披露**：官方 `/geo-terms` 明确说明网页与 API 样本不等同于消费端 ChatGPT、Google AI Overviews、Gemini、Claude 或 Copilot 回答，故 `platforms` 诚实保持 `[]`。同时记录以下观察项：LB Marketing 未在条款页披露公司注册号与适用管辖法域；营销落地页 `Workspace terms` 仍指向旧域名 `agent-brennan-geo-elite-free.onrender.com/geo-terms`（仅提及 Tavily 且无账号），而实时工作台指向更新版 `agent-brennan-mcp.onrender.com/geo-terms`（含保存项目、Groq 与 Exa Answer）；WordPress Pro 修复需管理员权限、PHP 8+、HTTPS 与 Yoast SEO；Claude 独立 AI 回答测试与 Copilot 端到端测试待完成。
- **录入**：`slug: "agent-brennan-geo-lab"`、`category: "geo-audit"`、`pricing: "Freemium"`、`platforms: []`、`tags: ["AI readiness", "MCP", "Evidence audit"]`、`featuredOrder: 313`、`alternativeSlug: "lumina-geo-readiness"`、`status: "published"`、`verifiedAt: "2026-12-25"`。

## 邮件三：RankRush 收录审核（`rankrush`）

- 来源邮件：英文来信，`Tool submission: RankRush`（申请分类 `AI Visibility`）。
- 查重：全表 312 条机械查重无命中（`rankrush.ai` 无重复 slug、名称或域名）。
- 官网核验（2026-12-25，经 `ego-browser` 访问 `/`、`/pricing/`、`/terms-and-conditions/`、`/privacy-policy/`、`/about/`、`/docs/getting-started/cli-api-mcp/`、`/mcp/`、`/geo-services/`、`/llms-txt-validator/`；另确认 `/integrations/` 跳转 `/mcp/`、`/free-audit/` 返回 404 未作信源）：
  - **运营主体与合规**：条款与隐私政策（均于 2026-04-26 更新）明确运营主体与数据控制者为英国注册公司 **Rankrush Limited**（Companies House 编号 `11997028`，地址 Kemp House, 152 City Road, London, EC1V 2NX；隐私联系 `privacy@rankrush.ai`），适用英格兰与威尔士法律及伦敦法院管辖；明确说明不利用客户内容训练第三方 AI 模型并在可用时关闭 API 训练选项。
  - **核心能力**：基础套餐监测品牌与竞品在 ChatGPT、Gemini 与 Google AI Overviews 的提及与引用（Perplexity 与 Claude 为付费加购）；约 50–60 项网站结构化数据、内容与权威性检查点审计与行动计划；起草博客、FAQ 与页面改写并推送至 WordPress 或 Shopify（发布前人工审核）；通过单一 `rr_live_` 密钥提供本地 `npx` MCP 服务（`@rankrush.ai/mcp`，约 50 项工具）、CLI（`@rankrush.ai/cli`）与 HTTP API；可选 Google Search Console 连接、免费 `llms.txt` 验证器及可选 Buzz 社区发帖模块。
  - **定价（`Paid`，EUR 月付，官方 JSON-LD 确认 `priceCurrency: "EUR"`，Stripe 结算、无长期绑定、除法定外不退款）**：
    - `Starter`：`€59/月`（1 站、50 词、4 次 AI 曝光扫描/月、20 次审计/月、30 篇文章/月、0 份线索报告）；
    - `Pro`：`€139/月`（3 站、150 词、12 次扫描、90 次审计、90 篇文章、100 份线索报告）；
    - `Growth`：`€399/月`（10 站、500 词、40 次扫描、400 次审计、450 篇文章、500 份线索报告）；
    - `Agency`：`€1,159/月`（30 站、1,500 词、120 次扫描、1,500 次审计、900 篇文章、1,000 份线索报告）；
    - `Enterprise`：`€1,899/月`（50 站、2,500 词、200 次扫描、2,500 次审计、1,500 篇文章、2,000 份线索报告、API、专属支持与 SSO）；
    - 试用与加购：全档含 **3 天免费试用（结账须绑卡，到期前取消不扣费，每客户限一次）**；Perplexity 与 Claude 加购标为 `€45/月`（定价页未明示为单引擎还是双引擎合计及是否含增值税）；代运营 GEO 服务 `€1,500/月` 起。
  - **轻量文档差异记录**：页脚版权标注 `RankRush Inc.` 而法务页载明英国公司 `Rankrush Limited`；条款第 3 节列 `Starter, Growth, Agency, and Enterprise` 而漏列定价页上的 `Pro`（€139/月）档；Buzz 模块社区发帖合规由用户自负。
- **录入**：`slug: "rankrush"`、`category: "ai-visibility"`、`pricing: "Paid"`、`platforms: ["ChatGPT", "Gemini", "Google AI Overviews", "Perplexity", "Claude"]`、`tags: ["Brand mentions", "Content workflow", "MCP"]`、`featuredOrder: 314`、`alternativeSlug: "peec-ai"`、`status: "published"`、`verifiedAt: "2026-12-25"`。

## 验证、构建、测试与预览检查

- Diff 复核：`edit_file` 精准局部编辑 `data/tools.json`（`+441/-9` 行）与 `data/site.json`（`+1/-1` 行，推进至 `2026-12-25`），`git status --short` 仅含上述两文件；`data/pages.json` 固定法律文案零改动。
- 双语质量扫描：3 条目标记录均为 `selectionNotes: 1`、`tags: 3/3`、0 反引号、0 引用编号残留、0 繁体专用字、全量打印中文 ASCII 词项人工复核均为品牌/产品/套餐/协议/路径专有名词。
- `npm run validate`：通过，`Data valid: { tools: 314, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 698 HTML pages; 314 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：**25/25 全部通过**（含固定法律文案 SHA-256 指纹与本地回环静态服务器测试）。
- 本地预览（`http://127.0.0.1:4333/`，检查结束后已关闭预览进程与标签页）：
  - 6 个详情页（`geordy`、`agent-brennan-geo-lab`、`rankrush` 中英）：单一 H1、8 栏目顺序完整、单张三列对比表（`Geordy` vs `Dualmark`、`Agent Brennan GEO Lab` vs `Lumina GEO Readiness`、`RankRush` vs `Peec AI`）、0 失效来源锚点（35 / 39 / 31 处全有效）、唯一 `Last checked` / `最近核验`、桌面与移动端（390×844）均无整页横向溢出；`geordy` 详情页与 `/assets/directory.json` 均无 `geordy.ai/mcp` 残留。
  - 12 个分类与聚合标签页（`geo-audit`、`ai-visibility`、`content-geo` 中英；`ai-readiness`、`mcp` 中英及 `brand-mentions`、`content-workflow` 英文）：均返回 HTTP 200 且包含目标 slug。
  - 7 组中英站内搜索（名称与索引字段原词）：全部命中。
  - `/sitemap.xml` 与 `/assets/directory.json`（314 条）：均包含新增条目与更新后的 `geordy`。

## 失败与阻碍处理

- `agentbrennan.com/geo-evidence-lab/` 首次 `page.goto` 在 25 秒超时但 `navigation committed`，按 L-09 直接读取 DOM 成功。
- `rankrush.ai` 在并发 `fetch` 子页时超时，改为在 `p5` 内串行 `page.goto` / 逐页读取后全部获取成功。
- `agent-brennan-geo-elite-free.onrender.com/geo-terms` 首次加载命中 Render 冷启动页（`Render - Application loading`），随后同标签页自动完成跳转并读到完整条款正文。
- 预览 QA 脚本首次误将 `/assets/directory.json` 当作顶层数组调用 `dir.find`，改为 `Array.isArray(dir) ? dir : dir.tools` 后全部通过。

## 邮件回复

- 按来信语言（英文）在各自隔离标签页（`p1`、`p2`、`p3`）核对 `h2.hP` 主题与 `.gD[email]` 发件人后回复：
  - Geordy 线程：确认已移除 `geordy.ai/mcp` 独立诊断服务描述与 `/mcp-server` 来源链接，保留专属已验证站点 MCP 服务说明，告知将在下次发布上线。
  - Agent Brennan GEO Lab 线程：确认独立核验并收录至 `GEO Audit`（`agent-brennan-geo-lab`），说明 `platforms` 留空以准确区分网页/API 样本与消费端 AI 回答、注明 Pro 订阅暂未开放，并友好提示营销落地页 `Workspace terms` 仍指向旧 Render 域名；告知将在下次发布上线。
  - RankRush 线程：确认独立核验并收录至 `AI Visibility`（`rankrush`），说明按 `Paid` 欧元月付（含 3 天绑卡试用）录入，并友好指出页脚 `Inc.` 与法务 `Limited` 差异、条款漏列 `Pro` 档以及 `€45/月` 加购计费粒度与税费说明缺口；告知将在下次发布上线。

## 复盘与经验库

- 更新 `skills/ggeo-data-update/references/lessons.md` 中本轮实际命中的 **L-09**（补充 Render 冷启动页与并发 `fetch` 超时改串行 `goto`）、**L-14**、**L-15**、**L-16**、**L-17**、**L-19**、**L-21**、**L-29**（命中 3 次）。
- 规则修订建议（需用户确认后实施）：
  - 延续 2026-12-22 / 2026-12-23 建议：建议在 `skills/ggeo-data-update/SKILL.md` 中补充（1）核验定价页时同步核对卡片、明细表与条款套餐清单（含加购计费粒度与税费标注）；（2）多封邮件回复前优先独立标签页隔离并双重断言 DOM 主题与发件人邮箱匹配。
