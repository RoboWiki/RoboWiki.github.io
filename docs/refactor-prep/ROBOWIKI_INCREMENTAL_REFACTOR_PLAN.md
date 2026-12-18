# RoboWiki 增量整改计划（P0 → P3）

- 生成日期：2026-12-18
- 仓库：`RoboWiki.github.io`（`D:\ROBOSelect\RoboWiki.github.io`）
- 基线：`main` @ `d979da6402e4c8713c02d93c19d71b8db4bdc946`（工作区干净，仅未跟踪 `clients/`、`wiki/`、本次新增 `docs/refactor-prep/`）
- 阶段性质：**只读扫描 + 整改准备**。本阶段未修改任何业务代码、样式、模板、文案、数据脚本，未删除文件，未提交、未推送、未打 tag、未触发部署。
- 配套文件（同目录）：
  - `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md`
  - `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md`
  - `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv`
  - `ROBOWIKI_VALIDATION_AND_SMOKE_PLAN.md`
  - `ROBOWIKI_REFACTOR_ACCEPTANCE.md`

---

## 0. 执行红线（每个阶段都必须遵守）

1. 不在 `main` 分支直接改代码；每个阶段一条独立分支，逐阶段提交、逐阶段人工确认。
2. 不一次性跨阶段提交；上一阶段验收通过后才创建下一阶段分支。
3. 不删除任何既有 `.html` 路由，不改动 `canonical` / `sitemap` 语义。
4. 不改动 `catalog.json` 既有字段名与类型；P3 只允许**追加**字段/文件。
5. 不引入新的前端框架或重型 UI 组件库（依赖清单 `apps/web/package.json` 保持锁定；`pnpm-lock.yaml` 不动）。
6. 不重绘看板娘立绘，不删除 `apps/web/public/vendor/ds-pet/` 下任何文件；不新增规范外动画、发光渐变、毛玻璃。
7. 改写文案不得引入新套话（`先…再…`、`不是…而是…`、赋能、一站式、全方位、释放潜力、轻松上手等）。
8. 不执行 `git push`、强制覆盖、任何线上部署命令。
9. 每次修改前先重读目标文件（防止编辑器旧缓冲区覆盖磁盘改动）。
10. 每阶段只允许改本计划白名单（`ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv` 中对应 `phase` 行）里的文件。

---

## 1. 本地实测基线（扫描结论）

### 1.1 工具链与构建

| 项目 | 实测值 |
|---|---|
| 站点仓 HEAD | `d979da6`（`main`，工作区唯一未跟踪项为 `clients/`、`wiki/`） |
| 前端框架 | Astro `7.4.5` + React islands `19.3.1` + Tailwind CSS `4.3.4`（`@tailwindcss/vite`） |
| 路由配置 | `output: 'static'`、`build.format: 'file'`、`trailingSlash: 'never'`、`site: https://robowiki.org.cn`（`apps/web/astro.config.mjs`） |
| 包管理 | 根 `package.json` 标注 `pnpm@10.0.0`；本机全局 pnpm `9.15.1`，但 `node_modules` 已就绪，不安装新依赖时不受影响 |
| Node | 系统 Node `v22.12`；本次基线构建用便携 Node `v24.18.0`（`/d/tmp/node-v24.18.0-win-x64`） |
| Python | 仓库虚拟环境 `.venv/Scripts/python.exe`（3.12.13） |
| 基线构建命令 | `cd apps/web && node ./node_modules/astro/bin/astro.mjs build` |
| 基线构建结果 | **退出码 0，771 页，6.21s**；`dist` 内共 811 个 `.html`（含 `public/` 静态页与 `web_export` 跳转页） |
| 构建产物 | `apps/web/dist`（已 gitignore）；`apps/web/src/data/*.json`、`apps/web/public/{catalog,materials,…,llms.txt,semantics.json}`、`apps/web/public/parts`、`share` 均为生成物（gitignore 命中，不入库） |

### 1.2 数据版本实测（⚠ 前置差异）

| 来源 | 值 |
|---|---|
| `data.lock.json`（main 已提交） | `data-v2026.11.12.5`、schema `1.1.0`、parts `417`、ids `978`、assets `712` |
| 本地 `.data/MANIFEST.json` | 2026-12-08 生成、parts `427`（含 75 设备 = 352 部件）、ids `988`、assets `722`、semantics `1.2.0` |
| `apps/web/src/data/site-meta.json` | `data-v2026.12.8` |
| `apps/web/public/catalog.json` `meta` | `record_count: 427`、`generated_at: 2026-12-08T15:03:48Z`、`source_commit: d979da6` |
| 首页/规格书引用数字 | `352 部件 · 75 设备 · 42 方案 · 234 采购渠道 · data-v2026.12.8` |

**结论**：当前 `main` 上 `data.lock.json` 仍锁在 `v2026.11.12.5`，而本地 `.data/` 与已生成产物是 `v2026.12.8`。CI（`.github/workflows/pages.yml`）按 `data.lock.json` 下载 release，因此从干净状态跑 `python -m pipeline build` 会得到 417 条（非 427）。这属于**前置问题**：启动 P0 前需确认以 `data-v2026.12.8` 为基线并更新 `data.lock.json`（或合并对应数据锁 PR），否则 P1 文案表里的 352/75/427 数字与 CI 产物不一致。详见 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` §1。

### 1.3 主题与全局壳层实测

- `--rw-*` 令牌**唯一总源**：`packages/tokens/src/tokens.css`（由 `apps/web/src/styles/global.css` `@import "@robowiki/tokens/tokens.css"` 引入；`@theme` 再映射为 Tailwind 工具类）。
  - 现状：青碧暖纸主题（`--rw-bg:#f5f1e8`、`--rw-primary:#0e7a6d`、`--rw-surface:#fdfbf6`、`--rw-grid-line: rgb(14 122 109 / 0.03)`）；含 `[data-theme="dark"]`、`[data-theme="ios"]`、`.dark[data-theme="ios-dark"]` 三套覆盖块；末尾还有 `[data-theme="light"],[data-theme="dark"]` 大字号/字体覆盖块（Trebuchet MS、圆角 6/10/14/18、字号整体 +1px）；保留 `page` 选择器注释（兼容旧小程序默认令牌）。
  - 多色 layer 色：mech `#7c3aed` / hw `#0e7490` / emb `#0f766e` / elec `#0e7490` / algo `#b45309` / sys `#1d4ed8`（深浅各一套）。
  - 圆角：`4 / 8 / 12 / 16 / 999` px（末尾覆盖为 `6 / 10 / 14 / 18`）。
