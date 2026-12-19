# 阶段 P0 验收报告（主题令牌与全局壳层）

- 阶段分支：`refactor/p0-theme`
- 基线 tag：`backup/pre-refactor-20261218`（annotated tag `f96bc5e1d7805457d321dc427368ea6de87adb9b` → commit `d979da6`）
- 本阶段 HEAD：`d979da6402e4c8713c02d93c19d71b8db4bdc946`（`main` 仍指向同一提交，未新增提交；P0 改动全部为分支工作区未提交改动，未 `git push`）
- 执行日期 / 执行人：2026-12-18 / Qoder（整改执行）
- 拟改清单：`docs/refactor-prep/phase-P0.changes.txt`（11 行 = 8 modify + 3 new fonts；人工确认时间/方式：2026-12-18 维护者回复「确认，方案A」）
- 主色方案：**方案 A（工程蓝）**：`--rw-primary: #005aff`，`--rw-accent: #ff5125`
- 阶段范围声明：本阶段只做了 P0 白名单内的主题令牌、全局壳层（Base/Prose/GroupPage/badge/SitePet/sw）与 3 个 Outfit 字体文件；未修改 P1 文案、P2 布局、P3 数据/脚本；未修改 `data.lock.json`、`package.json`、`pnpm-lock.yaml`、`astro.config.mjs`；未运行 `pnpm install`；未触碰 `clients/`、`wiki/`、`apps/web/public/vendor/ds-pet/**` 素材。`Base.astro` 页脚 tagline（「不卖零件、不收佣金」）按准备文档保留，留给 P1 统一处理。

## 1. 改动边界

### 1.1 分支 / tag / HEAD

```text
$ git branch --show-current
refactor/p0-theme

$ git rev-parse HEAD
d979da6402e4c8713c02d93c19d71b8db4bdc946

$ git rev-parse backup/pre-refactor-20261218
f96bc5e1d7805457d321dc427368ea6de87adb9b

$ git log --oneline --decorate -5 --all --simplify-by-decoration
d30b4c4 (origin/main, origin/HEAD) Ccc (#38)
8c6e3cd (origin/ccc, ccc) docs(worklog): 补记 data-v2026.12.8 切换提交号
d979da6 (HEAD -> refactor/p0-theme, tag: backup/pre-refactor-20261218, main) docs(worklog): 补记今日提交（main 受分支保护，待 PR 合入）
...
```

`git merge-base HEAD backup/pre-refactor-20261218` = `d979da6402e4c8713c02d93c19d71b8db4bdc946`；分支从 tag 切出，`main` 未改动。

### 1.2 git status --porcelain

```text
 M apps/web/public/sw.js
 M apps/web/src/components/parts/GroupPage.astro
 M apps/web/src/components/pets/SitePet.astro
 M apps/web/src/components/ui/badge.tsx
 M apps/web/src/layouts/Base.astro
 M apps/web/src/layouts/Prose.astro
 M apps/web/src/styles/global.css
 M packages/tokens/src/tokens.css
?? apps/web/public/fonts/
?? clients/
?? docs/refactor-prep/
?? wiki/
```

说明：`clients/`、`wiki/` 为整改前既有未跟踪目录，未改动未删除；`docs/refactor-prep/` 为本轮准备/验收文档目录；`apps/web/public/fonts/` 仅含白名单 3 个 woff2。`data.lock.json` 未出现在 status/diff 中。

### 1.3 git diff --stat（原文）

```text
 apps/web/public/sw.js                         |   2 +-
 apps/web/src/components/parts/GroupPage.astro |   6 +-
 apps/web/src/components/pets/SitePet.astro    | 129 ++++++----
 apps/web/src/components/ui/badge.tsx          |   2 +-
 apps/web/src/layouts/Base.astro               | 146 +++++++-----
 apps/web/src/layouts/Prose.astro              |   4 +-
 apps/web/src/styles/global.css                | 153 +++++++-----
 packages/tokens/src/tokens.css                | 324 ++++++++------------------
 8 files changed, 370 insertions(+), 396 deletions(-)
```

### 1.4 白名单比对

```text
$ python 比对 phase-P0.changes.txt vs（git diff --name-only + 3 个新增字体文件）
allowed: 11 changed: 11
extra: []
missing: []
```

`git diff --name-only`（8 个 modify）：

```text
apps/web/public/sw.js
apps/web/src/components/parts/GroupPage.astro
apps/web/src/components/pets/SitePet.astro
apps/web/src/components/ui/badge.tsx
apps/web/src/layouts/Base.astro
apps/web/src/layouts/Prose.astro
apps/web/src/styles/global.css
packages/tokens/src/tokens.css
```

新增（3 个 new，未跟踪但已存在于工作区与 `dist/fonts/`）：

```text
apps/web/public/fonts/outfit-latin-500.woff2
apps/web/public/fonts/outfit-latin-600.woff2
apps/web/public/fonts/outfit-latin-700.woff2
```

### 1.5 生成物快照对比（§2.1）

```text
$ .venv\Scripts\python.exe -X utf8 -c "...写入 docs/refactor-prep/generated-P0-after-sha256.json..."
23 files hashed
changed: []
```

### 1.6 路由快照与 diff（§2.2）

```text
811 html routes
removed: NONE
added: NONE
```

（对比 `routes-P0-before.txt` 与 `routes-P0-after.txt`，两边均 811 条。）

### 1.7 PROTECT 哈希核对（§2.4）

```text
mismatch: ['packages/tokens/src/tokens.css', 'apps/web/src/styles/global.css', 'apps/web/src/layouts/Base.astro', 'apps/web/src/layouts/Prose.astro', 'apps/web/src/components/pets/SitePet.astro', 'apps/web/src/components/ui/badge.tsx', 'apps/web/src/components/parts/GroupPage.astro', 'apps/web/public/sw.js']
```

mismatch 恰好等于 8 个预期已修改文件；`apps/web/public/vendor/ds-pet/**` 等受保护文件均不在 mismatch 中。

## 2. 构建

