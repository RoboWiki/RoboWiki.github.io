# RoboWiki 文案替换与详情噪音审计（基于实测扫描）

- 扫描日期：2026-12-18
- 扫描对象：`D:\ROBOSelect\RoboWiki.github.io` @ `main` `d979da6`（只读；未修改任何文件）
- 数据样本：`apps/web/src/data/catalog.json`（2026-12-08 生成，`data-v2026.12.8`，427 条 = 352 部件 + 75 设备）
- 说明：行号均为当前基线文件行号；「After」是建议改写方向，进入 P1 后仍按「先提交清单 → 人工确认」流程逐文件落笔。改写统一遵守：**事实 + 范围 + 条件**，不引入新套话。

### 规则代码（对应规范 §4.1 八条禁令）

| 代码 | 含义 |
|---|---|
| R1 | 「先 A，再 B / 不按 X，按 Y」对仗推进句式 |
| R2 | 「不是 A，而是 B / 是 A，不是 B」对立句式 |
| R3 | 口径 / 免责复读（只允许出现在 `/method.html`、`/semantics.html`、`/notice.html`） |
| R4 | 说教口吻（「读错后面全错」「比十页通用建议有用」等） |
| R5 | 营销化 / 入口化标题（值得先看、从哪进去、怎么用本站、选型主战场…） |
| R6 | 空泛形容词（丰富完善、轻松上手、一站式、全方位、释放潜力、赋能…） |
| R7 | 强制双语 kicker（`方案库 / Builds`、`材质库 / Materials`、`工具链 / Toolchain`、`Compare`、`Open Source Index`） |
| R8 | 标题缺少事实/范围/条件（口号式 h1、无信息量副标题） |

---

## 1. 14 个核心页面 Before → After

### 1.1 `/` 首页 — `apps/web/src/pages/index.astro`

| 行号 | 位置 | Before（原文） | 规则 | After（建议） |
|---|---|---|---|---|
| L36-41 | `steps` 数组 | 「查参数 / 看方案 / 试配 / 买与记录」四步用法 | R1/R3 | **P2 随「怎么用本站」整块删除**；P1 不必单独改写 |
| L43-60 | `faqs`（4 条） | Q1 答：「…读不到的值写 null，不猜、不用同类填补。」L46；Q4 答：「…本站自身不做售卖、不收佣金、不卖数据。」L58 | R3 | **P2 替换为 3 条 FAQ（页脚/社区区）**；P1 若先动则只保留事实句：「每条参数按厂商手册或官方数据表核对，并保留来源与核对日期。厂商未公布的值显示为 null。」／「代码与整理成果按 AGPL-3.0 发布；厂商手册与商品图版权归原方。」 |
| L67 | hero 网格 inline 样式 | `mask-image:radial-gradient(... #000 ...)` + 44px 网格 | P0 | P0 随网格背景一起去掉（`404.astro:80` 同） |
| L73-82 | 状态胶囊 | `{dataVersion} · {partCount} 个部件 · {equipmentCount} 台设备 · {robotsData.count} 套方案` | — | 保留事实；按 §3.1 合并进 hero 的单行 mono 统计，并补「234 采购渠道」 |
| L84-86 | `h1` | 机器人工程知识库（内测） | R8 | `RoboWiki 机器人工程知识库` |
| L88-90 | hero 副标题 `<p>` | 教程库看教程，选型台试配 BOM，部件库查参数、评分与实测；方案库看开源生态与 BOM，采购库找加工和商家，设备库找工具仪器；评分与实测统一走数据仓 GitHub Issue。 | R5/R8（导航式罗列，无信息增量） | 收录机器人部件参数、开源整机方案、加工采购渠道与常用工具仪器，所有参数附厂商来源，支持按规格筛选、对比与 BOM 试配。 |
| L92-112 | hero 按钮组 | 进入部件库 / 选型台（试验版）/ 从教程库入门 | — | 保留「进入部件库」「选型台（试验版）」；搜索框按 §3.1 给示例词 `DM4310 / TPS5430 / XT60` |
| L114-136 | hero 搜索表单 | 仅有 placeholder，无示例词 | — | 增加示例词一行（小号 ink-3，可点击填入） |
| L139-180 | 「能力分层 / 4 层 + 1 大脑」卡（L143 `4 层 + 1 大脑`，L152 `{layer.index}`） | 4 层 + 1 大脑卡（含 01/02/03/04、★、多色 layer 竖条 `layerBar` L16-21） | R5/R6 + 装饰序号 | **P2 删除整卡**；分层用法保留在 `/method.html#layers` |
| L184-196 | 7 项统计条 + L194 脚注 | 脚注：「所有条目均已按厂商资料订正；参数缺失一律写 null，不猜、不用同类填补。」 | R3 | 保留统计数字；脚注改为 `口径见 数据方法与来源 →`（链接 `/method.html`）或随 P2 重排并入 hero 统计行 |
| L198-228 | 「从哪进去」7 卡（L201 h2；L206-214 desc 如「参数带来源，缺失写 null」「按加工品类找店，先看有没有坑」） | 入口卡片墙 | R5/R3 | **P2 删除**（入口并入第 2 块「核心品类矩阵」） |
| L230-264 | 「怎么用本站」+「按品类浏览」（L232 h2、L238 `0{i+1}` 编号、L249 h2） | 4 步卡片 + 品类列表 | R5/R1/装饰序号 | **P2 删除**「怎么用本站」；品类列表并入第 2 块矩阵（4 个向上入口 + 品类网格） |
| L266-325 | 「值得先看」精选部件（L269 h2） | 8 张精选卡，每卡 `partFacts` 全量 | R5 | **P2 改为「常用部件速览」**（白底；每卡 3–4 个核心参数 + 价格） |
| L327-340 | 社区三卡（L330「…而不是只看均分。」） | 三卡介绍实测 / 贡献者 / 参与 | R2/R5 | **P2 删除或并入第 4 块**；如保留文案改为：「每个部件页下有实测与评价记录，按具体使用条件查看。」 |
| L342-355 | 「常见问题」4 条 | 含 R3 复读（见上） | R3 | **P2 改为第 4 块 3 条 FAQ**（数据多久更新 / 可以商用吗 / 怎么纠错），口径细节链接到 `/method.html`、`/notice.html` |
| L357-381 | 底部 CTA 卡（L360「你知道某个参数的真实值，或者踩过坑？」） | 投稿引导大卡 | R5 | **P2 并入第 4 块**（灰底两栏：3 FAQ + 2 个 Issue 按钮「提交数据纠正」「提报实测」） |

