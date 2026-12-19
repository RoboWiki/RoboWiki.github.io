# RoboWiki Git 备份与回滚方案

- 生成日期：2026-12-18
- 适用仓库：`D:\ROBOSelect\RoboWiki.github.io`（站点仓，当前 `main`）
- 关联数据仓：`D:\ROBOSelect\RoboWiki`（核心数据仓，本方案只做只读引用，不在本轮改动）
- 说明：**本文件只是方案**。准备阶段未创建 tag、未建分支、未提交、未推送。以下命令在获得人工授权、正式开始整改时执行；均可在 `cmd.exe` 中直接粘贴（从仓库根目录执行）。

---

## 1. 基线记录（实测）

| 项 | 值 |
|---|---|
| 当前分支 | `main` |
| HEAD（完整 SHA） | `d979da6402e4c8713c02d93c19d71b8db4bdc946` |
| HEAD（短） | `d979da6` |
| 近 5 条提交 | `d979da6`、`e3e1992`、`88cd824`、`757ba14`、`e917e06` |
| 工作区状态（准备阶段开始时） | 仅未跟踪 `clients/`、`wiki/`；无已修改的跟踪文件 |
| 准备阶段新增 | `docs/refactor-prep/`（6 个文档，未跟踪，属于交付物，阶段分支提交时一并纳入或单独文档提交均可，建议随 P0 分支首个提交一起带上） |
| 本地生成物（gitignore，不入库） | `.data/`、`apps/web/src/data/*.json`、`apps/web/public/{catalog,materials,robots,software,suppliers,contributors,learn,ratings,semantics,protocols}.json`、`apps/web/public/llms.txt`、`apps/web/public/{parts,share}/`、`apps/web/dist/`、`apps/web/public/parts/<cat>/index.html`、`apps/web/public/en/index.html`、`apps/web/public/en/learn/index.html` |
| 基线构建 | `cd /d D:\ROBOSelect\RoboWiki.github.io\apps\web && node .\node_modules\astro\bin\astro.mjs build` → 退出码 0，771 页，`dist` 811 个 `.html`（Node v24 便携版；系统 Node 22.12 亦可） |
| 数据版本现状 | `data.lock.json` = `data-v2026.11.12.5`；本地 `.data/` 与生成物 = `data-v2026.12.8`（见整改计划 §1.2，前置项） |

> `clients/`、`wiki/` 是准备阶段之前就存在的本地未跟踪目录，**不属于整改范围，不删除、不提交、不 stash**。所有 diff/status 检查都排除它们。

---

## 2. 备份策略

### 2.1 基线 tag（仅本地，不推送）

命名：`backup/pre-refactor-20261218`（日期按实际执行日调整也可，但一旦创建不要复用/移动）。

在获得授权后、修改任何文件前执行（cmd.exe）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
git rev-parse HEAD
git status --porcelain
git tag -a backup/pre-refactor-20261218 d979da6402e4c8713c02d93c19d71b8db4bdc946 -m "RoboWiki pre-refactor baseline (P0-P3 before changes)"
git show --no-patch backup/pre-refactor-20261218
```

注意：
- 只创建本地 tag，**不执行** `git push origin backup/pre-refactor-20261218`。
- 创建 tag 后不要再 amend / rebase `d979da6` 及更早提交。
- 如需同时保留一份「实验分支保护」，可再从该 tag 建 `backup/pre-refactor-20261218-branch`（可选）。

### 2.2 生成物与数据快照（git 管不到的部分）

`.data/` 和生成物被 gitignore，回滚分支不会还原它们。进入 P0 前与 P3 前各做一次哈希快照（只读，不复制大文件；如需恢复到旧数据，重新解压 `.data/robowiki-data-v2026.12.8.tar.gz` 并重跑 `python -m pipeline build`）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -c "import hashlib,glob,os,json; fs=['data.lock.json']+sorted(glob.glob('apps/web/src/data/*.json'))+sorted(glob.glob('apps/web/public/*.json'))+['apps/web/public/llms.txt']; out={f:hashlib.sha256(open(f,'rb').read()).hexdigest() for f in fs if os.path.exists(f)}; open('docs/refactor-prep/generated-baseline-sha256.json','w',encoding='utf-8').write(json.dumps(out,ensure_ascii=False,indent=1)); print(len(out),'files hashed')"
```

（该 JSON 为准备/验收辅助记录，可随阶段报告附上；如不希望入库，可写到仓库外临时目录。）

### 2.3 SHA256 变更白名单清单