命令：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io\apps\web
D:\tmp\node-v24.18.0-win-x64\node.exe .\node_modules\astro\bin\astro.mjs build
```

输出末 5 行 + 退出码：

```text
17:08:37 ✓ Completed in 4.05s.
17:08:37 [@astrojs/sitemap] `sitemap-index.xml` created at `dist`
17:08:37 [build] 771 page(s) built in 5.09s
17:08:37 [build] Complete!
EXIT=0
```

（构建完整日志末段另含 `17:08:37 ✓ Completed in 1.90s.` 与 `dist` 生成过程；`page(s) built` 计数 1 行确认 = `771`。）

产物计数（§2.3）：

```text
html 811 rendered 720 redirect 91
```

## 3. 验收清单结果

| 编号 | 期望 | 实际（贴命令关键输出） | 通过 |
|---|---|---|---|
| P0-01 | 分支、tag、白名单 | branch `refactor/p0-theme`；HEAD `d979da6402e4c8713c02d93c19d71b8db4bdc946`；tag `backup/pre-refactor-20261218`；白名单 `allowed: 11 changed: 11 / extra: [] / missing: []`；`data.lock.json` 无 diff；未 push。 | ✅ |
| P0-02 | 旧色值 / 旧字体 / 旧 `ios` 主题清零 | `old hits 0 []`；`ios selectors 0 []`（基线 44 / 4）。`--rw-layer-elec` 兼容名保留；`Base.astro` legacy 映射保留 `ios-dark`/`test-dark` 字符串（不在 CSS 扫描范围）。 | ✅ |
| P0-03 | 新令牌就位 | 令牌检查全 True：`{'primary': True, 'radius-xs': True, 'radius-sm': True, 'radius-md': True, 'radius-lg': True, 'radius-full': True, 'grid-line': True, 'font-display': True, 'font-mono': True}`；`built: {'primary': True, 'Outfit': True, 'grid-line-transparent': True}`；方案 A 色值表见 §5.1。 | ✅ |
| P0-04 | 构建与产物计数 | 退出码 0；`771 page(s) built in 5.09s`；`html 811 rendered 720 redirect 91`。 | ✅ |
| P0-05 | 壳层静态检查 | `old theme-option pages 0`；`index rw-pet: True | toggle count: 2`；源码 `modes: ["modes = ['light', 'dark']"]`、`static script tag: False`、`rw-pet count: 3`、`mount.js count: 2`；旧引用扫描 `CLEAN`。**例外**：`missing toggle 1 ['apps/web/dist\\404.html']`、`static mount.js tags 1 ['apps/web/dist\\404.html']`——`404.astro` 为独立壳层，CSV 勾稽为 P1 文件且用户 P0 授权白名单未含它，本阶段未改；720 个 Base 渲染页中除 404 外全部含唯一主题按钮。详见 §5.2。 | ⚠️ 例外待签署 |
| P0-06 | 字体文件或回退 | 自托管已启用，无回退；`{'outfit-latin-500.woff2': True, 'outfit-latin-600.woff2': True, 'outfit-latin-700.woff2': True}`；dist CSS 含 3 个 `url(/fonts/outfit-latin-*.woff2)`；字体来源/哈希见 §5.1。 | ✅ |
| P0-07 | 主题交互与旧值兼容 | 切换：`before light → after dark`、`theme dark`、`dark true`、`stored dark`、`fired 1`、`aria-pressed true`、`aria-label 切换到浅色模式`、`toggleCount 1`；刷新持久（dark 刷新后 `theme/dark/stored` 仍 dark，`bodyBg rgb(15,18,23)`）；旧值 `ios/warm/test/system/contrast → ['light','light',false]`，`ios-dark/test-dark → ['dark','dark',true]`；`modes ['light','dark']`；`apply('dark', true)` 可用；构建产物中内联脚本位于唯一样式表 `<link>` 之前（字节 1755 < 3051）。**未实测**：Slow 3G 首屏限速与 390×844 移动设备模式（当前 in-app browser 固定 innerWidth 1128 / dpr 1.5，无 DevTools 视口模拟）；详见 §5.3。 | ⚠️ 桌面通过，移动/Slow 3G 待人工补测 |
| P0-08 | 背景 / 卡片 / 标签 / 字体视觉 | `body` 无网格（light/dark 均 `backgroundImage: 'none'`）；卡片 `bg rgb(255,255,255)`、`border 1px`（CSS 规则 1px；本机 dpr 1.5 计算值 0.666667px）、`radius 6px`、`shadow none`、`transform none`；`.chip` 32 个 radius `4px`；GroupPage 卡片（39 个）`transform none`、`transition border-color, box-shadow`、img `transform none` 且无 `scale` 类；标题 `font-family Outfit, Inter, "PingFang SC", "Microsoft YaHei", sans-serif`、weight `600`、`letter-spacing -0.92px`；`.mono` `JetBrains Mono` + `tabular-nums`；顶栏搜索/仓库/提建议/主题单按钮与页脚 3 组导航/看板娘开关/AGPL 许可行齐全。**例外**：非白名单文件仍有 Tailwind `rounded-full`（999px）与 `index.astro` hero 内联网格装饰，按白名单留待 P1/P2；详见 §5.2。 | ⚠️ 白名单范围通过，非白名单胶囊留 P1/P2 |
| P0-09 | 看板娘默认关闭 + 开关 | 首访：`pet: null`、`dockHidden: true`、`dsPetResources: []`、Network 无 ds-pet 请求；点开关 3s 后：`pet: 'on'`、`dockHidden: false`、`dsPetResources` 含 `mount.js` / `web/jingjing-pet.js` / `shared/motion.js` / `codex/jingjing-spritesheet.webp`、`asset: 'ready'`；刷新保持加载；关闭后 `pet: 'off'`、dock/tab 隐藏、挂载点子节点 0、刷新无 ds-pet 资源无脚本标签；部件页开关共存且状态持久；`mismatch` 不含 `vendor/ds-pet/**`。**说明**：验证脚本查的 `[data-site-pet-mount]?.shadowRoot` 为 `false`，因为实际 shadow host 是 mount.js 创建的子元素 `<jingjing-pet>`，其 `shadowRoot` 为 `true`（既有实现，见 §5.3）。 | ✅ |
| P0-10 | Service Worker 版本 | `["const CACHE = 'robowiki-v3'"]`；`api skip kept: True`；`dist copy same: True`；`git diff apps/web/public/sw.js` 仅 `robowiki-v2` → `robowiki-v3` 一行。 | ✅ |
| P0-11 | 路由与生成物不变 | `changed: []`；`removed: NONE`；`added: NONE`。 | ✅ |
| P0-12 | `/en/` 主题继承 | `/en`（preview 下 200）加载后 `h1Font Outfit...`、`--rw-primary #005aff`、`toggleCount 1`、点击切换 `light→dark→light` 成功、Console 无 error、Network 无 404。**注**：直接 `/en/` 在 `astro preview` 返回 404，属预览服务器对既有 `build.format:'file'` + `trailingSlash:'never'` 的路径处理差异（`/en/index.html` 与 `/en` 均 200，构建路由未变）；`/learn/` 同理，见 §5.3。 | ✅ |
| P0-13 | 核心交互不回归 | `/catalog.html`：32 个 `.chip`，点击筛选 chip 后选中态切到「全部352」、chip 数 27、部件卡 24，无 console error；`/selector.html`：88 个控件渲染、无 console error；`/compare.html`：加载 `catalog.json` 200、无 console error；`/search.html?q=DM-H55`：加载 `search-index.json` 200、页面命中 `DM-H55`、无 console error。 | ✅ |
| P0-14 | 报告与签署 | 本文件完成；§8 签署待验收人执行（未改 acceptance 文档）。 | ⏳ 待验收签署 |

### 3.1 静态检查完整命令输出

§3.1：

```text
old hits 0 []
ios selectors 0 []
```

§3.2：

```text
{'primary': True, 'radius-xs': True, 'radius-sm': True, 'radius-md': True, 'radius-lg': True, 'radius-full': True, 'grid-line': True, 'font-display': True, 'font-mono': True}
built: {'primary': True, 'Outfit': True, 'grid-line-transparent': True}
```

§3.3 壳层静态：

```text
html 811 rendered 720 | missing toggle 1 ['apps/web/dist\\404.html']
old theme-option pages 0
static mount.js tags 1 ['apps/web/dist\\404.html']
index rw-pet: True | toggle count: 2
----
modes: ["modes = ['light', 'dark']"]
mount.js count: 2 | rw-pet count: 3 | static script tag: False
----
CLEAN
----
{'outfit-latin-500.woff2': True, 'outfit-latin-600.woff2': True, 'outfit-latin-700.woff2': True}
```

§3.3 构建产物补充核对：

```text
preloads: ['<link rel="preload" href="/fonts/outfit-latin-600.woff2" as="font" type="font/woff2" crossorigin>', '<link rel="preload" href="/fonts/outfit-latin-700.woff2" as="font" type="font/woff2" crossorigin>']
mount.js script tags: []
dist CSS: url(/fonts/outfit-latin-500.woff2) / url(/fonts/outfit-latin-600.woff2) / url(/fonts/outfit-latin-700.woff2)
dist index.html 内联脚本位置 1755 < 样式表 <link> 位置 3051；`rw:themechange` CustomEvent 含 `bubbles: true`（dist 中 1 处）
```

§3.5：

```text
["const CACHE = 'robowiki-v3'"]
api skip kept: True
dist copy same: True
```

```diff
--- a/apps/web/public/sw.js
+++ b/apps/web/public/sw.js
@@ -1,5 +1,5 @@
 /* RoboWiki service worker: pages network-first, static stale-while-revalidate, API network-only. */