> 首页 P1 只改 h1、hero 副标题、脚注；其余结构性删除/替换放 P2，避免同文件两次大改冲突。

### 1.2 `/catalog.html` 部件库 — `apps/web/src/pages/catalog.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L64 | `h1` | 按任务找件，不按广告找件。 | R1/R2/R8 | `部件库` |
| L66 | 副标题 `<p>` | 所有条目均已按厂商资料订正；价格缺就写询价，参数缺就写 null。 | R3 | 收录 {partCount} 个机器人常用部件，支持按品类、品牌与参数区间筛选，以及最多 4 项并排对比。 |
| L69-71 | 辅助链接 | 并排对比 2–4 个部件 → / 只看带开源仓库的 / 焊台、电源与仪器去设备库 | — | 保留；P2 与工具栏整合为一行 |
| L74+ | 统计 `<dl>` | 部件/品类/品牌等计数 | — | 保留（P2 可压成一行 mono 统计） |

### 1.3 `/selector.html` 选型台 — `apps/web/src/pages/selector.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L31 | `h1` | 先定构型，再定功能，最后才是零件。 | R1/R8 | `选型台` + 保留 L32 `试验版` 徽标 |
| L34-39 | 副标题 `<p>` | {models.length} 个经 URDF 校验的参考机型 → 每个角色先给虚拟件需求，参考选项附评价、自己挑 → 电池/总线/分线板随执行器联动，可导入导出、可分享、可下 MJCF。结构件、紧固件和 3D 打印件不在范围内。选型台目前是试验版：推导用于起步，最终 BOM 以部件库参数为准。 | R1/R8 | 基于 {models.length} 个经 URDF 校验的参考机型，按构型与功能推导 BOM；电池、总线与分线板随执行器联动，支持 BOM 导入导出、分享链接与 MJCF 下载。结构件、紧固件与 3D 打印件不在范围内；推导结果用于起步，最终 BOM 以部件库参数为准。 |
| L40-46 | 计数/链接行 | 四足/四轮足/人形/机械臂计数 + 去部件库核对参数 | — | 保留 |

### 1.4 `/builds.html` 方案库 — `apps/web/src/pages/builds.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L92 | 头部装饰 | `blur-3xl` 光斑 | P0/规范 | P2 删除 |
| L94 | kicker | 方案库 / Builds | R7 | `方案库` |
| L95-97 | `h1` | 先看能不能复现，再看开源生态。 | R1/R8 | `开源与半开源机器人方案`（或 `方案库`，与 kicker 不重复） |
| L98-102 | 副标题 `<p>` | 方案分两类：全开源公开 BOM、机械设计与硬件资料，能照着做一台；半开源开放 SDK、URDF、训练或部署，但机械结构与硬件不公开。卡片按仓库里真实存在的资料标 BOM / 机械 / 硬件，不用“全开源”三个字代替证据。 | R4/R2 | 收录 {robots.length} 套开源与半开源机器人方案（{FULL_COUNT} 套全开源、{BOM_COUNT} 套含 BOM、{CAD_COUNT} 套含机械 CAD）。全开源：公开 BOM、机械设计与硬件资料；半开源：开放 SDK、URDF、训练或部署资料，机械结构与硬件不公开。卡片按仓库中实际存在的资料标注 BOM / 机械 / 硬件。 |
| L111 | 脚注 | …生态是参考库索引，不等于官方支持。 | — | 可保留（范围限定）；精简为「…台有厂商公开标价。生态索引不等于官方支持。」 |
| L156 | 排序选项 | 开源生态丰富度 | R6 | `开源生态`（或 `仓库资料完整度`） |

### 1.5 `/equipment.html` 设备库 — `apps/web/src/pages/equipment.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L35 | `h1` | 做机器人的工具，单独一库。 | R8/R5 | `设备库` |
| L37-39 | 副标题 `<p>` | 进机器人身体的是部件库；用来把机器人做出来的，在这里。参数按厂商官方页面逐项核对，缺的写 null，不拿电商页凑数。按 加工设备 / 焊接与返修 / 电源 / 测量仪器 / 调试与工具 五族十六类筛，也能直接按厂商找。 | R3/R4 | 收录 {equipmentCount} 台常用制作与调试设备，按 加工设备 / 焊接与返修 / 电源 / 测量仪器 / 调试与工具 五族十六类筛选，也可按厂商查找。参数按厂商官方页面核对，厂商未公布的值显示为 null。 |
| L42-43 | 链接 | 去找机器人零件 → / 加工与采购去采购库 | — | 保留（P2 可压缩） |

### 1.6 `/materials.html` 材质与工艺库 — `apps/web/src/pages/materials.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L76 | kicker | 材质库 / Materials | R7 | `材质与工艺库` |
| L78 | `h1` | 先看物理属性，再看工艺能不能做。 | R1/R8 | `材质与工艺库`（或 `结构与工艺材料`） |
| L81 | 副标题 `<p>` | 收录 {materials.length} 种材料与 {processes.length} 种加工工艺，共 {total} 条。参数取公开资料与供应商典型值；没有公开值的字段显示 —，不用推算值填空。 | R4 | 收录 {materials.length} 种结构材料与 {processes.length} 种加工工艺，共 {total} 条。参数取自公开资料与供应商典型值；没有公开值的字段显示 —。 |

