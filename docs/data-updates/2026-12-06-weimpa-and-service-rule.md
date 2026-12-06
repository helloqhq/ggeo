# 2026-12-06 收录策略调整（定制内容架构／市场图谱服务商）与 Weimpa 收录

- 核验与更新日期：2026-12-06（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：根据用户明确指示，将“面向 AI 搜索可见性的定制内容架构／市场图谱服务商”纳入目录收录范围，自行决定特殊标签标注方式并同步调整相关技能；完成 `Weimpa`（`https://weimpa.com/`）的查重、官网公开核验、双语录入、规则与文档同步、校验与构建测试。
- 边界：本轮更新源码数据、构建产物与技能文档，未自行提交／推送 Git 或部署线上站点；未发送新的外部邮件（待用户按需授权）；未修改 `data/pages.json` 固定法律文案或其测试指纹，未创建广告、联盟或友情链接关系，未将个人邮箱写入目录。

## 规则与标签策略调整

1. **特殊标签决策**：采用条目级双语功能标签 `Managed GEO service` / `定制 GEO 服务` 作为首项标签，明确标明其咨询与合同定制交付属性，并在 `pricingDetails`（`Contact Sales`）与 `limitations` 如实写明非自助 GEO SaaS 与无曝光/排名保证的边界。暂不在 `data/tags.json` 增设对应聚合标签，因为 `tests/site.test.mjs` 强制所有聚合标签达到 `MIN_TAG_INDEX_TOOLS >= 3` 个已发布条目，待同类服务商达到 3 条以上时再补充聚合目录页。
2. **同步修订的技能文件**：
   - `skills/ggeo-site-collect/SKILL.md`：更新准入判据与写入约定，允许收录具备公开方案边界、可追溯主体条款与公开案例／配套工具证据的定制内容架构／市场图谱服务商，归入 `content-geo` 并标注 `Managed GEO service` / `定制 GEO 服务`；常规传统 SEO 代理及无证据获客页仍不收录。
   - `skills/ggeo-site-collect/references/research-method.md`：补充 `content-geo` 覆盖范围及服务商核验卡门槛。
   - `skills/ggeo-site-collect/references/discovery-lessons.md`：更新 `D-03`，区分常规代运营获客页（继续排除）与面向 AI 搜索可见性的定制内容架构／市场图谱服务商（经核验后可收录并标注特殊标签）。
   - `skills/ggeo-data-update/SKILL.md` 与 `skills/ggeo-data-update/references/data-contract.md`：同步准入范围、特殊标签与边界披露规则。

## Weimpa 核验与录入

- **查重**：写入前基线 267 个工具（最大 `featuredOrder: 267`），`normalizeWebsite("https://weimpa.com/") === "weimpa.com"` 及 slug `weimpa` 均无重复。
- **官网核验**（2026-12-06，核验 `weimpa.com` 首页、`/products/`、`/products/pages/`、`/products/markets/`、`/products/launch/`、`/products/radar/`、`/products/radar/pricing/`、`/products/radar/terms/`、`/technology/knowledge/`、`/solutions/enterprise/`、`/proof/`、`/team.html`、`/legal.html` 与 `/blog/search-visibility/measure-ai-citations/`）：
  - **主体**：`Weimpa Inc.`（美国特拉华州 C 类公司，迪拜运营团队），法律与隐私条款页（`Sep 5, 2026` 更新）完整可读。
  - **核心定位与服务边界**：以 `1000&1 Pages`（买家问题与企业事实结构化页面及内链核对）、`1000&1 Markets`（可维护行业参与者图谱，示例见 `demo1001.com`）、`1000&1 Launch` 与 `Enterprise` 试点为核心，由咨询与签署合同定制交付；配套在线工具 `1000&1 Radar` 仅做 `/sitemap.xml` 与浅层抓取的 URL 路径可视化（免费演示 1,000 页/次，Early Access `$9.99/月` 或 `$99/年`，Design Partner `$499` 一次性预付，Enterprise 预约询价），不含自动 AI 提及、引用、`llms.txt` 或 AI 爬虫指令监测。
  - **对比对象**：`selectionNotes` 关联同属 `content-geo` 分类的 `wordlift`（`WordLift`），对比自助/PM 化 SaaS 知识图谱工具与咨询交付型内容架构/市场图谱服务的模式差异，并保留双方官方来源。
- **录入变更**：`data/tools.json` 尾部追加 `weimpa`（`status: "published"`，`category: "content-geo"`，`pricing: "Contact Sales"`，`platforms: []`，`featuredOrder: 268`，`verifiedAt: "2026-12-06"`，`sponsored: false`，`logo: null`，16 条官方来源）；`data/site.json` 的 `updatedAt` 推进至 `2026-12-06`。

## 验证、构建与测试结果

- 双语文本复核：`weimpa` 中英字段 0 反引号、0 `[1]`/`Source:` 残留标记、0 繁体专用字符。
- `npm run validate`：通过，`Data valid: { tools: 268, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 606 HTML pages; 268 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：**25/25 全部通过**（含固定法律文案 SHA-256 指纹校验与本地回环服务器测试）。
- 本地预览（`PORT=4326 scripts/serve.mjs`，检查完毕后已关闭服务）与生成产物核验：
  - `/en/tools/weimpa/` 与 `/zh/tools/weimpa/`：HTTP 200，单一 H1、8 个规范栏目顺序一致、单张三列表（`Comparison item | Weimpa | WordLift` / `对比项 | Weimpa | WordLift`）、38 处行内来源编号无失效锚点、唯一核验日期 `2026-12-06`、官网外链附带 `utm_source=ggeo.ai`。
  - `/en/category/content-geo/` 与 `/zh/category/content-geo/`：HTTP 200，均包含 `Weimpa` 与特殊标签（`Managed GEO service` / `定制 GEO 服务`）。
  - `/sitemap.xml` 与 `/assets/directory.json`（268 个工具）：均已包含 `weimpa`。
  - 站内搜索（`src/app.mjs` 实测）：英文 `Weimpa`、`Managed GEO service` 与中文 `定制 GEO 服务`、`市场图谱` 均命中对应详情页。

## 经验库维护与后续提示

- 已更新 [discovery-lessons.md](../../skills/ggeo-site-collect/references/discovery-lessons.md) 中的 `D-03`（区分常规代运营获客页与 GEO 定制内容架构／市场图谱服务商）；[lessons.md](../../skills/ggeo-data-update/references/lessons.md) 无新增可复用过程故障经验，保持未作冗余改动。
- 后续提示：此前已按当时规则就 `1000&1 Radar` 单独回复过申请人；本次将 `Weimpa`（`https://weimpa.com/`）纳入 `Content GEO` 后尚未另行发送跟进通知，待用户确认需要后可再向原 Gmail 线程补充回复或统一部署上线。