- 全站壳层：`apps/web/src/layouts/Base.astro`
  - 反向 FOUC 内联脚本（L118-143）：`KEY='rw-theme'`、`modes=['light','dark','ios','ios-dark']`，含 legacy 映射（`warm/test/system/contrast`→light、`test-dark`→dark），挂 `window.__rwTheme`。
  - 顶栏 4 选项下拉 `<details class="theme-menu">`（L228-254），色块写死在 `themeOptions`（L33-38）：`#0e7a6d / #45d6b8 / #f2f2f7 / #000000`。
  - L144 始终加载 `<script src={withBase('/vendor/ds-pet/mount.js')} defer>`；`<SitePet />` L362。
  - 页脚 L322-360（tagline L337 含「不卖零件、不收佣金」）。
- 网格背景：`apps/web/src/styles/global.css` L538-549 对 `[data-theme="light"] body` / `.dark[data-theme="dark"] body` 铺设 `--rw-grid-line` 网格；另 `index.astro:67`、`404.astro:80` 有 inline 网格 + `mask-image ... #000`。
- 硬编码色：`tokens.css`+`global.css` 共 108 处 hex；其中 `global.css` L81-82、L431-432 与 `Prose.astro` L99-100 写死 `#0b1220/#e2e8f0`（代码块）。
- 字体：当前无 Outfit/Inter 本地字体文件，无 `@font-face`/preload；`font-display` 变量不存在。
- 看板娘：`apps/web/src/components/pets/SitePet.astro` 默认桌面展示（L262-265：仅 `rw-guide-hidden === '1'` 时收起；移动端首访收为标签）；`loadPet()` L196-242 动态挂载。素材在 `apps/web/public/vendor/ds-pet/`（`mount.js`、`web/jingjing-pet.js`、`shared/motion.js`、`codex/jingjing-spritesheet.{webp,png}`、`LICENSE`、`NOTICE.md`）。
- 圆角/动效细节：`global.css` `.chip`、`.tier`、`.theme-dot` 等 `border-radius: 999px`；`components/ui/badge.tsx:6` `rounded-full`；`GroupPage.astro:43/46`、`CatalogExplorer.tsx` 卡片 hover `-translate-y-0.5` / `scale-[1.03]`；`builds.astro:92` 有 `blur-3xl` 装饰光斑。

### 1.4 文案与详情页噪音实测（摘要）

- 14 个核心页面的 h1 / 副标题 / 区块标题几乎都命中「先…再…」「不是…而是…」或说教句式，逐条 Before/After 见 `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md`。
- 口径/免责复读出现在：首页 FAQ 1/4、首页 footnote、catalog 副标题、equipment 副标题、materials 副标题、PartDetail 底部「数据口径」卡、PartDetail 优惠卡注记、Base 页脚、404 页脚、CompareTable 底部、SelectorConsole 提示等。
- 装饰性 `01/02/03/04` 编号：`packages/content/src/index.ts` `LAYERS[].index`、`index.astro` L152、`method.astro` L60/69/88/119/149/180/196/245、`semantics.astro` L69/78/89/129/161/312、`competitions.astro` L89/116/153、`sources.astro` L81/97/115/129/150/223。真实顺序（D1–D14 学习路径、方法步骤）保留。
- 强制双语 kicker：`builds.astro:94`、`materials.astro:76`、`tools.astro:53`、`compare.astro:28`（`Compare`）、`learn/_GuideLanding.astro:73`。`suppliers.astro:111` 只有中文、`method.astro:48`/`semantics.astro:48`/`sources.astro:62` 为中文 kicker，按 spec 统一保留中文单语。
- PartDetail（`apps/web/src/components/parts/PartDetail.astro`）：
  - `toSpecRows()` L115-156 会把 `specs.params`（中文键扁平对象）拆成行，同时顶层同义字段（如 `voltage_in`）又各占一行 → 实测 72 条含 `params` 的部件里有 **23 条（chip 20 + open_hw 3）** 出现重复参数行；重复键对统计：工作电压↔voltage_in ×18、输出电流↔current_out ×16、输出电压↔voltage_out ×14、功能类型↔function_type ×7、输出极性↔polarity ×6 等。
  - LCSC 营销字段：`specs.coupon`（27 条部件有值，`下单最高92折`×27、`运9元运费券`×22、`商满16-15`×5、`9.8折近30天最低价`×1、`返11%/14%` 各 1）与 `specs.tags`（27 条有值，`SMT补贴`×27、`私有库`×27、`下单最高92折`×27、`运9元运费券`×22、`近30天最低价`×13、`商满16-15`×5、`RoHS`×2 等）会被 `SPEC_LABELS` 的 `coupon: ['优惠券 / 标签']`、`tags: ['标签']` 渲染成参数行。
  - 底部「数据口径」卡（L500-510）+ 优惠卡注记（L343）+ 规格表头 `{missing} 项为 null`（L417）为重复免责说明。
  - 芯片数据完整度：`category=chip` 共 **24** 条，其中 **20** 条有 `lcsc_part`/`jlc_library`，**4** 条两者皆缺：`adi-max3051`（ADI MAX3051）、`mps-mp5048`（MPS MP5048）、`ti-tps54560`（TI TPS54560）、`ti-ina240`（TI INA240）。`jlc_library` 分布：扩展库 19、基础库 1、缺失 4。
  - 示例样本：`jlc-c2682616` / slug `adi-max17048g-t10`（`specs.params` 4 键全部与顶层重复 + `coupon` 3 项 + `tags` 5 项）。

### 1.5 数据接口与 P3 缺口实测

- `apps/web/public/semantics.json` 存在（version `1.2.0`，顶层键：`version / note / field_semantics(47) / red_lines(6) / conversions(6) / comparability(4) / supplier_questions(7) / trinary(3)`），但**没有** `public/api/` 目录；静态托管无重写规则 → 页面链接 `/api/v1/semantics` 实测 404。
- 死链位置（3 处页面 + 1 处英文待核）：`apps/web/src/pages/semantics.astro:53`、`:298`，`apps/web/src/pages/sources.astro:230`（均写 `withBase('/api/v1/semantics')`，无 `.json` 后缀）。
- `pipeline/build_site.py` `write_llms_txt()`（L821-1028）：
  - L875-885 头部同时写了 `{n_parts}` 与 `{n_equip}`；
  - L889 `全部 {len(rows)} 个部件的结构化数据`、L904-905 `（{len(rows)} 件…` 把 427（含 75 设备）标成「个部件/件」→ 与头部及首页统计不一致；缺少「共 427 条目」表述。