### 1.7 `/suppliers.html` 采购库 — `apps/web/src/pages/suppliers.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L111 | kicker | 采购库 | — | 保留（或与 h1 去重） |
| L113 | `h1` | 按加工品类找店，先看有没有坑。 | R1/R8 | `采购库与加工渠道` |
| L115-119 | 副标题 `<p>` | 先按买什么（加工品类）缩小范围，再按怎么买（采购目的）挑出符合自己采购目的的记录：红榜优先、避开有坑、需要开票、交期快、价格低。每张卡保留公开原话里的质量、交期、价格、发票和踩雷原因，不做“适合所有人”的抽象推荐。 | R1/R2 | 汇总 {suppliersData.count} 家加工厂与元件店铺，可按加工品类、采购目的、工艺能力与红黑榜筛选。每张卡保留公开原话里的质量、交期、价格、发票与踩雷原因。 |
| L196-198 | 公开原话说明 | 「质量、交期、价格、发票」来自公开原话，是某次交易的记录，不是量化评分；…红黑榜不展示填写人、掌柜 ID、店铺链接或联系方式。 | —（事实 + 范围） | 保留；可将「不是量化评分」改为「不构成量化评分」 |

### 1.8 `/tools.html` 工具链 — `apps/web/src/pages/tools.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L53 | kicker | 工具链 / Toolchain | R7 | `工具链` |
| L55 | `h1` | 先选许可证，再选框架。 | R1/R8 | `开源工具链` |
| L58 | 副标题 `<p>` | 收录 {items.length} 个项目，按「仿真 / 训练 / 方法 / 架构 / 中间件 / 数学 / 模仿学习」分组。许可证取自仓库，商用前请以仓库 LICENSE 为准。 | — | 保留（事实型）；可把「商用前请以…为准」改为「许可证以仓库 LICENSE 为准。」 |

### 1.9 `/open.html` 开源索引 — `apps/web/src/pages/open.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L54 | kicker | Open Source Index | R7 | 删除或改为中文 `开源索引` |
| L55 | `h1` | 开源索引 | — | 保留 |
| L57 | 副标题 `<p>` | 开源不是一类产品，而是「这条数据可被验证、这个设计可被复用」的证据。这里把三类对象里带仓库的挑出来，标注许可与可复现程度。 | R2/R4 | 汇总站内带公开仓库的机型、部件与工具，标注许可证与可复现程度（数量用页面已有统计变量）。 |
| L82 | 分组说明 | 仓库 + URDF 齐全的，才可能真的复现。 | R4 | 带公开仓库与 URDF 的机型单独标注。 |

### 1.10 `/method.html` 数据方法与来源 — `apps/web/src/pages/method.astro`

> 本页是口径规则正文的允许保留地（R3 豁免），但 hero 与修辞仍按 R1/R2/R4 清理。

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L6-11 | `steps` 四步 | 「先看来源 / 再看口径字段 / 缺的当缺的 / 最后才比派生量」；L10「…是结果不是原因：用来发现异常，不用来选型。」 | R1/R2/R4 | 标题名词化：`来源核对` / `口径字段` / `缺失值处理` / `派生量核验`；L10 正文改为：「派生量（扭矩密度、峰值/额定比、反射惯量占比）用于发现异常值，不用于选型。」 |
| L48 | kicker | 方法 | — | 保留 |
| L49 | `h1` | 先说怎么判，再谈推荐。 | R1/R8 | `数据方法与来源` |
| L50-53 | 副标题 `<p>` | 本站不排序「最好」，只说明「这个数字在什么口径下、来源是什么、能不能比」。评级由来源可追溯性与口径可比性共同决定，缺一就不给结论。 | R2 | 说明本站参数的采信来源、A–D 可比性分级与异常值复核阈值。本站不对部件做「最好」排序；评级由来源可追溯性与口径可比性共同决定，缺少任一项不给出结论。 |
| L60/69 | 编号 01–04 与 `text-2xl text-brand/35` 大数字 | 装饰性大号编号 | 规范 §2.4 | 四步为真实顺序 → 保留 01–04，但样式改为小号 mono `text-xs text-ink-3`（与语义页一致） |
| L201 | 分层说明 `<p>` | 系统集成不是第五层，而是横贯四层的大脑：… | R2 | 系统集成横贯机械、硬件、嵌入式与算法四层：需求定义、接口契约、预算分配、联调与迭代在这里收口。 |
| L205 | 分层说明 `<p>` | 「机械—硬件—嵌入式—算法」四层 + 系统集成，是设计评审的检查表，不是浏览路径。… | R2 | 四层 + 系统集成是设计评审的检查表：一个电机同时涉及机械（扭矩、法兰）与硬件（母线电压、驱动），归入唯一一层会丢失信息。用法是在方案确定后按四层各检查一遍，再由系统集成收口。 |
| L23 / L180 / L245 | 步骤序号 `0n` | 有序列表编号（`supplier_questions`、目录） | — | 真实顺序，保留（按 P0 圆角/字号统一） |

### 1.11 `/semantics.html` 参数口径 — `apps/web/src/pages/semantics.astro`

> 同为口径正文允许保留地；hero、步骤措辞与死链在此清理。

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L20-23 | `steps` 四步 | L21「…这两个字段读错，后面全错。」L22「— 是「没公布」，不是「不支持」，也不是 0。不要用同类件填补，也不要假设额定 = 峰值 / 2。」L23「…是结果不是原因：帮你发现异常，不帮你选型。」 | R2/R4 | 标题同 method 名词化；L21：「tau_basis 取 peak 或 rated，inertia_basis 取 rotor 或 output，比较前需核对这两个字段。」；L22：「「—」表示厂商未公布该字段，不等于「不支持」或 0；不要用同类件填补，也不假设额定 = 峰值 / 2。」；L23：「派生量用于发现异常值，不用于选型。」 |
| L48 | kicker | 参数口径 | — | 保留 |
| L49 | `h1` | 同一个数，在不同厂商嘴里不是同一件事。 | R2/R8 | `参数口径说明` |
| L51-54 | 副标题 `<p>` | 「峰值扭矩 40 N·m」可能指瞬时 1 秒、也可能指持续堵转；…本页把字段定义、缺口含义与复核阈值写清楚；机器可读版本见 `/api/v1/semantics`。 | R8 + 死链 | 统一定义各物理量字段的测量端、工况条件与换算规则，并说明缺失值与复核阈值。机器可读版本见 `/api/v1/semantics.json`（P3 改链接；示例句可保留「峰值扭矩 40 N·m 可能指瞬时 1 秒或持续堵转」的事实说明） |
| L53 / L298 | API 链接 | `withBase('/api/v1/semantics')`（404） | P3 | `withBase('/api/v1/semantics.json')` |
| L56-62 | 硬规则框 | 扭矩与转速一律指输出端（含减速箱）+ M3508 换算示例 | — | 保留（口径正文） |
| L69/78 等 | 章节编号与大数字卡 | `01`…`04`、`text-2xl text-brand/35` | 规范 §2.4 | 编号保留（真实章节序），大号装饰数字改为小号 mono（同 method） |
| L312 | 目录 `0n` | 目录序号 | — | 保留 |

