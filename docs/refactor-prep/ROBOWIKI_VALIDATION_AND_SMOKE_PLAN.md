# RoboWiki 分阶段验证与冒烟方案（P0 → P3）

- 生成日期：2026-12-18
- 适用：每个阶段（P0 / P1 / P2 / P3）开工前、构建后、提交前
- 基线：`main` @ `d979da6402e4c8713c02d93c19d71b8db4bdc946`；`astro build` 771 页 / `dist` 811 个 `.html`（720 个 Base 渲染页 + 91 个跳转页）；本地数据 `data-v2026.12.8`（见 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` §1 前置项）
- 配套：`ROBOWIKI_INCREMENTAL_REFACTOR_PLAN.md`（白名单）、`ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv`（SHA256 清单）、`ROBOWIKI_COPY_REPLACEMENT_AUDIT.md`（文案 After 表与源码正则）、`ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md`（tag/分支/回滚）

> 本文所有命令均为 **cmd.exe 单行**，直接从仓库根 `D:\ROBOSelect\RoboWiki.github.io` 粘贴即可（`github` 仓库，不是数据仓）。
> 约定：
> - Python 统一用仓库虚拟环境 `.venv\Scripts\python.exe -X utf8`（避免 GBK 控制台乱码）。
> - Node 统一用本次基线实测通过的便携版 `D:\tmp\node-v24.18.0-win-x64\node.exe`（系统 Node v22.12 未在本轮基线验证）。
> - 正则里的 `%` 写成 `\x25`（Python `re` 的十六进制转义），这样存成 `.bat` 也不会被 cmd 吞掉。
> - 浏览器检查以**文字记录**（URL、操作、期望、实际）贴进阶段报告，不保存本地截图文件。

---

## 1. 原则

1. **只读校验**：验证命令不修改源码/数据；输出只写到 `docs/refactor-prep/` 或终端。
2. **双保险**：源码级正则 + 构建后 `dist` 渲染文本扫描，两轮都要过。
3. **构建范围**：P0–P2 只跑 `astro build`（只重写 `dist/`），**不跑** `python -m pipeline build`；只有 P3 在 §6.1 前置项完成后才可跑 pipeline。
4. **失败即停**：任一「必须」项不达标 → 不进下一阶段，按 `ROBOWIKI_GIT_BACKUP_AND_ROLLBACK_PLAN.md` 回滚。
5. **每阶段两轮**：阶段开始（确认基线未漂移）→ 修改 → 构建 → 阶段结束（对照基线）。所有输出回填 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` 对应阶段证据表。

---

## 2. 通用门禁（每阶段开始与结束各执行一次）

### 2.1 生成物与数据快照（对应回滚文档 §2.2）

