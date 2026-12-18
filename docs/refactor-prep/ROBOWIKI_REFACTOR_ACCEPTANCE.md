# RoboWiki 整改验收清单与前置项（P0 → P3）

- 生成日期：2026-12-18
- 适用仓库：`D:\ROBOSelect\RoboWiki.github.io`（站点仓）；外部数据仓 `D:\ROBOSelect\RoboWiki` 仅在 P3 前置中列为只读引用
- 基线：`main` @ `d979da6402e4c8713c02d93c19d71b8db4bdc946`；`astro build` 771 页 / `dist` 811 个 `.html`（720 个 Base 渲染页 + 91 个跳转页）
- 准备阶段性质：只读扫描 + 生成文档。**本阶段未改任何业务文件、未建 tag/分支、未提交、未推送、未部署。** 本文件只定义「什么算通过」，不代替执行。
- 配套文件（同目录）：
  - `ROBOWIKI_INCREMENTAL_REFACTOR_PLAN.md`（P0–P3 文件清单与改动要点）
  - `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md`（tag / 分支 / 白名单闭环 / 分级回滚）
  - `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md`（文案 Before/After、详情页去噪规则、源码正则）
  - `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv`（108 行 SHA256 白名单与保护清单）
  - `ROBOWIKI_VALIDATION_AND_SMOKE_PLAN.md`（每阶段命令、期望值、浏览器冒烟步骤）

> 使用方法：每阶段开始前读 §1 确认前置项；执行时按 §3–§6 的清单逐项跑验证文档对应小节，把实际输出填进「结果（执行时填）」列；全部「必须」项通过后在 §8 签署表签字，才允许开下一阶段。

---

## 1. 准入前置项（Pre-issues）

状态图例：`未关闭` = 阻塞中；`待确认` = 等维护者文字答复；`信息项` = 知悉即可，不阻塞；`阶段内` = 该阶段内部闭环。

| 编号 | 前置项 | 实测现状（2026-12-18） | 为什么阻塞 | 处理方式 | 关闭判据 | 状态 |
|---|---|---|---|---|---|---|
| **PRE-1** | 数据版本锁不一致（`data.lock.json` vs 本地/生成物） | `data.lock.json`：`data-v2026.11.12.5`、schema `1.1.0`、`parts 417`、`ids 978`、`assets 712`、`semantics_version 1.1.0`、`release_asset robowiki-data-v2026.11.12.5.tar.gz`。本地 `.data/MANIFEST.json`：`2026-12-08T15:01:33Z` 生成、`parts 427`、`ids 988`、`assets 722`、`semantics 1.2.0`。`apps/web/src/data/site-meta.json`：`data-v2026.12.8`；`catalog.json` meta：`record_count 427`、`generated_at 2026-12-08T15:03:48Z`、`source_commit d979da6`；`public/semantics.json` version `1.2.0` | CI（`.github/workflows/pages.yml`）按 `data.lock.json` 下载 release → 从干净状态跑 `python -m pipeline build` 会得到 417 条而非 427；P1 文案表的 `352 部件 / 75 设备 / 427 条目`、P2 首页统计、P3 `llms.txt` 与 hardware 计数都以 `data-v2026.12.8` 为准 | 维护者确认以 `data-v2026.12.8` 为基线，并合入更新 `data.lock.json` 的 PR（预期：`data_version data-v2026.12.8`、`counts.parts 427`、`ids 988`、`assets 722`、`semantics_version 1.2.0`）；若坚持基线为 `11.12.5`，则必须全量重新生成产物并同步改 P1/P2/P3 文档中的所有数字（不推荐）。**不得**在阶段分支里顺手改 `data.lock.json`（它不在任何阶段白名单） | 在仓库根执行：`.venv\Scripts\python.exe -X utf8 -c "import json; l=json.load(open('data.lock.json',encoding='utf-8')); print(l.get('data_version'), l.get('schema_version'), l.get('counts'))"` → `data_version` 为 `data-v2026.12.8` 且 `counts.parts == 427`（或维护者书面确认替代基线并已更新本文档数字） | **未关闭**（阻塞 P0 起始；强阻塞 P1/P2 统计与 P3 pipeline） |
| **PRE-2** | 品牌主色二选一 | 规范给两案：**A 工程蓝** `--rw-primary:#005aff`（accent `#ff5125`）；**B 地瓜橙红** `--rw-primary:#ff5125`（accent/链接蓝 `#005aff`）。准备阶段未选定 | P0 第一次写 `tokens.css`（验证文档 §3.2 的 `#005aff` 检查）必须先定色；两案只差两项色值，选错要返工全部深浅色与阴影核对 | 需要维护者文字回复「方案 A」或「方案 B」；把选择与最终 `tokens.css` 色值表写进 `phase-P0.changes.txt` 与阶段报告 | 维护者文字答复已记录；P0-03 中 `primary` 与 `accent` 与所选方案一致 | **待确认**（阻塞 P0 起笔） |
| **PRE-3** | 字体文件来源（Outfit 500/600/700，OFL） | 仓库当前无 `@font-face` / 本地字体文件 / `font-display` 变量；P0 需要 `apps/web/public/fonts/outfit-latin-{500,600,700}.woff2`（latin 子集，OFL） | 影响 P0 标题字体验收；不得为此引入构建依赖 | 优先：从 Google Fonts 或 `@fontsource/outfit` 取 3 个 woff2 文件直接放入 `public/fonts/`（静态资产，不改 `package.json`/`pnpm-lock.yaml`），`<head>` preload 600/700；若离线无法获取：退回 `--rw-font-display` 回退栈（含 Outfit 及系统字体），**不** preload 不存在的文件（避免 404），并在报告登记未启用自托管字体 | 验证文档 §3.3 字体检查 3 个 `True`；或报告写明「回退栈方案 + 无缺失字体请求」 | **阶段内**（P0 内闭环，不阻塞 P0 启动） |
| **PRE-4** | 运行环境约定 | 系统 Node v22.12；基线验证通过的是便携 Node `D:\tmp\node-v24.18.0-win-x64\node.exe`；Python 用仓库 `.venv\Scripts\python.exe`（3.12.13，统一加 `-X utf8`）；根 `packageManager: pnpm@10.0.0`，本机全局 pnpm `9.15.1`；`node_modules` 已就绪 | 防止装依赖/换包管理器改动 lock 文件；防控制台 GBK 乱码 | 全程只用便携 Node 直接跑 `astro.mjs` 与 venv Python；**不执行 `pnpm install`**；不改 `package.json`/`pnpm-lock.yaml`/`astro.config.mjs` | 各阶段 `git diff --name-only` 不含上述文件 | **信息项** |
| **PRE-5** | 本地未跟踪目录 `clients/`、`wiki/` | 准备阶段之前即存在的本地未跟踪目录 | 非整改范围；误删/误提交会污染仓库 | **不删除、不提交、不 stash、不 `git clean -fd`**；所有 `git status`/`git diff` 核对排除它们（白名单只允许 `docs/refactor-prep/` 作为未跟踪新增） | 各阶段 `git status --porcelain` 中 `?? clients/`、`?? wiki/` 保持原状且未 `git add` | **信息项**（全程） |
| **PRE-6** | P3 生成物入库策略（二选一） | `apps/web/public/api/v1/**` 与 `apps/web/public/llms-hardware.txt` 是 P3 新生成物；现有 `.gitignore` 的 `apps/web/public/*.json` 只匹配一级，不会忽略 `public/api/` | 决定 `.gitignore` 是否要改、PR 里是否出现生成 JSON | **默认**：`.gitignore` 追加 `apps/web/public/api/` 与 `apps/web/public/llms-hardware.txt`（生成物不入库，与 `llms.txt` 一致）；**备选**：不加忽略，PR 中提交 `public/api/v1/**` 生成 JSON。二选一后写进 P3 报告 | P3 开工前维护者/执行人确认；`git status` 中生成物出现与否符合所选策略 | **待确认**（P3 开工前） |
| **PRE-7** | 可选文案人工确认（`action=review` 两行） | `apps/web/src/content/learn/index.md` L15-16、`apps/web/src/content/learn/lightweight-design.md:3`（「先砍结构、再减材料」为课件原名） | 不强制改；改了要进 P1 白名单并记录 | P1 前人工确认：改 → 在 `phase-P1.changes.txt` 登记为新增白名单行；不改 → 写入报告豁免清单 | P1 报告「例外与豁免」中列明两文件处理结论 | **待确认**（不阻塞 P1） |