### 1.12 `/paths/electrical-14d.html` 14 天电控路径 — `apps/web/src/pages/paths/electrical-14d.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L136 | `h1` | 电控入门：14 天让四个轮子转起来 | R8 | `14 天电控入门路径` |
| L138 | 副标题 `<p>` | 不按“先学理论再动手”排，按“先让它转”排。每天只做一件事，做完对着判据检查一遍再往下走。 | R1/R2 | 面向零基础的实操训练表：按接线通电 → CAN 通信 → 单轮闭环 → 四轮联调推进。每天完成一项，对照判据检查后进入下一阶段。 |
| L154 | `0n / total` | 阶段序号 | — | 真实顺序 D1–D14，保留 |
| 全文 | D1–2…D13–14 | 阶段标题、判据 | — | 保留；仅复核其中是否命中 R1/R2 句式 |

### 1.13 `/competitions/hardware.html` 硬件实战 — `apps/web/src/content/competitions/hardware.md`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L2 | frontmatter `title` | 硬件 | R8 | 硬件实战与故障档案（路由不变） |
| L7-8 | 正文开头 | 硬件组在 RM 里管的是「电怎么进来、怎么稳住、怎么送到执行器」：电源树、驱动、接口、PCB、焊接与调试。这一模块现有两篇材料，都是可照做的训练路径。 | R1/R8 | 整理电源树、驱动、接口、PCB 与焊接调试资料；现有两篇训练材料。 |
| L47 | 结尾 | 一条这样的记录，比十页通用建议有用。 | R4 | 删除，改为「投稿请使用故障档案模板（见上）。」（保留 L48 投稿入口链接） |
| L25-33 / L37-45 | 故障档案模板 / 该补什么表 | 模板与清单 | — | 保留（事实与结构） |

### 1.14 部件详情页 `/parts/<category>/<slug>.html` — `apps/web/src/components/parts/PartDetail.astro`

| 行号 | 位置 | Before | 规则 | After |
|---|---|---|---|---|
| L343 | 优惠卡注记 | 优惠价通常有资格限制（如学生、参赛队、首购等），不是所有用户都能享受；价格、资格与截止时间以下单页面为准。本站不卖货、不收佣金。 | R3 | 资格限制与截止时间以下单页面为准。 |
| L380 | 仿真卡右上 | 数值来自公开参数；TODO 需按整机替换 | — | 保留 |
| L382-384 | 仿真卡说明 | 复制后替换关节名、父子连杆、轴向与限位。峰值扭矩按 datasheet 峰值填写，速度按空载转速换算为 rad/s。 | — | 保留（事实）或压缩为「峰值扭矩取 datasheet 峰值，速度按空载转速换算为 rad/s；复制后替换关节名、连杆、轴向与限位。」 |
| L415-418 | 规格表头 | 公开参数 · `{specEntries.length} 项有值 · {missing} 项为 null` | — | 保留计数（事实）；参数按 3 分组渲染（见 §3） |
| L452 | 空态 | 这个条目还没有公开参数，欢迎补充厂商手册中的原始值。 | — | 保留 |
| L500-510 | 侧栏「数据口径」卡 | 「缺失显示 null，表示厂商未公布，不是 0。」「参数均按厂商手册或官方数据表订正过，并保留来源与核对日期。」「评分少于 3 条时只显示样本，不给确定结论。」+「阅读方法与来源 →」 | R3 | **整卡删除**；在页头卡片右侧加 `口径说明 ↗`（链接 `/semantics.html`，可加 `title="字段定义与缺失值含义"`）；「评分少于 3 条」说明保留在评分模块内或 `/method.html` |
| L515 | 对比卡说明 | 把这个条目和另外 1–3 个部件并排看，差异项会自动标出来。已加入的部件会保留，最多 4 个。 | — | 与另外 1–3 个部件并排比较，差异项自动标出；已加入的部件会保留，最多 4 个。 |
| L530 | 纠错卡说明 | 参数写错、价格过期、链接失效都可以直接提纠正，进入下一个 data-v* 版本。 | — | 参数错误、价格过期或链接失效可提交纠正，进入下一个 data-v* 版本。 |

---

## 2. 补充页面 / 共享组件 / `/en/` 子集（纳入 P1 白名单）

