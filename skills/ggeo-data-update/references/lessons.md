# 经验库

维护规则见[自修复与自优化流程](self-improvement.md#经验库维护)。本库记录数据校验、构建、测试、抓取与工具链的过程经验，两类轮次共用；检索策略与信源线索记在[发现经验库](../../ggeo-site-collect/references/discovery-lessons.md)。每轮开始通读全部条目，收尾时新增、合并、修正与清理。条目格式：

```markdown
### L-<编号> <简短标题>
- 症状：
- 根因：
- 修复／预防：
- 记录：首次 YYYY-MM-DD · 最近 YYYY-MM-DD · 命中 N 次 · [轮次记录](../../../docs/data-updates/YYYY-MM-DD-主题.md)
```

## 条目

### L-01 WebFetch 截断或混入样式时改读本地保存源
- 症状：WebFetch 返回在 50,000 UTF-16 单位处截断，或正文被大段 CSS/JS 污染，关键定价表、FAQ 不在返回内容里。
- 根因：工具对可读化输出设上限；营销页内联样式脚本体积大，挤占正文配额。
- 修复／预防：不重复抓取同一 URL；直接 Read/Grep 返回末尾「Local page source」给出的完整本地源文件，按标题行号定位段落。注意临时文件约 7 天后可能清理，缺失时才重抓。第五轮多个产品、定价与法律页再次出现截断，按此读取本地完整源后完成核验。第六轮 Surva、Maya、GMBapi 等页面再次出现截断或污染，同样先读本地完整源；同一 URL 的 WebFetch 失败不反复重试，改用浏览器或既有完整源。
- 记录：首次 2026-11-17 · 最近 2026-11-27 · 命中 10 次 · [轮次记录](../../../docs/research/2026-11-27-geo-sites.md)

### L-02 官方定价页 403 时用记录内帮助文档备用入口
- 症状：工具 sources 中的定价页返回 403（如 birdeye.com/pricing/），金额无法复核。
- 根因：厂商对爬虫拦截定价页，但帮助文档域名通常可访问。
- 修复／预防：改用同一记录 sources 里已有的官方帮助/支持文章复核可验证事实；无法复核的 pricingDetails 条目保留原日期与缺口表述，不刷新、不编造金额。
- 记录：首次 2026-11-17 · 最近 2026-11-17 · 命中 1 次 · [轮次记录](../../../docs/data-updates/2026-11-17-batch-reverify.md)

### L-03 共享浏览器截图前先核对标签页
- 症状：Playwright 导航返回目标页标题，但截图内容是完全无关的其他站点页面。
- 根因：MCP 浏览器被多个会话共享，当前选中标签页可能被其他会话切换。
- 修复／预防：截图异常时先 browser_tabs list 核对当前标签页；用 browser_tabs new 新开专用标签页再导航截图，不占用他人标签页。
- 记录：首次 2026-11-17 · 最近 2026-11-17 · 命中 1 次 · [轮次记录](../../../docs/data-updates/2026-11-17-batch-reverify.md)

### L-04 子代理不可用时直接在主会话核验
- 症状：Agent 委派报 general-purpose 被 disallowedTools 禁用、claude 类型不存在（可用类型为空）。
- 根因：会话配置未开放任何子代理类型。
- 修复／预防：首次失败即确认本会话无可用子代理，改为主会话串行 WebFetch＋本地源文件阅读；不再反复尝试委派。
- 记录：首次 2026-11-17 · 最近 2026-11-17 · 命中 2 次 · [轮次记录](../../../docs/data-updates/2026-11-17-batch-reverify.md)

### L-05 推送瞬时网络失败改用 HTTP/1.1 重试
- 症状：`git push origin main` 报 `Recv failure: Operation timed out`、`Empty reply from server` 或 HTTP2 framing 错误，或长时间挂起无输出；仓库与权限实际正常。
- 根因：到 GitHub 的网络链路瞬时故障（HTTP/2 连接不稳定），非数据或权限问题；第九、十、十一轮发布阶段均出现。
- 修复／预防：失败后用 `git -c http.version=HTTP/1.1 push origin main` 重试；同轮后续推送可直接用 HTTP/1.1（第十一轮文档推送一次成功）。输出中 `credential-manager 不是一个 git 命令` 警告与成败无关，以出现 `<旧>..<新> main -> main` 行判定成功。重试两次仍失败则停止并报告，不盲目循环。
- 记录：首次 2026-11-16 · 最近 2026-11-17 · 命中 3 次 · [轮次记录](../../../docs/data-updates/2026-11-17-batch-reverify.md)

### L-06 定价页 JSON-LD 与可见正文冲突时以可见正文为准
- 症状：MaxAEO 定价页 JSON-LD offers 为 15/119/319，而页面可见定价文本为 $19/$149/$399，两者不一致。
- 根因：厂商结构化数据未随调价更新（陈旧），可见正文才是当前实际售价。
- 修复／预防：金额以可见正文为准记录，JSON-LD 仅作旁证；冲突时在搜集记录写明「以可见文本为准」。不据陈旧 JSON-LD 编造或推算金额。搜索摘要同样可能保留旧价：Sway 摘要仍显示 from $79，而当前官方定价页为 $99，应以当前官网可见正文为准并在记录中保留冲突。2026-11-28 轮 Mencoro 可见 FAQ 最高 EUR 799、JSON-LD 仍为 highPrice 500，属于明显陈旧数据；SoRank 的 JSON-LD 为标准月付价，而可见卡片为 Black Friday 促销价，并不一定陈旧。先确认币种、计费周期与价格角色，再决定采用值或披露冲突。80 工具轮 DataForSEO 标题把 100 万行写成 1.10 美元，正文与 FAQ 实为每任务 0.10 美元＋每行 0.001 美元；按 1,000 个任务计算为 1,100 美元，必须同时保留任务数与行数两个计费单位。
- 记录：首次 2026-11-17 · 最近 2026-11-28 · 命中 4 次 · [轮次记录](../../../docs/research/2026-11-28-geo-sites-80.md)

### L-07 WebFetch 正文不全时改用 curl 完整 Chrome UA 取原始 HTML
- 症状：snezzi.com 对 bot 返回精简 markdown 摘要（定价/主体不全）；readability 会剥掉页脚导致法律页链接漏检；短 "Mozilla/5.0" UA 仍被拦。
- 根因：站点按 UA/Accept 向爬虫提供 markdown 或精简内容；可读化提取丢弃页脚等结构。
- 修复／预防：用 curl 带完整 Chrome UA 取原始 HTML，再用脚本剥离 script/style 提取可见文本与页脚链接；不重复 WebFetch 同一 URL。完整 HTML 落 /tmp 后分段 Grep/Read。第二轮用于搜极星、GEOBase、DeepSmith 等主体与法律页核验；第四轮 genmark.ai、llmpulse.ai、cognizo.ai 对 WebFetch 返回 fetch failed，curl 后成功。
- 记录：首次 2026-11-17 · 最近 2026-12-22 · 命中 4 次 · [轮次记录](../../../docs/data-updates/2026-12-22-email-submissions.md)

### L-08 法律页对 bot 403 时用 ego-browser 真实浏览器读取
- 症状：rankmonster.ai/privacy 与 /terms 对 curl 与 WebFetch 均 403，无法核验运营主体与法律页日期。
- 根因：厂商对爬虫拦截法律页，但真实浏览器可正常访问（非登录/付费墙）。
- 修复／预防：改用 ego-browser（ego lite）真实浏览器打开读取，属正常访问而非绕过；先 `ego-browser skill` 遵循指南。仍 403 或需人工验证则记缺口并暂缓，不绕过验证码/付费墙。JS 渲染的定价（Omnia、Sellm、TopCited、GEOBase）同样用 ego-browser 读取。第三轮 Honeyb、SEOcrawl、ZeroRank、Elmo、Guzu 的定价与法律页全部用 ego-browser 读取；返回超长时改读工具输出目录里已保存的 .output 文件，不重复执行同一脚本。Next.js 站点的 `/pricing/index.md` 之类的 agent markdown 入口也可能只返回标题，此时不要反复抓取同一 URL，直接用 ego-browser 读可见正文（AgentSEO 2026-11-19）。第六轮 SEO Grow 的 About／Terms 读取失败、隐私页只有外壳，Maya 退款页 WebFetch 失败，LightSite DPA 首次只有 React 外壳，均由 ego-browser 读到实际正文；仍读不到时才记缺口。2026-12-02 轮 `curl` 访问 `operato-ai.com` 15 秒连接超时，改用 ego-browser 成功读取全部公开页与 JSON-LD。2026-12-08 轮 Node `fetch` 访问 `gmbapi.com` 失败（fetch failed），同样改用 ego-browser 成功读取全部定价档位、产品页、隐私政策与 EULA。2026-12-10 轮 `run_command` 沙盒下 Node `fetch`/`curl` 访问多数商业站点与 `raw.githubusercontent.com` 超时，改用 `ego-browser` 真实浏览器及同源 `fetch` 顺利核验全部官网与 GitHub 仓库。
- 记录：首次 2026-11-17 · 最近 2026-12-10 · 命中 8 次 · [搜集记录](../../../docs/research/2026-12-10-geo-sites.md)

### L-09 ego-browser 任务空间收尾用 finish({keep:[]})，keep 不接受 false
- 症状：`task.finish({keep:false})` 抛 TypeError（keep 须为 "all" 或非空标签数组）；脚本间 JS 变量不共享。
- 根因：ego lite API 约定 keep 为 "all" 或 Page 标签数组；任务空间/标签跨调用持久，但脚本变量不持久。
- 修复／预防：收尾先 `await page.close()` 再单独脚本 `await task.finish({keep:[]})`；跨调用用 `taskSpace(<spaceId>)` 恢复并 `(await task.pages())[0]` 取回标签；多步核验中间勿提前调 `finish({keep:"all"})`，否则标签控制权交还用户后后续无法操作；`Page` 无 `setViewportSize` 方法，切换移动/桌面视口用 `await page.cdp("Emulation.setDeviceMetricsOverride", ...)` 与 `clearDeviceMetricsOverride`；导航与测量拆成两次调用，evaluate 内不要触发 location.href 跳转。Page 没有 `getByText`/`goBack`，点击用 evaluate 内 `el.click()`；evaluate 回调不能引用 Node 变量，需作为第二参数传入；慢站 `page.goto` 超时但「navigation committed」时直接继续读取，不重开空间。第三轮 guzu.ai 首页 20 秒超时后同为 committed，继续读取成功；任务空间若在两次校验之间被回收，用同一目标名重新 `taskSpace()` 建空间即可，不要卡在旧 id 上重试。Gmail 等 SPA 的 `goto` 与 `reload` 等待 load 均会超时，重载超时后标题已更新、snapshot 即可读到邮件正文，不必反复重试导航；若 Gmail 离线 Service Worker 导致 `/sync/` 请求反复 60 秒超时，可先执行 `await page.cdp("Network.setBypassServiceWorker", { bypass: true })` 再导航，无需清理 Cookie 或存储。Gmail 的「View entire message」会在受管弹窗中打开独立文档，原页面的 `waitForFunction` 可能超时；直接检查 `task.page("p2")` 的标题与正文即可，读完关闭该弹窗。第六轮旧 TaskSpace 被回收后按同一目标名新建空间并记录新 ID；移动端截图前若用默认 `scrollIntoView`，平滑滚动会让截图仍停在页首，应传 `behavior: "instant"`、等待 `scrollY` 达到目标，并先处理遮挡的 Cookie banner。2026-11-28 轮中文清理后的两张移动端截图再次遇到默认滚动停页首；既然 DOM 已确认对比容器和滚动能力，最终未重复消耗时间截图，改用 DOM 几何检查完成复核。2026-12-01 轮使用 CDP 视口覆盖一次性完成桌面端与 390×844 移动端共 16 个详情页与搜索/分类检查。2026-12-02 轮继续以 `Network.setBypassServiceWorker` 稳定读取与回复 Gmail，并用同一空间的 `p2` 完成官网核验及桌面/移动端预览检查。2026-12-03 轮通过 `ego-browser nodejs`（ESM 须动态导入 `node:fs/promises`）统一核验 6 个动态定价页及 30 个新增详情页、14 个分类页和 10 组站内搜索。2026-12-04 轮确认 `ego-browser nodejs` 需通过标准 heredoc `<<'EOF'`（不加 `-` 参数或外部路径）传脚本并同步调用 `task.page("p1")`；完成 6 个动态定价/AGB 页面核验与 30 个详情页、14 个分类页及 16 组搜索 QA。2026-12-09 轮继续以 `Network.setBypassServiceWorker` 稳定读取与回复 Gmail，并在同一空间以 `p2` 完成官网核验及桌面/移动端预览检查。2026-12-10 轮确认 `page.evaluate()` 内并发 `fetch()` 必须设置 `AbortSignal.timeout(8000)` 防止单页挂起拖垮整批任务（且 `raw.githubusercontent.com` 存在严格 `connect-src 'none'` CSP，不可在页面内跨域 `fetch` 改用 `goto` 或在 `github.com` 源内请求）；完成 30 个详情页桌面/移动端、14 个分类页与 60 组站内搜索 QA。2026-12-23 轮确认在单次 `page.evaluate()` 内串行循环十余个同源 `fetch` 会触发 15 秒 `PageEvaluationTimeoutError`，改为 6–7 页分批 `Promise.all` 并发抓取后 11 秒内全部完成；慢站 `geordy.ai` 导航超时但已 committed 时直接读取 DOM 成功。2026-12-25 轮遇 `rankrush.ai` 并发 `fetch` 子页超时，改串行 `goto` 读取成功；遇 Render 托管页（`agent-brennan-geo-elite-free.onrender.com/geo-terms`）首次返回 `Render - Application loading` 冷启动过渡页，待同标签页自动跳转完成后再读取正文。 2026-12-30 轮上下文压缩后原 Gmail 任务空间被回收（`useTaskSpace` 报不存在），按同一目标名重新 `createTaskSpace` 新建空间继续预览 QA 与邮件回复。
- 记录：首次 2026-11-17 · 最近 2026-12-30 · 命中 21 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-12 定价页默认展示年付折算价，需切到月付再读
- 症状：Honeyb 定价页默认勾选 Annual，卡片显示 $23/$63/$159「每月」并注明每年账单，直接读取会把年付折算价当成标准月价；切到 Monthly 后为 $29/$79/$199。SEOcrawl 定价页另有币种选择器，切换后金额随之变化。
- 根因：定价组件把折扣周期设为默认视图，折算月价与标准月价只差一个开关；币种选择器会改变显示金额而非套餐内容。
- 修复／预防：读取定价页时先确认当前计费周期与币种标签，必要时点击月付/年付或币种切换后再提取；记录标准月价、年付折算月价与实际年账单分别是什么，促销折扣单独注明期限与性质。切换后重新读取卡片文本，不复用切换前的数值。注意反向陷阱（Geoptie 2026-11-23）：静态 HTML 显示的价格与页面上「Pay annually」标注不一定同属一个计费周期，选中态是 JS 组件状态，先在真实浏览器确认当前勾选的是月付还是年付再取数。另有两种非周期证据：Pixis 的 credits 每月更新不等于 $100/$400 标价按月收费；Moz 的首年 $950/$1,719/$2,868 不是永久年价，VisibAI 的“付 10 个月得 12 个月”也未公布年度总额，均不得推算。RecoRadar 的创始折扣与 Black Friday 首付折扣均标为临时促销，不替换标准套餐价格。2026-11-28 轮 SoRank 切到 Monthly 后，套餐卡片显示促销价而详细对比表仍显示另一组金额；切换动作成功不等于两个区域同步，必须分别提取。MentionedOn 页面只显示 `$`，通过官方 JSON-LD 的 `priceCurrency: "USD"` 确认币种；SoRank 同样由 JSON-LD 确认 USD。2026-12-03 轮 `Localo` 默认视图呈现 Black Friday 七折月付，勾选 `Pay yearly` 才展示年付常规折算；`Alhena` 默认年付 83 折，切到 `Monthly` 后显现标准月付价；`GeoRankers` 切换未改写季度价则据实记录季度计费。2026-12-04 轮复核 `Alhena` 月付切换（$239/$599/$1,199）与 `Listable Labs` 年付切换（$890/$2,490/$4,000/yr），并区分 `GeoStars` 德语/英语页 EUR 含税外常规月价与 8 折年付折算价。2026-12-06 轮复核 `Loamly` 时发现其静态 SSR HTML 与真实浏览器水合后币种背离（SSR 为 `$29/$89/$199`，客户端水合后仍显示 `€29/€89/€199` 与 `$89.00/month` 混排），验证动态定价仍须以真实浏览器最终渲染为准。2026-12-08 轮在 `ego-browser` 实操切换 `Ghostart` USD/GBP 与月/年付、`Shoptank` Annual 20% 折扣及 `GMBapi` 4 个门店数量档位，同时复核 `Loamly` 水合后币种冲突仍未消除。2026-12-09 轮在 CitePatch 定价页点击 `Annual save 25%` 确认 Pro 年付折算月价（€14/€59/€187/€449），并读取引擎图标 `title`/`alt` 属性核实 `Connect` 仅 6 引擎不含 Claude。2026-12-23 轮核验 `Geordy` 默认年付切换 `Monthly` 确认标准月付 `$49/$149/$399` 及圣诞限时 5 折边界，并复核 `CiraRank` 时发现其 `/terms` 与 `/pricing` 顶部卡片已统一为 `60/1,000/6,000/25,000`，但同页下方功能对比矩阵仍残留旧值 `15/600/3,000/10,000`——验证定价更新时必须同时核对卡片与下方明细表。
- 记录：首次 2026-11-18 · 最近 2026-12-23 · 命中 12 次 · [轮次记录](../../../docs/data-updates/2026-12-23-email-submissions.md)

### L-13 新工具部署后站内搜索受索引缓存影响
- 症状：详情页已返回 200，线上 `/assets/directory.json` 已含新条目，但用户搜索新工具名暂时无结果；过几分钟自行恢复。
- 根因：搜索在浏览器端读取 `/assets/directory.json`，GitHub Pages 对该文件返回 `cache-control: max-age=600`；部署前访问过的浏览器或已打开的页面继续使用旧索引。
- 修复／预防：索引请求使用 `fetch(..., {cache: 'no-cache'})`，按 ETag 每次重新验证；部署后核验搜索时用真实浏览器或 `cache: no-store` 请求，不把缓存滞后误判为数据或匹配缺陷。已打开的旧页面刷新一次即可。
- 记录：首次 2026-11-19 · 最近 2026-11-19 · 命中 1 次 · [轮次记录](../../../docs/data-updates/2026-11-19-search-cache.md)

### L-10 法律页存在性以读到的条款正文判定
- 症状：Sellm 的 /terms、/privacy 对 curl 返回 200，但真实浏览器渲染为 404；GEOBase 法律页在浏览器报客户端 500，curl 的服务端 HTML 却含完整协议正文。
- 根因：SPA 对任意路径返回同一外壳（状态码不代表页面存在）；部分站点 SSR 正常而客户端水合出错。
- 修复／预防：不以 HTTP 状态码判断法律页；curl 正文与浏览器渲染互为备用，任一方读到实际条款文本（标题、版本/日期、主体名）才记为存在；两者都读不到才记缺口。
- 记录：首次 2026-11-18 · 最近 2026-12-22 · 命中 3 次 · [轮次记录](../../../docs/data-updates/2026-12-22-email-submissions.md)

### L-11 核验跨过午夜时同步推进 site.updatedAt
- 症状：GEOBase 于 2026-11-18 核验，`npm run validate` 报 `verifiedAt: cannot exceed site.updatedAt`（site 仍为 2026-11-17）。
- 根因：校验器要求 `site.updatedAt` 不早于任何公开工具的核验日；会话日期在轮次中途变化。
- 修复／预防：`verifiedAt` 按实际读取官方页的日期记录，同轮把 `data/site.json` 的 `updatedAt` 推进到最大核验日；不改 `data/pages.json` 法律页日期（法律页测试会验证其不随动）。2026-11-28 轮研究跨过午夜，6 个新增事实核验日与 `site.updatedAt` 统一为 2026-11-28；2026-12-03 轮研究同样跨过午夜，15 个新增核验日与 `site.updatedAt` 统一推进为 2026-12-03。 2026-12-30 轮核验跨过午夜至 00:04，12 个新条目与 2 条更新的证据日期、`site.updatedAt` 与轮次记录统一记为 2026-12-30。
- 记录：首次 2026-11-18 · 最近 2026-12-30 · 命中 6 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-14 selectionNotes 每条渲染一张对比表，保持 1 条
- 症状：新条目写 2 条 selectionNotes（一条带 alternativeSlug、一条不带），详情页出现两张对比表，第二条回退选中同分类 featuredOrder 最小的工具，与第一张表对比对象相同，内容重复。
- 根因：`src/templates.mjs` 对 `selectionNotes` 的每个元素各渲染一张对比表；无 `alternativeSlug` 时回退取同分类三项对比资料齐全的第一个工具。既有 113 条数据均为 1 条 selectionNotes，多条没有先例。
- 修复／预防：默认每条工具只写 1 条 selectionNotes，把多个取舍角度合并进同一条 description（可含 alternativeSlug）；若未来确需多条，先确认每条的对比对象不同且各有双方官方证据，并在预览中检查表格数量。第六轮 6 个新条目均保持 1 条，中英 12 页各只渲染 1 张三列表。2026-11-28 轮 6 个新条目继续采用同一规则，中英 12 页各一张三列表，移动端在 `.selection-table-wrap` 内横向滚动且不撑破整页。 2026-12-30 轮 12 个新条目中英 24 页各仅 1 张三列表。
- 记录：首次 2026-11-21 · 最近 2026-12-30 · 命中 7 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-15 机械查重前置于收录决定，不靠记忆筛选候选
- 症状：搜集轮 5 个计划新增候选中 3 个（Geoptie、Trakkr、AIclicks）已完成官网核验后才发现早已收录，Conductor 靠临场印象排除；大量核验工作浪费，新增数从 8 修正为 5。
- 根因：候选筛选阶段靠记忆判断「像不像新工具」，全量 `normalizeWebsite` 机械比对没有在「决定收录」节点执行；厂商榜单文章（D-07）带来的熟悉名字尤其容易被误判为新工具。
- 修复／预防：把机械查重作为收录决定的强制门槛——任何候选写「可收录」结论前，先用 node 脚本把候选域名/名称与 `data/tools.json` 全表归一比对（hostname 去 www + pathname，加产品名与 slug 双向 grep）；榜单文章提到的新名字在打开官网核验前先过查重。发现已收录时不新增，若官网资料已有变化（如 Geoptie 新出公开月付档）记为下轮数据更新建议，不在发现轮顺手改动既有条目。第五轮 6 个拟新增候选均在深入录入前完成全量查重，结果为 `hits: []`。第六轮 6 个拟新增候选与 2 个暂缓候选同样先过全量归一化与名称／slug 查重；录入后重跑 132 个官网仍无重复。第七轮写入后复查时，排除自身必须使用候选的稳定 slug；用名称自动生成的 slug 会把 `pixelmojo-radar` 误判为自身命中，修正排除条件后 7 个新增均为 `hits: []`。2026-11-28 轮 7 个拟新增/暂缓候选在深入录入前完成查重，写入后再次核对 147 条记录；6 个新增网站均只命中自身。80 工具轮对全部批次候选求并集后发现 GEO Visibility Lab 跨 ai-visibility/prompts 重复，从 prompts 移除并换用 DataForSEO；最终 81 个合格候选按每类 10 条选取 80 条，原有 147 条、候选 slug/名称/规范化网址与新增集合均无重复。2026-12-03 轮 15 个新增候选在收录前跑完与现有 237 条（含 `draft`/`hidden`）的全量归一化网址、HTTP 跳转及名称/slug 查重，全部 `slugHit: false | urlHit: false`。2026-12-04 轮对 40+ 个初筛候选及最终 15 个拟收录工具执行 HTTP 重定向探测及与 252 条存量数据的全量查重，全部 `slugHit: false | urlHit: false`。2026-12-06 轮对 30+ 个候选及最终 10 个新增工具执行 HTTP 重定向探测及与 268 条存量数据的全量查重，全部 `slugHit: false | urlHit: false`。2026-12-08 轮对 25+ 个候选及最终 10 个新增工具执行 HTTP 重定向探测及与 278 条存量数据的全量查重，排除 `TrySight`（`sight-ai`）、`Ansvisor` 与 `GEOly`，全部新增 `slugHit: false | urlHit: false`。2026-12-10 轮对 40+ 个候选及最终 15 个新增工具执行与 289 条存量数据的全量查重（并注意避免 `github.com` 宿主前缀误报全部开源工具），排除已关联 `geoready` 的 `Auriti-Labs/geo-optimizer-skill`、已关联 `sougeo` 的 `YOOTeam/SouGEO-CLI` 及独立插件 `crawlpod-ai-visibility`，全部新增 `slugHit: false | urlHit: false`。 2026-12-30 轮 12 个候选（Canonry 与已有 Canonry Agent Readiness 区分并存）写入前后均完成归一名与 slug 查重，新增条目 website 无重复。
- 记录：首次 2026-11-23 · 最近 2026-12-30 · 命中 17 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-16 新增双语批次补扫繁体与中英混排
- 症状：结构校验通过后，新工具中文正文仍出现「內容」等繁体／混排用字，英文与中文的事实范围需人工对齐。
- 根因：校验器只检查双语字段存在与证据结构，不判断文字脚本质量；批量录入时容易保留模型生成中的繁体字或整段英文短语。
- 修复／预防：只对本轮新增记录扫描中文字段的繁体专用字与中英文相邻片段，再人工复核命中；不要机械替换「据／查／款」等简繁通用字。修正文案不刷新事实核验日，随后重跑 validate、build、test。第六轮首次正则把「行／理／容」等简繁通用字纳入，产生大量误报；收窄为繁体专用字符后 6 条新增记录 `hits: []`。第七轮把「內容」「明確」「條款」等词直接塞进字符类，会拆成「容／明／款」并误报大量简体正文；应改用繁体专用词或显式简繁映射，最终 7 条新增 `hits: []`。第八轮 Sway、RecoRadar 两条新增记录使用繁体专用字符扫描，结果均为空。2026-11-28 轮 6 条新增记录繁体专用字扫描为空；人工复核仍发现 listings、grounding、claims 等中英混排，改为中文表达后重新运行验证、构建与测试。2026-12-03 轮 15 条新增记录繁体专用字扫描均为 `NONE`，仅保留专有产品名、套餐名、AI 平台名、技术协议与路径缩写。2026-12-04 轮 15 条新增记录繁体专用字扫描为 0 命中，并同步清除正文中的 Markdown 反引号（因模板按纯文本转义，存量 `data/tools.json` 保持 0 反引号）。2026-12-06 轮 10 条新增记录保持 0 繁体专用字与 0 反引号，并在写前人工复核修正一处中文 `audience` 中的英文单词混用。2026-12-08 轮 10 条新增记录保持 0 繁体专用字、0 反引号与 0 残留标记（脚本自检再次确认字符类中须排除 `追`/`推` 等简繁通用字）。2026-12-10 轮 15 条新增记录保持 0 繁体专用字、0 反引号与 0 残留标记，并全量打印中文 ASCII 词项人工复核无普通英文单词混排。 2026-12-30 轮再次确认不可把多字繁体词整段塞入正则字符类（如「回應」会拆出「回」误报简体词组）；改用逐字繁体专用字集后 12 个新条目与 2 条更新条目 0 命中，并修正 Canonry 中文中的普通英文词。
- 记录：首次 2026-11-25 · 最近 2026-12-30 · 命中 16 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-17 摘要需与完整描述和官方配额逐项对齐
- 症状：结构校验与双语检查通过后，独立复核仍发现摘要遗漏加税、一次性计费、站点／竞品／内容产出配额，或把不同数据保留规则合并成一句。
- 根因：摘要为压缩文案，批量录入时只保留价格与部分功能；校验器证明字段和来源齐全，但不判断摘要是否覆盖完整描述中的选型关键事实。
- 修复／预防：对新增或更新的 `pricingDetails`、`limitations` 逐条比较 description 与 summary，保留账期、税费、关键配额、加购和未知状态；审计建议也必须回到官方源核实，未公布次数写“未公布”，不补推测数字。修正后重跑 validate、build、test，并检查中英比较表。第六轮重点保留 Surva 月付／年账单／刷新频率／深度追踪上限，以及 Maya 基础引擎／加购、文章周期未明、17% 年付未给总额、14 天退款附条件等口径。第七轮重点保留 Pixis 计费周期未知、Moz 首年账单与 Starter AI 配额未知、VisibAI 年付无总额与评分冲突、Shruwd 免费回答测量和月度日志额度并存。第八轮保留 Sway 的每日/每月抽样、查询与品牌查询配额、API/站点交付门槛，以及 RecoRadar 的审计定义、DataForSEO 依赖、Top Pick 加购和临时促销属性。2026-11-28 轮重点保留 MentionedOn 年付总额与月配额、Agent Monitor 事件上限与停止接收、Mencoro 的 checks 权重和含税口径、Cite42 充值/调用单位、Attensira 的 credits 与响应数，以及 SoRank 标准价与促销卡片冲突。2026-12-03 轮逐项对齐 Cloro（按月与年付 20% 折扣及提示词上限）、AmICited（Starter 仅年付）、AEOsome（SKU 档位与 Shopify 专属修复）、AEO God Mode（免费 10 点与 Pro/Growth 年付及站点数）、Stride（Scale+ 爬虫日志与单模型入口）及 Localo（常规价、黑五 7 折与年付折算）。2026-12-04 轮逐项对齐 PinMeTo（分三档门店规模与按模块定制）、Presence Scout（分档解锁引擎与共享词库）、GeoVector（Gemini 仅免费档/全 6 引擎需 Growth $499）、GeoStars（积分月末清零与 Claude 5x/Grok 10x 扣点）、Listable Labs（3 基础模型+付费加购且不退款）、Alhena（随客服套件捆绑计费）、Visiby（Lite 不含简报与日更门槛）、SiteTest.ai（单次买断与免费报告默认公开）。2026-12-06 轮逐项对齐 Atyla（EUR 不含税、1 品牌/1 市场与每 3 天/每周引擎频率）、AI SEO Tracker（$49 一次性与周更 Basic/Pro 及不按比例退款）、妙蛙 GEO（¥99/¥699 无自动续费与 11 付 12 年付及首轮后月付不退）、GeoReady（仅 Perplexity/美区 AI Overviews 自动查询，其余手贴）与各开源工具的 BYOK/自托管前提及每日消费上限。2026-12-08 轮逐项对齐 Clixera Ai 与 GMBapi 的 `$` 币种未明口径、Citelity 与 Ghostart 不含税与额外加购单价、Orion 扫描次数不结转及 4/6 引擎口径差异、程达 GEO 签约制及月配额清零，以及 AICW AI Mentions/auto-geo/AEOrank 的 BYOK 与实验托管边界。2026-12-10 轮逐项对齐 GBPPromote 单店 $57 vs 2–7 店 $19 单价口径、SourceTrack 条款免费降级与定价页未列配额差异、GrowthPro AI 模块化加购与印度 18% GST、Canlah AI 托管合同与 3 个月自助门槛、ThriveStack citedby 按量计费与 MentionScout 独立高级引擎池。 2026-12-30 轮逐项对齐 CiteProof 题量与审计/竞品配额与退款、Minineo 卢比结算/加购与一次性免费额度、SignalTo 优惠价与原价/按站点/不含税/不退款、CrawlCheck 免费限额与退款分级、Novelty 7 天试用与档位配额、TellNear 上线前候补与分档频率、Voris 事件超额规则与折扣、OpenGEO 一次性 99 美元与 14 天退款、Canonry 自托管/BYOK 边界，以及 Orima 与 Agent Brennan 的更新摘要。
- 记录：首次 2026-11-25 · 最近 2026-12-30 · 命中 16 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-18 Pages 部署 500 先区分服务故障与代码失败
- 症状：Actions 的校验、构建、测试与静态上传均成功，但 Deploy to GitHub Pages 在创建 deployment 时返回 status 500。
- 根因：GitHub Pages 服务端故障；GitHub Status 可显示 Pages `degraded_performance`，不是静态站代码或数据错误。
- 修复／预防：先读失败 job 的 annotation 与 GitHub Status；服务恢复后重跑失败 deployment，不为 500 改代码、数据或绕过检查。同一阻碍连续两次失败即停止重试，报告并等待外部恢复。
- 记录：首次 2026-11-26 · 最近 2026-11-26 · 命中 2 次 · [轮次记录](../../../docs/research/2026-11-25-geo-sites.md)

### L-19 搜索 QA 使用实际索引字段中的原词
- 症状：用只在 `summary` 中出现的词组搜索新工具，结果为空，容易误判为搜索索引遗漏。
- 根因：`src/app.mjs` 的搜索 haystack 包含名称、description、tags、features 和详情 description，不包含 `summary`；摘要为展示压缩文案，不是搜索索引来源。
- 修复／预防：搜索 QA 先从上述实际索引字段选独特原词，再核对名称、标签、功能或详情 description 能否命中；`summary` 词组无结果不构成缺陷，不为测试修改产品或搜索代码。中文还需保持词语连续，避免自行删掉“的”等字。第七轮用 Shruwd 详情中的“100,000 crawler-log lines”和“每月 100,000 行爬虫日志”均唯一命中；Radar/Lumina 名称查询出现彼此，是正文互引形成的相关结果，不是重复记录。2026-11-28 轮 6 个新增名称在中英搜索均命中对应详情；Agent Monitor 返回较多相关结果，检查目标链接是否存在即可，不把相关结果数量误判为重复或索引遗漏。2026-12-03 轮在真实浏览器中对 15 个新增工具执行 10 组中英名称与索引字段原词查询（如 `Shopify, WooCommerce or Stripe orders`、`开源中英双语 GEO 工作台`、`四层网站依赖链审计` 等），全部命中对应详情页（`searchMisses: []`）。2026-12-04 轮使用索引字段原词对 15 个新增工具执行 16 组中英站内搜索 QA。2026-12-06 轮再次确认 `audience` 与 `summary` 均不进入 `src/app.mjs` 搜索 haystack；改用实际索引字段（名称、`description`、`tags`、`features`、`useCases.description`）中的原词后 10 个新增工具中英搜索全部命中。2026-12-08 轮使用名称与 `useCases.description` 原词执行 40 组中英站内搜索 QA，全部命中（`searchMisses: []`）。2026-12-10 轮使用名称与 `useCases.description` 原词执行 60 组中英站内搜索 QA，全部命中（`searchMisses: []`）。 2026-12-30 轮在本地预览用真实浏览器执行 27 组中英索引字段原词搜索，全部命中。
- 记录：首次 2026-11-26 · 最近 2026-12-30 · 命中 15 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-20 客户侧不训练限制不等于厂商承诺
- 症状：Moz General Conditions 禁止订阅者用服务数据训练 AI，容易被误写成“Moz 承诺不训练”；其隐私政策并未具体说明 AI Visibility 的处理商、提示词处理或自身不训练立场。
- 根因：合同约束对象是客户，不是服务商；上游 API 条款、Google 用户数据条款与厂商对所有数据的政策也不能互相替代。
- 修复／预防：法律核验先确认义务主体。只有厂商明确政策或可核验合同支持时，才写“厂商不使用客户数据训练”；否则写明未知，并区分客户限制、提供商条款与厂商承诺。
- 记录：首次 2026-11-27 · 最近 2026-11-27 · 命中 1 次 · [轮次记录](../../../docs/research/2026-11-26-geo-sites-02.md)

### L-21 邮件提交回复前先落盘数据与研究记录
- 症状：完成官网核验后直接回复申请人，可能遗漏 JSON 写入、研究记录或最终验证，导致回复中的“已收录”与实际目录状态不一致。
- 根因：邮件沟通与代码/数据修改属于不同工作流，浏览器标签页不会自动反映本地构建结果。
- 修复／预防：邮件提交按“读信→查重→官网核验→写入数据与研究记录→validate/build/test→本地预览→回复”的顺序执行；回复前确认实际 slug、分类、featuredOrder、验证结果与预览状态，不在写入和验证前承诺已上线。
- 记录：首次 2026-11-27 · 最近 2026-12-30 · 命中 10 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-22 搜索摘要中的旧价格不覆盖当前官网定价
- 症状：Sway 的搜索结果摘要仍显示 from $79，当前官方定价页的 Starter 为 $99 USD/月。
- 根因：搜索引擎摘要可能来自旧版本页面、缓存或结构化数据更新滞后。
- 修复／预防：价格以当前官方定价页可见正文为准，搜索摘要只用于发现和定位；冲突时在研究记录中写明旧值、当前值与采用依据，不把旧价写入工具数据。 2026-12-30 轮 OpenGEO 来信仍写 `$299/mo` 托管服务，官网与条款已改为一次性 `$99` 8 周冲刺包与免费 MIT/MCP 入口；按当前官网录入并在回复中说明差异。
- 记录：首次 2026-11-27 · 最近 2026-12-30 · 命中 2 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-23 折叠 FAQ 答案可能不在 innerText
- 症状：Agent Monitor 的 `innerText` 未包含 Free 方案细节，初看只有卡片，容易误判免费档缺少配额或与 14 天试用冲突。
- 根因：FAQ 使用 `<details>` 或折叠容器，隐藏答案通常不参与 `innerText`，但仍存在于 DOM `textContent`。
- 修复／预防：价格与条款冲突核验时，除可见卡片外读取 `document.body.textContent` 或 ego 的 `fullText`，定位隐藏 FAQ 的完整答案；以官方完整文本和条款优先级判断，不凭缺失输出推断产品没有该说明。2026-12-01 审核 PRENCH 时，`prench.app/faq` 的折叠答案仅出现在 `textContent` 与 FAQ JSON-LD 中，据此核实当前仅测 Google Gemini，避免了误采来信中的 ChatGPT／Perplexity 说法。2026-12-02 轮核验 Operato AI 首页与定价页折叠 FAQ 时，同样通过 `<details>` 与 FAQ JSON-LD 读取完整问答。2026-12-09 轮审核 CitePatch 首页、定价页与 Visibility Monitor 页时，结合 DOM `textContent` 与 FAQ JSON-LD 核实试用到期转只读及采集方式细节。
- 记录：首次 2026-11-28 · 最近 2026-12-22 · 命中 6 次 · [轮次记录](../../../docs/data-updates/2026-12-22-email-submissions.md)

### L-24 页面只显示 $ 时从官方 JSON-LD 核对币种
- 症状：MentionedOn 与 SoRank 页面金额只显示 `$`，无法仅凭视觉符号确定是 USD 还是其他美元区币种。
- 根因：站点用简短货币符号展示价格，HTML 可见文本没有写出 ISO 代码。
- 修复／预防：查找同页官方 JSON-LD 的 `priceCurrency` 和对应 `Offer`，确认与可见金额、套餐和计费周期一致；无结构化证据时保留官方符号并引用其地区币种规则，不自行猜 USD。
- 记录：首次 2026-11-28 · 最近 2026-11-28 · 命中 1 次 · [轮次记录](../../../docs/research/2026-11-28-geo-sites.md)

### L-25 长页面证据抽取按文件与短语限量
- 症状：一次抽取多个长法律页与方法页片段产生约 147 KB 输出，随后 Read 报 token 超限，反而无法复核。
- 根因：多个页面的 `body.textContent` 被同时拼接，单次输出超过工具上下文预算。
- 修复／预防：每个文件只抽需要的短语，设置前后文宽度并分批读取；优先保存本地源后按标题或关键词 Grep 定位。不要把多个长页面一次性返回。使用 `DOMParser` 解析同源 `fetch` 响应时，先移除 `<script>`、`<style>`、`<noscript>` 与 `<svg>` 节点再读取 `textContent`，并跳过巨型页头导航提取正文（避免如 SourceTrack 内联同意脚本或巨型菜单挤占正文配额）。
- 记录：首次 2026-11-28 · 最近 2026-12-10 · 命中 2 次 · [搜集记录](../../../docs/research/2026-12-10-geo-sites.md)

### L-26 滚动数字组件 Shadow DOM 价格改查静态 SSR 与打包常量
- 症状：Asky 定价页在真实浏览器中 `innerText` 仅显示 `€ /month`，`number-flow-react` 的 `shadowRoot.textContent` 也只返回 `0123456789` 滚轮字模；Recometric 点击年付按钮后未在预期卡片容器提取到年付金额。
- 根因：滚动动画数字组件把各位数位字模全部放在 Shadow DOM 内并用样式遮罩，纯文本提取看不到当前显示数字；部分 SPA 切换态的卡片选择范围需紧跟切换器 DOM。
- 修复／预防：先核查静态 SSR HTML 与同页官方 JSON-LD `Offer`（`price` 与 `priceCurrency`），再从对应 Next.js/Vite 定价脚本 chunk 或紧邻切换器的价格卡片文本中核对标准月价与年付总额。
- 记录：首次 2026-12-01 · 最近 2026-12-01 · 命中 1 次 · [轮次记录](../../../docs/research/2026-12-01-geo-sites.md)

### L-27 批量并行请求 GitHub API 触发未认证限流时改用 raw 端点
- 症状：同时对 8 个开源仓库并行请求 `api.github.com/repos/<owner>/<repo>/readme` 时，前 4 个正常返回，后 4 个被匿名限流导致提取到的 README 退化为 9 字节占位文本。
- 根因：未认证 GitHub REST API 存在并发与每小时调用次数上限，而 `raw.githubusercontent.com/<owner>/<repo>/<branch>/README.md` 与 `LICENSE` 不受该 REST API 配额消耗影响。
- 修复／预防：获取元信息后，读取 `README.md` 与 `LICENSE` 优先请求 `raw.githubusercontent.com`（按 `main`/`master` 回退），避免并行触顶导致误判开源仓库缺少文档或协议。
- 记录：首次 2026-12-03 · 最近 2026-12-03 · 命中 1 次 · [轮次记录](../../../docs/research/2026-12-03-geo-sites.md)

### L-28 修改已有工具域名或核心套餐时同步扫描交叉引用
- 症状：更新 `promvia-ai` 域名（`promvia.app` → `promvia.ai`）与下线 `Lite €19/月` 后，全库仍有 4 条其他工具（`operato-ai`、`miaowa-geo`、`citepatch`、`geo-tracker-ai`）的 `sources` 与 `selectionNotes` 引用旧域名和旧套餐。
- 根因：多工具间通过 `alternativeSlug` 互引并在各自记录中保存对方官方证据 URL 与比较摘要，单改目标条目不会自动同步他处引用。
- 修复／预防：每次修改已有工具的域名、价格、免费档位或下线套餐时，先用脚本全库检索旧域名与目标 slug，按证据仅更新对方记录中受影响的 URL、比较表述与对应 `selectionNotes.verifiedAt`（不刷新无关基础日期），最后确认旧域名全库计数归零。
- 记录：首次 2026-12-22 · 最近 2026-12-22 · 命中 1 次 · [轮次记录](../../../docs/data-updates/2026-12-22-email-submissions.md)

### L-29 Gmail SPA 切 hash 后须校验主题与发件人再读或回复
- 症状：在 `ego-browser` 中通过 `window.location.hash` 批量切换 Gmail 线程时，`location.hash` 已更新但 DOM 仍停留在上一线程；结果把 `FMfcgzQjhKTNDhTPDCgfRPmLThtwNhJK`（`info@atlaven.com` 的 Promvia 跟进）误读为上一封 Amarkos 的重复邮件并误发了错误回复。
- 根因：Gmail SPA 异步渲染新线程，仅检查 `location.hash` 或短暂延时不能保证 `h2.hP` 与 `.a3s` 已切换到目标邮件。
- 修复／预防：批读时多封邮件优先分独立标签页（`p1`/`p2`）加载以彻底隔离状态；同页切 `hash` 须等待主题变化并打印验证实际 `subj`、`from`、`date` 与 `body` 首句（遇重复内容尤其核查）；回复前必须断言当前 DOM 的 `h2.hP` 主题与 `.gD[email]` 发件人同时匹配预期目标，不匹配立即中止不点发送。 2026-12-30 轮在新建任务空间重新打开原线程并逐封核对主题与发件人后再回复。
- 记录：首次 2026-12-22 · 最近 2026-12-30 · 命中 5 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)