-const CACHE = 'robowiki-v2'
+const CACHE = 'robowiki-v3'
 const PRECACHE = ['/', '/catalog.html', '/manifest.webmanifest']
```

## 4. 浏览器冒烟记录（文字，不存本地截图）

环境：Qoder in-app browser（Chromium），窗口 `innerWidth = 1128`、`dpr = 1.5`，非 DevTools 设备模式；预览服务器 `astro preview --port 4321`；无本地截图文件。

### 4.1 通用检查页（Console / Network）

| 页面/URL | 视口 | 操作 | 期望 | 实际 |
|---|---|---|---|---|
| `http://localhost:4321/` | 1128×?（桌面窗口） | 首次清 localStorage 打开；刷新；切换主题；看板娘开关全流程 | 无 console error；Network 无 404 | Console：无 error；有 2 条 `[warn] outfit-latin-600/700 preloaded ... not used within a few seconds`（非 error，见 §5.3）；Network 全部 200/304；fresh 时无 ds-pet 请求；开启后 ds-pet 4 个资源 200/304；关闭并刷新后无 ds-pet 请求 |
| `http://localhost:4321/catalog.html` | 同上 | 打开、点击筛选 chip | 无 error、无 404、筛选可用 | Console 无 error（2 条同款 preload warn）；Network 15 个请求均 200/304（无 404）；chip 交互见 P0-13 |
| `http://localhost:4321/selector.html` | 同上 | 打开 | 无 error、无 404 | Console：无消息；Network 14 个请求均 200/304（含 `outfit-latin-500.woff2`）无 404；88 个控件 |
| `http://localhost:4321/builds.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/equipment.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 13 个请求均 200/304，无 404 |
| `http://localhost:4321/materials.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/suppliers.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/tools.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/open.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/method.html` | 同上 | 打开；检查标题/主题按钮/背景 | 无 error、无 404、标题 Outfit、唯一 toggle | Console 无消息；Network 6 个请求均 200/304，无 404；`title 方法与来源 · RoboWiki`、`h1Font Outfit...`、`toggleCount 1`、`bodyBgImage none` |
| `http://localhost:4321/semantics.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/paths/electrical-14d.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/competitions/hardware.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/compare.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 13 个请求均 200/304（含 `catalog.json` 200），无 404 |
| `http://localhost:4321/submit.html` | 同上 | 打开 | 无 error、无 404 | Console 无消息；Network 6 个请求均 200/304，无 404 |
| `http://localhost:4321/learn/` | 同上 | 直接访问（按检查清单 URL） | 无 error、无 404 | **`astro preview` 返回 404**（`Failed to load resource ... /learn/:0`）；改访 `http://localhost:4321/learn`（200）：Console 无消息；Network 5 个请求均 200/304；`title 教程库 · RoboWiki`；`h1Font Outfit...`；`toggleCount 1`；`/learn/index.html` 也 200。原因见 §5.3 |
| `http://localhost:4321/en/` | 同上 | 直接访问（按检查清单 URL） | 无 error、无 404 | **`astro preview` 返回 404**；改访 `http://localhost:4321/en`（200）：Console 无消息；Network 5 个请求均 200/304；`title RoboWiki · Robot hardware selection`；`h1Font Outfit...`；`--rw-primary #005aff`；`toggleCount 1`；点击切换 `light→dark→light` 成功；`/en/index.html` 也 200。原因见 §5.3 |
| `http://localhost:4321/parts/actuator/damiao-dm-h55.html` | 同上 | 打开；检查卡片/字体/看板娘状态；开关看板娘 | 无 error、无 404、卡片样式、开关可见 | Console 无 error（2 条 preload warn）；Network 13 个请求均 200/304，无 404；`card {bg rgb(255,255,255), borderColor rgb(229,230,235), radius 6px, shadow none, transform none}`；`h1Font Outfit...`；`monoCount 48`、`tabularCount 25`；`petSwitchExists true`、`petChecked false`、`petStored off`；开启看板娘后资源加载正常并再关闭为 `off` |
| `http://localhost:4321/parts/actuator/damiao.html` | 同上 | 打开 GroupPage；检查卡片/图片 hover 相关样式 | 无 error、无 404、无位移缩放 | Console 无 error（2 条 preload warn）；Network 5 个请求均 200/304，无 404；`cards 39`、`cardTransform none`、`aTransform none`、`imgTransform none`、`imgHoverClasses "h-full w-full object-contain p-4"`、`cardTransition "border-color, box-shadow"`、`cardRadius 6px`、`linkRadius 6px`、`cardShadow none` |
| `http://localhost:4321/search.html?q=DM-H55` | 同上 | 打开搜索页 | 无 error、无 404、能搜到结果 | Console 无消息；Network 6 个请求均 200/304（`search-index.json` 200），无 404；`results 1`、`bodyTextHasH55 true` |

