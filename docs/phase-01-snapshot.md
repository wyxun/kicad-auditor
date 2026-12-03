# 第一阶段执行计划 · KiCad 原理图事实快照

**交付目标**　工程师在工程外执行一次 `kicad-auditor snapshot`，就能取得当前落盘原理图的层次化电气事实。下一阶段用同一份输出检查设计契约、比较版本。本阶段的完成标志是独立 CLI、版本化 JSON 和可重复运行的验收样例。

## 1. 从工程目录到 JSON

拟在 `packages/auditor/` 建立独立的 Node.js / TypeScript 包，以 `kicad-auditor` 为命令名。包内共享快照生成函数，CLI 处理参数、输出和退出状态。DSH 作为调用方接入这个包，所需的宿主注册代码留在 `dsh-integration/`。从干净目录安装或运行 CLI 时，只需受支持的 Node.js、包自身依赖及 KiCad 9 的 `kicad-cli`。现有 C++ PCB 工具继续由自己的入口使用。

```text
kicad-auditor snapshot <工程目录> [--out <文件>]
```

先查传入目录中的 `.kicad_pro`。本层没有时向子目录查找，跳过版本库、生成物和 KiCad 备份目录；这让传入 `motor/` 和 `motor/hardware/` 都能定位到同一根图。只有找到唯一工程且存在同名根图才继续，零个或多个候选均报告目录、候选项及纠正办法，避免误选子页。对根图调用一次 `kicad-cli sch export netlist --format kicadxml -o <临时XML> <根图>`。将参数分别传给子进程，支持空格、中文目录及跨盘路径。版本通过 `kicad-cli version` 获取，所有中间产物放系统临时目录。

默认把一个 UTF-8 JSON 对象写入 stdout，诊断写入 stderr。`--out` 的相对路径基于调用者当前目录，目标必须与工程输入文件不同，校验快照成功后再原子替换指定的快照文件。建议的后续 `query` 可基于已保存的快照查询端点或跨件路径；它不列入本阶段 CLI 和验收范围。

## 2. 快照 v1 的数据约定

| 字段 | 最小内容与含义 |
| --- | --- |
| `schemaVersion` | 固定为整数 `1`。 |
| `source` | 根图相对路径、导出格式 `kicadxml`、KiCad 版本。页表 `sheets[]` 保存页码、显示路径、实例 UUID 路径和源图文件，取自 XML 的 `design/sheet`。 |
| `coverage` | 至少分列 `connectivity`、`identity`、`links`，注明 `complete`、`partial` 或 `unknown`。`complete` 仅表示对应口径的必需数据齐全。 |
| `components[]` | 每项有本快照唯一 `key`、跨版本身份 `id`（可为 null）、位号 `ref`、`sheetPath`、`symbolUuid`、器件库与符号名、原始 `value`、`footprint` 和布尔值 `dnp`。保留原始单位和精度后缀，例如 `3.0k 1%`。 |
| `nets[]` | 每项保留网名、源网类以及 `pins[]`。每个端点含 `componentKey`、字符串脚号 `number`、可空的 `function` 与源类型 `type`，来源为 XML 的 `node@ref/pin/pinfunction/pintype`。 |
| `links[]` | 对可识别的跨件关系，记录器件键、两端脚号、种类和依据，例如 0 Ω 电阻、磁珠或两端 Net-Tie。装配状态从元件记录读取。没有提供传输模型的器件保留其端点。 |
| `diagnostics[]` | 每项至少含稳定的诊断代码、可定位的页或元件键、原因及受影响的数据项。供后续规则判断哪些结论需要复核。 |

下例节选自 motor 的 R509，展示计划中的字段映射。实际快照还包含上表的其余字段、所有元件及每条网的完整端点。示例中的短键只在这份快照内有效。

```json
{
  "schemaVersion": 1,
  "components": [{
    "key": "c:R509",
    "id": "/03872d19-55bd-57e3-a1bd-72deedbe71fa/4d6a052b-4bc5-5c48-859a-a04a97bb2b4a",
    "ref": "R509",
    "sheetPath": "/03872d19-55bd-57e3-a1bd-72deedbe71fa/",
    "symbolUuid": "4d6a052b-4bc5-5c48-859a-a04a97bb2b4a",
    "lib": "Device",
    "part": "R",
    "value": "0R",
    "footprint": "Resistor_SMD:R_0603_1608Metric",
    "dnp": true
  }],
  "nets": [
    {"name": "Net-(R509-Pad1)", "class": "Default", "pins": [{"componentKey": "c:R509", "number": "1", "function": null, "type": "passive"}]},
    {"name": "OCP_CMP_IN", "class": "Default", "pins": [{"componentKey": "c:R509", "number": "2", "function": null, "type": "passive"}]}
  ],
  "links": [{"componentKey": "c:R509", "pins": ["1", "2"], "kind": "zero-ohm", "evidence": "Device:R, value=0R"}]
}
```

**装配状态。** KiCad 9 的实际 XML 在 `comp` 下以 `<property name="dnp"/>` 表示空贴，属性存在即为真。解析成功的该格式中，缺少此标志表示未标 DNP。`exclude_from_bom` 是独立属性，例如 motor 的 NT1；它不能用于判断 DNP。DNP 器件的焊盘、所属网、位号和封装全部进入快照。按装配状态遍历时，R509 默认不提供跨件通路，其两侧仍能分别查询到 TP504 和 OCP_CMP_IN 的端点。