**准备阶段交付完毕后的当前判定**：`PRE-1` 未关闭 + `PRE-2` 待确认 → 结论 **B（存在需要先处理的前置问题）**。这两项关闭后即可按验证文档与回滚文档启动 P0。

---

## 2. 通用验收门禁（每阶段开始与结束都要过）

以下 G1–G9 对 P0/P1/P2/P3 全部适用；阶段清单里的具体项（P0-xx 等）是各阶段的额外专项。

| 编号 | 门禁 | 操作位置 | 通过标准 |
|---|---|---|---|
| G1 | 基线 tag 与阶段分支 | 回滚文档 §2.1、§3 | 本地 tag `backup/pre-refactor-20261218` 指向 `d979da6`；阶段分支 `refactor/p0-theme` / `p1-copy` / `p2-layout` / `p3-hardware-api` 从上一阶段验收通过的 tip 切出；`main` 无新提交；未 `git push`、未建远端分支 |
| G2 | 白名单边界 | 回滚文档 §4；验证文档 §2.4 | `phase-Pn.changes.txt` 已提交并获人工确认；实际改动文件集合 ⊆ 该文件 ∪ `docs/refactor-prep/phase-Pn.*`；`PROTECT` 行哈希与 CSV 一致（`mismatch` 只允许等于已改文件）；无白名单外文件被改/被删；`clients/`、`wiki/` 未动 |
| G3 | 本地构建 | 验证文档 §2.3 | `astro build` 退出码 0；P0–P2 输出 `771 page(s) built` 且 `html 811 rendered 720 redirect 91`；P3 记新页数与计数；build 日志结尾无 error |
| G4 | 路由只增不减 | 验证文档 §2.2 | `removed: NONE`（任何删除即失败）；P0–P2 `added: NONE`；P3 `added` 仅限计划内新增（如 `circuits/*`、`api/v1/*` 产物），逐条列入报告 |
| G5 | 生成物与数据契约 | 验证文档 §2.1、§4.4 | P0–P2 生成物快照 `changed: []`；`apps/web/public/catalog.json` 与基线 SHA256 逐字节一致；P3 只允许预期变化路径（`llms.txt`、`api/v1/**`、`llms-hardware.txt`，以及如变的 `catalog.json` `generated_at`），schema 快照前后一致 |
| G6 | 浏览器无报错 | 验证文档 §2.5 | 通用检查页（含 `/en/`、详情页）在桌面 1440×900 与移动 390×844 下 Console 无 error、Network 无 404（字体、`_astro/*`、`vendor/ds-pet/*` 按需、`*.json`）；无横向溢出撑破页面 |
| G7 | 文案与视觉红线 | 验证文档 §4.2；审计 §5.1/§5.2 | 不新增 R1–R7 句式与口径复读（新改句子人工通读一遍）；无规范外特效（发光/渐变/毛玻璃/`blur-3xl` 光斑/hover 位移）；语义色标签只允许规范三类（`嘉立创基础库`、`有优惠`、`有坑警告`） |
| G8 | 证据与人工签署 | 验证文档 §7；本文件 §7、§8 | `phase-Pn.report.md`（或本文件对应清单「结果」列）已填完整命令输出、浏览器文字记录、例外说明；§8 签署表该阶段行已签「通过」 |
| G9 | 禁止动作 | 计划 §0；回滚文档 §7 | 无 `git push`/`--force`/`push --tags`、无部署命令、不 amend/rebase 已发布提交、不 `git reset --hard main`、不 `git clean -fd`、不改 `data.lock.json` 语义（PRE-1 走单独 PR）、不引入新依赖 |

