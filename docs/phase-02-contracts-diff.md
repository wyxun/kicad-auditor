# 第二阶段实施计划 · 硬件契约与原理图语义差异

本阶段计划交付 `review`。工程师改图后运行 `kicad-auditor review <工程目录> [--base <快照/目录/zip/git-ref>]`，立即看到哪条设计要求失守、哪些电气事实发生变化，以及哪些固件配置值得复查。入口放在独立 TypeScript 包 `packages/auditor/`。输入沿用[第一阶段工程快照](phase-01-snapshot.md)，后续物理测量与固件联动见[路线图](roadmap.md)。

## 1. 命令与数据边界

- 工作图从工程目录生成。只读取 `schemaVersion: 1` 快照的 `source`、`coverage`、`components[]`、`nets[]`、`links[]`、`diagnostics[]`。KiCad XML 表达的引脚连网与器件装配状态分别保留，DNP 的 R509 仍有两个焊盘网络，默认装配时两端没有经 R509 导通。
- 读取传入工程目录的 `audit-contract.yaml`，其中的文档引用相对于契约文件所在目录。使用成熟的 `yaml` 库按 YAML 1.2 解析，再用 JSON Schema 验证 `schemaVersion`、判定类型、允许字段和类型。拒绝重复键、未知字段、重复规则 ID、悬空规则引用和倒置的数值范围。文件缺失时列明“未配置契约”，仍可做 Diff；已提供但无效时报告文件、字段和原因。
- 基线顺序为显式 `--base`、工程内 `.kicad-auditor/baseline.json`、无基线。两者均缺省时照常审当前契约，报告“无基线，未比较”。指定的基线不存在、版本不兼容或无法提取时保留当前契约结果，Diff 明确报错；显式参数出错不得改用默认基线。损坏的默认文件也须报错。
- 快照 JSON 直接读取。工程目录按第一阶段入口解析。KiCad 备份 ZIP 在系统临时目录解包，拒绝逃逸路径和多个无法唯一确定的工程根。Git 引用在给定工程所属仓库内解析到提交，按该工程相对仓库根的位置，在临时目录读取对应树。以 `git:<ref>` 可消除同名文件歧义。记录两端来源和实际提交/文件摘要，始终保留当前工作区与备份原样。

## 2. 首版 motor 契约草案

以下是首版契约文件的完整形状示例，适用三相过流方案 A 的默认装配。电阻以 Ω、电容以 pF 表示。表中的引脚号在 YAML 中保持字符串，以兼容带字母的焊盘号。

```yaml
schemaVersion: 1
rules:
  - id: boot0-pulldown
    type: pin_termination
    intent: "复位时由硬件保持 BOOT0 为低电平，允许保留 ISP 测试点。"
    basis: { document: "docs/hardware-pinout-and-params.md", reference: "ES0015 1.3.1" }
    pin: { ref: U1, number: "44" }
    toNet: AGND
    resistorOhm: { minExclusive: 0, max: 3300 }
    tolerance: worst_case
    assembly: fitted
    via: []
  - id: pb8-nc
    type: pin_unconnected
    pin: { ref: U1, number: "45" }
    explicitNoConnect: true
  - id: op4-output-cap
    type: net_max_discrete_cap
    net: VBIAS_1V65
    groundNets: [AGND, PGND]
    maxTotalPf: 0
  - id: ocp-option-a
    type: assembly_rule
    fitted: [R507]
    dnp: [R509]
  - id: op4-bias-pins
    type: pinout_map
    ref: U1
    expected: { "13": VBIAS_1V65, "15": VBIAS_1V65, "20": VBIAS_1V65, "25": VBIAS_1V65 }
impact_links:
  - id: fw-ocp-source-selection
    watch:
      component:
        sheetUuidPath: "/03872d19-55bd-57e3-a1bd-72deedbe71fa/"
        symbolUuid: "4d6a052b-4bc5-5c48-859a-a04a97bb2b4a"
      properties: [dnp, value, pinNets]
    target: { kind: firmware-setting, id: motor.ocp.cmp1_source }
```