### 4.2 看板娘按需加载（§3.4，Console 实测原文）

1. 清站点数据首访 `/`：

```js
{ pet: null, dockHidden: true, dsPetResources: [], mode: 'light', modes: ['light','dark'], theme: 'light', dark: false, toggles: 1, stored: null, petSwitch: 'false', bodyBgImage: 'none', h1Font: 'Outfit, Inter, "PingFang SC", "Microsoft YaHei", sans-serif', loadedFonts: ['Outfit 600'] }
```

Network 无 `mount.js` / spritesheet 请求（仅字体、SitePet CSS/JS、logo、首页示例部件图）。

2. 点击页脚「显示看板娘」开关（等 3 秒）：

```js
{ before: { checked: 'false', pet: null }, pet: 'on', checked: 'true', dockHidden: false, mountChildren: 1, shadow: false, asset: 'ready', dsPetResources: [
  'http://localhost:4321/vendor/ds-pet/mount.js',
  'http://localhost:4321/vendor/ds-pet/web/jingjing-pet.js',
  'http://localhost:4321/vendor/ds-pet/shared/motion.js',
  'http://localhost:4321/vendor/ds-pet/codex/jingjing-spritesheet.webp'
] }
```

补充：`mountChildren: 1` 的子节点为 `<jingjing-pet src="/vendor/ds-pet/codex/jingjing-spritesheet.webp" data-asset="ready" data-state="waving">`，其 `shadowRoot` 为 `true`；`shadow: false` 是因为验证片段查的是外层 `div[data-site-pet-mount]`，而实际 shadow host 是子元素（既有 mount.js 实现，P0 未改挂载方式）。dock `display flex`、尺寸 `184×231.86`、`dockRadius 8px`、`noteRadius 4px`、`actionBtnRadius 6px`、`stageRadius 10px`、`petSwitchRadius 4px`；Shadow 内注入样式生效（`injected: true`，暗色下气泡 `bubbleBg rgb(22, 27, 34)`、`bubbleColor rgb(240, 243, 247)`，文案「我是鲸鲸娘，知识库来的；点我换条提示。」）；内部 `.hint/.controls/.tools/details` 均 `display:none`。

3. 刷新：

```js
{ theme: 'dark', mode: 'dark', pet: 'on', checked: 'true', dockHidden: false, childShadow: true, asset: 'ready', injected: true, dsPetResources: [mount.js, jingjing-pet.js, motion.js, jingjing-spritesheet.webp] }
```

刷新时 Network 显示 ds-pet 4 个资源 200/304（reqid 287–290），Console 仅 2 条 preload warn。

4. 再次点击开关关闭并刷新：

```js
// 关闭后立即
{ pet: 'off', checked: 'false', dockHidden: true, tabHidden: true, mountChildren: 0, mountFlag: null }
// 刷新后
{ pet: 'off', checked: 'false', dockHidden: true, tabHidden: true, dsPetResources: [], scriptTags: [], mountChildren: 0 }
```

Network 无 ds-pet 请求（仅 5 个基础请求）。

5. 站内路由切换后在部件页：页脚开关可见（`petSwitchExists true`），状态 `off` 持久；在部件页开启再关闭：开启后 `pet: 'on'`、`dockHidden: false`、`childShadow: true`、`asset: 'ready'`，关闭后恢复 `off`、`dockHidden: true`、`mountChildren: 0`。

6. 驱动提示既有行为：`/catalog.html` 开启看板娘后点击「提示」按钮，2 秒后页面出现 2 个 `.driver-hint` 元素；首页无规则时按原逻辑由看板娘气泡提示（未抛错）。`vendor/ds-pet/**` 文件未改（§1.7 mismatch 不含）。

### 4.3 主题交互与兼容（§3.6）

- 切换（Console 原文结果）：

```js
{ before: 'light', after: 'dark', theme: 'dark', dark: true, stored: 'dark', fired: 1, ariaPressed: 'true', ariaLabel: '切换到浅色模式', toggleCount: 1 }
```