| 文件:行 | Before | 规则 | After |
|---|---|---|---|
| `apps/web/src/layouts/Base.astro:337` | 机器人工程知识库：教程、方案、采购、设备与部件库在同一站。评分与实测由 GitHub Issue 收集，不卖零件、不收佣金。 | R3 | 机器人工程知识库：教程、方案、采购、设备与部件库在同一站。评分与实测由 GitHub Issue 收集。 |
| `apps/web/src/pages/404.astro:123` | RoboWiki · 机器人工程知识库 · 教程、方案、采购、设备与部件库都在同一站。不卖零件，不收佣金。 | R3 | RoboWiki · 机器人工程知识库 |
| `apps/web/src/pages/contributors.astro:34` | 这些数不是天上掉下来的。 | R2/R4 | 参与数据核对与实测的人 |
| `apps/web/src/pages/contributors.astro:36` | 每一条参数背后都有人对着厂商手册逐页核过，每一个「—」都是有人确认过「确实没公布」。名字留在这里，是因为数据出错时得有人能被找到。 | R4 | 参数由贡献者对照厂商手册逐条核对并记录核对日期；「—」表示厂商未公布。贡献者按参与记录列出。 |
| `apps/web/src/pages/competitions.astro:74` | 五块内容：电控、机械、项目管理、硬件、强化学习。 | R8 | 竞赛实战资料：电控、机械、项目管理、硬件、强化学习 |
| `apps/web/src/pages/competitions.astro:89/116/153` | 01 / 02 / 03 装饰序号 | 装饰序号 | P2 删除或改为小号标签 |
| `apps/web/src/pages/compare.astro:28` | kicker `Compare` | R7 | 删除 kicker（h1 已说明） |
| `apps/web/src/pages/compare.astro:31` | 选 2–4 个部件并排看。字段取值不同的行会被标出来——差异往往不是谁更好，而是口径不同。 | R2 | 选择 2–4 个部件并排查看，取值不同的行会自动高亮。比较前请核对参数口径（例如峰值与额定）。 |
| `apps/web/src/pages/submit.astro:44` | 所有内容都走 GitHub Issue。 | R8 | 投稿与纠错通过 GitHub Issue 提交 |
| `apps/web/src/pages/submit.astro:45-48` | 本站不做站内账号，也不保存邮箱或密码。评分、实测、纠错和投稿都提交到数据仓的 Issue；… | — | 保留（事实） |
| `apps/web/src/pages/sources.astro:62-63` | kicker `数据来源` + h1 能不能指回一手来源，是唯一的准入条件。 | R8 | kicker 保留；h1 `数据来源与核对规则` |
| `apps/web/src/pages/sources.astro:230` | `/api/v1/semantics`（404） | P3 | `/api/v1/semantics.json` |
| `apps/web/src/components/SelectorConsole.tsx:669` | 先在「执行器」角色选一个真实型号，再按它的额定/峰值电流生成线束计算；虚拟件阶段不猜电流。 | R1 | 在「执行器」角色选择真实型号后，按额定/峰值电流生成线束计算；虚拟件不估算电流。 |
| `apps/web/src/components/CompareTable.tsx:318-321` | 高亮行表示这一列的值不一致。口径不同的数字（例如峰值与额定混比）不能直接比较，先看 参数口径 再下结论。 | R1 | 高亮行表示该行取值不一致。峰值与额定等口径不同的数值不可直接比较，定义见 参数口径。 |
| `apps/web/src/lib/selector.ts:403` | 执行器总线决定下位机/桥接与电池电压档，先定执行器再往下选。 | R1 | 执行器总线决定下位机/桥接与电池电压档，选型建议从执行器开始。 |
| `apps/web/src/lib/site-tips.ts:31,72,86,128` 等 | 「先搜型号，或者按品类筛。」「先看资料和评价，别急着下单。」等 | R1（轻） | 逐条人工复核（看板娘默认不挂载，优先级低）；改为「搜型号或按品类筛选。」等中性短句 |
| `apps/web/src/pages/learn/_GuideLanding.astro:73` | kicker `教程库 / Library` | R7 | `教程库`；L74-77 h1/p 未命中禁用句式则不动 |
| `apps/web/src/pages/en/index.astro:17` | `rounded-xl border border-line bg-white` | 硬编码浅色 | `rounded-lg border border-line bg-surface` |
| `apps/web/src/pages/en/catalog.astro:11` | `hover:bg-slate-700` | 硬编码 | `hover:bg-brand-hover` |
| `apps/web/src/pages/en/suppliers.astro:16` | `hover:bg-slate-700` | 硬编码 | `hover:bg-brand-hover` |
| `apps/web/src/pages/en/contributors.astro:11` | `hover:bg-slate-700` | 硬编码 | `hover:bg-brand-hover` |
| `apps/web/src/pages/en/semantics.astro:7-14` | "Do not fill gaps from similar parts." 等英文口径句 | R3(英) | 保留核心规则句；可精简为 "Unpublished fields are shown as —; do not substitute values from similar parts."（或列入豁免） |
| `apps/web/src/pages/en/sources.astro` / `en/learn/index.astro` | API 链接 / kicker / 类名 | — | 核对并同步修复 |

共享数据文案 `packages/content/src/index.ts`：

| 行号 | Before | 规则 | After |
|---|---|---|---|
| L18 | 本站定位、使用说明与入口 | — | 站点定位与核心入口 |
| L25 | 经典 PDF 与本站导读，按方向筛选 | — | 保留 |
| L32 | 按构型与功能推导 BOM 和 MJCF | — | 保留 |
| L39 | 参数带来源，缺失写 null | R3 | 按品类、品牌与参数区间筛选部件 |
| L46 | 可复现方案，含 BOM 与步骤 | R2（可复现措辞） | 开源与半开源整机方案 |
| L53 | 按加工品类找店，先看有没有坑 | R1 | 按加工品类与采购目的筛选渠道 |
| L60 | 做机器人的工具与仪器 | — | 制作与调试设备 |
| L108-112 | POSITIONING.full：教程、方案、采购、设备与部件库在同一站；部件页保留参数、价格、来源和 GitHub Issue 收集的实测评价。 | — | full 改为首页定位句：收录机器人部件参数、开源整机方案、加工采购渠道与常用工具仪器，所有参数附厂商来源，支持按规格筛选、对比与 BOM 试配。 |
| L139/153/170/184/198 | `LAYERS[].index` = `01/02/03/04/★` 与 `tone: text-layer-*` | 装饰序号 + 多色层 | P2 去掉 `index` 或置空；`tone` 改单色（P2 与首页卡片/方法页联动） |
| L349 | `coupon: ['优惠券 / 标签', '']` | 详情噪音 | 保留映射条目（兼容引用），但 `PartDetail` 不再渲染 `coupon`；同 L475 `tags` |

---