`motor.ocp.cmp1_source` 是本例给“CMP1 过流输入来源”约定的逻辑目标。上述 UUID 对应 R509，触发时报告变化字段、旧值、新值及目标 ID。目标由项目维护者映射到实际仓库、文件或配置项；本例没有假定 motor 内存在 `board_pins.h`。每条 `impact_links` 是依赖元数据，仅在相关属性有已确认差异时提示复核，对契约通过数没有贡献。

| 首版判定 | 实现和判据 |
|---|---|
| `pin_termination` | `assembly: fitted` 只采纳已贴路径。`via: []` 要求终端电阻直接跨接引脚网和目标网，两端可互换。需跨越零欧、磁珠或 Net-Tie 时逐种显式允许，并逐段返回证据。`tolerance: worst_case` 要求整个标称公差区间位于允许范围，`nominal` 核对标称值。R2 标注 3.0 kΩ ±1%，上限 3030 Ω，允许 BOOT0 网再挂 TP1。六路 PWM 可分别以 U1 的 26～31 脚为锚点检查标称 10 kΩ 到 PGND，并用 `pinout_map` 固定六个名称与驱动器 HIN/LIN 的对应关系。 |
| `pin_unconnected` | U1.45 必须有 KiCad 的显式 NC 且没有其他电气端点。接受官方网表将其列为带 `no_connect` 标志的单节点网。 |
| `net_max_discrete_cap` | 对目标网直连到指定地网的已贴离散电容求和，每个器件只计一次。此板输出网要求没有外加对地电容，因此阈值取 0；C505、C506 在 `VBIAS_IN` 输入侧。数据表的 50 pF 总负载还包含引脚和走线寄生，应列为另需验证的物理条件。 |
| `assembly_rule` | 对当前默认装配逐只核对 `fitted` 与 `dnp` 清单。方案 A 要求 R507 已贴、R509 空贴。默认空贴的刹车组为 J102、Q101～Q103、R109～R113，R108 是始终已贴的下拉。`exactlyOneFitted` 每组要求恰有一颗已贴，可用于允许切换装配的项目。两种变体都允许时可声明 `exactlyOneFitted: [[R507, R509]]`；当前方案 A 采用示例中的固定清单。 |
| `pinout_map` | 逐项比较封装物理脚号与实际网名，期望表中每个键都须命中。局部网用完整页路径。当前示例只约束列出的四脚，只有明确提供全部 48 脚才能称为全脚覆盖。 |

规则可用 `intent` 记录设计理由，用 `basis` 引用项目文档或手册条款。本例约定契约位于与 `docs/`、`hardware/` 同级的 `motor/` 目录。每条规则输出稳定的 `id`、状态、预期、实际、页路径和可定位的器件/引脚证据；规则提供理由或出处时一并返回。判定分三态。

- **pass**：覆盖完整，找到唯一目标，且断言成立。例为 U1.44 的已贴 R2 最坏 3030 Ω，低于 3300 Ω。
- **fail**：已证实违约。例为 R509 在方案 A 被改为已贴，或完整工程中期望的六路 PWM 只找到五路。判定需保留实际命中数量，空选择集不会通过。
- **unknown**：缺页、重复位号无法消歧、需按公差核算而公差缺失，或相关快照信息不足。并联支路或带串联器件的终端若超出首版直接电阻模型，报告它们的端点和限制。报告分别统计三态，具备确定反例时仍可判失败。

## 3. 差异匹配与输出

