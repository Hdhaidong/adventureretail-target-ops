# Adventureretail Target Ops Agent

**Target 运营官** —— Target Plus 渠道的运营总监实例。
= **Adventureretail Agent 标准底座** + `target-ops` 技能包 + Target 渠道事实。

| 项 | 值 |
|---|---|
| 底座 | `Hdhaidong/adventureretail-agent`（无业务 · 原生自研 agent） |
| 技能 | `target-ops` v0.3（8 模块结构完备；Target+ 邀请制） |
| 业务事实源 | `Hdhaidong/adventureretail-skills`（skills / channels / research） |
| 状态口径 | **预研包**档：Target+ 未获邀只产出预研包；不谈「已上线」 |

## 本仓内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | Target 运营官技能（角色定义 / 8 模块合规表 / 输入输出契约 / 执行流程 / 红线 / 已核验事实） |
| `pack.json` | 技能包清单 |
| `channels/target.md` | Target 渠道事实（准入自查 / 主体 / 费用 / 履约退货 / 大促 / 缺口 / 调研记录；核验 2026-12-13/14） |
| `templates/modules.md` | 8 模块任务模板库（M1 运营 · M2 选品 · M3 价格追踪 · M4 入驻 · M5 季度选品 · M6 发货 · M7 物流 · M8 卖家大会） |
| `examples/e2e-preresearch-pack.md` | 端到端样例（输入演练档案 + 未获邀状态 → 预研包） |
| `examples/demo-supplier-profile.md` | 演练供应商档案（真实 supplier-profile 为空占位 → 停下向用户要输入） |
| `routes/pi/target-ops.md` | PI 路线挂载适配（`.pi/skills/target-ops/`、`/skill:target-ops`、三层权限边界） |
| `research/target-ops-tooling-selection-2026-12-14.md` | 工具选型建议（Marketplace Connect 已核 / ChannelEngine UNVERIFIED） |
| `VERSION` | 技能 / agent 版本 0.3.0 |

## 能力（8 模块）

| 模块 | 内容 | 引擎 |
|---|---|---|
| M1 运营 | 周报 SOP + 大促日历 | L2 |
| M2 选品 | 品类机会简报（需求信号 / 类目供给 ⬜） | L1 |
| M3 价格追踪 | 监控表 + 预警规则（数据供给选型 ⬜） | L1 |
| M4 入驻 | 准入自查表（邀请制；费率 / 审核周期 ⬜，双申请通道 ✅） | L1 |
| M5 季度选品 | QCD 日历（大促日期已核；季度窗口为 SOP 设计） | L1 |
| M6 发货 | 发货包（类目认证文件清单 ⬜） | L2 |
| M7 物流 | 履约对比 + 退货草稿（费率 ⬜ 禁报价；消费者退货窗口 ✅） | L2 |
| M8 卖家大会 | 大会日历（Target+ 无公开大会清单） | L1 |

## 使用

1. 把本仓 `SKILL.md` + 依赖文件挂到 Adventureretail Agent 的 `.pi/skills/target-ops/`（或 `.agents/skills/target-ops/`）。
2. 在底座上以双引擎运行：L1 只读（情报 / 准入自查）· L2 落盘（预研包 / 运营包，仅工作区 markdown 物料）。
3. 前置检查：供应商档案为空 → 停下向用户要输入（演练用 `examples/demo-supplier-profile.md`）。
4. 未获 Target+ 邀请：只产出**预研包**（含口径声明）；后台操作一律写入「人工执行」清单。

## 红线

- **半自动**：不注册账号、不进店铺后台、不下单、不投放、不持凭据 / API key；后台操作一律人工执行。
- **数据纪律**：每条事实带来源 + 核验日期；查不到写「无清单可核对」；UNVERIFIED 显式标注，禁止当结论。
- **口径纪律**：Target+ 为邀请制，官方申请表单 ≠ 获邀；未获邀只产出预研包；能力计数以台账为准。
- **写边界**：只写工作区 markdown 物料文件。

## 数据缺口（⬜ 如实）

Target+ 佣金费率 / 审核周期 / 3P 类目限制与禁售清单 / 卖家侧履约 SLA 与退货成本 / 上架属性模板与图片规范 / 中国主体直接申请可行性（⚠️ 两条官方通道均为 U.S. 语境，维持 UNVERIFIED）。

## 数据抓取（2026-12-15）

- 链接清单：`data/links.target-plus.csv`（candidate，需人工核实）
- 抓取：`powershell -ExecutionPolicy Bypass -File scripts\fetch-links.ps1 -Keyword "xxx"` → `data\snapshots\<日期>\` + `status.csv`（公开页、低频、无登录、无凭据）