- 硬件导出数据源：`.data/data/catalog/{chip,connector,open_hw,...}`（按厂商分文件，每文件是部件 JSON 数组）；`chip` 子类分布：`dcdc` 9、`ldo` 6、`battery` 2、`vref` 2、`transceiver` 1、`pwr_switch` 1、`pmic` 1、`supervisor` 1、`current` 1；`chip` 的 specs 字段并集 33 个（`package, lcsc_part, jlc_library, params, price_tiers, price_lead, stock, lead_time, coupon, tags, doc_pdf, doc_url, fetched_at, voltage_in, voltage_out, current_out, freq, ...`）。`mcu/mosfet/transceiver/sense_protect` 等品类目录目前没有或只有 1 条 → P3 的导出脚本必须允许空类目（输出空数组 + `count: 0`），不能报错。
- 现有数据流水线：`python -m pipeline validate` / `build`（= `build_site` + `web_export`）/ `all`；`web_export.py` 负责 `public/*.json` → `src/data/*.json` 复制、`semantics.json`/`protocols.json` 双向复制、写 `site-meta.json`、生成旧入口跳转页。生成物在 `.gitignore` 中被忽略（`apps/web/public/*.json` 只匹配一级，`public/api/` 不会被忽略 → P3 需补 `.gitignore` 规则或明确提交生成物）。
- 站内搜索索引由 `apps/web/src/pages/search-index.json.ts`（Astro 静态 endpoint）构建期生成。

---

## 2. P0–P3 总览

| 阶段 | 目标 | 改动文件（详见 CSV） | 进入条件 | 退出条件（摘要） |
|---|---|---|---|---|
| **P0** 主题令牌与全局壳层 | 去暖纸网格/多主题，收敛 light/dark 两态，单按钮切换，字体与 mono/tabular 规范，看板娘默认关闭 | 8 改 + 3 新增字体 | 前置项关闭（data.lock、品牌主色确认） | 构建 0 错；无暖色/网格残留；切换无 FOUC；看板娘默认不加载 |
| **P1** 文案去 AI 味 + 详情页去噪 | 14 个核心页 + 补充页/组件文案按 §4.2 改写；PartDetail 参数去重、过滤营销标签、3 分组、删除底部口径卡 | 核心 14 + 支持 17 + en 7 + 2 待审 | P0 验收通过 | 禁用句式扫描清零（豁免页除外）；抽检 3 个详情页无重复行/无促销标签/无底部口径卡 |
| **P2** 首页与目录版式 | 首页 4 块白灰交替矩阵；删除引导卡与装饰序号/多色标签；目录页头部压缩 + 紧凑表格视图 | 4 改（index/catalog/expander/content）+ 可选新组件 | P1 验收通过 | 首页结构断言通过；搜索/筛选/表格视图/对比/选型台 BOM+MJCF 回归通过 |
| **P3** 硬件检索与 API | `/api/v1/semantics.json` 修复；llms.txt 口径统一；`/api/v1/hardware/*.json` + `/llms-hardware.txt`；`/circuits/` 模板与 `hardware/rules.json` | 6 改 + 7 新 + 外部数据仓清洗 + `.gitignore` | P2 验收通过 | 接口 200 且 JSON 合法；catalog.json 字段兼容；数值可筛选；路由只增不减 |

---

## 3. 受保护范围（任何阶段都不许破坏）

### 3.1 路由与 SEO
- 所有既有 `.html` 路由与 `web_export.py` 生成的旧入口跳转页（`/parts/<cat>/index.html`、`/en/index.html`、`/en/learn/index.html`）；`/start.html`、`/robots.html`、`/software.html`、`/layers/*` 重定向页保留。
- `canonical`、`sitemap-index.xml`/`sitemap-*.xml` 的 URL 规则（`trailingSlash:'never'`、`format:'file'`）；不得把 `.html` 改成目录式或反之。
- 路由清单在每阶段构建后做 before/after 差集，只允许新增（P3 的 `/circuits/`、`/api/v1/*`）。

### 3.2 数据契约
- `apps/web/public/catalog.json` 与 `apps/web/src/data/catalog.json`：既有顶层字段（`id, slug, category, subtype, subtypeLabel, vendor, model, price, image, builds, rating, offers, offer, tauPeak, tauRated, gear, mass, armature, rpm, od, len, soc, npuTops, ramGb, mcu, can, iface, bits, odrHz, fps, depthRange, rangeM, specs, featured, notes`）与 `meta/count/groups/featured/categories` 一个不删、类型不变；P3 只允许**追加**字段与新增 `api/v1/hardware/*` 文件。
- `apps/web/src/lib/catalog.ts` 类型与读取逻辑、`apps/web/src/lib/utils.ts`（`formatPrice` 缺价→"询价"、`bestOfferPrice`、`effectivePrice`、`withBase`、`partHref`）不改语义。
- `apps/web/src/data/*.json` 全部是 pipeline 生成物，不手改。

### 3.3 既有交互
- 全站搜索（`pages/search.astro` + `search-index.json.ts`）。
- 部件库多维筛选/搜索/排序/参数范围/分页（`CatalogExplorer.tsx` 的 `q/cat/openOnly/offerOnly/buildOnly/vendor/subtype/ranges/rangesOpen/sort/picked/compareOpen/limit` 状态与 `RangeFilter.tsx`）；对比托盘 `localStorage['rw-compare']`（最多 4）与 `/compare.html?ids=`（`CompareTable.tsx` 读取 `/catalog.json`）。
- 选型台（`SelectorConsole.tsx` + `lib/selector.ts` + `lib/mjcf.ts`）：模型选择、需求输入、虚拟件/角色推导、BOM JSON 导出、CSV 导出、BOM 导入、分享链接 `#b=<b64url>`、MJCF 生成/复制/下载 XML、重置；`selector-models.json` 数据不动。
- 部件详情：评分/实测（`RatingSummary.tsx`）、GitHub issue 搜索外链、加入对比（`rw-compare`）、仿真参数复制（`data-copy-target`）、资料与仓库链接。
- GitHub Issue 入口：评分/实测/纠错/投稿模板链接（`suggestion.yml`、`article.yml`、`/submit.html`）与 issue 搜索 `is:issue <part.id>` 的 URL 构造不动。
- 看板娘素材与 `mount.js` 接口（`window.__rwPet.mount`）不动，只改默认加载策略。

### 3.4 内容与资产
- `apps/web/src/content/notice/notice.md`（许可/免责正文）、`/method.html` 与 `/semantics.html` 的口径规则正文（文案豁免区）、教程 PDF 与封面、`apps/web/public/competitions/*` 课件、`apps/web/public/docs/*`、`apps/web/public/learn/covers/*` 及其许可。
- `apps/web/public/vendor/ds-pet/*` 全部文件（含 `LICENSE`、`NOTICE.md`、两张 spritesheet）。
- `data.lock.json` 的锁定机制、`.github/workflows/*`、`pipeline/{validate,load,paths,build_share,build_materials,build_robots,build_software,contrib_page}.py`。
- `main` 分支历史：不改写、不 force push、不 rebase 已发布提交。

---

## 4. 分阶段文件清单与改动要点

> 完整 108 行清单（含 size、SHA256、action、notes）见 `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv`。以下按阶段列出「必须改」与「明确不改」。