P0 开工前生成基线（文件名固定 `generated-baseline-sha256.json`）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import hashlib,glob,os,json; fs=['data.lock.json']+sorted(glob.glob('apps/web/src/data/*.json'))+sorted(glob.glob('apps/web/public/*.json'))+['apps/web/public/llms.txt']; out={f:hashlib.sha256(open(f,'rb').read()).hexdigest() for f in fs if os.path.exists(f)}; open('docs/refactor-prep/generated-baseline-sha256.json','w',encoding='utf-8').write(json.dumps(out,ensure_ascii=False,indent=1)); print(len(out),'files hashed')"
```

后续阶段把输出文件名换成 `generated-P1-before-sha256.json` / `generated-P1-after-sha256.json`（P2、P3 同理）。阶段结束对比：

```bat
.venv\Scripts\python.exe -X utf8 -c "import json; a=json.load(open('docs/refactor-prep/generated-baseline-sha256.json',encoding='utf-8')); b=json.load(open('docs/refactor-prep/generated-P1-after-sha256.json',encoding='utf-8')); ch=[k for k in sorted(set(a)|set(b)) if a.get(k)!=b.get(k)]; print('changed:', ch)"
```

期望：**P0–P2 `changed: []`**（`astro build` 只读 `public/`，不改生成物）。P3 允许变化，逐项说明（见 §6.1）。

### 2.2 路由快照与 diff（禁止删除既有 `.html`）

阶段开始（改代码前）与阶段结束（构建后）各拍一次：

```bat
.venv\Scripts\python.exe -X utf8 -c "import os; rs=sorted(os.path.relpath(os.path.join(d,n),'apps/web/dist').replace('\\','/') for d,_,fs in os.walk('apps/web/dist') for n in fs if n.endswith('.html')); open('docs/refactor-prep/routes-P0-before.txt','w',encoding='utf-8').write('\n'.join(rs)); print(len(rs),'html routes')"
```

（阶段结束把输出文件改为 `routes-P0-after.txt`；P1/P2/P3 替换文件名。）对比：

```bat
.venv\Scripts\python.exe -X utf8 -c "b=set(open('docs/refactor-prep/routes-P0-before.txt',encoding='utf-8').read().split()); a=set(open('docs/refactor-prep/routes-P0-after.txt',encoding='utf-8').read().split()); print('removed:', sorted(b-a) or 'NONE'); print('added:', sorted(a-b) or 'NONE')"
```

期望：
- `removed: NONE`（**必须**；任何删除都判失败）。
- `added: NONE`（P0–P2 应为空；P3 只允许新增 `/circuits/*` 与 `/api/**` 等新增文件，`.html` 新增需在报告列出并人工确认）。

### 2.3 构建命令与基线计数

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io\apps\web
D:\tmp\node-v24.18.0-win-x64\node.exe .\node_modules\astro\bin\astro.mjs build
```

通过标准：退出码 0；输出 `771 page(s) built`（P0–P2 应与基线一致；P3 新增内容页导致页数增加属预期，记录新值）。随后统计产物：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import glob; ps=glob.glob('apps/web/dist/**/*.html',recursive=True); red=[p for p in ps if 'http-equiv' in open(p,encoding='utf-8',errors='ignore').read()]; print('html',len(ps),'rendered',len(ps)-len(red),'redirect',len(red))"
```

基线：`html 811 rendered 720 redirect 91`。

### 2.4 变更边界（白名单 + 保护清单）

```bat
git status --porcelain
git diff --stat
.venv\Scripts\python.exe -X utf8 -c "import csv,hashlib,os; rows=list(csv.DictReader(open('docs/refactor-prep/ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv',encoding='utf-8-sig'))); bad=[]; [bad.append(r['path']) for r in rows if r['sha256'] and os.path.exists(r['path']) and hashlib.sha256(open(r['path'],'rb').read()).hexdigest()!=r['sha256']]; print('mismatch:', bad)"
```

期望：
- `git status` 里除 `clients/`、`wiki/`、`docs/refactor-prep/` 外，改动文件 ⊆ 该阶段白名单（CSV 中 `phase` 列对应行）；不在白名单的改动立即停止。
- `mismatch: []`（`PROTECT` 行与未改动文件哈希必须等于清单；已改文件自然出现在 mismatch 里，应恰好等于 `git diff --name-only` 的名单）。
- `data.lock.json`、`apps/web/package.json`、`pnpm-lock.yaml`、`astro.config.mjs`、`apps/web/public/vendor/ds-pet/**` 不在任何阶段白名单内，`git diff` 不得出现它们。

### 2.5 浏览器冒烟环境

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io\apps\web
D:\tmp\node-v24.18.0-win-x64\node.exe .\node_modules\astro\bin\astro.mjs preview --port 4321
```

- 访问 `http://localhost:4321/`；用**全新会话/清空 localStorage**做首次访问场景，另开一次保持持久化的会话。
- 视口：桌面 1440×900；移动 390×844（DevTools 设备模式）。
- 所有检查页：Console 无 error；Network 无 404（字体、`_astro/*`、`vendor/ds-pet/*`、`*.json`）。
- 通用检查页清单：`/`、`/catalog.html`、`/selector.html`、`/builds.html`、`/equipment.html`、`/materials.html`、`/suppliers.html`、`/tools.html`、`/open.html`、`/method.html`、`/semantics.html`、`/paths/electrical-14d.html`、`/competitions/hardware.html`、`/compare.html`、`/submit.html`、`/learn/`、`/en/`、一个详情页 `/parts/actuator/damiao-dm-h55.html`。

---

## 3. P0 验证（主题令牌、壳层、看板娘默认关闭、字体、SW）

### 3.1 旧色值 / 旧字体 / 旧 `ios` 主题块清零（必须 0）

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import glob,re; old=['#0e7a6d','#0b6257','#e2f0ec','#45d6b8','#14322b','#f5f1e8','#fdfbf6','#efe9dc','#e6dfce','#e2d9c6','#cdc2a8','#14120d','#1d1a14','#242019','#2c2820','#38342b','#4a453a','#f2f2f7','#af52de','#bf5af2','trebuchet','cascadia code']; files=['packages/tokens/src/tokens.css','apps/web/src/styles/global.css']+glob.glob('apps/web/dist/_astro/*.css'); css=['packages/tokens/src/tokens.css','apps/web/src/styles/global.css']+glob.glob('apps/web/dist/_astro/*.css'); h1=[(f,s) for f in files for s in old if s in open(f,encoding='utf-8',errors='ignore').read().lower()]; h2=[(f,m.group(0)) for f in css for m in re.finditer(r'data-theme\s*=\s*.?ios', open(f,encoding='utf-8',errors='ignore').read())]; print('old hits',len(h1),h1[:8]); print('ios selectors',len(h2),h2[:5])"
```

- 期望：`old hits 0 []`、`ios selectors 0 []`。
- 基线（P0 前）为 `old hits 44`、`ios selectors 4`（部分列在 `[:8]` 之外），可用于确认命令有效。
- 说明：`ios-dark` 字样允许保留在 `Base.astro` 内联脚本的 legacy 映射里（`'ios-dark' → 'dark'`），不在本条扫描范围（只扫 CSS/令牌）；`--rw-layer-elec` 兼容变量名允许保留。基线（P0 前）：`old hits 44`（只列前 8）、`ios selectors 4`，可用于确认命令有效。

### 3.2 新令牌就位（必须全 True）

```bat
.venv\Scripts\python.exe -X utf8 -c "import glob,re; t=open('packages/tokens/src/tokens.css',encoding='utf-8').read(); want={'primary':'#005aff','radius-xs':r'--rw-radius-xs:\s*2px','radius-sm':r'--rw-radius-sm:\s*4px','radius-md':r'--rw-radius-md:\s*6px','radius-lg':r'--rw-radius-lg:\s*8px','radius-full':r'--rw-radius-full:\s*4px','grid-line':r'--rw-grid-line:\s*transparent','font-display':r'--rw-font-display:[^;]*Outfit','font-mono':r'--rw-font-mono:[^;]*JetBrains Mono'}; print({k:(v in t.lower() if k=='primary' else bool(re.search(v,t,re.S))) for k,v in want.items()}); css=''.join(open(f,encoding='utf-8').read() for f in glob.glob('apps/web/dist/_astro/*.css')); print('built:', {'primary':'#005aff' in css.lower(),'Outfit':'Outfit' in css,'grid-line-transparent':bool(re.search(r'--rw-grid-line:\s*transparent',css))})"
```

- 人机确认品牌主色后再执行：方案 A 工程蓝用 `#005aff`（accent `#ff5125`）；方案 B 地瓜橙红把两处 `#005aff` 换成 `#ff5125`（accent 换成 `#005aff`）。深浅两套的 accent/语义色值按规范 §2.3 原样核对（在阶段报告贴 `tokens.css` 的最终色值表）。
- 期望：`radius-*`、`grid-line`、`font-display`、`font-mono` 均 `True`；`built.primary` / `outfit` / `grid-line-transparent` 均 `True`。

### 3.3 壳层静态检查（主题按钮、旧下拉、mount.js、字体文件）

```bat
.venv\Scripts\python.exe -X utf8 -c "import glob,re; pages=glob.glob('apps/web/dist/**/*.html',recursive=True); r=lambda p: open(p,encoding='utf-8',errors='ignore').read(); rendered=[p for p in pages if 'http-equiv' not in r(p)]; no_toggle=[p.replace('apps/web/dist/','') for p in rendered if 'data-theme-toggle' not in r(p)]; oldopt=[p for p in rendered if 'data-theme-option' in r(p)]; staticsrc=[p.replace('apps/web/dist/','') for p in pages if re.search(r'<script[^>]+src=.?[^>]*ds-pet/mount\.js',r(p))]; print('html',len(pages),'rendered',len(rendered),'| missing toggle',len(no_toggle),no_toggle[:8]); print('old theme-option pages',len(oldopt)); print('static mount.js tags',len(staticsrc),staticsrc[:5]); idx=r('apps/web/dist/index.html'); print('index rw-pet:', 'rw-pet' in idx, '| toggle count:', idx.count('data-theme-toggle'))"
```

期望（P0 后）：`html 811 rendered 720 | missing toggle 0 []`、`old theme-option pages 0`、`static mount.js tags 0 []`、`index rw-pet: True`、`toggle count ≥ 1`（内联脚本若也引用该选择器会 >1；页面按钮唯一性在 §3.6 用 `querySelectorAll(...).length === 1` 验证）。
（如果 P0 实现改用别的属性名而非 `data-theme-toggle`，把扫描命令里的属性名换成实际实现并写进报告，语义要求不变：每个 Base 渲染页恰好 1 个主题切换按钮，且不再有旧 4 选项下拉。）

源码级核对（`Base.astro` 内联脚本与注入逻辑）：

```bat
.venv\Scripts\python.exe -X utf8 -c "import re; t=open('apps/web/src/layouts/Base.astro',encoding='utf-8').read(); print('modes:', re.findall(r'modes\s*=\s*\[[^\]]*\]', t)[:3]); print('mount.js count:', t.count('mount.js'), '| rw-pet count:', t.count('rw-pet'), '| static script tag:', bool(re.search(r'<script[^>]+src=[^\n]*mount\.js', t)))"
```

期望：`modes: ["modes = ['light', 'dark']"]`、`static script tag: False`、`rw-pet count` > 0、`mount.js count` ≥ 1（动态注入）。
另核对旧引用清零（`[data-theme-option]`、`themeOptions`、旧 4 选项点击处理不得留在 Base 里；`window.__rwTheme` 仍暴露 `{ modes, apply, mode }`，`rw:themechange` 事件仍派发）：

```bat
.venv\Scripts\python.exe -X utf8 -c "import glob,re; fs=glob.glob('apps/web/src/**/*.*',recursive=True)+glob.glob('packages/content/src/*.ts')+['packages/tokens/src/tokens.css']; hits=[(f.replace('apps/web/src/',''),m.group(0)) for f in fs if re.search(r'\.(astro|tsx|ts|css|md)$',f) for m in re.finditer(r'data-theme-option|themeOptions', open(f,encoding='utf-8',errors='ignore').read())]; print(hits or 'CLEAN')"
```

字体文件（若采用自托管方案）：

```bat
.venv\Scripts\python.exe -X utf8 -c "import os; print({f:os.path.exists('apps/web/dist/fonts/'+f) for f in ['outfit-latin-500.woff2','outfit-latin-600.woff2','outfit-latin-700.woff2']})"
```

期望 3 个均 `True`（若 P0 无法联网下载字体，按计划回退到系统字体 + 回退栈，在报告注明未启用自托管字体）。

### 3.4 看板娘按需加载（浏览器）

1. 清空站点数据后打开 `/`。Console：
   ```js
   ({ pet: localStorage.getItem('rw-pet'), dockHidden: document.querySelector('[data-site-pet]')?.hidden, dsPetResources: performance.getEntriesByType('resource').map(r => r.name).filter(n => n.includes('ds-pet')) })
   ```
   期望：`pet: null`、`dockHidden: true`、`dsPetResources: []`（Network 也不应有 `mount.js` / spritesheet 请求）。
2. 点击页脚「显示看板娘」开关（约 1 秒后）：
   ```js
   ({ pet: localStorage.getItem('rw-pet'), dockHidden: document.querySelector('[data-site-pet]')?.hidden, dsPetResources: performance.getEntriesByType('resource').map(r => r.name).filter(n => n.includes('ds-pet')), shadow: !!document.querySelector('[data-site-pet-mount]')?.shadowRoot })
   ```
   期望：`pet: 'on'`、`dockHidden: false`、`dsPetResources` 含 `mount.js` 与立绘资源、`shadow: true`。
3. 刷新：看板娘仍加载；`data-guide` 隐藏/提示条等既有行为正常。
4. 再次点击开关关闭并刷新：`rw-pet` 变为关闭态（`'off'` 或移除，按实现记录）、无 `ds-pet` 请求、dock 隐藏。
5. 切换站内路由/打开部件页后再关闭：开关在页脚可见，状态持久。
6. `vendor/ds-pet/**` 资产逐字节未变（§2.4 `mismatch` 应不含这些路径）。

### 3.5 Service Worker 缓存版本

```bat
.venv\Scripts\python.exe -X utf8 -c "t=open('apps/web/public/sw.js',encoding='utf-8').read(); print([l.strip() for l in t.splitlines() if 'const CACHE' in l][:2]); print('api skip kept:', '/api/' in t); print('dist copy same:', t==open('apps/web/dist/sw.js',encoding='utf-8').read())"
```

期望：`["const CACHE = 'robowiki-v3'"]`、`api skip kept: True`、`dist copy same: True`；`git diff apps/web/public/sw.js` 只应有版本号一行变化。

### 3.6 主题交互与兼容（浏览器）

1. **首屏无闪烁**：DevTools Network 设 Slow 3G，刷新已选深色的页面，首屏直接是深色（无浅→深跳变）；`<head>` 内联脚本在样式之前。
2. **切换**（Console）：
   ```js
   (() => { let fired = 0; addEventListener('rw:themechange', () => fired++); const b = document.querySelector('[data-theme-toggle]'); const before = window.__rwTheme.mode; b.click(); setTimeout(() => console.log({ before, after: window.__rwTheme.mode, theme: document.documentElement.dataset.theme, dark: document.documentElement.classList.contains('dark'), stored: localStorage.getItem('rw-theme'), fired }), 250) })()
   ```
   期望：`before/after` 为 `light`↔`dark`；`theme === after`；`dark === (after === 'dark')`；`stored === after`；`fired ≥ 1`；页面主题按钮唯一：`document.querySelectorAll('[data-theme-toggle]').length === 1`。
3. **刷新持久**：切到另一模式刷新，`dataset.theme` 保持，无闪烁；按钮 `aria-label` / `aria-pressed` 同步。
4. **旧值兼容**（每次执行一条后看 Console 输出，再执行下一条）：
   ```js
   localStorage.setItem('rw-theme','ios'); location.reload()
   ```
   刷新后：`[window.__rwTheme.mode, document.documentElement.dataset.theme, document.documentElement.classList.contains('dark')]` → `['light','light',false]`。
   - `ios-dark`、`test-dark` → `['dark','dark',true]`。
   - `warm`、`test`、`system`、`contrast` → `['light','light',false]`。
   - `window.__rwTheme.modes` 为 `['light','dark']`；`window.__rwTheme.apply('dark', true)` 仍可编程切换。
5. **移动端 390×844**：顶栏主题按钮可点；移动导航 `<details>` 可开合；主题切换后菜单状态正常。
6. **无网格背景**：Console `getComputedStyle(document.body).backgroundImage` → `'none'`；深浅两套页面背景为暖纸/暖炭纯色（目视）。

### 3.7 视觉抽查（深浅两套，桌面 + 移动）

- 卡片：`--rw-surface` + 1px `--rw-border` + 6px 圆角，无投影；hover 仅边框高亮 + `--rw-shadow-sm`，**无位移**（`getComputedStyle(card).transform === 'none'` 或 hover 前后一致）。
- 标签/按钮圆角不再出现 999px 胶囊（纯圆点除外）；`GroupPage` 卡片无 `translate/scale` hover 位移。
- 数字/参数/价格：等宽 + `tabular-nums`；单位间距正常；标题字体为 Outfit（或回退栈）。
- 顶栏：搜索表单、GitHub 链接、提建议入口、主题单按钮齐全；页脚：导航分组 +「显示看板娘」开关 + 许可行。
- `/en/` 页继承同一主题与字体（颜色是否还有 `bg-white`/`hover:bg-slate-700` 留给 P1 处理，P0 只验证主题切换不破版）。

---

## 4. P1 验证（文案去 AI 味 + PartDetail 去噪）

### 4.1 源码级句式扫描

执行 `ROBOWIKI_COPY_REPLACEMENT_AUDIT.md` §5.1（R1–R7 句式）与 §5.2（口径复读）两条命令。

- 期望：§5.2 输出 `CLEAN`；§5.1 输出 `CLEAN` 或仅剩已登记的「真实操作顺序」命中（如 `paths/electrical-14d` 的 D1–D14、`method` 步骤说明、`semantics` 步骤说明），逐条在阶段报告说明允许原因。
- 豁免文件（扫描本身已排除或在报告中标注）：`content/notice/notice.md`、`content/learn/**`、`content/competitions/*.md`（`hardware.md` 除外）；`method`、`semantics` 不在句式豁免内。
- 注意：源码级 R1 对 `SelectorConsole.tsx:669`、`CompareTable.tsx:319-321`、`lib/selector.ts:403` 的命中也要清零（审计 §2 已列出这三处单行文案，逻辑不改）。

### 4.2 构建后渲染文本扫描（指定 27 页）

句式扫描（期望：除最后一行 `done` 外无任何输出）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import re; pages='index catalog selector builds equipment materials suppliers tools open method semantics 404 contributors competitions compare submit sources paths/electrical-14d competitions/hardware en/index en/catalog en/suppliers en/contributors en/semantics en/sources en/learn/index'.split(); pats={'R1_xianzai':r'先[^。\n]{1,20}[，,]\s*再','R1_buan':r'不按[^。\n]{0,16}按','R2_bushi':r'不是[^。\n]{0,24}而是','R4_preachy':r'比十页通用建议有用|后面全错|才可能真的复现','R5_market':r'值得先看|从哪进去|怎么用本站|选型主战场','R6_empty':r'赋能|一站式|全方位|释放潜力|轻松上手|丰富完善|繁荣活跃'}; strip=lambda h: re.sub(r'<[^>]+>',' ',re.sub(r'<(script|style)[^>]*>.*?</\1>',' ',h,flags=re.S)); [print(pg,n,'|',m.group(0).strip()[:50]) for pg in pages for h in [open('apps/web/dist/'+pg+'.html',encoding='utf-8').read()] for t in [re.sub(r'\s+',' ',strip(h))] for n,pat in pats.items() for m in re.finditer(pat,t)]; print('done')"
```

口径复读扫描（豁免 `/method`、`/semantics`、`/notice`；期望只有 `done`）：

```bat
.venv\Scripts\python.exe -X utf8 -c "import re; pages='index catalog selector builds equipment materials suppliers tools open 404 contributors competitions compare submit sources paths/electrical-14d competitions/hardware en/index en/catalog en/suppliers en/contributors en/semantics en/sources en/learn/index'.split(); p=r'不猜[、，]?不用同类填补|缺失(显示|写) ?null|不卖零件|不收佣金|不是 ?0|后面全错'; strip=lambda h: re.sub(r'<[^>]+>',' ',re.sub(r'<(script|style)[^>]*>.*?</\1>',' ',h,flags=re.S)); [print(pg,'|',m.group(0)[:50]) for pg in pages for h in [open('apps/web/dist/'+pg+'.html',encoding='utf-8').read()] for t in [re.sub(r'\s+',' ',strip(h))] for m in re.finditer(p,t)]; print('done')"
```

基线（P1 前）：第一条在 13 个页面共 21 条命中；第二条几乎每页都有命中（全站页脚「不卖零件、不收佣金」+ 导航 `catalog.desc`「缺失写 null」+ 页面正文）。
**实现提醒**：全站页脚 tagline 在 `Base.astro:337`、导航描述在 `packages/content/src/index.ts`（`WEB_NAV`）。若 P0 未顺手改 `Base.astro:337`，P1 必须把 `Base.astro` 列入 P1 变更清单并做白名单登记，否则这两条扫描无法清零。
其余豁免：`learn.html` 正文（`content/learn/**`）与 `notice.html` 不在上述页面集合内；`learn` 落地页 kicker（`_GuideLanding.astro:73`）由 §4.1 源码 R7 与人工目视确认。

### 4.3 详情页全量扫描（427 个 PartDetail 页）

以下四条均以 `part-badges` 标记识别 PartDetail 页（baseline 实测 = 427 页，与 `catalog.json` 条数一致；若页数 ≠ 427，先停下核对数据版本前置项）。

**① 营销/口径噪音（必须 0 命中）**

```bat
.venv\Scripts\python.exe -X utf8 -c "import re,glob; bad=re.compile(r'优惠券\s*/\s*标签|运费券|满\d+-\d+|最高\d+折|近30天最低价|SMT补贴|返\d+\x25|私有库|>数据口径<|缺失显示'); det=[(p,h) for p,h in [(p,open(p,encoding='utf-8').read()) for p in glob.glob('apps/web/dist/parts/*/*.html')] if 'part-badges' in h]; hits=[(p.replace('apps/web/dist/',''),m.group(0)) for p,h in det for m in bad.finditer(h)]; print('detail pages',len(det),'| hits',len(hits),hits[:12])"
```

基线：`detail pages 427 | hits 1062`；P1 后期望 `detail pages 427 | hits 0 []`。

**② 规格区重复中文标签（必须 0 页）**

```bat
.venv\Scripts\python.exe -X utf8 -c "import re,glob; st=lambda h: re.sub(r'\s+',' ',re.sub(r'<[^>]+>',' ',h)).strip(); lab=lambda d: st(re.match(r'\s*<span[^>]*>(.*?)</span>',d,re.S).group(1)) if re.match(r'\s*<span[^>]*>(.*?)</span>',d,re.S) else st(d); det=[(p,h) for p,h in [(p,open(p,encoding='utf-8').read()) for p in glob.glob('apps/web/dist/parts/*/*.html')] if 'part-badges' in h]; bad=[]; [bad.append((p.replace('apps/web/dist/',''),sorted({x for x in labs if labs.count(x)>1}))) for p,h in det for sec in [re.search(r'aria-labelledby=.specs..*?</section>',h,re.S)] if sec for labs in [[lab(d) for d in re.findall(r'<dt[^>]*>(.*?)</dt>',sec.group(0),re.S)]] if any(labs.count(x)>1 for x in labs)]; print('detail pages',len(det),'| dup pages',len(bad),bad[:8])"
```

基线：`detail pages 427 | dup pages 26`（20 个 chip 页同值重复 + 3 页同标签异值 params + 3 页顶层同标签，见审计 §3.1）；P1 后期望 `detail pages 427 | dup pages 0 []`。
注意：命令依赖规格区保留 `aria-labelledby="specs"` 且 `<dt>` 内第一个 `<span>` 是中文标签（与现状一致）。若 P1 改动该结构，须同步调整选择器并保证语义断言不变（同一页规格区相同中文标签只出现一次）。

**③ 口径链接与三分组（必须 427 / 0 / 0）**

```bat
.venv\Scripts\python.exe -X utf8 -c "import glob; det=[(p,h) for p,h in [(p,open(p,encoding='utf-8').read()) for p in glob.glob('apps/web/dist/parts/*/*.html')] if 'part-badges' in h]; no_link=[p.replace('apps/web/dist/','') for p,h in det if '口径说明' not in h]; nogrp=[p.replace('apps/web/dist/','') for p,h in det if '还没有公开参数' not in h and not any(g in h for g in ['核心电气','封装与接口','采购与资料'])]; print('detail pages',len(det),'| missing link',len(no_link),no_link[:6]); print('missing groups',len(nogrp),nogrp[:6])"
```

基线：`missing link 427`、`missing groups 419`（8 页本就无参数、显示空态）；P1 后期望 `missing link 0 []`、`missing groups 0 []`。

**④ 行数守恒（防误删有效参数）**

```bat
.venv\Scripts\python.exe -X utf8 -c "import re,glob; det=[h for h in [open(p,encoding='utf-8').read() for p in glob.glob('apps/web/dist/parts/*/*.html')] if 'part-badges' in h]; secs=[re.search(r'aria-labelledby=.specs..*?</section>',h,re.S) for h in det]; tot=sum(len(re.findall(r'<dt[^>]*>.*?</dt>',s.group(0),re.S)) for s in secs if s); print('detail pages',len(det),'spec sections',sum(1 for s in secs if s),'total dt rows',tot)"
```

基线：`detail pages 427 spec sections 427 total dt rows 5062`。
P1 后（保持一行一 `<dt>` 结构时）期望 `total dt rows 4924` = 5062 − 84（重复标签行）− 54（27 页 × `coupon`/`tags` 两行）。若某类行改用非 `<dt>` 结构渲染，给出等价的逐页行数对照，并至少人工核对 3 个样本页确认无有效字段丢失。

**人工必看 9 页**（3 个代表样本 + 6 个标签碰撞页）：
`parts/chip/adi-max17048g-t10.html`、`parts/motor_bldc/hobbywing-xrotor-2207-5sl-1980kv.html`、`parts/open_hw/qmini.html`；`parts/open_hw/huashuo0804-t5450ddar.html`、`parts/open_hw/infinite-future-robomaster-c.html`、`parts/open_hw/oneasone-lm5148-48v-24v.html`、`parts/controller_low/damiao-dm-mc-board02.html`、`parts/controller_low/dji-robomaster-c.html`、`parts/lidar/unitree-l2.html`。
核对点：不再出现第二个「工作电压」；`coupon`/`tags` 不进参数表；`jlc_library` 仍以「基础库/扩展库」标签可见；`price_tiers`/库存/交期/资料链接仍在；组标题与空组不渲染；页内 `口径说明 ↗` 指向 `/semantics.html`；底部「数据口径」卡消失；`N 项有值 · M 项为 null` 计数随行数变化且合理。

### 4.4 生成物与数据契约不变（必须 True）

```bat
.venv\Scripts\python.exe -X utf8 -c "import json,hashlib,os; f='docs/refactor-prep/generated-baseline-sha256.json'; b=json.load(open(f,encoding='utf-8')) if os.path.exists(f) else {}; cur=hashlib.sha256(open('apps/web/public/catalog.json','rb').read()).hexdigest(); print('baseline exists', bool(b), '| catalog identical', cur==b.get('apps/web/public/catalog.json'))"
```

期望：`baseline exists True | catalog identical True`（若 P1 误改了数据或生成脚本，先查 `git status` 是否有意外改动）。

### 4.5 浏览器冒烟

- 打开 3 个样本详情页 + `huashuo0804-tps5450ddar`：首屏参数分组可读；移动端 390×844 不横向溢出。
- 「加入对比」：点击后 `localStorage.getItem('rw-compare')` 含该 `id`，跳转 `/compare.html`；已选 4 个时提示「最多对比 4 个」且不跳转（沿用既有脚本逻辑）。
- 仿真参数卡：复制 MJCF/URDF/JSON 按钮显示「已复制」；`<details>` 参数 JSON 可展开。
- 资料与仓库链接可点；`口径说明 ↗` 跳到 `/semantics.html`。
- `/en/` 7 页 200：`/en/`、`/en/catalog.html`、`/en/suppliers.html`、`/en/contributors.html`、`/en/semantics.html`、`/en/sources.html`、`/en/learn/`；无 404 资源。
- `/method.html`、`/semantics.html`、`/notice.html` 仍保留口径说明（豁免页未被误删）；`/learn/` 落地页无 `教程库 / Library` 类双语 kicker。

---

## 5. P2 验证（首页 4 块、目录表格视图、交互回归）

### 5.1 首页结构与文案（构建后）

```bat
.venv\Scripts\python.exe -X utf8 -c "import re; t=open('apps/web/dist/index.html',encoding='utf-8').read(); txt=re.sub(r'\s+',' ',re.sub(r'<[^>]+>',' ',re.sub(r'<(script|style)[^>]*>.*?</\1>',' ',t,flags=re.S))); print('h1:', re.sub(r'<[^>]+>','',re.findall(r'<h1[^>]*>(.*?)</h1>',t,re.S)[0]).strip()[:80]); print('h2:', [re.sub(r'<[^>]+>','',h).strip() for h in re.findall(r'<h2[^>]*>(.*?)</h2>',t,re.S)]); print('search:', '/search.html' in t, '| gone:', {g:(g not in txt) for g in ['从哪进去','怎么用本站','值得先看','4 层 + 1 大脑','系统集成·大脑']}); print('stats:', {s:(s in txt) for s in ['352','75','42','234','data-v2026.12.8']})"
```

期望（数据版本为 `data-v2026.12.8` 时）：
- `h1` 为定稿短标题（计划：`RoboWiki 机器人工程知识库`；不含「（内测）」与长句）；
- `search: True`；
- `gone` 全 `True`（旧「从哪进去 / 怎么用本站 / 值得先看 / 4 层 + 1 大脑 / 系统集成·大脑」均不再出现）；
- `stats` 全 `True`（352 部件、75 设备、42 方案、234 渠道、`data-v2026.12.8` 由构建期变量得出，非手写死值）；
- `h2` 列表人工复核：只对应 4 个区块（核心品类 / 常用部件速览 / FAQ 或社区等），无旧区块标题；页头/页脚自带的 h2（找东西、教程与参与、关于）不算。
- 统计数字来源核对：`pipeline/build_site.py` 生成的 `apps/web/src/data/site-meta.json` 与 `catalog.json.meta.record_count` 一致；若数据版本前置项未解决（仍是 417），`352/75/427` 不会出现，先停下处理前置项。

首页 4 块目视（桌面 + 移动）：① 紧凑 hero（≤340px、搜索框、主按钮、「选型台（试验版）」）；② 品类矩阵（灰底）；③ 常用部件速览（每卡 ≤4 个参数 + 价格）；④ 社区/FAQ 区（2 个 Issue 入口 + `/submit.html`）。全页无「01–04」装饰编号、无新套话（§4.2 命令对 `index` 复跑应无命中）。

### 5.2 目录页 / 表格视图（浏览器，`/catalog.html`）

1. 默认视图加载：显示部件总数与首屏列表；Network `/catalog.json`（或内嵌数据）200，Console 无 error。
2. 切换到表格视图：出现 `<table>` 或等效网格，表头列（型号/厂商/品类/关键参数/价格/评分/操作）；表头排序（点列头切换 asc/desc，排序结果与旧下拉一致）；切回卡片视图状态不丢。
3. 筛选组合：搜索 `DM4310` → 命中关节电机条目；品类 chip `chip` → URL 同步 `?category=chip`；`有优惠`（`offer=1`）、`有开源方案`（`build=1`）、参数范围（`r=key:lo~hi`）逐个验证；清空恢复；品牌下拉 + 子类 chip + 排序（综合/数值字段）可用；「加载更多」正常。
4. 对比托盘：卡片与表格视图都能勾选/取消；`localStorage['rw-compare']` 与勾选一致；满 4 个再选第 5 个给出上限提示；「去对比」跳 `/compare.html`。
5. 视图切换只改 UI 状态，不改筛选/分页/对比 state（切回后已选条件与已勾选仍在）。
6. 移动端 390×844：表格可横向滚动不撑破页面；筛选 chips 可横滑；参数面板默认收起可展开。

### 5.3 对比页（`/compare.html`）

1. 从两个详情页各「加入对比」后打开 `/compare.html`：两列表头为对应部件，差异项高亮，仅差异开关（`diffOnly`）可用；URL 同步 `?ids=a,b`。
2. 直接访问 `/compare.html?ids=<id1>,<id2>,<id3>` 可复现；`rw-compare` 为空时也按 URL 渲染。
3. 增加/移除列：加第 4 列可用，第 5 列被阻止（`MAX = 4`）；移除后 `?ids=` 同步更新（`history.replaceState` 不刷页）。
4. 从部件库对比托盘进入与从详情页进入行为一致；Console 无 error；`catalog.json` 加载失败时仍显示既有错误提示。

### 5.4 选型台（`/selector.html`，交互逻辑零改动回归）

1. 选构型/档位/执行器角色 → 结果区出 BOM 与估算。
2. **导出 BOM JSON**：下载文件为合法 JSON（`JSON.parse` 通过，含 `lines`/需求字段）；**导出 CSV** 可打开；**导入 BOM** 选刚导出的 JSON → 提示「已导入 N 行 BOM」并恢复状态；导入坏文件 → 提示「导入失败：不是有效的 RoboWiki BOM JSON。」。
3. **分享链接**：操作后地址栏出现 `#b=…`；复制该 URL 在新标签打开 → 状态还原。
4. **MJCF/URDF**：复制按钮提示「MJCF 已复制」；下载按钮产出文件非空；URDF 缺失档位仍显示原有提示文案。
5. 重置按钮恢复默认；Console 无 error。
6. 只改了 `SelectorConsole.tsx:669` 提示文案与 `lib/selector.ts:403` advice 文案（其余逻辑未改：`git diff --stat` 核对改动行数，若逻辑文件 diff 超过文案行数则停下复核）。

