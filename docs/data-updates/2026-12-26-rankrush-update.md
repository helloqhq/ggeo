# 2026-12-26 RankRush 邮件跟进数据更新

- 核验与更新日期：2026-12-26（用户本地时区）
- 项目：ggeo.ai
- 任务范围与授权：处理 Gmail 线程 `Tool submission: RankRush` 中发件人针对 2026-12-25 审核反馈的英文跟进邮件，独立核验官网三处修改后更新 `rankrush` 双语记录，完成校验、构建、测试与本地预览检查，并按来信语言（英文）在原线程回复处理结果。
- 边界：仅更新本地源码数据、构建产物、轮次记录与经验库；未提交／推送 Git，未部署线上站点，未修改 `data/pages.json` 固定法律文案或其测试指纹，未将提交者个人邮箱写入公开目录或轮次记录。

## 官网独立复核

经 `ego-browser` 串行访问 `https://rankrush.ai/`、`https://rankrush.ai/pricing/` 与 `https://rankrush.ai/terms-and-conditions/`：

1. **页脚主体**：首页、定价页与条款页页脚均已改为 `© 2026 Rankrush Limited`，不再出现 `RankRush Inc.`，与服务条款及隐私政策载明的英国公司 `Rankrush Limited`（Companies House no. 11997028）一致。
2. **条款第 3 节**：条款更新日期已推进至 `December 25, 2026`，第 3 节已补全 `Pro` 档位（`currently Starter, Pro, Growth, Agency, and Enterprise`）。
3. **定价页加购与结账说明**：定价页可见文本明确标注 `Add-ons: Perplexity, Claude €45/mo each`、`Add-ons are priced per engine, per website. Prices are in euros, and nothing is added at checkout.`，未单独列出 VAT 明细行。

## 数据修改清单

- 交叉引用检查：全库检索 `rankrush` 仅命中 `data/tools.json` 中的 `rankrush` 条目本身，无其他工具互引旧描述。
- `data/site.json`：`updatedAt` 推进至 `2026-12-26`（同步满足不早于更新后局部证据日期的要求）。
- `data/tools.json`（`rankrush`）：
  - 保留顶层 `verifiedAt`、`useCases[*].verifiedAt`、`pricingDetails[0].verifiedAt` 与 `selectionNotes[0].verifiedAt` 为 `2026-12-25`（未重验全部条目）。
  - `pricingDetails[1]`（`verifiedAt: "2026-12-26"`）：中英 `description` 与 `summary` 更新为 Perplexity/Claude 加购各 `€45/月`（按引擎、按网站计费），价格以欧元计价且结账不再额外加价（未单独列出增值税明细）。
  - `limitations[0]`（`verifiedAt: "2026-12-26"`）：中英 `description` 与 `summary` 同步更新为 `per engine, per website` / `按引擎、按网站` 与结账不再加价说明，移除“粒度/税费未明”。
  - `limitations[1]`（`verifiedAt: "2026-12-26"`）：移除已核验解决的页脚主体与条款漏列 `Pro` 档差异，同时清理正文中遗留的核验日期字样；保留 Buzz 社区发帖合规责任与未单独标注增值税明细说明。
  - 双语复核：无繁体专用字、无反引号、无引用编号或日期展示残留，中文仅保留专有产品/模块名与缩写。

## 验证、构建、测试与预览检查

- `npm run validate`：通过，`Data valid: { tools: 314, categories: 8, tags: 18 }`。
- `npm run build`：通过，`Built 698 HTML pages; 314 published tools; 8 categories; 18 tags. Output: dist/`。
- `npm test`：
  - 沙箱内运行：24/25 通过（仅 `tests/site.test.mjs` 的 `static server returns real 404s` 因沙箱禁止回环连接 `EPERM 127.0.0.1:4329` 失败）。
  - 允许回环网络单独重跑该测试：`1/1` 通过（合计 25/25 全部通过，含固定法律文案指纹检查）。
- 本地预览（`http://127.0.0.1:4334/`，检查完毕后已关闭进程）：
  - `/en/tools/rankrush/` 与 `/zh/tools/rankrush/`（桌面 `1280×800`、移动 `390×844`）：单一 H1、8 栏目顺序完整、单张三列对比表（`RankRush` vs `Peec AI`）、29 个来源锚点 0 失效、唯一 `Last checked:` / `最近核验:`、无整页横向溢出；均已呈现新短语且无旧差异文本残留。
  - 中英站内搜索：`per engine, per website` 命中 RankRush（共 3 个结果），`按引擎、按网站` 唯一命中 RankRush（共 1 个结果）。

## 失败与阻碍处理

- `gmail` 插件 OAuth 未连接：用户改指示使用 `ego-browser` 真实浏览器读取并操作 Gmail，顺利完成。
- 沙箱内 `ego-browser` 与 `git` 均受限于系统权限（`operation not permitted`）：`ego-browser` 通过请求用户授权在沙箱外执行；`npm test` 的单条本地回环测试同样单独放行验证。

## 邮件回复

- 按来信语言（英文）在原线程（`Tool submission: RankRush`）核对主题与收件人（`nick@rankrush.ai`）后回复：确认三处官网改动均已独立复核生效，说明中英 `rankrush` 条目已按 `per engine, per website` 与 `nothing is added at checkout` 更新（并标注无单独 VAT 明细行）、移除已解决的两项差异记录，已通过校验、构建、测试与本地预览检查，将在下次发布上线。

## 复盘与经验库

- 维护 `skills/ggeo-data-update/references/lessons.md`：更新本轮命中的 **L-09**（命中 20 次）、**L-11**（命中 5 次）、**L-16**（命中 15 次）、**L-17**（命中 15 次）、**L-19**（命中 14 次）、**L-21**（命中 9 次）与 **L-29**（命中 4 次）。
- 规则修订建议（需用户确认）：延续前轮建议，可考虑在 `skills/ggeo-data-update/SKILL.md` 中明确“定价页写明结账不额外加价但无单独 VAT 标签时，按原话记录且不自行推断含税或不含税”。