**任一门禁不过 → 停：不进下一阶段；先按回滚文档 §5.1（未提交）或 §5.2（废弃阶段分支）处理，重做后从头复验该阶段。**

---

## 3. P0 验收清单（主题令牌与全局壳层，分支 `refactor/p0-theme`）

**入口条件**：PRE-1 已关闭（或维护者书面确认基线版本与数据锁 PR 计划）、PRE-2 已确认方案 A/B；`backup/pre-refactor-20261218` tag 已建；分支从 tag 切出；`phase-P0.changes.txt` = CSV 中 P0 行（8 modify + 3 new fonts）。

> 白名单注意：若 P0 顺手改 `apps/web/src/layouts/Base.astro:337` 页脚 tagline（「不卖零件、不收佣金」），该文件本就属于 P0 白名单，但该文案改动须在 P1 报告登记为「P0 已处理」，避免 P1 重复统计。

| 编号 | 验收项 | 方法（验证文档） | 期望 / 通过标准 | 结果（执行时填） |
|---|---|---|---|---|
| P0-01 | 分支、tag、白名单 | §2.4；回滚 §3–§4 | G1 + G2 通过；`git diff --name-only` ⊆ 8 改 + 3 新（+ 允许 `docs/refactor-prep/` 报告文件） | ☐ |
| P0-02 | 旧色值 / 旧字体 / 旧 `ios` 主题清零 | §3.1 | `old hits 0 []`、`ios selectors 0 []`（基线 44 / 4）；`--rw-layer-elec` 兼容变量名可留、`Base.astro` legacy 映射里的 `ios-dark` 字符串可留 | ☐ |
| P0-03 | 新令牌就位 | §3.2 | `radius-xs 2px / sm 4px / md 6px / lg 8px / full 4px`；`--rw-grid-line: transparent`；`--rw-font-display` 含 Outfit；`--rw-font-mono` 含 JetBrains Mono；`primary` = 确认方案（A `#005aff` / B `#ff5125`）、`accent` = 另一色；`built.*` 全 True；报告附最终深浅色值表 | ☐ |
| P0-04 | 构建与产物计数 | §2.3 | 退出码 0；`771 page(s) built`；`html 811 rendered 720 redirect 91` | ☐ |
| P0-05 | 壳层静态检查 | §3.3 | `missing toggle 0 []`、`old theme-option pages 0`、`static mount.js tags 0 []`、`index rw-pet: True`、`toggle count ≥ 1`；源码扫描 `CLEAN`（无 `data-theme-option`/`themeOptions`）；`modes = ['light', 'dark']`；`static script tag: False`；`window.__rwTheme { modes, apply, mode }` 与 `rw:themechange` 事件保留 | ☐ |
| P0-06 | 字体文件或回退 | §3.3 | `dist/fonts/outfit-latin-{500,600,700}.woff2` 全 True；或报告登记回退栈方案且无缺失字体 404 | ☐ |
| P0-07 | 主题交互与旧值兼容 | §3.6 | 首屏无 FOUC（Slow 3G 刷新深色不闪）；`[data-theme-toggle]` 全页唯一（`length === 1`）；点击后 `before/after` 为 `light`↔`dark`、`dataset.theme`/`.dark` 类/`localStorage['rw-theme']` 同步、`rw:themechange` 触发 ≥1；刷新持久；旧值 `ios/warm/test/system/contrast`→`light`、`ios-dark/test-dark`→`dark`；`__rwTheme.modes` 长度为 2；`apply('dark', true)` 可用；390×844 按钮可点、移动菜单正常 | ☐ |
| P0-08 | 背景 / 卡片 / 标签 / 字体视觉 | §3.6、§3.7 | `body` 无网格（`backgroundImage === 'none'`）；卡片 1px 边框 + `--rw-surface` + 6px 圆角、无投影；hover 无位移（`transform === 'none'`）；胶囊 999px 清零（纯圆点除外）；数值/价格/参数等宽 + `tabular-nums`；标题 Outfit（或回退栈）；顶栏搜索/star/提建议/主题单按钮与页脚导航/看板娘开关/许可行齐全；深浅两套桌面+移动抽查通过 | ☐ |
| P0-09 | 看板娘默认关闭 + 开关 | §3.4 | 清站点数据首访：`rw-pet: null`、dock 隐藏、`ds-petResources: []`（Network 无 `mount.js`/spritesheet）；点页脚开关后 `rw-pet: 'on'`、dock 显示、资源加载、`shadow: true`；刷新保持；关闭后刷新无请求；`vendor/ds-pet/**` 哈希与清单一致（`mismatch` 不含该目录） | ☐ |
| P0-10 | Service Worker 版本 | §3.5 | `const CACHE = 'robowiki-v3'`；`api skip kept: True`；`dist copy same: True`；`git diff apps/web/public/sw.js` 仅版本号一行 | ☐ |
| P0-11 | 路由与生成物不变 | §2.1、§2.2 | 快照对比 `changed: []`；路由 diff `removed: NONE` / `added: NONE` | ☐ |
| P0-12 | `/en/` 主题继承 | §3.7 | `/en/` 及各 en 页主题切换、字体、深色正常；P1 才处理其硬编码 `bg-white`/`hover:bg-slate-700` | ☐ |
| P0-13 | 核心交互不回归 | §2.5 | `/catalog.html` 列表与筛选、`/selector.html` 打开、`/compare.html` 打开、`/search.html` 搜索正常；无 console error | ☐ |
| P0-14 | 报告与签署 | §7；本文件 §8 | `phase-P0.report.md` 完整；§8 P0 行签署「通过」 | ☐ |