### L-30 定价页 404 或定价仅在首页锚点时回退首页区块与 JSON-LD
- 症状：Novelty SEO 的 `/pricing` 与 `/audit` 均返回 404，导航的 Pricing 实际指向首页 `#pricing`，但首页正文与 JSON-LD 均含完整套餐与价格。
- 根因：部分 SPA/营销站把定价放在首页锚点区块，独立路径未配置；若按常规路径抓取会误记缺口或把 404 页面列入 sources。
- 修复／预防：先核对首页链接的 href，直接读取首页 `#pricing` 区块可见文本，并用同页官方 JSON-LD `Offer` 核对币种与金额；sources 与 sourceUrls 只保留实际有效的官方 URL，不收录 404 路径。
- 记录：首次 2026-12-30 · 最近 2026-12-30 · 命中 1 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)

### L-31 上线前候补产品须核验开放状态并明确标注
- 症状：TellNear 提交邮件按常规产品描述，官网首页却显示 `Opening soon` 与 `Notify me` 候补邮箱，定价页注明 `From the day we open`。
- 根因：提交者陈述与官网实际开放状态可能不一致，仅读邮件或定价数字会误写成已售套餐。
- 修复／预防：收录前核对首页主 CTA、JSON-LD description 与定价页可用性表述；若确认尚在候补阶段，在 description、pricingDetails 与 limitations 均明确标注上线前状态与“开放日起生效”的试用/计费条件，并在回复邮件中向提交者确认当前仅能按候补状态收录，不承诺已上线。
- 记录：首次 2026-12-30 · 最近 2026-12-30 · 命中 1 次 · [轮次记录](../../../docs/data-updates/2026-12-30-email-submissions.md)