- 文件：`docs/refactor-prep/ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv`
- 列：`phase, action, path, file_type, size_bytes, sha256, notes`
- 用途：
  1. 开工前核对每个候选文件的当前哈希与清单一致（确认基线未被改动）；
  2. 每阶段结束核对「实际改动的文件集合 ⊆ 该阶段白名单」；
  3. 回滚后可校验文件是否恢复到清单中的原始 SHA256（`PROTECT` 文件必须与基线哈希一致）。

基线校验命令（cmd.exe）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -c "import csv,hashlib,os; rows=list(csv.DictReader(open('docs/refactor-prep/ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv',encoding='utf-8-sig'))); bad=[]; [bad.append(r['path']) for r in rows if r['sha256'] and os.path.exists(r['path']) and hashlib.sha256(open(r['path'],'rb').read()).hexdigest()!=r['sha256']]; print('mismatch:', bad)"
```

---

## 3. 分支模型

| 分支 | 来源 | 内容 | 合并方向（后续由维护者经 PR 走） |
|---|---|---|---|
| `main` | — | 受保护；不直接提交 | — |
| `refactor/p0-theme` | `main`（基线 tag） | P0 主题令牌、壳层、看板娘默认关闭、字体 | → `main` 的 PR（1 approve + validate/pr-gate） |
| `refactor/p1-copy` | `refactor/p0-theme`（**验收通过后**） | P1 文案 + PartDetail | → 前序分支/`main` PR |
| `refactor/p2-layout` | `refactor/p1-copy`（验收通过后） | P2 首页 4 块 + 目录表格视图 | → PR |
| `refactor/p3-hardware-api` | `refactor/p2-layout`（验收通过后） | P3 API、llms、circuits | → PR |

创建命令（逐阶段执行，示例为 P0；后续阶段把分支名替换即可）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
git switch main
git status --porcelain
git switch -c refactor/p0-theme backup/pre-refactor-20261218
```

说明：
- 分支名以 `refactor/` 前缀隔离，不占用 `ccc` / `ccc-preview` 等既有分支。
- 若阶段验收不通过并决定重做：不把未验收提交合入下一阶段，直接重建该阶段分支（见 §5.2）。
- 不执行 `git push`、`git push --force`、`git reset --hard main` 等远端/主干操作。是否推送 `refactor/*` 分支由人工在阶段结束确认后决定（默认**不推**）。

---

## 4. 每阶段变更闭环（白名单强制）

1. **提交拟改清单**：在 `docs/refactor-prep/` 生成 `phase-P0.changes.txt`（每行一个相对路径，来自 CSV 中该阶段行；应含「将新增」的文件路径）。人工确认文字回复后开始改。
2. **修改**：只对清单内文件 `Read` → `Edit`；不 `git add` 未在清单内的文件；`clients/`、`wiki/` 永远不碰。
3. **边界检查**（cmd.exe）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
git status --porcelain
git diff --stat
git diff --name-only > docs\refactor-prep\phase-P0.actual.txt
```

4. **白名单比对**（PowerShell 或 Python 均可；示例用 venv Python）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
.venv\Scripts\python.exe -c "exp={x.strip() for x in open('docs/refactor-prep/phase-P0.changes.txt',encoding='utf-8') if x.strip()}; imp={x.strip() for x in open('docs/refactor-prep/phase-P0.actual.txt',encoding='utf-8') if x.strip()}; extra=sorted(imp-exp); print('extra:', extra); assert not extra, 'OUT OF WHITELIST'"
```

（`actual.txt` 建议同时包含未跟踪新文件：`git status --porcelain` 里 `??` 行；上面命令的 `git diff --name-only` 只含已跟踪改动，补充一条 `git ls-files --others --exclude-standard` 排除 `clients/`、`wiki/` 后再比对。）

5. **构建 + 定向验证**：见 `ROBOWIKI_VALIDATION_AND_SMOKE_PLAN.md`。
6. **提交**：只在阶段内提交，commit message 写明阶段与验收点，例如：

```bat
git add packages/tokens/src/tokens.css apps/web/src/styles/global.css apps/web/src/layouts/Base.astro ...
git commit -m "refactor(p0): converge theme tokens to light/dark, single toggle, pet opt-in"
```

（按规范始终新建 commit，不 amend 已发布提交；不推送。）

7. **阶段报告 → 人工验收**：更新 `ROBOWIKI_REFACTOR_ACCEPTANCE.md` 对应章节与 `phase-P0.report.md`（可选），确认通过后进入下一阶段。

---

## 5. 回滚预案

### 5.1 级别 0：阶段内未提交改动（最常用）

