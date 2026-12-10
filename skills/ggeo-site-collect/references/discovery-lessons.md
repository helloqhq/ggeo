# 发现经验库

搜集与发现阶段的策略经验层，维护规则见[自修复与自优化流程](../../ggeo-data-update/references/self-improvement.md#经验库维护)。每轮搜集开始通读全部条目并据此调整检索计划，收尾时新增、合并、修正与清理。与共享[经验库](../../ggeo-data-update/references/lessons.md)分工：这里只记发现与检索策略；数据校验、构建、测试与工具链故障记在共享经验库。

只记录可复用的发现策略经验，例如：

- 高产或零产出的查询模式、同义词与平台名扩展；
- 信源线索质量：哪些目录／榜单／社区实际带来合格候选，哪些只重复已收录工具；
- 检索或候选官网访问受阻时有效的备用入口；
- `normalizeWebsite` 之外的查重陷阱模式（改名、并购、语言路径、子域）；
- 分类覆盖缺口与下轮优先方向。

单个工具的事实写进 `data/tools.json` 或本轮搜集记录，不写在这里。经验只调整策略，不得放宽相关性判据、风险筛选、证据、双语或日期约束；与 `SKILL.md`、[搜集与核验方法](research-method.md)或数据约定冲突时以规则为准，标记冲突并在交付中提修订建议。

条目格式：

```markdown
### D-<编号> <简短标题>
- 症状／观察：
- 原因：
- 策略调整：
- 记录：首次 YYYY-MM-DD · 最近 YYYY-MM-DD · 命中 N 次 · [搜集记录](../../../docs/research/YYYY-MM-DD-geo-sites.md)
```

新增条目必须本轮真实发生并关联可追溯的搜集记录；同类合并为一条并递增命中次数；总条数保持 30 条以内，优先清理长期未命中及已被 research-method.md 吸收的条目；维护后用 `git diff` 复核只有目标条目变化。无新经验时不为复盘制造变更。

## 条目

### D-01 优先复核上轮遗留候选，泛词查询易饱和
- 症状／观察：8 分类的泛词定向查询（prompts/competitors/citations/ai-traffic/content-geo）多返回已收录工具；本轮真正合格候选主要来自上轮遗留候选复核（Gracker、xSeek）与榜单/博客线索及中文检索。
- 原因：通用「best GEO tools」类查询被既有头部产品占满，新合格产品更多藏在垂直场景词、榜单与上一轮未完成核验的候选里。
- 策略调整：每轮先复核上轮记录中「暂缓/下轮候选」清单；用垂直/场景词（如 cybersecurity、local business、free GEO audit、backlink agent）与中文查询扩展，而非原样重复泛词；连续两批扩展无新合格候选即按方法结束，不以无关站点补数。第二轮中文查询（豆包/DeepSeek 品牌监测）贡献 4 条合格中的 2 条，国内平台监测方向值得每轮保留至少一条中文查询；引用日志/AI 爬虫方向两轮均只出暂缓或免费单点工具。第三轮泛词查询继续被已收录工具占满，新增合格候选多数来自上一轮遗留（Qvery、Hall、Cheers）与竞品博客清单，中文泛词本轮无新增。第四轮合格候选仍全部来自垂直词（free GEO audit suite、local business AI visibility、share of voice 竞品追踪）、上轮遗留复核（Raccoon AI、透镜GEO）与榜单线索，泛词未做；免费审计套件词一次带出一批候选，适合下轮复用。第五轮泛词仍主要返回文章或已收录产品，新增主要来自具体产品名查询和 audit/local、citation/traffic 分组核验；下轮继续优先垂直词与具体候选复核。第六轮三条泛词继续承担扩面作用，合格新增主要来自具体产品名、官网条款定向查询和子代理线索复核；达到 6 个后停止，未以无关产品补数。第七轮三条泛词与中文查询仍主要承担扩面，7 个新增来自遗留候选、免费/固定范围审计、具体产品名和并行子代理的本地 GEO／AI 流量线索；Needle 搜索服务报错后保持未核验，未凭记忆补录。2026-11-28 轮四条泛词与中文查询继续承担扩面，6 个新增主要来自 API 计费、AI 爬虫日志、本地 GEO 行动清单、免费单页审计与具体产品名复核；达到 6 个后停止，Salience 因核心保留期冲突暂缓。2026-12-01 轮聚焦 prompts/local-geo/citations/content-geo/competitors 缺口垂直词与搜索引文线索，取得 8 个主体清晰且证据完整的新增后停止，Salience 保留期冲突未消解维持暂缓。2026-12-03 轮结合垂直场景检索与 GitHub `awesome-geo`/`awesome-open-geo` 精选列表补充 15 个工具（含 8 个商业 SaaS、1 个混合插件与 6 个开源项目）。2026-12-04 轮延续缺口分类垂直检索、上轮备用/暂缓复核（Alhena、Meteoria、Searchstack、NGINX Markdown for Agents）及 `RankSpotAI/awesome-geo-tools` 线索，在 `local-geo`、`prompts`、`competitors`、`citations`、`content-geo`、`geo-audit` 与 `ai-traffic` 七个分类新增 15 个工具。2026-12-06 轮结合垂直场景检索、上轮遗留/备用候选复核及 GitHub 开源线索，在 `prompts`、`citations`、`geo-audit`、`content-geo`、`competitors` 与 `ai-traffic` 六个分类新增 10 个工具。2026-12-08 轮重点补充 `local-geo`、`competitors`、`citations`、`prompts`、`ai-traffic`、`geo-audit` 与 `content-geo` 七个分类（含解除 `GMBapi` 暂缓），共计新增 10 个工具。2026-12-10 轮在垂直检索之外重点拓展 WordPress.org 官方插件目录（`ai-traffic` / `geo-audit` 本地爬虫监测插件）与多门店本地 GEO SaaS，补充 7 个非 `ai-visibility` 分类共 15 个工具。
- 记录：首次 2026-11-17 · 最近 2026-12-10 · 命中 14 次 · [搜集记录](../../../docs/research/2026-12-10-geo-sites.md)

### D-02 子产品收录看独立产品页+独立定价+清晰 GEO 核心
- 症状／观察：Leapd Alex 有独立产品页与定价但母体是通用 AI 业务构建器；AI Rank Lab 是营销全家桶（GEO 仅一模块、INR-only 扣款）；SEOmator GEO Audit 是边界清晰的独立免费子工具。
- 原因：子产品与「泛 AI 应用/宽套件」的边界不清时，收录会稀释目录相关性；沿用 seoptimer-geo-audit 先例可收录定义明确的子工具。
- 策略调整：子产品仅在有独立产品页+独立定价+清晰 GEO/AI 搜索核心时收录；母体为通用 AI 应用或宽营销套件时暂缓并记为下轮候选；免费审计类子工具按 geo-audit 收录、website 落点取子工具页。同理暂缓 CLEO（Maps/Search/Social/Reviews/Leads 宽营销引擎）；GEOBase 虽属 AIBase，但有独立产品域名、独立套餐与协议，按独立产品收录。Qvery 主业为 AI 转型咨询，但 GEO Agent 有独立产品页、注册入口与自身 FAQ，按独立产品收录；Raccoon AI 的 GEO 有独立产品页但缺产品专属条款，按 D-05 暂缓，2026-11-23 复核补齐产品专属定价页（raccoonai.co/geo/pricing）后按独立产品收录，条款缺口写入 limitations。第五轮 Firecrawl AI Visibility Audit 同样以独立产品页、母体定价和清晰的单页技术审计边界收录，并明确不直接查询 AI 回答。本轮 Pixis Visibility 有独立产品页、定价、应用条款和覆盖该产品的公司隐私；Lumina 是有独立页面与明确免费范围的子工具。ToolsPivot 与 Juma 虽有免费审计页面，但分别因运营主体缺口和母子产品法律范围不清暂缓；BrightEdge、Ryze、Prefer、SearchEye 等宽套件未建立足够独立的核心。2026-11-28 轮 SoRank GEO Audit 有独立审计页、明确免费次数和独立就绪度边界，按 geo-audit 收录；其母体付费套餐价格必须与免费审计结果分开描述，不推定免费用户包含付费执行能力。80 工具轮 DataForSEO LLM Mentions API 有独立能力页与按任务/行计费，MentionBird 免费提示词生成器与付费追踪器共享运营方但入口、功能和定价不同，均按边界清晰的独立子产品收录，并明确生成提示词不等于监测真实查询。
- 记录：首次 2026-11-17 · 最近 2026-11-28 · 命中 8 次 · [搜集记录](../../../docs/research/2026-11-28-geo-sites-80.md)

### D-03 区分常规代运营获客页与 GEO 定制内容架构／市场图谱服务商
- 症状／观察：早期排查中，SkillMammoth 等承包商网站建设/SEO 代运营站点无自助软件产品被排除；2026-12-06 复核 `weimpa.com` 时，其核心业务为定制页面架构（Pages）、行业市场图谱（Markets）、机会评估（Launch）及辅助工具 Radar，虽非自助 GEO SaaS，但明确定位于 AI 搜索与搜索引擎可见性。
- 原因：纯常规 SEO 外包/泛营销获客页仍偏离目录核心；但经用户确认，面向 AI 搜索可见性的定制内容架构与市场图谱服务商本身对 GEO 选型有参考价值，需要与自助软件清晰区分而非一刀切排除。
- 策略调整：常规传统 SEO 代理、泛营销外包或缺少具体方案与证据的获客页继续排除；面向 AI 搜索可见性的定制内容架构／市场图谱服务商（具备公开方案边界、可追溯法律主体及公开案例或配套工具依据）准予收录，默认归入 `content-geo`，在 `tags` 标注 `"Managed GEO service"` / `"定制 GEO 服务"`，并在 `pricingDetails`（`Contact Sales`）与 `limitations` 如实写明合同交付方式与无自助 GEO 软件监测功能的边界。
- 记录：首次 2026-11-17 · 最近 2026-12-06 · 命中 2 次 · [轮次记录](../../../docs/data-updates/2026-12-06-weimpa-and-service-rule.md)
### D-04 国内厂商自评「测评/榜单」文章只作线索
- 症状／观察：新榜智汇站内大量「2026 GEO 工具测评/服务商排名」文章均把自家列为首选；但其中点名的竞品（如 GEOBase）经官网核验后合格。
- 原因：国内 GEO 厂商以 SEO 软文做获客，文章立场不中立，但会顺带列出真实同类产品。
- 策略调整：此类文章与新闻稿只用来提取候选名称，再以名称+官网检索核验；不采信其中排名、奖项与「首选」结论，也不据其补写功能或价格。英文厂商的对比/清单文章见 D-07。
- 记录：首次 2026-11-18 · 最近 2026-11-18 · 命中 1 次 · [搜集记录](../../../docs/research/2026-11-17-geo-sites-02.md)

### D-05 法律页缺失、模板化或无主体的候选先暂缓
- 症状／观察：Sellm 产品与定价真实但 /terms、/privacy 渲染为 404；TopCited 条款为通用模板、无公司主体、联系邮箱在另一域名；新榜智汇主体清晰但仅「申请演示」且未找到产品法律页。
- 原因：缺少可追溯的运营主体或条款时，无法完成风险筛选；与 SatelliteAI 先例一致。
- 策略调整：产品功能与定价真实但法律页/主体缺失或模板化时记「暂缓（下轮候选）」并写明缺口，下轮优先复核；主体清晰、仅隐私政策为集团共用（如搜极星）时可收录并把缺口写入 limitations。第三轮新增两类同型缺口：Guzu 页脚法律链接指向 `#`，ZeroRank 条款有加州管辖但全文无运营主体名称，Raccoon AI 只有集团法律页——均按暂缓处理。第四轮细化为两条分支：运营主体可追溯而条款正文模板化/缺失时，看实体证据强度——GeoRankNow（about 有公司名+CIN 但法律页只返回首页外壳）维持暂缓；透镜GEO（无独立法律页但页脚 ICP 备案主体明确）与 Raccoon AI（集团法律页+产品专属定价页补齐）按搜极星先例收录并把缺口写入 limitations；Siftly（terms 缺失且无注册主体，仅 YC 背景与具名创始人）暂缓。第四轮复核确认 Guzu、ZeroRank 缺口未消除，维持暂缓。第五轮 iGEO 只找到 Developer Terms，BrandVisibility.ai 无清晰法律主体，GeoRankNow 法律页仍为首页外壳，Orbator 缺主体与管辖地，Mettle 条款无主体且隐私仍称 private beta，均维持暂缓。本轮进一步区分：Lumina 的运营个人、imprint 与隐私足够追溯，且明确无商业意图，缺独立 ToS 可披露后收录；ToolsPivot 无法律公司名/运营地址且站点质量信号异常，维持暂缓；Juma 的父条款没有清楚覆盖免费免注册子产品，不能仅凭集团条款放行。2026-12-01 轮命中更多同型缺陷：Xtrusio 隐私页残留 `[your registered legal entity and address]` 占位符，LocalHQ 条款保留 WordPress 主题模板（`provided by (“Company”)`），Bloomiro、Attrifast、Slynnk、WhyIQ、Searcherries、Mentionova 仅写“where X operates”而缺具体注册公司名与注册地，均按暂缓处理。2026-12-03 轮按 D-05 暂缓缺注册实体或法域的 `AEOVisor`、`AEOProof`、`Forzeo`、`Meev`、`Peak Answer`、`LLMAudit` 及 `/terms` 404 的 `Alhena`；而 `Localo` 条款实际位于 `/regulations`（`LOCALO sp. z o.o.`），核实页脚实际链接后通过收录。2026-12-04 轮复核 `Alhena` 页脚确认服务条款位于 `/tos`（`Helix3 Labs, Inc.`）而非 404 的 `/terms`，解除暂缓并收录；同时暂缓缺少注册实体或法域的 `llms-txt.io`、`GrowRanko`、`GEO Checker` 及存在模板化且加州法域与布拉格仲裁冲突的 `RankSpot`；`GeoStars` 服务条款位于应用子域 `app.geostars.com/agb?lang=en`，核验主体 `Suchhelden GmbH` 后通过收录。2026-12-06 轮按 D-05 暂缓 `Orchly AI`（条款第 14.1 条残留 `[Your Jurisdiction]` 且缺注册主体）、`Searlo`（缺注册主体与管辖法域）、`Peak Answer`（复核 2026-12-06 更新条款仍缺注册主体与法域）及 `Prerender Buddy` 商业主站（仅见品牌名与独立开发者自述，转而收录其 Apache-2.0 开源本地工具 `Prerender Buddy MCP`）。2026-12-08 轮按 D-05 暂缓 `OptimizeGEO`（缺注册法人名称且存在纽约州法律与印度班加罗尔仲裁模板冲突）、`GeoAns`（仅写个人运营者且缺管辖法域）、`Local Visibility AI`（`/terms` 与 `/privacy` 均渲染首页外壳），并维持 `Orchly AI`、`Peak Answer`、`Searlo` 与 `daijinma/geo_marketing` 暂缓。2026-12-10 轮按 D-05 暂缓 `Yozigo`（`/terms` 写适用 `"the jurisdiction in which Yozigo is registered"` 而缺注册法律实体名称与具体法域）及 `TrendlyAI`（`/tos` 第 1 条残留旧版内容生成工具模板且缺实体与法域）。
- 记录：首次 2026-11-18 · 最近 2026-12-10 · 命中 16 次 · [搜集记录](../../../docs/research/2026-12-10-geo-sites.md)

### D-06 已被收购或仅剩等待名单的遗留候选直接结清
- 症状／观察：上一轮遗留候选 Hall（usehall.com）首页公告「Hall is now part of Tracksuit」（2026-07-21），只剩等待名单，无独立可购产品；Cheers 以人工代运营为主，FAQ 明说不适合只想买软件的团队。
- 原因：遗留候选在跨轮期间可能被并购、停售或改变商业模式，沿用旧判断会收录已失效或非软件产品。
- 策略调整：复核遗留候选时先看首页公告、导航与购买入口；出现并购/并入公告且无独立产品时记「排除」并写明日期与替代主体；商业模式变为纯代运营时按 D-03 排除。两者都从下轮候选清单结清，不再重复核验。
- 记录：首次 2026-11-18 · 最近 2026-11-18 · 命中 2 次 · [搜集记录](../../../docs/research/2026-11-18-geo-sites.md)

### D-07 竞品厂商的对比/清单文章是稳定线索源，但只取名称
- 症状／观察：本轮合格候选里多数先从厂商博客进入视野：3RD 的对比清单指向 Qvery、GEO 工具盘点指向 Guzu；Raccoon AI 的「Best AI Search Competitive Analysis Tools」与「Best AI Visibility Tools for Local Businesses」带来 SEOcrawl、ZeroRank、Elmo；Cheers 的行业文章带来 Limy 线索。
- 原因：厂商为做对比页与 SEO 会系统盘点同类产品，覆盖比单次搜索结果更广；但这些文章的排名、功能描述与价格常偏向作者自身或已过时。
- 策略调整：把此类文章当作候选名称来源，逐条回官网核验产品页、定价、法律页与主体；文章里的排名、优缺点与金额一律不采信。WebFetch 被截断或失败时改用 ego-browser 读原页或本地保存源（部分站点用 curl 完整 Chrome UA，见共享经验库 L-07）。第四轮 LLM Pulse 与 Cognizo 两篇文章带来的名字多数已收录（Trakkr、AIclicks、Conductor、Peec AI），仅 Genmark 为新合格候选——拿到名单先按 L-15 机械查重，再决定哪些值得核验。2026-12-03 轮复用 `trakkr-aisearch/awesome-geo`、`cloudapp-dev/awesome-open-geo` 与 `deeflect/awesome-geo` 批量提取工具清单并全量机械查重后，逐项核验官网/GitHub LICENSE 完成收录（如 `dualmark.dev` 对爬虫 403 时采用完整开源 GitHub 仓库入口）。2026-12-04 轮发现第三方榜单的协议元数据可能过时或失真（如 `RankSpotAI/awesome-geo-tools` 将 `alexpospekhov/searchstack-aeo` 标为 `none`，回源核验仓库 `LICENSE` 实为完整 MIT 协议），所有开源项目必须回源核验仓库实际 `LICENSE` 文件。
- 记录：首次 2026-11-18 · 最近 2026-12-04 · 命中 4 次 · [搜集记录](../../../docs/research/2026-12-04-geo-sites.md)

### D-08 核心授权或服务状态冲突暂缓，非核心缺口透明披露
- 症状／观察：Botric 自助付费产品真实，但条款只授予个人非商业使用，商业使用需书面许可，公开页未提供适用许可；GMBapi 的 API／MCP 可用性、套餐名称和免费档口径互相冲突。Surva 未公开独立退款政策、Maya 未公开 bundle 周期和文章交付周期，但核心产品、主体、能力与主要收费可核验。
- 原因：营销页和结账入口不能替代核心商业授权；核心服务是否可用、主要套餐如何识别属于准入问题，而可明确定位的附带字段缺口可以用 Unknown 或 limitations 表示。
- 策略调整：核心商业授权、核心服务可用性或主要套餐身份冲突未解决时暂缓；非核心字段无法证实时删除该字段、使用 Unknown／空数组或写入有官方来源的限制，不编造退款 URL、计费周期或配额。两类处理都要在记录中说明，不能把“披露缺口”变成放宽风险门槛。本轮 Radar 的免费资格口径差异和 VisibAI 的评分公式/样本差异均不改变核心产品或主要购买方式，明确披露后收录；Juma 免费子产品法律范围、Citability 的扫描方法与监测可用性、BotRank 的一年期合约属于核心问题，继续暂缓。2026-11-28 轮复核 Agent Monitor 后修正旧判断：定价页隐藏 FAQ 明确 Free 为持续方案，通用条款也允许定价表规定免费数量，只在用户选择付费版本后收费；两种口径同时披露后收录，并要求用户确认当前注册路径。Salience 的四年历史承诺与隐私保留期冲突则无法靠披露消除，按 D-10 暂缓。2026-12-08 轮通过 `ego-browser` 复核 `GMBapi`，确认其定价页、FAQ、Local AI Visibility 产品页、荷兰 `GMBapi.com B.V.` 隐私政策及 EULA 已消除早期版本免费档与 API/MCP 可用性冲突，解除暂缓并收录（将 `$` 未注币种及 `51–100` 年付切换异常写入 `limitations`）。
- 记录：首次 2026-11-26 · 最近 2026-12-08 · 命中 4 次 · [搜集记录](../../../docs/research/2026-12-08-geo-sites.md)

### D-09 用户提交是高质量候选来源，但仍先机械查重
- 症状／观察：用户转交的 Sway、RecoRadar 申请均指向真实产品，官网核验前仍需确认没有以新品牌、新域名或子路径重复收录。
- 原因：提交者通常已提供清晰官网和卖点，能节省发现时间，但申请本身不证明产品未收录，也不替代官方证据与风险筛查。
- 策略调整：邮件提交候选先按 `normalizeWebsite`、品牌别名、slug 和产品身份做全量查重，再核验官网、定价、方法、条款、隐私与退款页；通过后沿用同一数据约定和研究记录流程，不因来源是用户申请而跳过证据要求。
- 记录：首次 2026-11-27 · 最近 2026-11-27 · 命中 1 次 · [审核记录](../../../docs/research/2026-11-27-geo-sites.md)

### D-10 历史期限承诺与隐私保留期直接冲突时暂缓
- 症状／观察：Salience 定价页宣称 Pro 有 4 年 history，但隐私政策写明实时请求数据保留 90 天、聚合分析保留 1 年；DPA 仅说明终止后删除，未解释二者的兼容关系。
- 原因：营销页可能描述聚合分析历史或产品愿景，隐私政策描述原始与聚合数据的实际保留期；没有官方类型映射时不能推定兼容。
- 策略调整：价格、功能或服务承诺与隐私保留期直接冲突且找不到兼容解释时暂缓，不把冲突简单放进 limitations 后公开收录；下轮优先复核数据字典或官方保留说明。
- 记录：首次 2026-11-28 · 最近 2026-11-28 · 命中 1 次 · [搜集记录](../../../docs/research/2026-11-28-geo-sites.md)

### D-11 旧品牌域名重定向与个人登录自动化需二次筛选
- 症状／观察：`darkvisitors.com` 在静态查重阶段未命中已收录的 `knownagents.com`（`known-agents`），HTTP 探测后才发现其 301 重定向至 Known Agents；开源项目 `OneGlanse` 使用 MIT 协议，但以反检测浏览器（Camoufox）配合用户个人消费端 AI 账号与住宅代理自动跑题。
- 原因：品牌改名后旧域名常通过 HTTP 重定向保留入口，静态域名比对无法覆盖；开源 MIT 许可不豁免通过个人消费端会话自动化访问第三方平台所带来的服务条款授权边界。
- 策略调整：初筛阶段对新域名先执行 HTTP 重定向探测，将最终落点 URL 再过一遍 `normalizeWebsite` 查重；对靠个人消费端登录态+代理自动化采集的开源工具与商业工具（如 Finseo）执行同等授权边界筛选，存疑时暂缓。2026-12-04 轮核查 `GEO Checker`（`geochecker.net`）隐私政策披露其浏览器扩展在嵌板内自动化操作用户已登录的第三方 AI 网页会话并绕过嵌入限制，叠加缺失注册主体信息，继续按本条与 D-05 暂缓。2026-12-10 轮暂缓 MIT 开源项目 `cooleryu/opengeo`，因其通过用户本机浏览器会话自动采集 ChatGPT 与 Google AI Overviews，涉及消费端会话自动化条款边界。
- 记录：首次 2026-12-01 · 最近 2026-12-10 · 命中 3 次 · [搜集记录](../../../docs/research/2026-12-10-geo-sites.md)

### D-12 多区域货币切换与 JSON-LD 多重价格冲突的处置
- 症状／观察：`Loamly` 静态抓取定价页为 `$29/$89/$199`，浏览器会话切换为 `€29/€89/€199` 而页内估算器仍写 `$89.00/month`，JSON-LD 则保留旧版 `Free $0 / Pro $79 / Business $199`；`Forzeo` 卡片为 `$499/mo` 而 JSON-LD 为 `249`；`Localo` 英文版默认展示黑五七折促销价（原价 `$39/$69`）且条款页引用波兰语含税 PLN 价表。
- 原因：IP/区域动态切币、未同步更新的结构化数据与限时促销叠加，使静态与真实浏览器的价格表述产生背离。
- 策略调整：能在浏览器切换后明确区分常规价、促销期限与税费/地域表的（如 `Localo`）如实披露并收录；存在多处币种与套餐金额自相矛盾且单页无法消歧的（如 `Loamly`）先暂缓，记录具体冲突待复核。2026-12-04 轮复核 `Loamly` 定价页已新增 `From $990` 一次性情报报告，但监测套餐卡片仍标 `€29/€89/€199`、同页估算器仍显示 `GROW, $89.00/month`，币种冲突未消解，维持暂缓。2026-12-06 轮发现 `Loamly` 静态 SSR HTML 已显示 `$29/$89/$199`，但用 `ego-browser` 真实浏览器加载水合后仍呈 `€29/€89/€199` 卡片与 `GROW, $89.00/month` 估算器并存，确认冲突尚未消除，维持暂缓。2026-12-08 轮再次在 `ego-browser` 复核 `Loamly` 定价页，仍呈 `€29/€89/€199` 卡片与 `GROW, $89.00/month` 估算器并存，继续维持暂缓。
- 记录：首次 2026-12-03 · 最近 2026-12-08 · 命中 4 次 · [搜集记录](../../../docs/research/2026-12-08-geo-sites.md)