## 3. PartDetail 详情页噪音与去重规则（实测数据支撑）

### 3.1 重复参数行（中文 `params` + 顶层同义字段）

来源机制：`apps/web/src/components/parts/PartDetail.astro` `toSpecRows()`（L115-156）把 `specs.params` 的每个中文键拆成独立行（`key: 'params.<中文>'`、`label: <中文>`），而 LCSC 抓取时同步写入的顶层字段（`voltage_in` 等）又由 `specKey → SPEC_LABELS` 渲染成「中文标签 + 小号灰色 key」。两者完全相同 → 同一参数显示两遍。

实测（`apps/web/src/data/catalog.json`）：含 `specs.params` 的部件 72 条（chip 20、open_hw 45、imu 7），其中 **23 条**（chip 20 + open_hw 3）存在与顶层等值字段的重复行。

**样本 `adi-max17048g-t10`（`id=jlc-c2682616`，category=chip，subtype=battery）**：

| `specs.params` 键: 值 | 顶层字段: 值 | 现状 | 处理后 |
|---|---|---|---|
| 芯片类型: 监测芯片 | `chip_function`: 监测芯片 | 两行（`params.芯片类型` + `chip_function 芯片类型`） | 只留 `芯片类型 chip_function` 一行 |
| 工作电压: 2.5V~4.5V | `voltage_in`: 2.5V~4.5V | 两行（`params.工作电压` + `voltage_in 工作电压`） | 只留 `工作电压 voltage_in` |
| 电池类型: 锂电池 | `battery_type`: 锂电池 | 两行 | 只留顶层 |
| 电池节数: 1 | `cells`: 1 | 两行 | 只留顶层 |

**重复键对频次（全量统计，Top 12）**：`工作电压↔voltage_in` 18、`输出电流↔current_out` 16、`输出电压↔voltage_out` 14、`功能类型↔function_type` 7、`输出极性↔polarity` 6、`芯片类型↔chip_function` 3、`开关频率↔freq` 3、`输出类型↔output_type` 3、`电池类型↔battery_type` 1、`电池节数↔cells` 1、`类型↔switch_type` 1、`通道数↔channels` 1；其余 `输入控制逻辑↔logic`、`功能特性↔features`、`输入电压/输入↔voltage_in`、`精度↔accuracy`、`最大充电电流↔charge_current`、`充电饱和电压↔v_float`、`输出↔voltage_out`、`接口↔connector`、`体积↔dims` 各 1。

**去重规则（渲染层，不改数据）**：

```
展开 specs.params 时：
  若 specs 中存在某个顶层标量字段 topKey（topKey != 'params' 且 topKey 不在 NOISE/LINK 集合）
  且 String(顶层值) === String(params[subKey]) → 跳过该 params 行；
  否则保留该行（label=中文子键，key 显示为 params.<subKey>）。
```

- 顶层行继续按「中文标签（`semantics.json` 优先 / `SPEC_LABELS` 兜底）+ 小号灰色字段 key」渲染（现有 L423-428 逻辑）。
- 无顶层等值字段的 `params` 子键照常显示（如 imu 的「加速度计轴向/量程」、open_hw 的「作者/收藏/浏览/更新/用途」）。
- 效果核对：`adi-max17048g-t10` 规格区不再出现第二个「工作电压」。

**渲染结果复核（baseline `dist` 的 427 个 PartDetail 页，按规格区可见中文标签统计）**：共 **26 页、84 对**重复标签。除上面的同值重复（77 对，全部在 20 个 chip 页）外，另有 7 对「标签相同但值不同」，仅按等值规则去重不会清零，补充规则 ②③：

| 类型 | 页（标签） | 字段 | 补充规则 |
|---|---|---|---|
| 顶层 ↔ params 同标签、值不同（4 对 / 3 页） | `open_hw/huashuo0804-tps5450ddar`（接口、保护）、`open_hw/infinite-future-robomaster-c`（CAN）、`open_hw/oneasone-lm5148-48v-24v`（重量） | 顶层 `iface/protection/can/weight_g` vs params 中文键 | ② 跳过 params 同标签行（顶层值是规范字段；4 处 params 文本更详细，若要保留细节回填数据仓顶层字段，网页不并列） |
| 顶层 ↔ 顶层 同标签（3 对 / 3 页） | `controller_low/damiao-dm-mc-board02`（尺寸：`dims`/`size_mm` 同值）、`controller_low/dji-robomaster-c`（尺寸：`dims`/`size_mm` 异值）、`lidar/unitree-l2`（工作温度：`temp_range`/`temp_range_C` 异值） | 两个顶层 key 映射到同一中文标签 | ③ 顶层同标签只保留先出现的一行（实测规范键 `dims` / `temp_range` 均在前），后出现者隐藏 |

补充后的完整规则（渲染层，不改数据）：

```
toSpecRows() 输出顺序：
  ① 顶层标量 key 先展开，同中文标签只保留首次出现（规则 ③）；
  ② 展开 specs.params：子键中文标签（去空白）与任一顶层行标签相同 → 跳过（规则 ②，含值相等的情况）；
  ③ 顶层标量值与 params 子键值字符串相等（键不同）→ 跳过（规则 ①，值相等时标签通常也相同，与 ② 等价）；
  ④ 其余 params 子键保留；coupon/tags 见 §3.2 永不渲染。
```

- 验收标准：427 页规格区重复中文标签 = 0（baseline 26 页 / 84 对）；全量 `<dt>` 行数 baseline 5062，按规则 + 过滤 `coupon`/`tags`（27 页 × 2 行）后应为 4924（若 P1 改用非 `<dt>` 结构渲染某类行，在阶段报告给出等价对照）。
- 3 个代表样本（`adi-max17048g-t10` chip、`hobbywing-xrotor-2207-5sl-1980kv` 电机、`qmini` open_hw）+ 上表 6 个碰撞页为人工必看项。

### 3.2 采购平台营销字段 / 标签