把工作区恢复到当前阶段分支的上一个提交（只回滚已跟踪文件；新文件手动删除）：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
git restore --source=HEAD --staged --worktree .
git status --porcelain
```

只回滚某个文件：`git restore --source=HEAD --worktree -- packages/tokens/src/tokens.css`
删除本阶段新增但未跟踪的文件（先确认路径在清单内）：`del apps\web\public\fonts\outfit-latin-600.woff2`（逐文件执行，不用 `rd /s` 批量删目录）。

### 5.2 级别 1：废弃某阶段分支 / 某个阶段提交

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
git switch main
git branch -D refactor/p0-theme
git switch -c refactor/p0-theme backup/pre-refactor-20261218
```

若阶段已有关联的后续分支（例如 P1 从 P0 切出），同样丢弃并从前一验收通过的提交重建：

```bat
git branch -D refactor/p1-copy
git switch -c refactor/p1-copy refactor/p0-theme
```

> 这是本地分支操作；若分支已被推送到远端（默认不推），不要用强推覆盖，改为在 PR 上 revert。

### 5.3 级别 2：整体回到基线（放弃全部 P0–P3 改动）

保留现有分支以防复用，另起回退分支或直接在 `main` 校验：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io
git switch main
git diff --stat main backup/pre-refactor-20261218
git status --porcelain
```

`main` 未动时无需任何操作；若误在 `main` 有本地提交（**未推送**）：

```bat
git branch rescue/pre-reset-YYYYMMDD
git reset --hard backup/pre-refactor-20261218
```

若已经误推送（不应发生，发生立即停手并告知维护者）：不要 `git push --force`；改用 `git revert <bad-commit>` 新提交并通过 PR 修复。

### 5.4 级别 3：回滚后校验

1. 校验 `PROTECT` 文件哈希与 CSV 清单一致（重复 §2.3 命令，`mismatch` 应为空；`modify` 行回到基线后也应一致）。
2. 重建站点确认可构建：

```bat
cd /d D:\ROBOSelect\RoboWiki.github.io\apps\web
node .\node_modules\astro\bin\astro.mjs build
```

3. 若生成物被破坏（误跑 pipeline / 误改 `src/data`）：从 `.data\robowiki-data-v2026.12.8.tar.gz` 确认存在后重跑 `python -m pipeline build`（先在仓库根 `cd /d D:\ROBOSelect\RoboWiki.github.io`，并确保环境变量与 CI 一致：`ROBOWIKI_DATA_DIR=%CD%\.data\data`、`ROBOWIKI_SCHEMA_DIR=%CD%\.data\schema`、`ROBOWIKI_ASSETS_DIR=%CD%\.data\assets\parts`）；随后再 `astro build`。
4. 浏览器复核首页、`/catalog.html`、1 个部件详情、`/compare.html`、`/selector.html` 可打开（HTTP 200、无 console 报错）。

---

## 6. 关键文件原始 SHA256（改动前记录）

以下为准备阶段实测的原始哈希（完整列表见 CSV；此处列 P0/核心入口，便于快速核对）：

| 文件 | SHA256 |
|---|---|
| `packages/tokens/src/tokens.css` | `6857bd782d41f5aa44c04c77e9126ffc2a36cbfc15c681989a0560283f8c8690` |
| `apps/web/src/styles/global.css` | `f11e6b49069671766a0769788e60c3e2930ac9e89c2bee5ac5cc2476a64a3d1e` |
| `apps/web/src/layouts/Base.astro` | `b2a4de84f9064969d6a0798ec8be6882e43cebcef6cb8c187cbd7889b1f16de5` |
| `apps/web/src/layouts/Prose.astro` | `9bbd4d70e6324b48a9d4e63babc83241d2da11d55e11d30290a60a308cb1d8d9` |

> 其余（`SitePet.astro`、`global.css` 之外页面、pipeline、保护资产等）见 `ROBOWIKI_TOKEN_AND_ASSET_MANIFEST.csv` 的 `sha256` 列；`action=new`/`external` 行无哈希。

---

## 7. 禁止操作清单（回滚/备份相关）

- 不 `git push`、不 `git push --force`、不 `git push --tags`。
- 不 `git reset --hard` 受保护的 `main`（除非本地误提交且未推送，按 §5.3 先建 rescue 分支）。
- 不 `git clean -fd`（会删掉未跟踪的 `clients/`、`wiki/`、`.data/` 之外的未知文件；如确需清理只在阶段清单确认后按文件删除）。
- 不删除或重写 `main` 已有提交历史；不改 `data.lock.json` 的语义（更新数据版本走 PR）。
- 不删除 `apps/web/public/vendor/ds-pet/**` 或 `docs/refactor-prep/**` 既有文档。