### P0 主题令牌与全局壳层（分支 `refactor/p0-theme`）

前置：确认品牌主色（方案 A 工程蓝 `--rw-primary:#005aff` / 方案 B 地瓜橙红 `#ff5125`；另一色仅作 `--rw-accent`）。以下按方案 A 默认书写，方案 B 只替换两项色值。

| 文件 | 改动要点 |
|---|---|
| `packages/tokens/src/tokens.css` | 按规范 §2.3 重写浅/深两套语义色（bg/surface/border/ink/primary/accent/success/warning/danger、`--rw-grid-line: transparent`、单色 layer：浅 `#4e5969` / sys `#1d2129`，深 `#9aa4b2` / sys `#e5e9f0`）；圆角 `xs 2 / sm 4 / md 6 / lg 8 / full 4`；阴影 4 档新值；字体：`--rw-font-display: "Outfit","Inter","PingFang SC","Microsoft YaHei",sans-serif`、`--rw-font-sans: "Inter",-apple-system,…`、`--rw-font-mono: "JetBrains Mono",SFMono-Regular,Consolas,…`；**删除** `[data-theme="ios"]` 与 `.dark[data-theme="ios-dark"]` 两块及末尾 `[data-theme="light"],[data-theme="dark"]` 覆盖块（Trebuchet/大字号/改圆角）；保留 `page` 兼容选择器注释与 `.dark` 深色选择器；保留 `--rw-space-*`、`--rw-control-*`、`--rw-focus`、`--rw-dur-*` |
| `apps/web/src/styles/global.css` | `@theme` 映射对齐新令牌（含 `--font-display` 若使用）；**删除** L538-549 body 网格规则；L81-82、L431-432 `#0b1220/#e2e8f0` 改语义变量；`.chip`/`.tier`/`.theme-dot`/range 的 `999px` → 令牌圆角（纯圆点用独立 `border-radius:50%` 或 `rounded-full` 工具类）；`.card-hover:hover` 去掉 `translateY(-1px)`，改为边框高亮 + `--rw-shadow-sm`；driver.js popover 硬编码 `10px` 改 `var(--rw-radius-md)`；删除 `.theme-menu`/`.theme-option`/`.theme-swatch` 旧下拉样式（改为单按钮样式）；L550-553 `letter-spacing: normal` 覆盖按需保留；`h1,h2,h3` 使用 `--rw-font-display` + `letter-spacing:-0.02em`；`.params`/价格/数值使用 mono + `font-variant-numeric: tabular-nums`（`.mono`/`.tabular` 已存在，确保 `tabular` 生效于工具类） |
| `apps/web/src/layouts/Base.astro` | ① 内联脚本：`modes=['light','dark']`；legacy 映射保留并扩充（`ios/warm/test/system/contrast/legacy`→`light`，`ios-dark/test-dark`→`dark`）；`apply(m,persist)` 仍写 `data-theme`、`data-theme-mode`、`.dark` 类、`colorScheme`、localStorage `rw-theme` 与 `rw:themechange` 事件，`window.__rwTheme` 结构不变（`modes/apply/mode`），保证旧脚本/其它页调用兼容；② 顶栏 `<details class="theme-menu">` 4 选项 → 单个 `<button>` 图标按钮（aria-label「切换深色模式/浅色模式」，`aria-pressed` 或 `data-theme-toggle`），点击 `__rwTheme.apply(dark?'light':'dark', true)`；删除 `themeOptions` 与 `[data-theme-option]` 点击处理（L364-398 中相关片段）；③ `<head>` 增加字体：自托管 `/fonts/outfit-latin-{500,600,700}.woff2` 的 `@font-face`（放在 global.css 或 Base `<style>`，`font-display: swap`）+ preload 600/700；④ **移除** L144 无条件 `<script src=…mount.js>`，改为「仅当 `localStorage.getItem('rw-pet') === 'on'` 时动态注入」；⑤ 页脚增加低对比「显示看板娘」开关（`role="switch"`/checkbox，读写 `rw-pet`，切换后动态加载/卸载 `mount.js` 与 `<SitePet />` 挂载点）；⑥ 保留搜索表单、GitHub 链接、提建议入口、移动端导航、SW 注册逻辑 |
| `apps/web/src/components/pets/SitePet.astro` | 默认不挂载：仅在 `localStorage.getItem('rw-pet') === 'on'` 时执行 `loadPet()` 并显示 dock；移除「桌面默认出窝/移动端默认标签」逻辑（L256-266 改为默认 `hidden`）；监听页脚开关自定义事件或 `storage` 事件以即时显示/收起；保留 `mount.js` 使用方式、shadow style、driver.js 提示逻辑（不重绘、不改素材） |
| `apps/web/src/layouts/Prose.astro` | L99-100 `pre` 背景/前景改 `var(--rw-surface-2)`/`var(--rw-ink)`（或新语义 `--rw-code-bg/--rw-code-ink`，需在 tokens.css 定义） |
| `apps/web/src/components/ui/badge.tsx` | `rounded-full` → `rounded-full` 之外用 `rounded-[var(--rw-radius-full)]`（P0 后 `--rw-radius-full` 为 4px；或直接 `rounded` 遵循令牌）；标签最小化样式 |
| `apps/web/src/components/parts/GroupPage.astro` | L43 `group-hover:-translate-y-0.5`、L46 `group-hover:scale-[1.03]` 去掉；卡片边框/阴影令牌化；胶囊 `rounded-full` → 令牌圆角 |
| `apps/web/public/sw.js` | `CACHE` 名 `robowiki-v2` → `robowiki-v3`（确保旧 CSS/字体缓存失效）；precache 逻辑与 `/api/` 跳过规则不动 |
| `apps/web/public/fonts/outfit-latin-{500,600,700}.woff2` | **新增**（OFL 许可，来自 Google Fonts 官方 woff2 或 `@fontsource/outfit` 的 latin 子集，仅自托管 3 个字重；若暂不下载，Base.astro 改用 `<link rel="preconnect">` + Google Fonts CSS 并回退系统字体，不得引入构建依赖） |

明确不改：`apps/web/astro.config.mjs`、`package.json`、`SelectSite` 以外的看板娘素材、`data.lock.json`、任何页面正文（P1 才动）。

P0 文案附带：`Base.astro:337` 页脚 tagline 中「不卖零件、不收佣金」可留到 P1 统一处理（若 P0 顺手改，需按 P1 白名单记录）。

---

### P1 文案去 AI 味 + PartDetail 噪音清理（分支 `refactor/p1-copy`）

#### P1-A 核心 14 页（Before/After 逐条见 `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md`）