**不通过处理**：任一「必须」项失败 → 不进入 P1；按回滚文档 §5.1 回滚未提交改动，或 §5.2 废弃 `refactor/p0-theme` 后从 tag 重建，重做后全量复验 P0-01…P0-14。

---

## 4. P1 验收清单（文案去 AI 味 + PartDetail 去噪，分支 `refactor/p1-copy`）

**入口条件**：P0 在 §8 已签署「通过」；分支从 `refactor/p0-theme` 验收 tip 切出；`phase-P1.changes.txt` = CSV 中 P1 行 + P1/P2、P1/P3 行的 P1 部分（核心 14 + 支持 17 + en 7 + 可选 review 2；若 P0 未改 `Base.astro:337` tagline，需将其登记为 P1 文案行）。

**跨阶段文件拆分约定**（同一文件在 P1 与 P2/P3 都被修改）：
- `index.astro`、`catalog.astro`、`packages/content/src/index.ts`（P1：文案 + `WEB_NAV`/`POSITIONING`/`SPEC_LABELS` 处理；P2：`LAYERS` 装饰编号/tone、首页 4 块、目录头部）。
- `semantics.astro`、`sources.astro`、`en/semantics.astro`、`en/sources.astro`（P1：文案；P3：API 链接改 `.json`）。
- 每阶段报告要注明「本阶段只做了哪部分」，`git diff` 只含本阶段内容。

| 编号 | 验收项 | 方法（验证文档） | 期望 / 通过标准 | 结果（执行时填） |
|---|---|---|---|---|
| P1-01 | 分支、白名单 | §2.4 | G1 + G2 通过；改动 ⊆ P1 白名单（含登记后的 `Base.astro` 文案行、review 行若改） | ☐ |
| P1-02 | 源码句式扫描 | §4.1；审计 §5.1 | 输出 `CLEAN`，或仅剩已登记且报告中说明原因的「真实操作顺序」命中（如 D1–D14、方法/语义步骤）；无未登记命中 | ☐ |
| P1-03 | 源码口径复读扫描 | §4.1；审计 §5.2 | 输出 `CLEAN`（含 `WEB_NAV` 描述、`Base.astro` 页脚 tagline） | ☐ |
| P1-04 | 组件内单行文案 | §4.1 | `SelectorConsole.tsx:669`、`CompareTable.tsx:319-321`、`lib/selector.ts:403` 的 R1 命中清零；三个文件 `git diff` 只含文案行，逻辑零改动（行数核对写入报告） | ☐ |
| P1-05 | 构建后 27 页句式扫描 | §4.2 第一条 | 仅输出 `done`（基线：13 页 21 条命中） | ☐ |
| P1-06 | 构建后口径复读扫描 | §4.2 第二条 | 仅输出 `done`（基线几乎每页命中；页脚 tagline / 导航 desc / 页面正文均已清理） | ☐ |
| P1-07 | 详情页营销/口径噪音 | §4.3 ① | `detail pages 427 | hits 0 []`（基线 1062 命中；含 `>数据口径<`、`缺失显示`、coupon/tags 营销串） | ☐ |
| P1-08 | 详情页重复中文标签 | §4.3 ② | `detail pages 427 | dup pages 0 []`（基线 26 页 84 对；规则 a/b/c 见计划 §4 P1-C） | ☐ |
| P1-09 | 口径链接与三分组 | §4.3 ③ | `missing link 0 []`、`missing groups 0 []`（基线 427 / 419）；`口径说明 ↗` 链接指向 `/semantics.html` | ☐ |
| P1-10 | 规格行数守恒 | §4.3 ④ | `total dt rows 4924`（= 5062 − 84 重复 − 54 coupon/tags）；若结构改动则附等价逐页对照；`N 项有值 · M 项为 null` 计数随行数更新且合理 | ☐ |
| P1-11 | 人工必看 9 页 | §4.3 人工清单 | `adi-max17048g-t10`、`hobbywing-xrotor-2207-5sl-1980kv`、`qmini`、`huashuo0804-t5450ddar`、`infinite-future-robomaster-c`、`oneasone-lm5148-48v-24v`、`damiao-dm-mc-board02`、`dji-robomaster-c`、`unitree-l2`：无第二个「工作电压」类重复行；coupon/tags 不进参数表；`jlc_library` 仍以「基础库（浅绿）/扩展库（灰）」标签可见；`price_tiers` 阶梯表、库存/交期/资料/仓库链接仍在；空组不渲染；底部「数据口径」卡消失；口径规则只在 `/method`、`/semantics` | ☐ |
| P1-12 | 数据契约不变 | §4.4 | `catalog identical True`；`specs.coupon/tags` 等数据字段未被删除；`packages/content` 的 `SPEC_LABELS` 条目保留 | ☐ |
| P1-13 | 浏览器交互冒烟 | §4.5 | 3 样本页 + `huashuo0804-tps5450ddar` 桌面/移动可读不溢出；「加入对比」写 `rw-compare` 并跳 `/compare.html`，满 4 给上限提示；MJCF/URDF/JSON 复制显示「已复制」，`<details>` 可展开；资料链接可点；`口径说明 ↗` 可达；`/en/` 7 页 200 无 404；`/learn/` 无 `教程库 / Library` 双语 kicker | ☐ |
| P1-14 | 豁免页未被误改 | §4.5；计划 §3.4 | `/method.html`、`/semantics.html`、`/notice.html` 口径正文仍在；`content/notice/notice.md`、`content/learn/**`（除 PRE-7 确认改动）、`content/competitions/*.md`（除 `hardware.md`）无 diff | ☐ |
| P1-15 | 通用门禁与回归 | §2.1–§2.4；§3 复跑 | 构建 771/811/720/91；路由 `removed: NONE` / `added: NONE`；生成物 `changed: []`；P0 的旧色/ios/壳层/看板娘静态检查保持通过；无新套话（R6 词表 0 命中）、无新增特效 | ☐ |
| P1-16 | 报告与签署 | §7；本文件 §8 | `phase-P1.report.md` 完整（含豁免/真实顺序命中逐条说明）；§8 P1 行签署「通过」 | ☐ |