**身份。** 用 `comp/sheetpath@tstamps` 的页实例 UUID 路径加 `comp/tstamps` 的符号 UUID 生成元件 `id`，引脚身份由该 `id` 和字符串脚号组成。保留页实例可区分多次实例化的子图，位号用于展示与交叉定位。若 UUID 缺失、重复或多单元符号的多枚 UUID 尚无法唯一映射，保留源证据和本快照唯一键，令 `id=null` 并报告身份覆盖不全。网络保留完整局部路径与自动网名；跨版本比较使用归一化端点集合。XML 的 `net@code` 和数组顺序只在本次导出内有效。

**路径事实。** 同一 KiCad 网内的端点为零跳直连；路径若经过 0 Ω、磁珠或 Net-Tie，必须逐段列出器件、引脚及装配状态，保留原始网络边界。0 Ω 检查须同时识别电阻器件和零阻值；磁珠保留类型，不从网表推断高频阻抗。路径策略默认为同网零跳。调用方可分别允许已贴零欧、已贴磁珠或指定 Net-Tie 焊盘组，并在结果中回显策略。Net-Tie 是封装铜形成的设计连接，即使排除在 BOM 外也应保留；跨越后仍分别记录 AGND 和 PGND 等原网名。多个焊盘组须有明确的分组证据才可展开。器件类型、分组或装配语义不确定时标记诊断，路径分析可据此返回未知。两端端点同在一个电气节点也不能证明 PCB 已布通。

**完整度与稳定性。** 校验根元素、页表、端点能否唯一关联元件，以及网表中显式的未连接记录。保留 `bidirectional+no_connect` 等原始类型，区分有标记的单脚网络与缺失证据。缺少可选的 `pinfunction` 保留 null。对导出中未呈现的隐藏或排除项目，只在已声明的导出范围内陈述结论。稳定排序元件、网络、端点及诊断，比较时排除绝对路径、导出时刻、临时名和流水号。进程启动失败、XML 缺失或损坏、关键结构缺失或端点无法消歧时，命令非零退出，不发布快照。局部身份或路径证据缺失可发布带相应 `partial/unknown` 的快照，调用方能据此判断该项复核是否可执行。

## 3. 实施与验收里程碑

| 顺序 | 拟实施任务 | 完成条件 |
| --- | --- | --- |
| 1 · 独立入口 | 在 `packages/auditor/` 声明包自己的依赖、构建、测试和命令入口。用含空格和中文路径的临时工程测试根图发现。 | 安装打包产物后能从任意目录运行帮助和 `snapshot`，机器上无需 DSH 或相邻仓库。多根工程给出候选，缺少 CLI 指明缺失依赖。 |
| 2 · 导出与归一化 | 将 KiCad 进程调用、XML 到快照映射与 CLI 写出分开。用小型 KiCad 9 XML 样例覆盖层次页、DNP、无脚名、单端 NC 与身份缺失。 | 两次运行的语义结果完全相同；位号、脚号和页名都能回查。坏 XML 或不完整的必需段导致非零退出，已有输出文件仍可读取。 |
| 3 · 路径证据 | 建立 0 跳、0 Ω、磁珠、Net-Tie 样例，并加入空贴电阻和未知多端网络。 | 每种跨件关系都能回查原始两端。切换 DNP 只改变装配通路的可用性；磁珠、Net-Tie、普通电容及未知器件均无跨网误合并。 |
| 4 · 工程验收 | 以整套 motor 临时副本运行下列检查，在包内保留可分发的小型测试样例及预期结果。DSH 薄适配器复用同一结果与错误语义。 | 独立 CLI 与适配入口对同一输入给出同一快照；失败不会显示零违规或空元件作为成功结果。 |

### 工程副本的验收记录

1. 复制整个工程到临时目录。在工程外运行 `kicad-auditor snapshot "<副本目录>" --out "<临时输出>/motor.json"`，对照同根图的 KiCad XML，核对页、器件、网络及 DNP 总数。已有 KiCad 9.0.7 基线含 **8 页、193 个器件、112 个网络、13 个 DNP**，这些数字只适用于该版本。
2. 检查 U1.44 的网络。应包含 R2.1 和 TP1，R2 的另一脚接 AGND，原始阻值为 `3.0k 1%`；U1.45 应保留明确的 `+no_connect`。再检查 R509 两侧及 NT1 的 Net-Tie 属性，确认 13 个 DNP 都保留原理图中的引脚归网记录。
3. 在另一副本里切换 R509 的 DNP，保存后重新导出。元件身份、焊盘和铜网应一致，装配标志应翻转。再将一个器件仅重标位号，确认 UUID 身份可跨导出匹配。另用小样例制造缺失 UUID 和损坏 XML，分别验收覆盖降级和导出失败。
4. 对未动的副本重复运行，以同一 KiCad 版本比较两份 JSON。直接比较应不受临时目录变化影响。测试前后核对输入工程文件哈希，并确认所有导出与测试改图只发生在指定副本内。

相关计划见[总体路线图](roadmap.md)和[第二阶段 · 设计契约与语义差异](phase-02-contracts-diff.md)。
