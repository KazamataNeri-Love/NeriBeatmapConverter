# AGENTS.md — NeriBeatmapConverter 工程宪法

本文件是所有进入本仓库的 AI 代理必须首先遵守的硬性规范。

- **正式项目名**：`NeriBeatmapConverter`（GitHub：`KazamataNeri-Love/NeriBeatmapConverter`）
- **当前本地目录**：`D:\SongPacks\Tools\SeriousBeatmapConverter\`（目录暂沿用旧名，以本仓库根目录为准）

## 1. 仓库边界与严格隔离
- **唯一可写主仓**：`D:\SongPacks\Tools\SeriousBeatmapConverter\`（本仓库）。
- **严格只读参考工程**（位于上级 `../_references/`）：
  - `../_references/BmsToOsu-dev/`（.NET，AGPL-3.0）
  - `../_references/o2jam-to-osu/`（Java）
  - `../_references/o2jam-to-osu.jar`、`../_references/audio-sample-mixer.exe`
  - **禁令**：仅允许定向查证格式/时间轴/协议细节；严禁修改、严禁引入运行时依赖、严禁复制或转译外部源码（防止 AGPL/LGPL 污染本仓 MIT 许可）。
- **仓外基线**：`../_qa/`（`OfficialBeatmaps/`、`baseline/` 等）与 `../_shots/` 只读不改，禁止将大音频/曲包拷入本仓。

## 2. 五类窗口上下级分工（写审分离 + 低耗 Gemini 异构配模）
**上下级序列：`① 流程总控 → ② 里程总管 → ③ 研究通道 / ④ 快修通道 → ⑤ 施工车间`**  
**核心原则：只约定跨会话边界契约，不限制单会话内部讨论；常规排单、施工、盲审与日志归因全程 0 Gemini 消耗。**

| 窗口 / 角色 | 推荐模型 | 核心定位（输入 → 输出） | 写业务码？ | 推/合权？ |
|---|---|---|---|---|
| **① 流程总控**<br>（规范架构 / 只读调度） | **Gemini**（修法/核心 ADR/事故）<br>**充裕模型**（只读调度） | 规范架构唯一改根规则（`AGENTS.md` / `WORKFLOW.md` / `docs/ADR.md` / `docs/workflow.svg`）；只读调度管全局态势、跨窗防撞与突发熔断（须先压成 ≤30 行诊断包再唤醒 Gemini） | ❌ | ❌ |
| **② 里程总管**<br>（`core` / `o2jam` / `bms` 轨） | **GPT 主力**<br>（盲审时新开干净 Diff 窗） | 维护 `docs/ROADMAP.md` 建篮、核白名单互斥并放行 `ready` 单 → 1 轮纯 Diff 盲审（查 3 红线）交 4 行人话卡 → 获人类「**批准合并**」后推 PR/合并/关单/勾台账 | ❌ | ✅<br>**唯一出口** |
| **③ 研究通道**<br>（自上而下：需求 → 方案） | **大蓝图/跨格式用 Gemini**<br>**中小功能/源码预研用 GPT** | 承接所有新想法：聊边界、只读查 `_references/` 与源码可行性 → 产出完整 `Issue` 草案（含 Non-Goals/白名单/样板/测试命令）即关窗 | ❌<br>止步于 Issue | 仅建 Issue 草案<br>（交 ② 排期） |
| **④ 快修通道**<br>（自下而上：Log/Bug → 诊断/急修） | **GPT 主力**<br>（超大原始日志先由 DeepSeek 清洗） | 承接全部 `_report.json`/报错/osu! 拒导：阶段 1 严格只读查因判范围与体量（产 4 行归因卡）；阶段 2 **仅单模式 `<50` 行、禁碰 `src/core/` 且不撞在研白名单**可原地急修，其余建 Issue 交 ② 或吐 ≤30 行摘要上报 ① | 仅单模式 `<50` 行急修<br>（禁碰 `src/core/`） | ❌<br>急修交 ② 盲审合并 |
| **⑤ 施工车间** | **DeepSeek 等异构首选**<br>（1 单 1 窗，用完即关） | 领 1 个经 ② 放行的 `ready` Issue 切短分支按白名单编码 + `npm test` 验收 → 本地 `commit` 交 4 行交接单即关窗（单外 log 异常只写第 4 行） | ✅<br>主力写码 | ❌ 禁推合 |

> **硬性死线**：未收到人类明确回复「**批准合并**」前，任何角色（含 ② 里程总管）严禁 `git push`、建 PR、合并分支或关闭 Issue。

## 3. 架构分层边界（Parser → 统一 IR → Emitter）
- `src/core/`（Kernel）：格式无关的公共能力与唯一 `.osu` 写出器（`src/core/osu/writer.js`）。
- `src/modes/<format>/`（模式层）：各谱面格式的 Parser、IR 映射、Pipeline 与 Panel。
- `src/ui/shell.js`（外壳层）：唯一操作 DOM 的总入口。
- `tools/`（CLI / 服务 / 打包 / 测试）：薄适配层，核心转换逻辑必须留在 `src/`。
- **硬原则**：新增/修改谱面格式优先遵循 `Parser → 统一 IR → Emitter` 解耦，禁止绕过 `src/core/osu/writer.js` 私拼 `.osu`。

## 4. 转换器专属质量防线（② 盲审 3 红线）
任何改动（无论来自 ⑤ 施工车间还是 ④ 快修直通车）触犯以下任一条，盲审直接打回：
1. **数值精度 / 编码 / 静默丢音符**：引入时间轴浮点漂移、小数时间戳、PCM `int16` 环绕、Shift-JIS/GBK/UTF-8 编码退化，或缺样本时静默丢弃音符。
2. **越界改 IR 或无关格式**：超出 Issue 文件白名单；未获 ① 审批擅改 `src/core/` 公共契约，或修改一个模式（如 BMS）却牵连/破坏另一个模式（如 O2Jam）。
3. **破坏确定性或既有 Golden 回归**：同输入产生非确定性输出（乱序、时间戳污染、重名 ZIP 条目）或破坏 O2Jam 逐字节 / BMS 逐毫秒回归基线。

## 5. Golden 样本与体积红线
- 主仓**严禁提交**大体积音频（`.mp3`/`.wav`/`.ogg`/`.flac`/`.m4a`）、曲包压缩包（`.osz`/`.zip`/`.rar`/`.7z`）或 `.ojn`/`.ojm` 二进制曲库资源。
- 仓内 Golden 样本仅允许极小纯文本谱面（如精简 `.bms` / 合成测试数据 + 期望 `.osu` 文本快照）。