**不通过处理**：同 P0（回滚文档 §5.1 / §5.2；P1 分支从 `refactor/p0-theme` 验收 tip 重建）。

---

## 5. P2 验收清单（首页 4 块 + 目录表格视图，分支 `refactor/p2-layout`）

**入口条件**：P1 在 §8 已签署「通过」；分支从 `refactor/p1-copy` 验收 tip 切出；`phase-P2.changes.txt` = CSV 中 P2 行（`CatalogExplorer.tsx`、`partFacts.ts`、`PartTable.tsx` new）+ P1/P2 行的 P2 部分（`index.astro`、`catalog.astro`、`packages/content/src/index.ts` 的 `LAYERS`）+ 若 P1 未完成的 `builds.astro`/`GroupPage.astro`/`competitions.astro` 装饰清理。

| 编号 | 验收项 | 方法（验证文档） | 期望 / 通过标准 | 结果（执行时填） |
|---|---|---|---|---|
| P2-01 | 分支、白名单 | §2.4 | G1 + G2 通过；改动 ⊆ P2 白名单；`lib/catalog.ts`、`lib/utils.ts`、`lib/selector.ts`、`lib/mjcf.ts`、`RatingSummary.tsx`、`EquipmentExplorer.tsx`、`pages/parts/**`、`search-index.json.ts` 无 diff | ☐ |
| P2-02 | 首页结构与文案断言 | §5.1 | `h1` 为定稿短标题（不含「（内测）」）；`search: True`；`gone` 全 True（`从哪进去/怎么用本站/值得先看/4 层 + 1 大脑/系统集成·大脑`）；`stats` 全 True（`352/75/42/234/data-v2026.12.8`）；`h2` 列表只对应 4 个区块；无 `01–04` 装饰编号；对 `index` 复跑 §4.2 句式/口径扫描无命中 | ☐ |
| P2-03 | 首页统计来源核对 | 源码 diff 审阅 | 统计数字由 `catalog.count − equipmentCount`、`suppliers.json.count`、`robots.json`、`dataVersion` 等构建期数据得出，不是手写死值；与 `catalog.json`、`site-meta.json` 一致 | ☐ |
| P2-04 | 首页 4 块目视 | §5.1 | 桌面 + 移动：① 紧凑 hero（≤340px、搜索框、`进入部件库`、`选型台（试验版）`）② 品类矩阵（灰底）③ 常用部件速览（每卡 ≤4 参数 + 价格）④ 社区/FAQ 区（2 个 Issue 入口 + `/submit.html`）；白/灰交替区块正常 | ☐ |
| P2-05 | 目录页 / 表格视图 | §5.2 第 1–3、6 步 | 默认视图正常；切换表格视图出现列（型号/厂商/品类/关键参数/价格/评分/操作）且表头排序复用现有 `sortField/sortDir` 结果与旧下拉一致；搜索、品类 `?category=`、`offer=1`、`build=1`、`r=key:lo~hi`、品牌、子类、排序、清空、加载更多（PAGE=24）逐个通过；移动端表格横滚不撑破 | ☐ |
| P2-06 | 对比托盘（两种视图） | §5.2 第 4–5 步 | 卡片/表格勾选一致；`localStorage['rw-compare']` 一致；满 4 再选第 5 个给上限提示；`去对比` 跳 `/compare.html`；切视图不改筛选/分页/对比 state | ☐ |
| P2-07 | 卡片视图与 `partFacts` 契约 | §5.2；计划 P2 | 每卡 `partFacts(p)` 截断为 3–4 项且缺失仍 `'—'`；价格/操作区正常；卡片与图片 hover 无位移/缩放；`rounded-xl` 改为令牌圆角；16 个 `EQUIPMENT_FACTS` 未改；`partFacts(p)` 返回结构不变 | ☐ |
| P2-08 | 对比页 | §5.3 | 详情页加入对比 → `/compare.html` 表头/差异高亮/`diffOnly` 正常、URL `?ids=a,b` 同步；直接访问 `?ids=` 可复现且 `rw-compare` 为空时仍按 URL 渲染；第 4 列可加、第 5 列被阻止（MAX=4）；`history.replaceState` 不刷页；加载失败提示仍在；Console 无 error | ☐ |
| P2-09 | 选型台零逻辑改动回归 | §5.4 | 构型/档位/角色出 BOM 与估算；BOM JSON 下载可 `JSON.parse`；CSV 可打开；导入刚导出文件提示「已导入 N 行 BOM」并恢复；坏文件提示「导入失败：不是有效的 RoboWiki BOM JSON。」；分享 `#b=` 新标签还原；MJCF 复制提示「MJCF 已复制」、下载非空、URDF 缺失提示保留；重置恢复默认；`git diff` 仅文案行 | ☐ |
| P2-10 | 通用门禁与全量回归 | §5.5；§2.1–§2.4 | 复跑 §3 与 §4.1–§4.3 保持 0/CLEAN；路由 `removed: NONE` / `added: NONE`；构建 771/811/720/91；生成物 `changed: []` 且 `catalog identical True`；`/builds/amazing-hand.html`、`/equipment.html`、`/materials.html`、`/suppliers.html`、顶部导航与移动菜单无回归 | ☐ |
| P2-11 | 报告与签署 | §7；本文件 §8 | `phase-P2.report.md` 完整；§8 P2 行签署「通过」 | ☐ |