随后点击切回：`{ dark: false, label: '切换到深色模式', mode: 'light', pressed: 'false', stored: 'light', theme: 'light' }`。

- 刷新持久：`window.__rwTheme.apply('dark', true)` 后刷新，读取 `{ mode: 'dark', theme: 'dark', dark: true, stored: 'dark', pressed: 'true', label: '切换到浅色模式', bodyBg: 'rgb(15, 18, 23)', bg: 'none' }`；再切回浅色并刷新恢复正常。按钮 `aria-label` / `aria-pressed` 同步。
- 旧值兼容（每次设置 `localStorage['rw-theme']` 后 `location.reload()` 读取 `[mode, dataset.theme, classList.contains('dark')]`）：

```text
ios      → ["light","light",false]   (localStorage 保留原值 "ios"，运行时归一)
ios-dark → ["dark","dark",true]
test-dark→ ["dark","dark",true]
warm     → ["light","light",false]
test     → ["light","light",false]
system   → ["light","light",false]
contrast → ["light","light",false]
```

- `window.__rwTheme.modes` = `["light","dark"]`；`window.__rwTheme.apply('dark', true)` 返回后 `{ dark: true, mode: "dark", modes: ["light","dark"], pressed: "true", stored: "dark", theme: "dark" }`。
- 首屏无闪烁：dist `index.html` 中主题内联脚本位于 `<link rel="stylesheet">` 之前（字节 1755 < 3051）；深色 localStorage 刷新后首次读取即 `bodyBg rgb(15, 18, 23)`。**未做** Slow 3G DevTools 限速实测（工具无网络限速能力）。
- 无网格背景：浅色/深色 `getComputedStyle(document.body).backgroundImage === 'none'`。
- 移动端 390×844：**未执行**，in-app browser 固定 `innerWidth 1128 / dpr 1.5`，无 DevTools 设备模式接口；需人工在浏览器 DevTools 补测移动断点。

### 4.4 视觉抽查（§3.7，桌面实测）

- 卡片：`bg rgb(255,255,255)`、`borderColor rgb(229,230,235)` = `#e5e6eb`、`radius 6px`、`boxShadow none`、`transform none`；`.card-hover` 过渡仅 `border-color, box-shadow`（源码 `.card-hover:hover { border-color: var(--rw-primary); box-shadow: var(--rw-shadow-sm); }`，无 `translateY`）。
- 标签/胶囊：部件库 `.chip` radius `4px`（32 个）；`.tier` 用 `--rw-radius-full` = 4px；`badge.tsx` 改为 `rounded-[var(--rw-radius-full)]`；主题按钮 radius `6px`；看板娘 dock `8px` / note `4px` / 按钮 `6px`。
- 标题：首页/部件库/详情/GroupPage/`method`/`learn`/`en` `getComputedStyle(h1).fontFamily` 均以 `Outfit` 开头，weight `600`，首页 `letter-spacing -0.92px`。
- 数字：详情页 `.mono` 48 个、`.tabular` 25 个，`fontVariantNumeric: 'tabular-nums'`，`fontFamily` 以 `JetBrains Mono` 开头。
- 顶栏：搜索表单（`input#site-search`）、GitHub 链接、提建议入口、主题单按钮（`[data-theme-toggle]` 唯一）齐全；页脚：3 组导航、`[data-pet-toggle][role=switch]`、AGPL 许可行齐全。
- 深色抽查：`theme=dark` 时 `bodyBg rgb(15, 18, 23)`、卡片/气泡使用 dark 令牌（`--rw-surface #161b22`、`--rw-ink #f0f3f7`），切换/刷新正常。

## 5. 例外与豁免（逐条说明原因）

### 5.1 方案选择、最终令牌色值与字体登记

- 本次选择：主色方案 A（工程蓝 `#005aff`，accent `#ff5125`）；P3 入库策略等后续阶段项未涉及。
- 最终 `tokens.css` 色值表：

| 令牌 | 浅色 | 深色 |
|---|---|---|
| `--rw-bg` | `#f5f7fa` | `#0f1217` |
| `--rw-surface` | `#ffffff` | `#161b22` |
| `--rw-surface-2` | `#f9fafc` | `#1c222b` |
| `--rw-surface-3` | `#eef1f5` | `#242c37` |
| `--rw-border` | `#e5e6eb` | `#2b3340` |
| `--rw-border-strong` | `#c9cdd4` | `#3d4757` |
| `--rw-ink` | `#1d2129` | `#f0f3f7` |
| `--rw-ink-2` | `#4e5969` | `#b4bcc8` |
| `--rw-ink-3` | `#86909c` | `#7d8796` |
| `--rw-ink-inverse` | `#ffffff` | `#0f1217` |
| `--rw-primary` | `#005aff` | `#3b82f6` |
| `--rw-primary-hover` | `#0046cc` | `#60a5fa` |
| `--rw-primary-soft` | `#edf3ff` | `rgba(59, 130, 246, 0.14)` |
| `--rw-primary-foreground` | `#ffffff` | `#ffffff` |
| `--rw-accent` | `#ff5125` | `#ff6a45` |
| `--rw-accent-soft` | `#fff2ee` | `rgba(255, 106, 69, 0.14)` |
| `--rw-success` / `-soft` | `#00a870` / `#e8f8f2` | `#22c55e` / `rgba(34, 197, 94, 0.14)` |
| `--rw-warning` / `-soft` | `#d97706` / `#fef6e7` | `#f59e0b` / `rgba(245, 158, 11, 0.14)` |
| `--rw-danger` / `-soft` | `#d93025` / `#fdeeed` | `#f87171` / `rgba(248, 113, 113, 0.14)` |
| `--rw-layer-mech/hw/emb/elec/algo` | `#4e5969` | `#9aa4b2` |
| `--rw-layer-sys` | `#1d2129` | `#e5e9f0` |
| `--rw-grid-line` | `transparent` | `transparent` |
| `--rw-shadow-xs` | `0 1px 2px rgba(29,33,41,0.04)` | `0 1px 2px rgba(0,0,0,0.25)` |
| `--rw-shadow-sm` | `0 2px 8px rgba(29,33,41,0.06)` | `0 2px 8px rgba(0,0,0,0.35)` |
| `--rw-shadow-md` | `0 6px 20px rgba(29,33,41,0.08)` | `0 8px 24px rgba(0,0,0,0.45)` |
| `--rw-shadow-lg` | `0 12px 32px rgba(29,33,41,0.12)` | `0 16px 40px rgba(0,0,0,0.55)` |

