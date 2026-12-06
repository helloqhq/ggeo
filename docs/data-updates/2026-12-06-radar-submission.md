# 2026-12-06 收录审核：1000&1 Radar（暂不收录）

- 核验日期：2026-12-06（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理用户转交的 Gmail 收录申请（主题 `GEO Audit tool suggestion: 1000&1 Radar`，来信语言：英文），按项目约定完成全量查重、官网公开核验与相关性筛选，保持未改动目录数据，并按来信语言回复处理结果。
- 边界：未修改 `data/tools.json`、`data/site.json`、`data/pages.json`（固定法律文案及测试指纹）或其他运营配置；未注册账号、未购买套餐、未提交第三方表单，未在记录中保存提交者个人邮箱。

## 查重与官网核验

- **机械查重**：检索 `data/tools.json` 全量 267 条记录（`published`、`draft`、`hidden`），`normalizeWebsite("https://weimpa.com/products/radar/")`、`normalizeWebsite("https://weimpa.com/")` 及名称/slug 均无 `weimpa` 或 `1000&1 Radar` 命中。
- **官网核验**（2026-12-06，通过 `ego-browser` 访问公开页面与前端接口）：
  - **产品定位与实现**：`https://weimpa.com/products/radar/`、`https://weimpa.com/radar.html`、`https://weimpa.com/products/radar/terms/` 与 `https://weimpa.com/radar_widget.html` 显示，`1000&1 Radar`（Weimpa Inc.）是一款网站 URL 路径结构可视化与浅层发现工具。工具从公开 `/sitemap.xml`（不足时回退浅层抓取）采集页面 URL，按路径前缀分为 `home`、`hub` 与 `leaf`，并以 0–100 启发式分值衡量路径树规模与比例。
  - **诊断检查范围**：核对前端调用的 `/api/v3_radar_issues.php`（共 12 个检查项）与 `/api/v3_radar_tips.php`，诊断内容仅限 `/robots.txt`（通用 `User-agent:*` 全局禁止与 200/304 可达性）、`/sitemap.xml`（XML 解析与可达性）及首页 HTTP 200/304 连通性；付费版 Early Access（`$9.99/月` 或 `$99/年`）补充对 URL 结构图的 AI 解读、双站同屏对比与授权 JSON 快照导入。
  - **GEO 相关性核查**：官网未提供针对 AI 搜索曝光的直接可核验功能（例如 AI 爬虫 UA 分项检测、`llms.txt` / `llms-full.txt` 校验、Schema.org/JSON-LD 检查、SSR 与 CSR 爬虫可见性差异或 AI 回答提及/引用监测）。页面提及的 `citation panel` 链接至人工测量表格方法博文（`https://weimpa.com/blog/search-visibility/measure-ai-citations/`），并非 Radar 产品内置功能；来信亦明确说明该工具不测量 AI 提及、排名或索引状态，仅作 URL 路径辅助对照。

## 审核结论

- **结论：暂不收录（排除）**。
- **依据**：依据 `skills/ggeo-data-update/SKILL.md`、`skills/ggeo-site-collect/SKILL.md` 与 `skills/ggeo-site-collect/references/research-method.md`，目录仅收录与 GEO / AI 搜索曝光直接相关的工具；通用网站架构或传统 SEO 工具须具备明确可核验的 GEO 能力，不能仅以辅助用途或页面字面出现的 `GEO` / `AI` 词组作为收录依据。因此本轮不写入 `data/tools.json`，亦不推进 `data/site.json` 的 `updatedAt`。

## 仓库验证与邮件回复

- `npm run validate`：通过，`Data valid: { tools: 267, categories: 8, tags: 18 }`。
- `npm test`：首次沙盒内 24/25 通过（`tests/site.test.mjs:340` 因回环端口监听受限报 `EPERM 127.0.0.1:4329`）；允许回环监听重跑后 25/25 全部通过（含固定法律文案 SHA-256 指纹测试）。
- `git diff` 复核：`data/tools.json`、`data/site.json` 与 `data/pages.json` 均无改动。
- 邮件回复：在 Gmail 原线程按英文回复审核结果，说明因缺乏直接 GEO 专项审计能力暂不收录，以及后续上线相关能力后的复审方式。