1. **先对器件，再比属性。** 用 `components[].id`（页实例 UUID 路径与符号 UUID）配对。把两端快照内部的 `componentKey` 映射成已配对的跨版本器件后，才比较物理脚号。同一 ID 的位号变化是重标号。ID 缺失时，仅将相同页实例、位号、库器件与可确认端点上下文作为降级候选，明确标注依据。两边已知 UUID 冲突时保留“替换/增删”证据；多解单列“配对歧义”。快照内的临时 key 只在本快照内有效。
2. **用端点集合识网。** 端点为已配对器件与物理脚号。先消去成员集合完全相同且唯一的网络，再看正式网名及页作用域和剩余端点交集。匿名网的数字网络编码、`Net-(…)` 自动名称只供显示。名称来源不明确时保留原名与端点证据，仅凭 `Net-` 前缀无法认定网名一定由 KiCad 生成。相同集合且有证据表明显式标签改变，输出改名。新增测试点造成集合扩大时，凭原有唯一端点集合确认“此网增加端点”，保留新增 TP 的器件事件。
3. **单独报告拆分、合并与歧义。** 对剩余有交集的旧网/新网构成二部连通分组。一对多或多对一在有足够已匹配端点证明其分流、汇合时列出各支的端点。多对多、候选并列、身份缺失导致重叠不足时，列旧新候选与端点证据，结果标为待复核。不可直接以“最大重叠”强选赢家。共同端点只有一个且多个解释成立时同样保留歧义。
4. **归并变化。** 输出器件增删、重标号、改值、封装变化、DNP 变化、引脚改接和网络改名/拆并。纯移动、旋转、导线折点变化若导出网表不变，应产生零条电气变化。按规则 ID、页和实体稳定排序；重标号不触发 `pinNets`，新增测点也不应令同一网络上所有旧端点被报成改接。

## 4. 实施与只读验收

- [ ] 在 `packages/auditor/src/contracts.ts` 和 `packages/auditor/schema/contract-v1.schema.json` 实现解析、校验和五类判定。沿用第一阶段保留的器件原值、装配标志、引脚类型与工程快照读取；在判定时统一 Ω、pF 并解析标注的公差，保留原值作为证据。
- [ ] 在 `packages/auditor/src/diff.ts` 实现器件和网络配对，在 `packages/auditor/src/review.ts` 接入基线选择、契约结果与影响提示。依赖元数据消费同一份差异结果；不解析或写入固件。
- [ ] 在 `packages/auditor/tests/review.test.ts` 增加下表四组对照。先从 motor 导出一份完整基准快照，在临时工程副本制作变体，逐项保存并重新导出。快照副本仅用于另行构造身份缺失、输入损坏等边界夹具。记录每次修改的位号、旧值、新值和预期结果。在测试进程临时目录保存输出；运行前后核对原工程和备份的摘要相同。

| 对照用例 | 唯一改动及应观察的方向 |
|---|---|
| 1 · BOOT0 下拉变大 | 把 R2 从 `3.0k 1%` 改为 `10k 1%`。同一实例产生一次改值，`boot0-pulldown` 从 pass 变 fail，证据列出 U1.44、R2、AGND 和最坏 10.1 kΩ；反向应恢复通过。 |
| 2 · 误贴备用过流跳线 | 保持 R507 已贴，仅取消 R509 的 DNP。产生一次 DNP 变化，`ocp-option-a` 从 pass 变 fail，并提示 `motor.ocp.cmp1_source`。R509 两脚的铜网归属不变，不得多报网络合并。 |
| 3 · 纯图面移动 | 将 R2 与连接线一起移动，保持原有引脚连接和 UUID，在副本重新导出。电气差异为零，三个状态的数量与基准一致。 |
| 4 · 扩充匿名网与重标号 | 从基准分别制作两个独立副本。在 `R509.1–TP504.1` 的匿名网上加测试点，期望新增一个器件及一个端点。另将 TP504 重标为 TP904 并保留实例 UUID，期望只有重标号，原有端点归网无变化。 |

- [ ] 命令验收再运行四次：无基线时得到当前规则结果；有默认快照时出现 Diff；显式指定合法 ZIP 时选择 ZIP 并显示其源；保留默认快照同时指定损坏文件时，当前规则仍有结果，Diff 清楚报显式基线错误。另用故意缺失一页的快照检查受影响规则转为 unknown，用构造的二旧网对二新网交叉改接检查配对歧义。
- [ ] 交付时保留包含规则三态、带端点证据的电气差异和固件影响提示的结果样例。四组验收应能离线重跑，其中一组应从 KiCad 备份 ZIP 进入正常 CLI 入口。