1. `apps/web/src/pages/index.astro`
2. `apps/web/src/pages/catalog.astro`
3. `apps/web/src/pages/selector.astro`
4. `apps/web/src/pages/builds.astro`
5. `apps/web/src/pages/equipment.astro`
6. `apps/web/src/pages/materials.astro`
7. `apps/web/src/pages/suppliers.astro`
8. `apps/web/src/pages/tools.astro`
9. `apps/web/src/pages/open.astro`
10. `apps/web/src/pages/method.astro`
11. `apps/web/src/pages/semantics.astro`
12. `apps/web/src/pages/paths/electrical-14d.astro`
13. `apps/web/src/content/competitions/hardware.md`
14. `apps/web/src/components/parts/PartDetail.astro`

#### P1-B 共享文案与补充页面（扫描到同样句式，纳入 P1 白名单）

- `packages/content/src/index.ts`：`WEB_NAV` 描述（`catalog.desc` L39「参数带来源，缺失写 null」→ 事实型短句；`suppliers.desc` L53「按加工品类找店，先看有没有坑」→「按加工品类与采购目的筛选」；`home.desc` L18、`builds.desc` L46 等顺手校对）；`POSITIONING` L108-112 对齐 spec §4.2 首页定位句；P2 再处理 `LAYERS[].index`（`'01'..'04','★'`）与 `tone`。
- `apps/web/src/pages/404.astro`（L123 页脚复读）、`contributors.astro`（L34 h1）、`competitions.astro`（L74 h1；装饰序号 01/02/03 在 P2 去）、`compare.astro`（L28 kicker、L31 简介）、`submit.astro`（L44 h1 保留事实、L45-48 简介）、`sources.astro`（L62-63 kicker/h1；L230 API 链接在 P3 改）。
- 组件内单行文案：`SelectorConsole.tsx:669`（仅改 `先在…再按…` 一句，逻辑零改动）、`CompareTable.tsx:319-321`（仅改一句）、`lib/selector.ts:403`（仅改一条 advice 文案）。
- `apps/web/src/lib/site-tips.ts`（看板娘 tips/reactions，逐条人工复核，默认不挂载后优先级低）。
- `apps/web/src/pages/learn/_GuideLanding.astro:73`（`教程库 / Library` 去双语 kicker；h1/p 复核）。
- `/en/` 子集（7 页）：`pages/en/{index,catalog,suppliers,contributors,semantics,sources}.astro`、`pages/en/learn/index.astro`；修 `hover:bg-slate-700`、`bg-white`/`rounded-xl`，英文文案同步事实型（不要求逐字翻译中文改写）。
- 待人工确认（`action=review`，不强制）：`apps/web/src/content/learn/index.md`（L15-16 教程库落地页）、`apps/web/src/content/learn/lightweight-design.md:3`（课件原名「先砍结构、再减材料」建议保留）。

#### P1-C PartDetail 去噪规则（`apps/web/src/components/parts/PartDetail.astro`，必要时辅以 `packages/content/src/index.ts`）

1. **参数去重（渲染层，不改数据；按渲染后中文标签验收，实测见审计文档 §3.1）**
   - 规则 a：`toSpecRows()` 展开 `specs.params` 时，若 `specs` 顶层存在标量字段值（字符串化）与之相等且键不同，则**跳过该 params 行**（实测 20 个 chip 页共 77 对）。
   - 规则 b：params 子键的中文标签（去空白）与任一顶层行标签相同（即使值不同）→ 跳过该 params 行（实测 3 页 4 对：`open_hw/huashuo0804-tps5450ddar` 接口/保护、`open_hw/infinite-future-robomaster-c` CAN、`open_hw/oneasone-lm5148-48v-24v` 重量；被隐藏的 params 文本更详细时，把完整文本回填数据仓顶层字段，不在网页并列）。
   - 规则 c：两个顶层 key 映射到同一中文标签 → 只保留先出现的一行（实测 3 页 3 对：`dims`/`size_mm` ×2、`temp_range`/`temp_range_C` ×1，先出现者均为规范键）。
   - 无碰撞的 params 子键照常显示（如 `imu.params` 的「加速度计轴向」等），按小号灰色 key 处理。
   - 顶层字段标签由 `semantics.json.field_semantics` 优先，`@robowiki/content` `SPEC_LABELS` 兜底；`voltage_in` → 「工作电压」只需出现一次。
   - 验收基线：427 个详情页规格区重复中文标签 = 26 页 84 对 → 必须清零（扫描命令见验证文档 §4.3）。
2. **过滤采购/营销噪音（渲染层）**
   - 新增 `NOISE_SPEC_KEYS = new Set(['coupon', 'tags'])` 永不进参数表/分组；同时从 `packages/content/src/index.ts` 的 `SPEC_LABELS` 移除或保留但不被引用（推荐保留 map 条目避免其它引用破坏）。
   - 即使数据里出现其它营销字符串（匹配 `(运费券|满\d+-\d+|最高\d+折|近30天最低价|补贴|返\d+%|下单.*折|包邮)`）也不得渲染到参数区；`tags` 中仅「RoHS」等信息性标签可按需进「认证/合规」文本行（可选，默认隐藏全部 tags 最稳）。
   - 数据字段本身保留在 `catalog.json` 与 `specs` 里，不删数据；「嘉立创基础库/扩展库」信息只用 `jlc_library` 字段展示为标签（基础库浅绿，扩展库中性灰；规范只允许这一个语义色标签）。
3. **参数三分组**（在 `公开参数` 区块内按组渲染，组内按现有 `toSpecRows` 顺序，空组不渲染）
   - 组 1 **核心电气 / 机械参数**：`tau_peak_Nm, tau_rated_Nm, gear, mass_kg, voltage_V, kv, max_thrust_g, power_w, weight_g, speed_rated_rpm, range_m, fps, od_mm, l_mm, soc, npu_tops, ram_gb, voltage_in, voltage_out, current_out, freq, v_float, charge_current, channels, accuracy, …`（其余未归类标量字段兜底进此组）。
   - 组 2 **封装与接口**：`package, interface, connector, connector_wire, can, iface, mcu, bits, odr_hz, depth_range_m, form_factor, connectors, comm_upper, logic, polarity, output_type, function_type, switch_type, features, dims, cpu, cores, clock_mhz, control_range_m` 等连接/封装/协议字段。
   - 组 3 **采购与资料**：保留 `lcsc_part, jlc_library, package(不重复), stock, price_tiers(表格), lead_time, doc_pdf, doc_url, repo_urls, urdf_urls, repo_license`；`price_tiers` 以阶梯表渲染；`doc_*`/`repo_*` 链接保留在「资料与仓库」区块（现 L456-480）。
   - 分组映射表放在 `PartDetail.astro` 顶部常量或 `packages/content/src/index.ts`，**以 key 集合为准、未知 key 兜底组 1**，保证没有字段丢失。