### 5.5 回归

- 复跑 §3 全部命令（P0 检查）与 §4.1–§4.3 全部扫描：结果保持 0/CLEAN。
- §2.2 路由 diff：`removed: NONE`；`added: NONE`。
- §2.3 构建：771 页 / `html 811 rendered 720 redirect 91`。
- 抽查 `/builds/<slug>.html`（如 `/builds/amazing-hand.html`）、`/equipment.html`、`/materials.html`、`/suppliers.html` 交互无回归；顶部导航与移动端菜单正常。
- `catalog.json` 哈希同 §4.4（`catalog identical True`）。

---

## 6. P3 验证（硬件 API、llms.txt、`/circuits/`）

### 6.1 前置项与数据流水线

1. 确认数据锁前置项已解决（**必须**，见验收文档 §1）：
   ```bat
   .venv\Scripts\python.exe -X utf8 -c "import json; l=json.load(open('data.lock.json',encoding='utf-8')); print(l.get('data_version'), l.get('schema_version'), l.get('counts'))"
   ```
   期望 `data-v2026.12.8` 且 `counts.parts == 427`；若仍是 `data-v2026.11.12.5` / 417，**停止 P3**，先走数据锁 PR。
2. 打 P3 前快照（§2.1 换名 `generated-P3-before-sha256.json`）。
3. 跑数据流水线（只在 P3 分支、快照之后）：
   ```bat
   cd /d D:\ROBOSelect\RoboWiki.github.io
   .venv\Scripts\python.exe -m pipeline validate
   .venv\Scripts\python.exe -m pipeline build
   ```
   若提示缺少环境变量，按根目录 `.env` 的 `ROBOWIKI_DATA_DIR`、`ROBOWIKI_SCHEMA_DIR`、`ROBOWIKI_ASSETS_DIR` 先 `set` 再执行（以 P3 开工时实测为准）。`validate` 必须 0 错误；`build` 记录输出的条目统计（应含 427）。