**不通过处理**：同 P0（回滚文档 §5.1 / §5.2；P2 分支从 `refactor/p1-copy` 验收 tip 重建）。

---

## 6. P3 验收清单（硬件 API、llms.txt、`/circuits/`，分支 `refactor/p3-hardware-api`）

**入口条件**：P2 在 §8 已签署「通过」；**PRE-1 必须已关闭**（`data.lock.json` = `data-v2026.12.8` / parts 427，否则 `pipeline build` 会生成 417 条导致全部统计失败）；PRE-6（生成物入库策略）已确认；分支从 `refactor/p2-layout` 验收 tip 切出。

`phase-P3.changes.txt` = CSV 中 P3 行（5 modify + 7 new + 1 external 仅登记）+ **电路内容文件** `apps/web/src/content/circuits/*.md`（首批 5 个模块，同目录 `README.md` 已列；按 `apps/web/src/content/circuits/**` 登记为新增行）。

| 编号 | 验收项 | 方法（验证文档） | 期望 / 通过标准 | 结果（执行时填） |
|---|---|---|---|---|
| P3-01 | 数据锁前置检查 | §6.1 第 1 步 | `data.lock.json` 输出 `data-v2026.12.8` 且 `counts.parts == 427`；否则停止 P3 | ☐ |
| P3-02 | P3 前快照 + pipeline | §2.1；§6.1 第 2–4 步 | `generated-P3-before-sha256.json` 已存；`python -m pipeline validate` 0 错误；`python -m pipeline build` 输出含 427 条；随后 `astro build` 退出码 0 | ☐ |
| P3-03 | 生成物变化范围 | §2.1、§6.1 第 4 步 | 对比 P3-before：仅 `apps/web/public/llms.txt`、`apps/web/public/api/v1/**`、`apps/web/public/llms-hardware.txt` 及（若变）`catalog.json` 的 `generated_at`；其它 `public/*.json`、`src/data/*.json` 逐字节一致 | ☐ |
| P3-04 | 生成物入库边界 | §6.1 第 5 步 | 按 PRE-6 所选策略：默认 `git status --porcelain` 不出现 `public/api/`、`llms-hardware.txt`、`llms.txt`（`.gitignore` 已加规则）；若选提交策略则 PR 只含预期生成 JSON 且无其它噪音 | ☐ |
| P3-05 | `/api/v1/semantics` 修复 | §6.2 | `api exists True | old exists True`；`same bytes True`；`version 1.2.0`；`semantics.html` 与 `sources.html` 均 `json-link True | bare-link False`；preview 下 `/api/v1/semantics.json` 200 可解析、`/semantics.json` 仍 200、页面链接点击直达 JSON | ☐ |
| P3-06 | `llms.txt` 口径 | §6.3 | `bad 427 parts: []`；`good stats: True`（`352 个部件`、`75 台设备`、`427 条目`）；`preachy: []`（`不猜/不卖零件/不收佣金/不是 0/缺失写` 全无）；URL `missing 0 []`；头部与「机器可读数据」新增 `api/v1/semantics.json` 与 `api/v1/hardware/index.json` 链接 | ☐ |
| P3-07 | 硬件导出 JSON | §6.4 | `index.json` 含 `meta`（`data_version`/`generated_at`/`schema_version`）与 `counts`；`categories` 覆盖 `dcdc, ldo, mcu, mosfet, transceiver, sense_protect, connector`；`missing files []`；各类目 `len(items) == count`；10 个文件全部存在（空类目 `mcu/mosfet/sense_protect` 也有 `items: []`）；参考计数 `dcdc 9 / ldo 6 / transceiver 1 / connector 24`（若数据仓有增补按当次统计记录）；数值字段非数值 0；`dcdc` 条目 id 全在 `catalog.json`；`circuits.json`、`rules.json` 存在可解析；`llms-hardware.txt` 5 个链接全 True；抽查 1 条 dcdc 与 `catalog.json` 原始 `specs` 数值一致；营销字段（coupon/tags）不进导出 | ☐ |
| P3-08 | `/circuits/` 页面 | §6.5 | `circuits/index.html` 存在（`index True`）；详情页 ≥1（计划首批 5 个）；每页 5 段固定结构标题齐全（适用边界 / 核心器件与外围计算 / 推荐 BOM 表 / 关键网络连接约束 / PCB Layout 检查项）；BOM 站内部件链接全部 200；列表→详情可点；移动端不溢出；Console 无 error | ☐ |
| P3-09 | `catalog.json` 兼容 | §6.6 第 1 步 | P3 前后 schema 快照一致：`top` 6 键、`meta` 4 键、`parts 427`、字段 `union` 相同（无字段删除/改名/类型变化）；`git diff` 中未见 `lib/catalog.ts` 等改动 | ☐ |
| P3-10 | 全量回归 | §6.6 第 2–4 步 | 复跑 §3、§4.1–§4.3、§5.5 保持 0/CLEAN；路由 diff `removed: NONE`，`added` 仅新增（`circuits/*`、api 产物等，逐条列出）；浏览器回归首页/详情/对比/选型台（导出/导入/分享）通过；`/api/v1/hardware/index.json` 直接访问 200 | ☐ |
| P3-11 | 外部数据仓事项状态（不阻塞上线） | 计划 P3-C 第 4 点 | 报告记录：`adi-max3051`、`mps-mp5048`、`ti-tps54560`、`ti-ina240` 的 `lcsc_part/jlc_library` 补全进度；`specs.coupon/tags` 清理或导出层过滤已生效；本仓未改动 `D:\ROBOSelect\RoboWiki` | ☐ |
| P3-12 | 报告与签署 | §7；本文件 §8 | `phase-P3.report.md` 完整；§8 P3 行签署「通过」 | ☐ |