4. **删除底部「数据口径」卡（L500-510）**
   - 在页头卡片右上角（`header.card` 内、`data-guide="part-badges"` 行右侧或标题行右侧）加一个 `口径说明 ↗` 链接（`href={withBase('/semantics.html')}`，可加 title「字段定义与缺失值含义」）；如希望同时指向方法页，`/method.html` 仍可从全站导航到达。
   - 规格表头保留 `N 项有值 · M 项为 null`（事实计数，非说教）；`L343` 优惠注记精简为「资格与截止时间以下单页面为准。」并去掉「本站不卖货、不收佣金」（已在页脚）。
   - 精简 `L380-384` 仿真卡提示中与 `specs` 重复的说明（保留 TODO 提示与换算规则一句话）；保留 `L452` 空态。
   - `L417` 中 `null` 字样保留（必要事实），但不再出现「缺失显示 null，表示厂商未公布，不是 0」整句（口径规则只在 `/method`、`/semantics`）。

#### P1 不改

- `apps/web/src/content/notice/notice.md`、`/method` 与 `/semantics` 的口径正文（仅改 hero/标题句式）、教程正文 `content/learn/*.md`（除人工确认）、`apps/web/src/content/competitions/*` 其它文章、`en/semantics.astro` 的「Do not fill gaps from similar parts.」（如保留则列入豁免清单）。

---

### P2 首页与目录版式（分支 `refactor/p2-layout`）

| 文件 | 改动要点 |
|---|---|
| `apps/web/src/pages/index.astro` | 按 §3.1 重排为 4 个白/灰交替区块：① 紧凑 hero（≤340px：h1 `RoboWiki 机器人工程知识库`、单行定位、主搜索框（`action=/search.html`、示例词 `DM4310 / TPS5430 / XT60`）、单行 mono 统计 `352 部件 · 75 设备 · 42 方案 · 234 采购渠道 · 数据版本 data-v2026.12.8`；保留「进入部件库」「选型台（试验版）」按钮，删掉旧长句与 3 个 CTA 中的冗余项）；② 核心品类矩阵（灰底：4 个「向上入口」+ 品类网格，数据来自 `topCategories`）；③ 常用部件速览（白底：3–4 个核心参数 + 价格，`partFacts(p)` 截断为 ≤4 项）；④ 页脚/社区区（灰底两栏：3 条 FAQ + 2 个 Issue 按钮「提交数据纠正」「提报实测」，分别链接到 `data_fix`/`review` issue 模板或 `/submit.html`）。**删除**：L139-180 能力分层「4 层 + 1 大脑」卡、L198-228「从哪进去」、L230-264「怎么用本站」、L266-325「值得先看」、L36-41 steps、L330「而不是只看均分」、L343 旧 FAQ、L357-381 底部 CTA 大卡（改并入第 4 块）。保留 7 项统计中的事实数字与搜索能力。 |
| `apps/web/src/pages/catalog.astro` | 头部压缩：保留 h1（按 §4.2 改为「部件库」+ 一句统计说明），去掉 L64 标语句，删 L66 null 复读；链接行精简；保留统计 `<dl>`（或压缩到一行）；`CatalogExplorer client:load` 不动 props |
| `apps/web/src/components/CatalogExplorer.tsx` | ① 头部/工具栏压缩为单行：品类 tabs（`chip-row`）、搜索框（`#catalog-search`/现有 sticky 搜索）、筛选 chips（`仅看开源`/`仅看基础库`/`有实测` 或映射现有 `openOnly/offerOnly/buildOnly`，不改 URL 逻辑）、品牌/排序、视图切换按钮组（卡片 / 紧凑表格，`aria-pressed`，状态存 `localStorage['rw-catalog-view']` 可选或仅组件 state）；② 新增**紧凑表格视图**：列 = 型号 / 厂商 / 品类 / 3–4 核心参数 / 价格 / 对比勾选；表头可点击排序复用现有 `sortField/sortDir`；行复用现有 `partHref`、对比 `picked`；空态复用现有空状态；③ 卡片视图每卡只显示 `partFacts(p)` 的 3–4 项（`slice(0,4)`）；④ 去掉卡片 `hover:-translate-y-0.5`、图片 `group-hover:scale-[1.03]`、`rounded-xl` → 令牌圆角；⑤ **不改**：`q/cat/openOnly/offerOnly/buildOnly/vendor/subtype/ranges/rangesOpen/sort/picked/compareOpen/limit` 状态语义、URL 参数 `?category=&offer=1&build=1` 读写、compare tray（`对比 N/4`、展开/收起、完整对比 → `compare.html?ids=`、清空）、`加载更多`（PAGE=24）与 `PAGE` 逻辑 |
| `apps/web/src/lib/partFacts.ts` | 卡片速览字段裁剪/排序（每品类保留 3–4 个最关键项）；`partFacts(p)` 返回结构与 `'—'` 缺失值逻辑不变；16 个 `EQUIPMENT_FACTS` 不动 |
| `packages/content/src/index.ts` | `LAYERS[].index` 去掉装饰 `'01'..'04','★'`（或改为无语义空串），`tone: 'text-layer-*'` 改单色/无彩色类；`SKELETON_LAYERS`/`BRAIN_LAYER` 派生逻辑兼容 |
| `apps/web/src/pages/builds.astro` | L92 `blur-3xl` 装饰光斑移除；头部左对齐紧凑（P1 已改文案）；筛选 bar 不动 |
| `apps/web/src/components/parts/GroupPage.astro` | 与 P0 协同确认卡片无 translate/scale hover、圆角令牌 |
| `apps/web/src/pages/competitions.astro` | 去装饰 `01/02/03` 编号（如 P1 未处理） |

---

### P3 硬件检索与 API（分支 `refactor/p3-hardware-api`）

#### P3-A 修复 `/api/v1/semantics` 404

1. `pipeline/web_export.py`：在复制 `semantics.json` 时，同时写入 `WEB_PUBLIC / "api" / "v1" / "semantics.json"`（内容与当前 `semantics.json` 1.2.0 相同）；`WEB_DATA` 里已有 `semantics.json` 供 Astro 构建期 import，无需重复。
2. 页面链接改为 `/api/v1/semantics.json`：`apps/web/src/pages/semantics.astro` L53、L298；`apps/web/src/pages/sources.astro` L230；核对 `apps/web/src/pages/en/semantics.astro`、`en/sources.astro` 是否也有旧链接。
3. 保留旧 `/semantics.json` 可访问（不删）；不添加无 `.json` 的兼容文件（页面里不再引用裸路径）。

#### P3-B 统一 `llms.txt` 统计口径