- 圆角：`--rw-radius-xs 2px / sm 4px / md 6px / lg 8px / full 4px`；字体：`--rw-font-display: "Outfit", "Inter", "PingFang SC", "Microsoft YaHei", sans-serif`、`--rw-font-sans: "Inter", -apple-system, ...`、`--rw-font-mono: "JetBrains Mono", SFMono-Regular, Consolas, ...`。删除 ios/ios-dark 与末尾 light/dark 覆盖块；保留 `page` 兼容选择器、`.dark` 深色选择器、`--rw-space-*` / `--rw-control-*` / `--rw-focus` / `--rw-dur-*` 与 `--rw-layer-elec` 兼容别名。
- 字体（PRE-3 自托管已成功，未回退）：来源 `https://cdn.jsdelivr.net/fontsource/fonts/outfit@latest/latin-{500,600,700}-normal.woff2`（OFL，latin 子集），`font-display: swap`，存 `apps/web/public/fonts/` 并复制到 `dist/fonts/`：

| 文件 | 字节 | SHA-256 |
|---|---|---|
| `outfit-latin-500.woff2` | 13528 | `fc9bff941def6d924a71632bd8a93190528872eae6414844f3c367ff948d92fd` |
| `outfit-latin-600.woff2` | 14140 | `8cfe15c2c6de6ef8efff3eedbd52a383ac9ef23d6c23f6cd9f9b838f5f37dc36` |
| `outfit-latin-700.woff2` | 14060 | `5d5e3734089a74707292ce8a3e186def34cd63e33879f9ac3689a8d8da9d0706` |

- 回退方案（如需）：若验收要求移除 preload 或字体，回退为令牌字体栈 + 系统字体，移除 `@font-face` 与 preload；当前无需回退。

### 5.2 静态检查例外（需验收人确认）

1. **`dist/404.html`（`apps/web/src/pages/404.astro`）**：独立 HTML 壳层，不含 `Base.astro`，因此缺少 `data-theme-toggle`（`missing toggle 1`）且仍带静态 `<script src="/vendor/ds-pet/mount.js">`（`static mount.js tags 1`），其内联主题脚本仍为旧 4 态 `modes = ['light','dark','ios','ios-dark']`。`ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv` 将其列为 **P1** 行（备注「P0 可同步」），但本轮 P0 授权白名单仅 8 modify + 3 fonts，且明确禁止跨阶段修改，故本阶段未触碰。其余 720 个渲染页（719 个 Base 页 + 404）中除 404 外全部通过；`old theme-option pages 0`。请验收人二选一：接受该页作为 P1 遗留例外签署通过，或授权将 `apps/web/src/pages/404.astro` 加入 P0 白名单后再补改（需重新构建与复验）。
2. **非白名单组件中的 Tailwind `rounded-full` 胶囊**：Tailwind v4 的 `rounded-full` 编译为常量 `border-radius:2147483647px`，不读 `--radius-full`；为避免把头像/状态圆点压方，未在 `@theme` 覆盖 `--radius-full`。白名单内壳层已令牌化（`.chip` / `.tier` / `badge.tsx` / `GroupPage` / 主题按钮 / 看板娘 chrome，浏览器实测 `.chip 4px`、主题按钮 `6px`）。扫描 `apps/web/src` 仍有 75 处 `rounded-full` 分布在 24 个非白名单文件（`CatalogExplorer.tsx`、`PartDetail.astro`、`MaterialGrid.astro`、`RatingSummary.tsx`、`SelectorConsole.tsx`、`pages/404.astro`、`pages/builds/*`、`pages/index.astro`、`pages/learn/*`、`pages/materials/*`、`pages/method.astro`、`pages/open.astro`、`pages/parts/[category]/index.astro`、`pages/paths/electrical-14d.astro`、`pages/search.astro`、`pages/selector.astro`、`pages/semantics.astro`、`pages/sources.astro`、`pages/suppliers.astro`、`pages/tools.astro` 等），按准备文档属 P1/P2 范围，本阶段不动。
3. **`index.astro` hero 内联网格装饰**：`apps/web/src/pages/index.astro:65-69` 的 `linear-gradient` 网格与 `mask-image ... #000` 不在 P0 白名单（准备文档列为后续清理项），本阶段未改；`body` 全局网格已删除（`backgroundImage: none`）。404 页内联网格同理留 P1。
4. **`apps/web/public/manifest.webmanifest`**：仍为 `background_color:#f7f8fb` / `theme_color:#2563eb`，不在 P0 白名单，未改；留待后续阶段或单独确认。
5. **`rw:themechange` 冒泡**：为满足验证脚本在 `window` 上监听（`addEventListener('rw:themechange', ...)`），事件改为 `bubbles: true` 从 `document` 派发，结构/语义不变，`fired: 1` 已验证。

### 5.3 浏览器工具限制与口径说明