`specs.coupon` 与 `specs.tags` 会经 `SPEC_LABELS`（`packages/content/src/index.ts:349 coupon: ['优惠券 / 标签']`、`:475 tags: ['标签']`）进入参数表。实测 27 条部件带这两个字段（chip 20 + 其它 7）：

| 字段 | 值（出现次数） | 处理 |
|---|---|---|
| `coupon` | 下单最高92折(27)、运9元运费券(22)、商满16-15(5)、9.8折近30天最低价(1)、返11%(1)、返14%(1) | **全部不进参数表/分组**（渲染层 `NOISE_SPEC_KEYS = new Set(['coupon','tags'])`） |
| `tags` | SMT补贴(27)、私有库(27)、下单最高92折(27)、运9元运费券(22)、近30天最低价(13)、商满16-15(5)、RoHS(2)、9.8折近30天最低价(1)、返11%(1)、返14%(1) | **默认全部隐藏**；`RoHS` 如需展示只作为「合规」文本标签（不进参数表） |

- **保留并正常展示的采购/资料字段**：`lcsc_part`、`jlc_library`、`package`、`stock`、`price_tiers`（阶梯价表）、`lead_time`、`doc_pdf`、`doc_url`、`repo_urls`、`urdf_urls`、`repo_license`。
- `jlc_library` 单独作为标签渲染：`基础库`（浅绿，成功语义）、`扩展库`（中性灰）；空值不显示。规范允许的语义色标签只有三类：`嘉立创基础库`、`有优惠`、`有坑警告`。
- 数据层保留字段不删（`catalog.json` 兼容）；**不**在 `packages/content` 删除 `SPEC_LABELS.coupon/tags` 条目，避免其它引用报错，只在 PartDetail 不渲染。
- 禁止再出现在参数区的模式（验证用）：`运费券`、`满\d+-\d+`、`最高\d+折`、`近30天最低价`、`SMT补贴`、`返\d+%`、`私有库`。

### 3.3 参数三分组（`公开参数` 区块内）

| 分组 | 归入 key（主列表） | 兜底规则 |
|---|---|---|
| **核心电气 / 机械参数** | `tau_peak_Nm, tau_rated_Nm, gear, mass_kg, voltage_V, kv, max_thrust_g, power_w, weight_g, speed_rated_rpm, range_m, fps, od_mm, l_mm, soc, npu_tops, ram_gb, voltage_in, voltage_out, current_out, freq, v_float, charge_current, channels, accuracy, …` | 未在其它两组出现的 key 一律进本组（保证零丢失） |
| **封装与接口** | `package, mcu, can, iface, interface, bits, odr_hz, depth_range_m, connector, connector_wire, connectors, comm_upper, logic, polarity, output_type, function_type, switch_type, features, dims, cpu, cores, clock_mhz, control_range_m, form_factor` | 空组不渲染 |
| **采购与资料** | `lcsc_part, jlc_library, stock, price_tiers, lead_time, doc_pdf, doc_url, repo_urls, urdf_urls, repo_license` | 链接类字段继续走「资料与仓库」区块（L456-480），`price_tiers` 用阶梯表；其它进本组表格 |

- 表格行样式沿用现有 `dl` 双列 + 分割线；每行仍显示「中文标签 + 小号灰色 key」。
- 规格表头保留 `{specEntries.length} 项有值 · {missing} 项为 null`（只改事实计数，不写口径解释）。

### 3.4 删除底部「数据口径」卡

Before（`PartDetail.astro:500-510`）：

```html
<section class="card p-5">
  <h2 class="text-sm font-semibold text-ink">数据口径</h2>
  <ul ...>
    <li>缺失显示 <span class="mono">null</span>，表示厂商未公布，不是 0。</li>
    <li>参数均按厂商手册或官方数据表订正过，并保留来源与核对日期。</li>
    <li>评分少于 3 条时只显示样本，不给确定结论。</li>
  </ul>
  <a href={withBase('/method.html')} ...>阅读方法与来源 →</a>
</section>
```

After：整卡删除；在页头 `header.card` 内（L257 的标题/徽标区域右侧）新增：

```html
<a href={withBase('/semantics.html')} class="ml-auto text-xs text-ink-3 hover:text-brand" title="字段定义与缺失值含义">口径说明 ↗</a>
```

（「评分少于 3 条只显示样本」规则留在 `/method.html` 与 `RatingSummary` 组件自身；侧栏只保留「实际使用」「和别的比一比」「发现错误？」三卡。）

---

## 4. 明确不改 / 豁免清单

| 文件 | 原因 |
|---|---|
| `apps/web/src/content/notice/notice.md` | 免责声明与许可正文（文案禁区例外页 `/notice.html`） |
| `apps/web/src/pages/method.astro` / `semantics.astro` 的规则正文（红线、可比性分级、字段释义、硬规则） | 口径定义的唯一出处；仅改 hero、步骤措辞、装饰数字样式与死链 |
| `apps/web/src/data/semantics.json` 内容与 `apps/web/src/content/competitions/*.md` 其它学科正文 | 规则/教程内容，不在改写范围 |
| `apps/web/src/content/learn/index.md`（L15-16 等） | 教程库落地页文案，`action=review`，需人工确认；默认不改 |
| `apps/web/src/content/learn/lightweight-design.md:3` | 「先砍结构、再减材料」来自原课件描述，建议保留 |
| `apps/web/src/content/learn/*` 引用的 PDF 标题与原文 | 课件原名/版权内容不改 |
| `apps/web/src/content/competitions/hardware.md` 的故障档案模板、投稿链接 | 功能内容，不改 |
| `apps/web/src/lib/partFacts.ts:7` 注释 | 注释不进页面 |
| `apps/web/src/pages/en/semantics.astro` 规则句 | 如保留英文规则表述，则加入豁免并在此登记 |

---

## 5. 扫描命令与验证正则（P1 验收用）

> 以下命令从仓库根 `D:\ROBOSelect\RoboWiki.github.io` 执行，`cmd.exe` 可直接粘贴。扫描排除：`node_modules`、`dist`、`docs/refactor-prep`、`apps/web/public/vendor/ds-pet`、教程内容 `apps/web/src/content/learn`、`apps/web/src/data`。