- `pipeline/build_site.py` `write_llms_txt()`：
  - 头部：`352 个部件、75 台设备（共 427 条目）、42 套整机方案、234 条采购渠道`（数字全部来自实际 `rows` 统计，不写死）；
  - L889/L904-905：把 `len(rows)` 标成「个部件/件」的句子改为「全部 427 个条目（352 个部件 + 75 台设备）」或拆开分别写；统一「部件 352 / 设备 75 / 条目 427」；
  - 复查 L1023 收尾句与正文中的免责句，删除与 `/method`、`/semantics` 重复的说教（保留事实说明即可）；
  - 若 `write_llms_txt()` 签名改变，调用点（约 L2708 附近）同步。
- `llms.txt` 生成物仍写入 `apps/web/public/llms.txt`（gitignore）。

#### P3-C 硬件结构化导出（增量）

1. **新增 `pipeline/export_hardware.py`**（或在 `build_site.py` 内新增函数 + 新模块封装，推荐独立模块）：
   - 输入：`.data/data/catalog/chip/*.json`、`connector/*.json`、`open_hw/*.json`（按 `ROBOWIKI_DATA_DIR` 解析；用 `pipeline.paths`/`load.py` 现有加载函数）。
   - 输出（写入 `apps/web/public/api/v1/hardware/`）：
     - `index.json`：`{meta:{data_version, generated_at, schema_version}, counts:{chips, dcdc, ldo, mcu, mosfet, transceiver, sense_protect, connector, …}, categories:[{id, file, count, numeric_fields:[…]}]}`；
     - 分品类数值 JSON：`dcdc.json`、`ldo.json`、`mcu.json`、`mosfet.json`、`transceiver.json`、`sense_protect.json`、`connector.json`（每个含 `meta` + `items` 数组；空类目输出 `count:0, items:[]` 而非省略文件）；
     - `circuits.json`（电路模块机器索引，来自 `/circuits/` 内容或内容前置数据，P3 首批可先输出 `{count:0, items:[]}` 占位并随内容更新）；
     - `rules.json`（结构定义：字段名、单位、枚举、派生规则/校验阈值，与 `semantics.json`/`hardware` 字段对照，不复制粘贴口径长文）；
     - `apps/web/public/llms-hardware.txt`：llmstxt.org 风格文本索引（指向各 JSON、字段说明、筛选示例）。
   - DC-DC 数值 schema（按 spec §5 示例落地，字段全部来自现有 specs，缺失写 `null`）：
     `id, vendor, mpn(model), lcsc_part, jlc_library, package, topology(无则 null), vin_min_v, vin_max_v, vout_min_v, vout_max_v, iout_max_a, fsw_khz, sync(bool|null), price_1, stock, datasheet_url(doc_pdf), alt_parts([]), errata(null)`。
     - 解析规则：从 `specs` 现有字段（`voltage_in`、`voltage_out`、`current_out`、`freq`、`price_cny`、`stock`、`doc_pdf`、`package`、`lcsc_part`、`jlc_library`）与 `params`（中文键兜底）解析数值区间；解析失败保留 `null` 并在 `errata`/`parse_notes` 标注，不猜值；`price_1` 取 `price_cny`（1 片价）。
     - `connector.json`：型号/厂商/封装/触点/额定电流电压/间距/价格/库存等，仅数值与枚举字段可筛选。
   - 在 `pipeline/__main__.py` 的 `STEPS["build"]`/`["all"]` 追加 `"export_hardware"`（或由 `build_site` 内部调用；两者择一，避免重复跑）。
2. **`pipeline/web_export.py`**：把 `public/api/v1/**` 同步/确认复制到 `apps/web/src/data`（若 Astro 页面需要构建期引用；API JSON 以 `public/api` 直接发布为主，src/data 可选）。`web_export.py` 打印输出中补充 api 文件计数。
3. **`.gitignore`**：新增 `apps/web/public/api/` 与 `apps/web/public/llms-hardware.txt`（生成物，与 `llms.txt`/`*.json` 惯例一致；不忽略现有已跟踪文件）。若团队决定提交生成 JSON，则**不**加忽略并在 PR 中提交 `public/api/v1/**`——两种二选一，需在 P3 开工前确认，默认按生成物不入库。
4. **数据仓前置（外部仓 `D:\ROBOSelect\RoboWiki`，非本站仓库）**：
   - 为 `adi-max3051`、`mps-mp5048`、`ti-tps54560`、`ti-ina240` 补 `lcsc_part` 与 `jlc_library`（当前 4/24 缺）；
   - 清理 `specs.coupon` / `specs.tags` 的营销字段（27 条部件有值）或在导出脚本里过滤；发布新 `data-v*` 后 bump `data.lock.json`（经 PR 流程）。
   - 本站改动不依赖该外部仓修改即可先上线（渲染层已过滤；导出脚本过滤营销字段），但补全 `lcsc_part/jlc_library` 需要数据仓发版。
5. **数据兼容校验**：导出脚本只读 catalog 数据，绝不改 `apps/web/public/catalog.json` 结构与内容；`catalog.json` 的 SHA256 在 P3 前后必须一致（如果 P3 不改 `build_site.py` 中 catalog digest 段）。

#### P3-D `/circuits/` 标准电路模块

1. **内容集合**：新增 `apps/web/src/content/circuits/*.md`（首批建议 5 个：DC-DC Buck 24V→5V、LDO 稳压、CAN 收发器（CAN FD）、MCU 最小系统、电源保护/采样），并在 `apps/web/src/content.config.ts` 注册 `circuits` 集合（frontmatter：`title, slug/类目, 适用边界摘要, 器件清单, 状态`），schema 使用现有 `z`，不新增依赖。
2. **页面**：新增 `apps/web/src/pages/circuits/index.astro`（列表，沿用全站 `Base`、卡片/表格令牌）与 `apps/web/src/pages/circuits/[slug].astro`（详情，5 段固定结构：① 适用边界 ② 核心器件与外围计算 ③ 推荐 BOM 表（可链接站内部件 slug）④ 关键网络连接约束 ⑤ PCB Layout 检查项）。渲染可复用 `Prose`/`CompetitionArticle`/`LearnIndex` 的壳与样式，不新增第三方库。
3. 站点导航/搜索接入（可选但推荐）：`packages/content/src/index.ts` 的 `WEB_NAV` 增加或挂到「硬件」下（需确认不打破现有 7 项导航语义）；`search-index.json.ts` 如加入 circuits 需保持既有条目字段不变，仅追加。
4. `hardware/rules.json`（见 P3-C）与电路模块的 `rules` 字段对应，供 LLM/Agent 做检查项查询。

---

## 5. P0–P3 之外的额外依赖与注意点