1. **`/learn/`、`/en/` 在 `astro preview` 下 404**：既有构建配置为 `build.format: 'file'` + `trailingSlash: 'never'`，`astro preview` 不做目录索引映射（`GET /learn/ → 404`，`GET /learn → 200`，`GET /learn/index.html → 200`；`/en/` 同理）。P0 未改 `astro.config.mjs` 与路由产物（811 条不变）；GitHub Pages 静态托管下 `learn/index.html` 会按目录索引提供服务。本报告改用 `/learn`、`/en` 及 `/learn/index.html`、`/en/index.html` 验证页面功能，Console/Network 均通过。
2. **移动端 390×844 未实测**：当前 in-app browser 固定 `innerWidth 1128`、`dpr 1.5`，无 DevTools 设备模式/视口切换工具；需要人工在 Chrome DevTools 以 390×844 补测顶栏主题按钮、移动导航 `<details>` 开合与主题切换后菜单状态、移动断点视觉。桌面布局与交互已验证。
3. **Slow 3G 首屏限速未实测**：工具无网络限速接口；已通过构建产物顺序（内联脚本在样式表之前）与深色刷新首帧状态验证。
4. **看板娘 `shadow: true` 校验口径**：`api.mount` 在 `div[data-site-pet-mount]` 内创建 `<jingjing-pet>`，Shadow DOM 挂在该子元素上；因此 `[data-site-pet-mount]?.shadowRoot` 为 `false`，`[data-site-pet-mount] jingjing-pet` 的 `shadowRoot` 为 `true`。这是既有 `mount.js` 行为，P0 未改素材/挂载方式；其余指标（`rw-pet: 'on'`、dock 可见、4 个 ds-pet 资源、`asset: ready`、刷新保持、关闭后卸载）均符合预期。
5. **Console 字体 preload 警告**：Chromium 在部分标题不含拉丁字形的页面（如首页全中文 h1）会打印 `[warn] outfit-latin-600/700.woff2 was preloaded using link preload but not used within a few seconds`；非 error，Network 字体 200，`document.fonts` 显示 600 在需要拉丁字形页面为 `loaded`。preload 600/700 按 P0 计划添加；若需彻底消除 warning，可在验收后决定仅 preload 实际使用的字重或移除 preload（会改 Base.astro，属 P0 白名单）。
6. **`--rw-pet` 关闭态取值**：实现写 `'off'`（非移除键）；验证脚本期望的 `'off' 或移除`均满足；开启/关闭/刷新均按此记录。

## 6. 失败项与回滚（如有）

- 无失败命令；静态检查除 §5.2 登记的 404.html 例外外全部通过；浏览器桌面验证无 console error、无 404（除 `astro preview` 对 `/learn/`、`/en/` 尾斜杠的既有行为，见 §5.3）。未触发回滚；分支工作区保持未提交，便于验收后按 `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md` 处理（未执行 `git push`）。

## 7. 结论

- 通过 / 不通过：**P0 实现与验证完成，待验收人签署**。严格通过：P0-01、P0-02、P0-03、P0-04、P0-06、P0-10、P0-11、P0-12、P0-13。需验收人确认/补测：P0-05（`404.astro` 独立壳层例外，P1 白名单）、P0-08（非白名单 `rounded-full` 与 `index.astro` 内联网格留 P1/P2）、P0-07（桌面交互/旧值/持久全部通过；390×844 与 Slow 3G 需人工在 DevTools 补测）、P0-09（看板娘加载/卸载/持久通过；`shadow` 校验按子元素 `<jingjing-pet>` 记录）、P0-14（待签署）。
- 验收人 / 日期：待验收人填写（本报告未修改 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` §8 签署表）。

---

## 8. P0 最终调整记录（2026-12-18 第二次验收反馈后）

最终口径：保留新版工程冷灰主题为默认（`light` / `dark`），原版青碧暖纸配色作为两套独立主题留存（`warm` / `warm-dark`）；**不恢复** `ios` / `ios-dark`；看板娘恢复 `main` 基线原样。所有改动仍在 `refactor/p0-theme` 未提交工作区，`main` 无新提交。

### 8.1 主题令牌（`packages/tokens/src/tokens.css`）

1. 默认 `:root, page`：保留 P0 冷灰 `light`（`--rw-bg:#f5f7fa`、`--rw-primary:#005aff`、accent `#ff5125`、Outfit/Inter/JetBrains Mono、圆角 xs 2 / sm 4 / md 6 / lg 8 / full 4、`--rw-grid-line: transparent`）。
2. `[data-theme="dark"], .dark, page.dark`：保留 P0 深碳灰 `dark`（`--rw-bg:#0f1217`、`--rw-primary:#3b82f6`）。
3. 新增 `[data-theme="warm"]`（暖纸浅色）：`--rw-primary:#0e7a6d`、`--rw-bg:#f5f1e8`，并还原基线暖纸的 surface / border / ink / success-warning-danger / layer 色与暖色阴影，`color-scheme: light`。
4. 新增 `.dark[data-theme="warm-dark"]`（暖纸深色）：`--rw-primary:#45d6b8`、`--rw-bg:#14120d`，并还原基线暖炭的 surface / border / ink / 语义色 / layer 色与深色阴影，`color-scheme: dark`。
5. `warm` / `warm-dark` 继承根令牌的 Outfit 字体、等宽字体、收紧圆角与透明网格线；源码中已无 `ios` / `ios-dark` 令牌块，产物 CSS 中仅存 `[data-theme=dark]`、`[data-theme=warm]`、`[data-theme=warm-dark]` 三组主题选择器。

### 8.2 全局壳层（`apps/web/src/layouts/Base.astro`）与看板娘

1. `themeOptions` 恢复 4 项：`浅色`（`light`，swatch `#005aff`）、`深色`（`dark`，`#3b82f6`）、`暖纸浅色`（`warm`，`#0e7a6d`）、`暖纸深色`（`warm-dark`，`#45d6b8`）；顶栏 `<details class="theme-menu">` 以既有 2×2 菜单渲染 `[data-theme-option]` 按钮，点击写入 `localStorage['rw-theme']` 并派发 `rw:themechange`，菜单样式与外部点击/Esc 关闭沿用基线。
2. `<head>` 防闪烁脚本：`modes = ['light', 'dark', 'warm', 'warm-dark']`；旧值兼容：`ios / test / system / contrast → light`，`ios-dark / test-dark → dark`；`dark` 类与 `style.colorScheme = 'dark'` 对 `dark` 与 `warm-dark` 均生效；`window.__rwTheme = { modes, apply, mode }` 结构不变。
3. 看板娘恢复基线：`apps/web/src/components/pets/SitePet.astro` 与 `main` 一致（`git status` 无改动）；`Base.astro` 保留静态 `<script is:inline src={withBase('/vendor/ds-pet/mount.js')} data-base={withBase('/')} defer></script>`；页脚无看板娘开关（源码无 `.pet-switch`）。
4. `Base.astro` 相对 `main` 仅 4 处差异：`themeOptions` 4 行、两行 Outfit 600/700 preload、防闪烁脚本主题名与旧值映射、`dark`/`colorScheme` 判定（其余菜单标记与脚本均与基线一致）。