4. `astro build`（§2.3）；再跑 §2.1 快照对比：除 `apps/web/public/llms.txt`、新生成的 `apps/web/public/api/v1/**`、`apps/web/public/llms-hardware.txt`（以及 `catalog.json` 的 `generated_at` 时间戳，若变）外不应有其它改动；`apps/web/public/*.json` 内其它文件应逐字节一致，否则停下排查。
5. 新生成物入库边界：`git status --porcelain` 中不得出现 `apps/web/public/api/`、`llms-hardware.txt`、`llms.txt`（`.gitignore` 已加规则）；若团队决定提交生成 JSON，则按计划二选一并在报告登记。

### 6.2 `/api/v1/semantics` 404 修复

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -X utf8 -c "import json,os; p='apps/web/dist/api/v1/semantics.json'; s='apps/web/dist/semantics.json'; print('api exists', os.path.exists(p), '| old exists', os.path.exists(s)); print('same bytes', bool(os.path.exists(p)) and open(p,'rb').read()==open(s,'rb').read()); d=json.load(open(p,encoding='utf-8')) if os.path.exists(p) else {}; print('version', d.get('version'), '| keys', sorted(d.keys())[:8])"
.venv\Scripts\python.exe -X utf8 -c "import re; ps=['semantics.html','sources.html']; [print(p, 'json-link', '/api/v1/semantics.json' in t, '| bare-link', bool(re.search(r'/api/v1/semantics(?![.\w])', t))) for p in ps for t in [open('apps/web/dist/'+p,encoding='utf-8').read()]]"
```

期望：`api exists True | old exists True`、`same bytes True`、`version 1.2.0`；两页均 `json-link True | bare-link False`（基线为 `json-link False | bare-link True`）。
浏览器（preview）：打开 `/api/v1/semantics.json` → 200 且 JSON 可解析；`/semantics.json` 仍 200；`/semantics.html` 与 `/sources.html` 上的 API 链接点击直达 JSON（不再 404）。

### 6.3 `llms.txt` 统计口径

```bat
.venv\Scripts\python.exe -X utf8 -c "import re; t=open('apps/web/dist/llms.txt',encoding='utf-8').read(); print('bad 427 parts:', re.findall(r'427\s*(个部件|件)', t)[:5]); print('good stats:', bool(re.search(r'352\s*个部件', t) and re.search(r'75\s*台设备', t) and re.search(r'427\s*条目', t))); print('preachy:', [s for s in ['不猜','不卖零件','不收佣金','不是 0','缺失写'] if s in t])"
.venv\Scripts\python.exe -X utf8 -c "import re,os; t=open('apps/web/dist/llms.txt',encoding='utf-8').read(); urls=sorted(set(re.findall(r'https://robowiki\.org\.cn(/[^\s)）]+)', t))); bad=[u for u in urls if not (os.path.exists('apps/web/dist'+u.split('#')[0]) or os.path.exists('apps/web/dist'+u.split('#')[0]+'.html'))]; print('urls',len(urls),'missing',len(bad),bad[:8])"
```

期望：`bad 427 parts: []`、`good stats: True`、`preachy: []`；`missing 0 []`（基线 `missing 0 []`，528 条 URL）。另人工读一遍头部四行与「机器可读数据」清单：新增 `api/v1/semantics.json` 与 `api/v1/hardware/index.json` 链接，口径说教只留事实描述（规则集中指向 `/method`、`/semantics`）。

### 6.4 硬件结构化导出（`/api/v1/hardware/*` 与 `llms-hardware.txt`）

```bat
.venv\Scripts\python.exe -X utf8 -c "import json,os; base='apps/web/dist/api/v1/hardware/'; idx=json.load(open(base+'index.json',encoding='utf-8')); print('meta', idx.get('meta')); print('counts', idx.get('counts')); cats=idx.get('categories',[]); miss=[c['file'] for c in cats if not os.path.exists(base+c['file'])]; bad=[]; [bad.append((c['id'], len(json.load(open(base+c['file'],encoding='utf-8')).get('items',[])), c.get('count'))) for c in cats if os.path.exists(base+c['file'])]; print('cats',len(cats),'missing files',miss); print('count check', bad)"
.venv\Scripts\python.exe -X utf8 -c "import json,os; base='apps/web/dist/api/v1/hardware/'; fs=['index.json','dcdc.json','ldo.json','mcu.json','mosfet.json','transceiver.json','sense_protect.json','connector.json','circuits.json','rules.json']; print({f:os.path.exists(base+f) for f in fs}); r=json.load(open(base+'rules.json',encoding='utf-8')) if os.path.exists(base+'rules.json') else {}; print('rules keys', sorted(r.keys())[:10])"
.venv\Scripts\python.exe -X utf8 -c "import json; d=json.load(open('apps/web/dist/api/v1/hardware/dcdc.json',encoding='utf-8')); num=['vin_min_v','vin_max_v','vout_min_v','vout_max_v','iout_max_a','fsw_khz','price_1','stock']; bad=[(it.get('id'),k,it.get(k)) for it in d.get('items',[]) for k in num if it.get(k) is not None and not isinstance(it.get(k),(int,float))]; print('dcdc items',len(d.get('items',[])),'non-numeric',len(bad),bad[:8])"
.venv\Scripts\python.exe -X utf8 -c "import json; c=json.load(open('apps/web/dist/catalog.json',encoding='utf-8')); ids={p['id'] for p in c['parts']}; d=json.load(open('apps/web/dist/api/v1/hardware/dcdc.json',encoding='utf-8')); bad=[it.get('id') for it in d.get('items',[]) if it.get('id') not in ids]; print('dcdc items',len(d.get('items',[])),'unknown ids',len(bad),bad[:8])"
.venv\Scripts\python.exe -X utf8 -c "import os; p='apps/web/dist/llms-hardware.txt'; print('exists', os.path.exists(p)); t=open(p,encoding='utf-8').read() if os.path.exists(p) else ''; print('links', {f:(f in t) for f in ['hardware/index.json','hardware/dcdc.json','hardware/ldo.json','hardware/connector.json','hardware/rules.json']})"
```

期望（`data-v2026.12.8` 实测计数）：
- `index.json` 有 `meta`（含 `data_version` / `generated_at` / `schema_version`）与 `counts`；`categories` 覆盖 `dcdc, ldo, mcu, mosfet, transceiver, sense_protect, connector`；`missing files []`；每个类目 `len(items) == count`。
- 10 个文件全部 `True`（**空类目也要有文件**：`mcu`、`mosfet`、`sense_protect` 当前数据为 0 → `items: []`、`count: 0`，不得省略文件）。
- 参考计数：`dcdc 9`、`ldo 6`、`transceiver 1`、`connector 24`（若因数据仓增补而变化，以当次数据仓统计为准并在报告记录）。
- 数值字段只能为 `number | null`（`non-numeric 0`）；`dcdc` 条目 `id` 必须都存在于 `catalog.json`（`unknown ids 0`）；解析失败的条目在 `errata`/`parse_notes` 注明，不得猜值。
- `circuits.json` 存在（首批可为 `{count: 0, items: []}` 占位）；`rules.json` 存在且能被 JSON 解析、含字段/单位/枚举定义；`llms-hardware.txt` 存在且 5 个链接标记全部 `True`。
- 抽查 1 个 dcdc 条目（如 `ti-tps5430ddar` 对应记录）与 `catalog.json` 原始 `specs` 数值一致（单位换算在 `rules.json` 写明）。

### 6.5 `/circuits/` 标准电路模块

```bat
.venv\Scripts\python.exe -X utf8 -c "import os,glob; print('index', os.path.exists('apps/web/dist/circuits/index.html'), '| details', [p.replace('apps/web/dist/circuits/','') for p in glob.glob('apps/web/dist/circuits/*.html')][:8])"
```

- 期望：`index True`；至少 1 个详情页（按首批 5 个模块计划）；每页 5 段固定结构标题齐全（适用边界 / 核心器件与外围计算 / 推荐 BOM 表 / 关键网络连接约束 / PCB Layout 检查项），BOM 中站内部件链接（`/parts/...`）全部 200。
- 浏览器：`/circuits/` 列表可进入详情；移动端不溢出；Console 无 error。
- 若在 `WEB_NAV` 或 `search-index.json.ts` 追加了入口，按「只追加不改既有字段」验证：`search-index.json.ts` 既有条目字段（`k/t/d/u/x`）不变；导航原有 7 项语义不变。

### 6.6 `catalog.json` 兼容与全量回归

1. P3 开工前已在分支上生成结构快照：
   ```bat
   .venv\Scripts\python.exe -X utf8 -c "import json; c=json.load(open('apps/web/public/catalog.json',encoding='utf-8')); print('top', sorted(c.keys())); print('meta', sorted(c.get('meta',{}).keys())); print('parts', len(c['parts'])); print('union', sorted(set(k for p in c['parts'] for k in p.keys())))" > docs\refactor-prep\catalog-schema-before.txt
   ```
   P3 后再执行一次输出到 `catalog-schema-after.txt`；`fc /b docs\refactor-prep\catalog-schema-before.txt docs\refactor-prep\catalog-schema-after.txt`（或肉眼/`python` 比较）必须一致（`parts 427`、`meta` 4 键、`union` 字段集相同）。当前基线 union 为：`armature, bits, builds, can, category, depthRange, featured, fps, gear, id, iface, image, len, mass, mcu, model, notes, npuTops, od, odrHz, offer, offers, price, ramGb, rangeM, rating, rpm, slug, soc, specs, subtype, subtypeLabel, tauPeak, tauRated, vendor`。
2. 复跑 §3、§4.1–§4.3、§5.5 命令：全部保持 0/CLEAN。
3. §2.2 路由 diff：`removed: NONE`；`added` 仅列出新增（如 `circuits/index.html`、`circuits/<slug>.html` 等），人工确认无旧路由消失。
4. 浏览器回归：首页、部件详情、对比、选型台（导出/导入/分享）各做一遍 §5.4 的 1–4 步；`/api/v1/hardware/index.json` 直接访问 200。

---

## 7. 证据留存

每阶段完成后，把下列内容贴进 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` 对应阶段证据表（或其中引用的 `phase-Pn.report.md`）：

1. 分支名、`git rev-parse HEAD`、`git diff --stat`、`git status --porcelain`（排除 `clients/`、`wiki/`、`docs/refactor-prep/`）。
2. §2.4 白名单核对结果（改动集合 ⊆ 阶段白名单；PROTECT 哈希一致）。
3. 构建输出末 5 行 + §2.3 产物计数。
4. 阶段对应章节每条「必须」命令的完整输出（0 命中/全 True 的证据）。
5. 浏览器冒烟记录：页面、操作、期望、实际（文字；不保存本地截图）。
6. 失败项与回滚记录（如有）：失败命令、原因、处理级别（回滚文档 §5）。