| 项 | 说明 | 处理时机 |
|---|---|---|
| `data.lock.json` 仍锁 `data-v2026.11.12.5` | 与本地 `.data`/生成物 `v2026.12.8` 不一致（417 vs 427 条、semantics 1.1.0 vs 1.2.0）；CI 按锁文件拉数据。需先确认/合并对应数据锁更新（PR），使基线统计 352 部件/75 设备/427 条目成立 | 启动 P0 前（前置项） |
| 品牌主色二选一 | 方案 A 工程蓝 `#005aff`（accent `#ff5125`）或方案 B 地瓜橙红 `#ff5125`（链接蓝 `#005aff`）；P0 的第一处提交前需确认 | 启动 P0 前（前置项） |
| 字体文件来源 | 需要 3 个 Outfit latin woff2（500/600/700，OFL）；仓库当前无字体文件。可下载自 Google Fonts / fontsource；如无法联网，则退回 `font-family` 回退栈 + 系统字体（不影响 P0 其它项） | P0 内 |
| `apps/web/public/sw.js` 缓存版本 | P0 改 CSS/字体后必须 bump，否则老访客拿旧缓存 | P0 |
| `/en/` 子集 7 页 | 共用 `Base`（继承主题/字体/看板娘），但有 `bg-white`、`hover:bg-slate-700`、`rounded-xl` 等硬编码类与英文说教句；纳入 P1 白名单 | P1 |
| 未跟踪目录 `clients/`、`wiki/` | 本地既有，非本次产物；**不删除、不提交**；所有 `git status`/`git diff` 检查需排除它们 | 全程 |
| pnpm 版本 | 根 `packageManager: pnpm@10.0.0`，本机全局 9.15.1；不安装新依赖时绕过（直接用 node 跑 astro）；若必须执行 `pnpm install` 需先与维护者确认 | 全程 |
| 看板娘素材许可 | `public/vendor/ds-pet/LICENSE`、`NOTICE.md` 必须随素材保留，不得删除或替换 | 全程 |
| 生成物快照 | `.data/`、`apps/web/src/data/*.json`、`apps/web/public/{*.json,llms.txt,semantics.json,parts,share}`、`apps/web/dist` 均不入库；改动前后建议记录 SHA256（见验证文档 §2.1） | 全程 |
| 教程正文 | `content/learn/index.md` 等有轻微套话/标题句，属教程文案；默认不改，仅列出待人工确认 | P1 可选 |

---

## 6. 每阶段执行闭环（硬流程）

1. **创建阶段分支**（从上一阶段验收通过的 tip 切出，见备份与回滚文档）。
2. **提交阶段变更清单**：从 `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv` 过滤该阶段（含 P1/P2 跨阶段行按阶段拆分说明），写入阶段报告草稿的「拟改文件列表」并贴出 `git status`。
3. **等待人工确认**：确认前不落笔。
4. **只改清单内文件**：先 `Read` 再 `Edit`（防缓冲区覆盖）；不顺手改其它文件；新增文件仅限清单 `action=new` 行。
5. **本地构建**：`node ./node_modules/astro/bin/astro.mjs build` 退出码 0，记录页数/HTML 数（基线 771 / 811）。
6. **边界检查**：`git diff --stat`；`git status --porcelain`（排除 `clients/`、`wiki/`、`docs/refactor-prep/`）；白名单之外出现改动即停下回退。
7. **定向验证**：按 `ROBOWIKI_VALIDATION_AND_SMOKE_PLAN.md` 对应阶段命令跑检查（样式/正则/路由/JSON/浏览器冒烟）。
8. **阶段报告 + 人工验收**：填 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` 对应章节，贴命令输出；人工确认通过后才进入下一阶段。
9. **失败回滚**：按 `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md` 对应级别回滚，不把半成品带到下一阶段。

---

## 7. 风险清单

| 风险 | 影响 | 规避 |
|---|---|---|
| 令牌重写影响未列入白名单的组件（`rounded-full`、`--rw-grid-line`、`text-layer-*` 等仍被引用） | 视觉回归/局部裂开 | P0 改完先全局 grep 旧令牌名（`--rw-grid-line`、`--rw-radius-full`、`text-layer-`、`bg-brand-soft` 等）；保留被兼容引用的变量名（`--rw-layer-elec` 注释兼容）并让旧名映射到新语义值 |
| 顶栏主题下拉删除后，遗留脚本引用 `[data-theme-option]` 或 `__rwTheme.modes` 长度 | JS 报错 | 保留 `window.__rwTheme` API 形状；`modes` 变短后检查 `SyncThemeMenu` 等引用点；构建后在浏览器 console 检查无异常 |
| 看板娘默认不挂载被误解为删除 | 资产/许可风险 | 不改 `public/vendor/ds-pet/**`；`mount.js` 仍按需加载；`SitePet.astro` 保留组件与 mount 流程；仅改触发条件与页脚开关 |
| PartDetail 去重误删有效参数 | 数据展示缺失 | 只在「顶层存在等值标量字段」时跳过 params 行；无等值保留；抽检 3 类详情页 + 统计 `specEntries` 数量变化合理（不出现骤降） |
| 过滤营销 tags 误伤 `RoHS`/基础库 | 信息缺失 | `jlc_library` 单独展示；`RoHS` 可选保留在合规行；`coupon`/`tags` 不进参数表 |
| Catalog 表格视图引入新状态破坏对比托盘/URL 参数 | 交互回归 | 视图切换为纯 UI 状态（不改筛选/分页/对比 state）；对比仍用现有 `picked`/`rw-compare`；按验证文档冒烟 |
| `pipeline build` 重写生成物覆盖本地增量 | 数据/产物不一致 | P0–P2 不跑 `pipeline build`（仅 `astro build`，它只写 `dist`）；P3 需跑完整 pipeline 前先快照 `.data` 与生成物哈希；P3 前确认 `data.lock.json` 已是 v2026.12.8 |
| P3 新生成 `public/api/` 被 git 误纳入 | 仓库噪音 | `.gitignore` 加规则（P3 白名单）；提交前 `git status` 核对 |
| 改写文案引入新套话 | 返工 | 按审计文档「禁止词表」正则扫描；人工读一遍改写句 |

---

## 8. 交付物索引（本目录）

| 文件 | 内容 |
|---|---|
| `ROBOWIKI_INCREMENTAL_REFACTOR_PLAN.md` | 本文件：基线、保护范围、P0–P3 白名单与改动要点、风险 |
| `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md` | 基线 tag、分阶段分支、白名单闭环命令、分级回滚命令（cmd.exe 可直接粘） |
| `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md` | 实测扫描的文案 Before/After、重复字段与促销标签统计、豁免清单、扫描正则 |
| `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv` | 108 行：phase/action/path/file_type/size_bytes/sha256/notes |
| `ROBOWIKI_VALIDATION_AND_SMOKE_PLAN.md` | 每阶段构建、静态断言、正则扫描、浏览器冒烟、接口与 JSON 校验步骤 |
| `ROBOWIKI_REFACTOR_ACCEPTANCE.md` | 准入前置项、阶段验收清单、阶段报告模板、最终签署表 |