### 8.3 保留的 P0 排版基础优化

- Outfit 500/600/700 自托管（`public/fonts/outfit-latin-*.woff2`，未跟踪）+ `@font-face` + `--rw-font-display` + `h1,h2,h3` 使用 Outfit；参数/价格 `font-mono tabular-nums`。
- 圆角收紧（xs 2 / sm 4 / md 6 / lg 8 / full 4；`badge.tsx`、`GroupPage.astro`、`global.css` 同步）。
- 去掉背景网格线（`body backgroundImage === 'none'`）；卡片 hover 去位移，仅边框高亮 + `--rw-shadow-sm`；`GroupPage` 卡片与图片去 translate/scale。
- 语义化 `.prose pre`、driver popover 圆角走令牌、SW 缓存版本 `robowiki-v3`。

### 8.4 复验结果

- **构建**：`astro build` 退出码 0，`771 page(s) built`；`apps/web/dist` 共 `811` 个 `.html`（`rendered 720 redirect 91`）。
- **路由**：对比 `routes-P0-before.txt`：`html 811 | added 0 [] | removed 0 []`（`removed: NONE` / `added: NONE`）。
- **生成物**：`generated-baseline-sha256.json` 23 项 `changed 0 []`；`apps/web/public/catalog.json` SHA256 与基线一致（`b26a389f06882680…`，`catalog identical True`）；未执行 `pipeline build`，未改 `data.lock.json`。
- **产物静态检查**：`dist/index.html` 含 `const modes = ['light', 'dark', 'warm', 'warm-dark']`、4 个 `data-theme-option`（`light/dark/warm/warm-dark`）、`src="/vendor/ds-pet/mount.js"`、Outfit 600/700 preload；产物 CSS 无 `data-theme=ios*` 选择器；`apps/web/public/sw.js` 与 `dist/sw.js` 一致（`dist copy same: True`）；`dist/fonts/outfit-latin-{500,600,700}.woff2` 与 `public/fonts` SHA256 一致。
- **4 主题切换自检**（浏览器 `http://localhost:4321/`，依次点击 `[data-theme-option]`，事件计数 4、detail 依次 `{mode,theme}`）：

| 点击项 | `dataset.theme` / `__rwTheme.mode` | `.dark` 类 | `style.colorScheme` | `--rw-primary` | `--rw-bg` | `localStorage['rw-theme']` | `aria-pressed` |
|---|---|---|---|---|---|---|---|
| 浅色 `light` | `light` | false | light | `#005aff` | `#f5f7fa` | `light` | `light` |
| 深色 `dark` | `dark` | true | dark | `#3b82f6` | `#0f1217` | `dark` | `dark` |
| 暖纸浅色 `warm` | `warm` | false | light | `#0e7a6d` | `#f5f1e8` | `warm` | `warm` |
| 暖纸深色 `warm-dark` | `warm-dark` | true | dark | `#45d6b8` | `#14120d` | `warm-dark` | `warm-dark` |

- **持久化**：切到 `warm-dark` 后刷新，`mode/theme = warm-dark`、`.dark = true`、`colorScheme = dark`、`--rw-primary #45d6b8`、`--rw-bg #14120d`、按钮 `aria-pressed` 保持。
- **旧值兼容（设置 `rw-theme` 后刷新）**：`ios → light`（`#f5f7fa`/`#005aff`，`.dark false`）、`ios-dark → dark`（`#0f1217`/`#3b82f6`，`.dark true`、`colorScheme dark`）、`test → light`、`test-dark → dark`、`system → light`、`contrast → light`；回落只作用于生效主题，不改写旧缓存键。
- **看板娘基线**：桌面首次访问 `dockHidden: false`、`tabHidden: true`、`window.__rwPet` 已加载、`[data-site-pet-mount]` 内有挂载内容；页面无 `.pet-switch` / `[data-pet-toggle]`。
- **排版抽查**：`body backgroundImage: 'none'`；`h1/h2` 计算字体 `Outfit, Inter, "PingFang SC", "Microsoft YaHei", sans-serif`（`h1` 字重 600，`document.fonts` 中 Outfit 600 `loaded`）。
- **Console**：0 error；仅 2 条 `[warn]`（`outfit-latin-600/700.woff2` preload 后在当前页未使用；属字体 preload 提示，非报错）。
- **`git diff --stat`**（未计入未跟踪的 `apps/web/public/fonts/` 3 个字体文件）：

```
 apps/web/public/sw.js                         |   2 +-
 apps/web/src/components/parts/GroupPage.astro |   6 +-
 apps/web/src/components/ui/badge.tsx          |   2 +-
 apps/web/src/layouts/Base.astro               |  24 ++-
 apps/web/src/layouts/Prose.astro              |   4 +-
 apps/web/src/styles/global.css                |  91 ++++----
 packages/tokens/src/tokens.css                | 287 +++++++++++---------------
 7 files changed, 189 insertions(+), 227 deletions(-)
```

- 字体 SHA256：`outfit-latin-500.woff2 fc9bff94…`、`600 8cfe15c2…`、`700 5d5e3734…`（`public/fonts` 与 `dist/fonts` 一致）。

### 8.5 口径更新与作废项

- 此前基于「单按钮主题 / 看板娘默认关闭 / `ios`/`ios-dark` 主题」的验收期望（原 §5.2 中 P0-05「单按钮/动态加载看板娘」、P0-07「`modes` 长度为 2 / 仅 light↔dark」、P0-09「默认关闭 + 页脚开关」、P0-02「ios selectors 0」）以及上一版 §8 的 `ios` 纠偏记录均作废，以本节最终口径为准。
- P0-02 当前口径：旧 `ios` / `ios-dark` 令牌块清零；`Base.astro` 防闪烁脚本中旧值兼容字符串 `ios` / `ios-dark` 保留（有意）。P0-05/07 当前口径：4 主题菜单 + `modes = ['light','dark','warm','warm-dark']` + 旧值回落。P0-09 当前口径：看板娘保持 `main` 基线默认行为，不新增开关。