### 5.1 句式禁令扫描（期望：0 命中，或仅剩豁免文件）

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import re,glob,os; pats={'R1_xianzai':r'先[^。\n]{1,20}[，,]\s*再','R1_buan':r'不按[^。\n]{0,16}按','R2_bushi':r'不是[^。\n]{0,24}而是','R2_shinot':r'是设计评审的检查表[，,]?不是','R4_shuojiao':r'比十页通用建议有用|后面全错','R5_market':r'值得先看|从哪进去|怎么用本站|选型主战场','R6_empty':r'赋能|一站式|全方位|释放潜力|轻松上手|丰富完善|繁荣活跃','R7_kicker':r'>[^<]{0,12}[A-Za-z][^<]{0,2}/ ?[A-Za-z][^<]{0,20}<'}; files=[f for f in glob.glob('apps/web/src/pages/**/*.astro',recursive=True)+glob.glob('apps/web/src/pages/**/*.md',recursive=True)+glob.glob('apps/web/src/components/**/*',recursive=True)+glob.glob('packages/content/src/*.ts') if os.path.isfile(f) and '__tests__' not in f]; hits=[(n,f,i+1,l.strip()[:90]) for f in files for n,p in pats.items() for i,l in enumerate(open(f,encoding='utf-8',errors='ignore')) if re.search(p,l)]; print('\n'.join(f'{n} {f}:{ln} {t}' for n,f,ln,t in hits) or 'CLEAN')"
```

人工复核说明：
- `R1_xianzai` 可能误报真实操作顺序（如 D1–D14 学习路径、方法步骤说明），需逐条确认；页面正文里凡属「操作步骤」的保留并在阶段报告中注明。
- `R7_kicker` 正则只做提示，最终以构建后的 `dist` HTML 逐页抽查为准；`method.html`、`semantics.html` 的步骤序号不算命中。
- 豁免文件：`apps/web/src/content/notice/notice.md`、`apps/web/src/content/learn/**`、`content/competitions/*.md`（除 `hardware.md`）。`method.astro`/`semantics.astro` 不在句式扫描豁免内（其 hero/步骤应改），只在「口径复读」扫描中豁免。

### 5.2 口径复读扫描（豁免 `/method`、`/semantics`、`/notice` 外应为 0）

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import re,glob,os; p=r'不猜[、，]?不用同类填补|缺失(显示|写) ?null|不卖零件|不收佣金|不是 0'; skip=('pages\\method.astro','pages\\semantics.astro','content\\notice\\notice.md','content/notice/notice.md','pages\\en\\semantics.astro','content\\learn'); files=[f for f in glob.glob('apps/web/src/pages/**/*.astro',recursive=True)+glob.glob('apps/web/src/content/competitions/*.md')+glob.glob('apps/web/src/components/**/*.astro',recursive=True)+glob.glob('packages/content/src/*.ts')]; hits=[(f,i+1,l.strip()[:80]) for f in files if not any(s in f for s in skip) for i,l in enumerate(open(f,encoding='utf-8',errors='ignore')) if re.search(p,l)]; print('\n'.join(f'{f}:{ln} {t}' for f,ln,t in hits) or 'CLEAN')"
```

### 5.3 详情页噪音扫描（构建后 `dist` 抽检，期望 0 命中）

样本页（以 `data-v2026.12.8` 基线为例）：
- `dist/parts/chip/adi-max17048g-t10.html`（`jlc-c2682616`，重复参数 + coupon/tags 最全）
- 电机样本：`dist/parts/motor_bldc/hobbywing-xrotor-2207-5sl-1980kv.html`
- 开源硬件样本：`dist/parts/open_hw/qmini.html`

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import re,glob; pages=['apps/web/dist/parts/chip/adi-max17048g-t10.html','apps/web/dist/parts/motor_bldc/hobbywing-xrotor-2207-5sl-1980kv.html','apps/web/dist/parts/open_hw/qmini.html']; bad=r'优惠券 / 标签|运费券|满\d+-\d+|最高\d+折|近30天最低价|SMT补贴|返\d+%|私有库|>数据口径<|缺失显示'; [print('HIT',p,m.group(0)) for p in pages for m in re.finditer(bad,open(p,encoding='utf-8').read())]; print('done')"
```

重复参数行检查（`adi-max17048g-t10` 页内「工作电压」应只出现 1 次于规格表标签位置，允许语义说明/目录链接中提及）：

```bat
.venv\Scripts\python.exe -X utf8 -c "import re; t=open('apps/web/dist/parts/chip/adi-max17048g-t10.html',encoding='utf-8').read(); dt=re.findall(r'<dt[^>]*>(.*?)</dt>',t,re.S); labels=[re.sub(r'<[^>]+>',' ',x).strip() for x in dt]; print([x for x in labels if '工作电压' in x or '芯片类型' in x or '电池类型' in x or '电池节数' in x])"
```

期望：`工作电压` / `芯片类型` / `电池类型` / `电池节数` 每个只出现一次（各带 `voltage_in` / `chip_function` / `battery_type` / `cells` 小号 key）。同时检查「数据口径」卡被 `口径说明` 链接取代：

```bat
.venv\Scripts\python.exe -X utf8 -c "t=open('apps/web/dist/parts/chip/adi-max17048g-t10.html',encoding='utf-8').read(); print('data-koujing-card:', '>数据口径<' in t, '| link:', '口径说明' in t, '| groups:', all(s in t for s in ['核心电气','封装与接口','采购与资料']))"
```

---

## 6. 改写后自检（每句改写完成时）

- 是否只陈述「是什么 / 范围 / 条件 / 数字」？
- 能否删掉形容词仍然成立？能则删。
- 有没有「先…再…」「不是…而是…」对仗？
- 口径规则是否只留在 `/method`、`/semantics`、`/notice`？
- 数字是否来自构建期变量（不手写会过期的 352/75/42/234）？
- 是否引入了规范外新词（赋能、一站式、全方位、释放潜力、轻松上手）？