**不通过处理**：同 P0（回滚文档 §5.1 / §5.2；P3 分支从 `refactor/p2-layout` 验收 tip 重建）。若误跑 pipeline 破坏生成物：按回滚文档 §5.4 第 3 步用 `.data/robowiki-data-v2026.12.8.tar.gz` 重跑恢复后再 `astro build`。

---

## 7. 阶段报告模板（`docs/refactor-prep/phase-Pn.report.md`）

每阶段复制一份，按实填；正文里所有命令输出用代码块贴原文（不要只写「通过」）。

```markdown
# 阶段 Pn 验收报告（<阶段名>）

- 阶段分支：refactor/pN-xxx
- 基线 tag：backup/pre-refactor-20261218（d979da6）
- 本阶段 HEAD：<git rev-parse HEAD>
- 执行日期 / 执行人：
- 拟改清单：docs/refactor-prep/phase-Pn.changes.txt（人工确认时间/方式：）

## 1. 改动边界
- git diff --stat（原文）
- 白名单比对输出：extra: []
- 生成物快照对比：changed: []
- 路由 diff：removed: NONE / added: NONE（或列出新增）
- PROTECT 哈希核对：mismatch（仅列出预期已改文件）

## 2. 构建
- astro build 输出末 5 行 + 退出码
- html/rendered/redirect 计数

## 3. 验收清单结果
| 编号 | 期望 | 实际（贴命令关键输出） | 通过 |
|---|---|---|---|
| Pn-01 | ... | ... | ✅/❌ |

## 4. 浏览器冒烟记录（文字，不存本地截图）
| 页面/URL | 视口 | 操作 | 期望 | 实际 |
|---|---|---|---|---|

## 5. 例外与豁免（逐条说明原因）
- 真实操作顺序命中（R1）：
- 豁免文件：
- 回退方案（如字体）：
- 本次选择（如主色方案 A/B、P3 入库策略）：

## 6. 失败项与回滚（如有）
- 失败命令 / 原因 / 处理（回滚文档 §5 级别）：

## 7. 结论
- 通过 / 不通过：
- 验收人 / 日期：
```

---

## 8. 最终签署表与整体验收

### 8.1 分阶段签署表（每阶段结束后填写，未签不进入下一阶段）

| 阶段 | 分支 | HEAD SHA | 验收人 | 日期 | 结论（通过 / 不通过） | 备注（例外/偏差） |
|---|---|---|---|---|---|---|
| P0 主题令牌与壳层 | `refactor/p0-theme` | | | | | |
| P1 文案去 AI 味 + 详情页去噪 | `refactor/p1-copy` | | | | | |
| P2 首页与目录版式 | `refactor/p2-layout` | | | | | |
| P3 硬件检索与 API | `refactor/p3-hardware-api` | | | | | |
| **整体验收（P0–P3 全部通过后）** | — | | | | | |

### 8.2 整体验收（P3 签署通过后逐项勾）

