# ROADMAP.md — NeriBeatmapConverter 路线图与批次台账

> **维护规则**：由 ② 里程总管（GPT）日常维护并在合并 PR 后顺手勾选；换版或改向直接升修订号（如 `v0.4-r1 → v0.4-r2`）并记录变更摘要，不维护重度 Milestone。

## 当前批次：`v0.4-r1`（方案 A 已拍板，共 4 张 Issue，严格串行；批次上限 3~5 张）
- 原则：白名单有交集（尤其触碰 `src/core/`）必须串行，标明前置依赖；本批不触碰 `src/core/` 公共契约。
- 排单门禁：全程 `WIP = 1`；前序单由人类回复「批准合并」并合并至 `main` 后，方可移除下一单 `blocked` 标签并开工。
- 建单节奏：首批先在 GitHub 正式创建 #1、#2（回填编号并提交本文件至 `main` 清场）；#3、#4 先占位定序，待 #2 合并前由 ③ 研究通道补齐精确白名单与仿写样板、经 ② 里程总管核验后正式建单。
- 批次顺序（下列 #1、#2 为实际 GitHub Issue 编号；第 3、4 项仍为批次占位序号）：
  1. [ ] [#1](https://github.com/KazamataNeri-Love/NeriBeatmapConverter/issues/1) · Ready `[feat]` 统一项目展示名与包名（展示名 `NeriBeatmapConverter`；npm 包名 `neri-beatmap-converter`，首单全链路演练；`start.cmd` / `tools/bundle.mjs` 无旧展示名，列入 Non-Goals）
  2. [ ] [#2](https://github.com/KazamataNeri-Love/NeriBeatmapConverter/issues/2) · blocked `[test][bms]` 补齐仓内极小纯文本 Golden 样本与无仓外 `OfficialBeatmaps` 自包含回归（ADR-003）；**前置依赖：#1 合并至 `main`**。优先补 BMS 纯文本样本与快照，保留有外部曲库时的 `OJN_ROOT` O2Jam 回归。
  3. [ ] *(待建单 · blocked)* `[feat][bms]` BMS `#LNTYPE 2` 完整语义补齐 + 纯文本 Golden 快照；**前置依赖：#2 合并至 `main`**（白名单限 `src/modes/bms/` + `test/golden/**` + `tools/test-suite.js`，禁动 `src/core/` 与 `o2jam`）。
  4. [ ] *(待建单 · blocked · 可选收官)* `[feat][bms]` BMS DP 14K 实战校验与 `#RANDOM` 多重嵌套补强 + 纯文本 Golden 快照；**前置依赖：#3 合并至 `main`**（与 #3 白名单交集，强制串行；若耦合过高由 ② 里程总管顺延至 `v0.4-r2` 或交 ③ 研究通道拆单）。

### Issue #1 契约摘要：统一正式展示名与包名

#### 目标
将用户可见的项目展示名统一为 `NeriBeatmapConverter`，并将 `package.json` 包名设为 `neri-beatmap-converter`。作为 v0.4-r1 首单，完成命名变更的全链路演练，确保浏览器页面、README、CLI 帮助与服务启动信息一致，现有测试和浏览器构建通过。

#### 前置依赖
- 无

#### Non-Goals（明确不做）
- 不改项目目录名、GitHub 仓库地址或仓外路径引用。
- 不重命名内部变量、测试夹具、诊断脚本中的目录匹配词或转换产物。
- 不改转换行为、CLI 参数、架构分层、依赖或版本号。
- `start.cmd` 与 `tools/bundle.mjs` 不含旧展示名，不修改；打包产物从 `index.html` 继承展示名。
- 不改 `src/core/`、`src/modes/`、测试套件或 Golden 样本。

#### 文件白名单（仅允许修改以下路径）
- `package.json`
- `README.md`
- `index.html`
- `tools/cli.js`
- `tools/serve.js`

#### 仿写样板（参考风格与接口约定）
- `README.md`：沿用现有中文说明结构与命令示例。
- `index.html`：沿用现有页面标题和主标题文案风格。
- `tools/cli.js`：沿用现有 CLI usage/help 排版。
- `tools/serve.js`：沿用现有启动状态日志风格。
- `package.json`：保持现有 JSON 字段与脚本结构，仅调整名称及描述中的旧项目名。

#### 验收与测试命令
- `npm test`
- `npm run bundle`
- 人工核对浏览器页签标题、页面主标题、README 标题、CLI 帮助标题、服务启动提示均使用 `NeriBeatmapConverter`。
- 确认 `package.json` 的 `name` 为 `neri-beatmap-converter`，且白名单文件中不再出现旧展示名 `SeriousBeatmapConverter`。

## 下一批次候选（Next / `v0.4-r2`）
- 公共装配层收拢（`src/core/assemble.js`）—— *动 `src/core/` 前须由 ① 流程总控（Gemini）拍板 ADR-006 契约，且须待 `v0.4-r1` 的 #2 自包含回归与单模式业务单跑通后启动*
- 如 #4（DP 14K / `#RANDOM`）在 `v0.4-r1` 拆分，则余项顺延至本批

## 远期构想池（Later / Ideas，仅记录不排期）
- BGA → 视频/故事板（`[Events]` Sprite/Video）
- 新格式扩展：PMS 9K / bmson / `iidx2bms`
- 浏览器侧开放 OGG 选项 / 谱面预览

---

## 换版记录（纠错与改向日志）
- `v0.4-r1`（方案 A 总控定序）：经人类拍板与 ① 总控裁定，第一版锁定 4 单严格串行（#1 展示名与包名演练 → #2 自包含 Golden 回归底座 → #3 BMS `#LNTYPE 2` → #4 BMS DP 14K / `#RANDOM` 可选收官），`src/core/assemble.js` 移至 `v0.4-r2`；首批先建 #1、#2 并提交本台账清场后再开工。