| 编号 | 总验收项 | 通过标准 | 结果 |
|---|---|---|---|
| A-01 | `main` 未被直接修改 | `git log main` 无 P0–P3 提交；改动全部在 `refactor/*` 分支（后续合入经 PR 由维护者执行） | ☐ |
| A-02 | 无推送 / 无部署 | 全程未 `git push`、未建远端分支、未触发任何发布；本地 tag 仅在本地 | ☐ |
| A-03 | 路由只增不减 | 四个阶段全部路由 diff `removed: NONE`；新增仅 `circuits/*`（及 api 产物）且逐条列出 | ☐ |
| A-04 | `catalog.json` 字段兼容 | P3 后 schema 快照（top/meta/union/parts 427）与基线一致；前端读取（`lib/catalog.ts`）未改 | ☐ |
| A-05 | 受保护交互全通 | 全站搜索、部件库筛选/排序/参数范围/分页、对比（`rw-compare`、MAX 4、`?ids=`）、选型台（BOM JSON/CSV/导入/分享 `#b=`/MJCF/重置）、详情页评分/GitHub issue 搜索链接/对比/仿真复制、Issue 模板与 `/submit.html` 链接均通过 P1/P2/P3 回归 | ☐ |
| A-06 | 看板娘资产与许可 | `public/vendor/ds-pet/**` 全部文件哈希与清单一致；`LICENSE`、`NOTICE.md` 未被删改；默认不加载、开关可启用 | ☐ |
| A-07 | 依赖与框架 | `package.json`、`pnpm-lock.yaml`、`astro.config.mjs` 无 diff；未引入新前端框架/重型 UI 库 | ☐ |
| A-08 | 文案红线 | 最终构建复跑 R1–R7 与口径重复扫描：0 命中（豁免页/真实顺序命中已登记）；人工通读首页、目录、详情、对比、选型台、`/en/` 无新套话 | ☐ |
| A-09 | 口径与噪音终极状态 | 详情页噪音 0、重复标签 0、`口径说明` 缺失 0、分组缺失 0、`dt` 行数 4924；`/api/v1/semantics.json` 200 且旧 `/semantics.json` 仍在；`llms.txt` 统计 352/75/427 且无说教；hardware JSON 与 `llms-hardware.txt` 可访问；`/circuits/` 可访问 | ☐ |
| A-10 | 数据基线与 CI 一致 | `data.lock.json` = `data-v2026.12.8`（PRE-1 已关闭）；从干净状态按锁文件跑 pipeline 得到的条数与本地一致（427） | ☐ |
| A-11 | 本地未跟踪目录完好 | `clients/`、`wiki/` 未被修改/删除/提交；`docs/refactor-prep/` 全部交付物在库（随阶段分支提交或单独文档提交） | ☐ |
| A-12 | 生成物可恢复 | `generated-baseline-sha256.json`、`generated-P3-before/after-sha256.json`、`routes-Pn-*.txt`、`catalog-schema-before/after.txt` 均已归档在 `docs/refactor-prep/`；回滚文档 §5.4 的恢复路径经实测可用 | ☐ |

### 8.3 最终结论

- 通过（A-01…A-12 全勾 + §8.1 五行均为「通过」）：可请维护者按 PR 流程合入（1 approve + validate/pr-gate，由维护者执行，不由整改执行者推送）。
- 不通过：记录未过项，回到对应阶段按回滚文档 §5 处理，重新走该阶段验收。

---

## 9. 证据与文件索引

**准备阶段交付物（`docs/refactor-prep/`，均未跟踪，待随 P0 首个提交纳入或单独文档提交）：**

| 文件 | 用途 |
|---|---|
| `ROBOWIKI_INCREMENTAL_REFACTOR_PLAN.md` | 基线实测、保护范围、P0–P3 文件清单与改动要点、额外依赖、风险 |
| `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md` | baseline tag、分支模型、白名单闭环、分级回滚命令 |
| `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md` | 14 核心页与补充页文案 Before/After、详情页去重与噪音规则、豁免清单、源码正则 |
| `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv` | 108 行白名单与 SHA256（P0 8+3 / P1 26+2+跨阶段 / P2 2+1 / P3 5+7+external / PROTECT 46） |
| `ROBOWIKI_VALIDATION_AND_SMOKE_PLAN.md` | 每阶段构建、静态断言、正则扫描、浏览器冒烟、JSON/接口校验命令与期望值 |
| `ROBOWIKI_REFACTOR_ACCEPTANCE.md` | 本文件：前置项、通用门禁、P0–P3 验收清单、报告模板、签署表 |
| `catalog-schema-before.txt` | 基线 `catalog.json` 结构快照（验证文档 §6.6 对比用） |

**阶段内将产生的证据文件（执行时填写，非准备阶段产物）：**

| 文件 | 生成时机 | 对应章节 |
|---|---|---|
| `generated-baseline-sha256.json`、`generated-P1/P2/P3-before/after-sha256.json` | 验证文档 §2.1 | G5；P0-11、P1-15、P2-10、P3-03 |
| `routes-Pn-before.txt` / `routes-Pn-after.txt` | 验证文档 §2.2 | G4；各阶段路由于 diff |
| `phase-Pn.changes.txt` / `phase-Pn.actual.txt` | 回滚文档 §4 | G2；各阶段 -01 项 |
| `phase-Pn.report.md` | 本文件 §7 | 各阶段末项；§8 签署依据 |
| `catalog-schema-after.txt` | 验证文档 §6.6 | P3-09 |
