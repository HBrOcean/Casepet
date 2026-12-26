# Casepet-resourse 第七批（10 角色 / 30 皮肤）整理与校验报告

- 仓库：`/home/trae/casepet-batch7/repo`（分支 `feat/batch7-10chars`，HEAD `b49b886fb990e7ab34d5882c018be83a8117cb4a` = `origin/main`）
- 方案：`/home/trae/casepet-batch7/plan.md`（第 3 节落盘规范、第 5 节发布前门禁）
- 原始素材：`/home/trae/casepet-batch7/raw/`（10 目录，1,591 文件 / 385,846,316 B）+ `raw/files.jsonl`（1,591 行）
- 结论：**全部门禁通过**。1,591/1,591 文件按 `files.jsonl` 逐文件核对字节与 sha256 全等；10 个 `character.json`、`manifest.json`、`README.md` 均与方案 3.3–3.5 一致；旧 62 角色零变更；共修正 3 处（见第 7 节）。**未做 commit / push / tag，未创建 Release，未重新抓取全量素材。**
- 本批无站点侧缺漏，无需按 `source_url` 补取任何文件。

---

## 1. 现状审计：1,591 文件对账与目录结构

### 1.1 方法与结果

| 核对项 | 方法 | 实测 | 结论 |
| --- | --- | --- | --- |
| 行数 | `wc -l raw/files.jsonl` | 1,591 行 | 通过 |
| 逐文件存在性 | 以 `files.jsonl` 的 `role` 映射到方案 3.1 落盘路径（`headicon_img→illustration`、`headicon_img_l2d→illustration-l2d`、`headicon_middle→portrait`、`headskinicon_small→skin-card`、`headicon_small→avatar`、`chibi→chibi`、`udimo→udimo`、`characterskin/live2dbg→background`、`signature→signature`、模型保持站点原相对路径），再逐条 `os.path.isfile` | 1,591/1,591 存在，0 缺失 | 通过 |
| 逐文件字节数 | `os.stat().st_size` 与 `files.jsonl.bytes` 比对 | 1,591/1,591 相等 | 通过 |
| 逐文件 sha256 | 本地重算 sha256 与 `files.jsonl.sha256` 比对 | 1,591/1,591 相等 | 通过 |
| 与 `raw/` 源文件一致性 | 同法对 `raw/` 侧比对（抽样全量） | 0 差异 | 通过 |
| 多余文件 | 磁盘文件集合 − 期望集合 | 10 个目录各 0 个多余文件 | 通过 |
| 目录结构（方案 3.1） | 顶层只允许 `character.json` / `signature` / `images` / `models`；`images` 只允许 8 个合法子目录；`models` 只允许 `live2d` / `chibi` / `udimo`（本批无 `spine`） | 0 处异常；10 个目录均无 `models/spine` | 通过 |
| 空文件 | `find <10 目录> -type f -size 0` | 0 个 | 通过 |
| HTML 错误页 | 逐文件读取前 64 字节，检测 `<!DOCTYPE` / `<html`（忽略前导空白） | 0 个 | 通过 |

### 1.2 逐角色数值（必须吻合项全部吻合）

| 角色 | 皮肤 | 文件数 | 字节 | 预期 | 结论 |
| --- | --- | --- | --- | --- | --- |
| igor | 309201/309202/309203 | 145 | 36,553,223 | 145 / 36,553,223 | 通过 |
| ulrich | 310701/310702/310703 | 128 | 31,336,201 | 128 / 31,336,201 | 通过 |
| corvus | 313201/313202/313203 | 184 | 36,535,186 | 184 / 36,535,186 | 通过 |
| brume | 313501/313502/313503 | 168 | 44,605,244 | 168 / 44,605,244 | 通过 |
| cornerstone | 314001/314002/314003 | 163 | 33,024,713 | 163 / 33,024,713 | 通过 |
| everecho | 314501/314502/314503 | 162 | 44,058,122 | 162 / 44,058,122 | 通过 |
| ms._stranger | 314701/314702/314704 | 158 | 45,195,314 | 158 / 45,195,314 | 通过 |
| hedone | 315601/315602/315603 | 190 | 49,333,337 | 190 / 49,333,337 | 通过 |
| narcissus | 315701/315702/315703 | 166 | 47,421,136 | 166 / 47,421,136 | 通过 |
| dikke | 302201/302202/302203 | 127 | 17,783,840 | 127 / 17,783,840 | 通过 |
| **合计** | **30** | **1,591** | **385,846,316** | 1,591 / 385,846,316 | 通过 |

结构/素材计数：Live2D 目录 30、Q 版 chibi 目录 30、尤提姆 udimo 目录 19、展示背景 10、全身 Spine 0；模型文件 live2d 1,225 + chibi 90 + udimo 57 = 1,372，站点图片 219（含签名 10），合计 1,591。

### 1.3 站点侧特殊项复核

| 项 | 结果 |
| --- | --- |
| `ms._stranger` 皮肤集合 | 仅 `314701/314702/314704` 三条，未出现 `314703`（文件名与路径全库 grep 命中 0） |
| `dikke 302203` 类别 | `roar_jukebox`（`character.json`、`manifest.json`、README 三处一致） |
| `313501/e_nanguo.exp3.json`、`313503/b_idle.motion3.json` | 本批实取均为 HTTP 200 完整长度，`files.jsonl` 中无 206 回退记录（全部 1,591 条 `http_status=200`） |
| 最大单文件 | `characters/ms._stranger/models/live2d/314704/314704.moc3` = 7,550,080 B（7.2 MiB），远低于 100 MB |

---

## 2. `character.json` 校验与修正

对 10 个 `characters/<slug>/character.json` 逐项校验：

| 校验项 | 结果 |
| --- | --- |
| 字段集合与顺序 = `slug/id/name_zh/name_en/source_page/skins/file_count/bytes/category_counts/files` | 10/10 通过 |
| `slug` = 目录名；`source_page` = `https://uttu.merui.net/profiles/{slug}/`（`ms._stranger` 为原值点号，未转写） | 10/10 通过 |
| `skins[]` 按皮肤 ID 升序、`category` 用站点实际值（含 `roar_jukebox`）、`slug` 符合 README「四」1/7 条命名规则（撇号/引号删除后再 kebab-case，`St. Giles'`→`st-giles`） | 10/10 通过（30 条皮肤逐条比对） |
| `files[]` 不含 `character.json` 自身、无重复、与磁盘文件集合完全相等 | 10/10 通过 |
| `category_counts` 之和 = `file_count` = 磁盘文件数；且各键与实测分类计数逐键相等 | 10/10 通过 |
| `bytes` = 实测总字节 | 10/10 通过 |
| `files[]` 按路径字典序排列（方案 3.3） | **修正前 10/10 不符合（原为「签名优先 + 类别循环」），已重排** |

**修正 1**：10 个 `character.json` 的 `files[]` 重新按路径字典序排序（内容/字段/格式不变，仍为 2 空格缩进 + 末尾换行）。原顺序与第六批一致，但方案 3.3 明确要求字典序，故按方案执行。`manifest.json` 的 `files[]` 保持「按角色分组、组内生成顺序」的追加语义不变（方案 3.4 未要求排序）。

---

## 3. `manifest.json` 校验与修正

| 校验项 | 方法 | 实测 | 结论 |
| --- | --- | --- | --- |
| 顶层字段与顺序 | `name/description/generated_at/source_site/asset_hosts/license_notice/characters/casepet_models/totals/files` | 一致；`name/source_site/asset_hosts/license_notice` 与基线逐字段相同 | 通过 |
| `description` | 旧文本为前缀 + 末尾追加方案 3.4 第 1 条指定 10 个角色名 | 逐字一致 | 通过 |
| `generated_at` | 实际时间 + `+08:00` | `2026-12-26T21:39:14+08:00` | **已更新（修正 3）** |
| `characters` | 62 + 10 = 72；新增 10 条只含 `slug/id/name_zh/name_en/source_page/skins/file_count/bytes` 且与各自 `character.json` 同名字段逐字段相等 | 72 / 10 条全等 | 通过 |
| `files` | 11,225 + 1,591 = 12,816；新增条目 `path` 无重复、全局 `path` 无重复 | 12,816 / 全库唯一 | 通过 |
| 新图片条目字段 | `path, character, skin, skin_name, category, role, source_url, source_page, bytes, sha256, width, height, original_bytes, note`（签名 10 条按既有惯例不含 `skin_name/original_bytes/note`） | 209 条图片 + 10 条签名全部符合；`original_bytes == bytes`、`note == ""` | 通过 |
| 新模型条目字段 | `path, character, skin, skin_name, category, role, source_url, source_page, bytes, sha256` | 1,372 条全部符合 | 通过 |
| 新条目数值 | `bytes`/`sha256`/`source_url`/`skin`/`role` 逐条回查 `files.jsonl`；`width/height` 用 PIL 实测 | 1,591/1,591 全等 | 通过 |
| `source_page` | 图片/签名 → `https://uttu.merui.net/profiles/{slug}/`；模型 → `https://uttu.merui.net/live2d-sandbox/`（沿用旧库惯例） | 1,591/1,591 | 通过 |
| `casepet_models` | 570 + 79 = 649；新增 79 条按方案 3.4 第 4 条表格逐字符生成（`{id}` / `{id}-q` / `{id}-uttu`，`kind` = live2d/spine，名称规则含 `· 皮肤名`、`· Q版（皮肤名）`、`· 尤提姆`），`path` 均指向存在的目录 | 79/79 全等 | 通过 |
| `totals` | `{characters:72, files:12816, bytes:3225689687}` | 一致 | 通过 |
| 旧 62 条目零变更 | `characters[0:62]`、`files[0:11225]`、`casepet_models[0:570]` 与 `origin/main` 列表逐元素（`==`）相等 | 全等（含顺序） | 通过 |
| `druvis_iii/300302` 特例 | `files` 中该前缀条目数仍为 3；`casepet_models` 中仍无 `('druvis_iii','300302-q')` | 3 / 无 | 通过 |
| 差额 | 10 / 1,591 / 79 | 精确 | 通过 |

**修正 2/3**：`generated_at` 由抓取时刻 `2026-12-25T15:32:39+08:00` 更新为本次整理完成时间 `2026-12-26T21:39:14+08:00`（方案 3.4 第 6 条）。

JSON 格式保持基线风格（2 空格缩进、`ensure_ascii=False`、LF、末尾无多余空行）；`git diff` 对 `manifest.json` 仅删除 5 行（`description`/`generated_at`/`totals` 三行），其余全为新增。

---

## 4. `README.md` 校验与修正（方案 3.5 的 11 处）

| # | 更新点 | 实测 | 结论 |
| --- | --- | --- | --- |
| 1 | 第 4–5 行「已收录七十二名角色、263 套皮肤」 | 已改，且无「六十二名角色」残留 | 通过 |
| 2 | 顶部角色表 +10 行、合计行 | 表体 72 行，逐行核对中文名/英文名/ID/皮肤数/文件数/体积（`bytes/1048576` 保留 1 位）全部与 manifest 相等；合计行逐字为 `\| **合计** \| \| \| **263** \| **12816** \| **3076.2 MiB** \|`（行尾无空格、LF） | 通过 |
| 3 | 顶部合计说明段 | 含 `合计 72 个角色 / 263 套皮肤 / 12,816 个素材文件 / 3,225,689,687 B（约 3076.2 MiB）`、`其中第七批为 10 个角色 / 30 套皮肤 / 1,591 个文件 / 385,846,316 B`、`（72 个，共 1,044,490 B）`（实测 72 个 `character.json` 合计 1,044,490 B） | 通过 |
| 4 | 目录结构 +10 行 | 10 个目录齐备，末行 `└── dikke/`；注释标注 `ms._stranger` 点号 slug 与「本批无 `models/spine`」 | 通过 |
| 5 | 角色清单 +10 小节 | 10 个 `### 中文名 English（ID）` 小节，每节 3 行皮肤行；`可获取素材` 由 manifest 实际 `category` 集合反推，逐字符相等（含 `314703` 断档脚注、dikke `roar_jukebox` 脚注） | 通过 |
| 6 | 模型汇总 +10 行 | 每行 `3（三皮肤ID） \| 3 \| 0 \| 尤提姆数（ID）`，与目录实测一致（dikke 为 `1（302201）`） | 通过 |
| 7 | 命名规则第 9 条 | 已新增点号 slug（`ms._stranger`）条目，目录/签名/`source_page` 均按原值 | 通过 |
| 8 | 五、对接说明 | 新增段：30 套全部可在线导入 `https://model.merui.net/l2d/{皮肤ID}/{皮肤ID}.model3.json`；30 套 Q 版 + 19 套尤提姆需复制目录；本批无全身 Spine | 通过 |
| 9 | 六、已做的处理 | 新增第七批统计行；核对段数字原为 1,195 模型文件、307 张图片，**与实测不符，已修正**（见第 7 节修正 2） | 修正后通过 |
| 10 | 七、缺失项 6 行 | 6 行齐备（全身 Spine 30 / 尤提姆 Spine 11 / 尤提姆立绘 11 / `live2dbg` 背景 20 / `314703` 断档 / Ulrich 版本差异） | 通过 |
| 11 | 八、版权第 9 条 | 已新增第七批十角色条目，措辞与第 6–8 条一致 | 通过 |

---

## 5. 发布前门禁（方案 5.1–5.4）

### 5.1 旧 62 个角色零变更（4 道）

| # | 判据 | 命令/方法 | 结果 |
| --- | --- | --- | --- |
| 1 | 逐目录 tree sha | `git ls-tree origin/main:characters` 逐项与 `git rev-parse HEAD:characters/<name>` 比对（用 `-c core.quotePath=false` 处理 `coppélia`） | 62/62 相等，无 `CHANGED` 输出；`git diff --name-only origin/main -- characters` 为空 | 通过 |
| 2 | 目录集合 | `comm -23`（旧有新无）为空；`comm -13`（新有旧无）恰 10 行：`brume cornerstone corvus dikke everecho hedone igor ms._stranger narcissus ulrich` | 62 → 72，只增 10 个 | 通过 |
| 3 | 改动范围 | `git diff --name-only origin/main` = `manifest.json`、`README.md`；`git status --porcelain` 另有 10 个 `?? characters/<slug>/`（新增目录未提交，符合「不 commit」约束） | 无越界改动 | 通过 |
| 4 | manifest 旧条目 + 差额 | 方案 5.1 第 4 段 Python 脚本原样执行 | `OK: 旧条目零变更；新增 10 角色 / 1591 文件 / 79 casepet 条目` | 通过 |

### 5.2 新增角色完整性 A–F

| 项 | 判据 | 实测 | 结论 |
| --- | --- | --- | --- |
| A1 | 0 字节文件 | 0 | 通过 |
| A2 | `character.json.files` == 磁盘集合（不含自身）、路径唯一 | 10/10 | 通过 |
| A3 | 每个 WebP 可解码、宽高 > 0；同角色内图片 sha256 去重为 0 | 369/369 解码通过；无重复 | 通过 |
| A4 | `category_counts` 和 = `file_count` = 磁盘数；`bytes` = 实测 | 10/10 | 通过 |
| B1 | `model3.json` 可解析、`Version ∈ {3,4}` | 30/30 `Version=3` | 通过 |
| B2 | `FileReferences.Moc` 指向的 `.moc3` 存在 | 30/30 | 通过 |
| B3 | `Textures[]` 全部存在且 `RIFF....WEBP` | 101/101 存在且 WebP | 通过 |
| B4 | `Motions[].File`、`Expressions[].File` 存在且可解析；`exp3.json` 的 `Motion` 引用存在 | 855 组动作 + 209 个表情全部存在/可解析；`exp3 → Motion` 0 缺失 | 通过 |
| B5 | 非空可选引用（Physics/PhysicsV2/Pose/DisplayInfo/Motions[].Sound）一并校验 | 30/30 均为空，无遗漏 | 通过 |
| B6 | 模型目录文件数 = 引用并集 | 30/30 相等（live2d-model 共 1,225 文件） | 通过 |
| C1 | moc3 首 4 字节 = `MOC3` | 30/30 | 通过 |
| C2 | 偏移 4 的 Cubism 版本 ∈ {3,4} | 30/30 = 3 | 通过 |
| D1 | `.skel` 非 0 字节；`.atlas` 可解析 | 49/49（Q 版 30 + 尤提姆 19） | 通过 |
| D2 | atlas 贴图页存在、非 0 字节、`size:` 与实际像素一致 | 49/49 页存在且尺寸一致 | 通过 |
| D3 | atlas 页名与本地文件名大小写一致（Linux 区分大小写） | 49/49 精确命中 | 通过 |
| E1 | 30 L2D / 30 chibi / 19 udimo / 10 背景 / 0 spine | 一致 | 通过 |
| E2 | 30 皮肤 ID、10 slug、10 角色 ID 与旧 233/62 零交集 | 交集均为 ∅ | 通过 |
| E3 | 新增 79 条 `casepet_models` 且 `path` 存在 | 79/79 | 通过 |
| F1 | 文件头不得为 `<!DOCTYPE` / `<html` | 0 | 通过 |
| F2 | 206 回退文件长度校验 | 本批无 206（1,591 条全为 200），无此项 | 通过（不适用） |
| F3 | `source_url` 均在 `manifest.files` 中且为 `https` | 1,591/1,591 | 通过 |

### 5.3 空文件 / HTML / 解码

`find -size 0` → 0；HTML 头检测 → 0；369 张 WebP（站点图片 219 + 模型贴图 101 + Spine 贴图页 49）PIL 全部 `verify()` 通过，0 失败。

### 5.4 README 合计行与缺失项

合计行逐字比对通过；正文说明三项数值与实测一致；「七」6 行缺失项齐备，口径与方案 5.4 表格一致。

---

## 6. 按 Casepet 导入器规则的静态校验

依据已挂载 Casepet 仓库 `/workspace/Casepet-zx7iurz6`：
- `src/main/importer.ts:297-321` `validateModel`：`model3.json` 可 JSON 解析 → `FileReferences.Moc` 必存在 → 打开 `Moc` 读前 4 字节必须为 `MOC3`（仅校验魔数，不校验版本）。
- `src/main/importer.ts:211-253` `collectReferences`：`Moc/Textures/Physics/Pose/UserData/DisplayInfo/Expressions/Motions[].File` 全部按相对路径解析，且必须落在模型目录内（越界或绝对地址即报错）。
- `src/main/importer.ts:323-364` `validateSpineModel`：`.skel` 非空 → `.atlas` 非空 → atlas 中首个含 `:` 行之前的每行视为贴图页 → 每页必须与 atlas 同目录存在且非空。
- `src/main/character-pack.ts:246-272` + `importer.ts:499-513`：Spine 需要同目录 `.skel` 与「同名」`.atlas`（或同目录唯一 atlas）。

| 校验 | 实测 | 结论 |
| --- | --- | --- |
| 30 套 Live2D：`model3.json` 解析 + `Moc` 引用 + `MOC3` 魔数 | 30/30 全部满足 | 可导入 |
| 30 套 Live2D：引用相对路径不外越、无绝对路径、无 `file:` | 1,225 个文件引用 0 越界 | 可导入 |
| 30 套 Live2D 的 moc3 为 Cubism 3 | 30/30 版本 3（`4d 4f 43 33 03 00 00 00`） | 可导入 |
| 30 套 Q 版 chibi：`.skel` + 同名 `.atlas` 同目录 | 30/30 同名（`{id}.skel` / `{id}.atlas`） | 可导入 |
| 19 套尤提姆 udimo：同上 | 19/19 同名同目录 | 可导入 |
| 49 套 Spine 的 atlas 贴图页（各 1 页）存在、非空、尺寸匹配 `size:` | 49/49 | 可导入 |
| 本批 `models/spine`（全身 Spine） | 0 套（本批 30 皮肤站点均未提供） | 不适用 |
| `casepet_models` 映射可直接被 Casepet 消费 | 79 条 `casepet_folder`/`kind`/`path` 与目录一一对应 | 通过 |

> 说明：`validateModel` 只校验魔数，本报告额外按方案 5.2 C2 校验了 Cubism 版本 = 3。

---

## 7. 本次修正清单（3 处）

| # | 文件 | 修正内容 | 依据 |
| --- | --- | --- | --- |
| 1 | `characters/{igor,ulrich,corvus,brume,cornerstone,everecho,ms._stranger,hedone,narcissus,dikke}/character.json` | `files[]` 由「签名优先 + 类别循环」重排为**路径字典序**（字段、内容、格式不变，10 个文件均只改 `files` 顺序） | 方案 3.3「`files` 按路径字典序排列」 |
| 2 | `README.md`（六、已做的处理） | 第七批核对段：`1,195 个模型文件` → `1,225 个模型文件`；`307 张图片` → `369 张图片` | 实测：live2d-model 1,225 文件（30 model3 + 30 moc3 + 101 贴图 + 855 动作 + 209 表情）；图片 = 219 站点图 + 101 模型贴图 + 49 Spine 贴图页 = 369 |
| 3 | `manifest.json` | `generated_at` → `2026-12-26T21:39:14+08:00` | 方案 3.4 第 6 条「实际生成时间 +08:00」 |

未改动：旧 62 角色任何文件（含 `druvis_iii/models/chibi/300302` 历史特例）、旧 62 条 `characters`、旧 11,225 条 `files`、旧 570 条 `casepet_models`、`manifest` 其余顶层字段、README 其余段落。

---

## 8. 仍缺失项清单（均为站点侧缺失，如实登记，未用占位素材）

| 项目 | 数量 | 实际情况 | 登记位置 |
| --- | --- | --- | --- |
| 第七批全身 Spine | 30 项 | 30 套皮肤均无 `/spine/`（`.skel` + `.atlas`），站点 3×404；对照 `300401` 端点正常，排除 URL 误判 | README「七」第 1 行 |
| 第七批尤提姆 Spine | 11 项 | 19/30 有；10 个 insight 皮肤全缺，另 `302203`（Dikke 枪尖向上）缺 | README「七」第 2 行 |
| 第七批尤提姆立绘 | 11 项 | 与尤提姆 Spine 缺失集合完全一致 | README「七」第 3 行 |
| 第七批 `live2dbg` 展示背景 | 20 项 | 10/30 有；10 个默认皮肤 + 10 个 insight 皮肤全缺，仅各角色第三套（advanced/unique/`roar_jukebox`）有 | README「七」第 4 行 |
| 无名者 `314703` | 1 项 | 站点 `/garments/` 无记录，`/l2d`、`/chibi`、`headicon_img` 均 404；皮肤 ID 断档，按约束**不补、不推断** | README「七」第 5 行 + 角色小节脚注 |
| 乌尔里希版本号差异 | 1 项 | `/profiles` 记 2.8、`/garments` 的 `garment.version` 记 2.4；`character.json` 不写版本字段，素材不受影响 | README「七」第 6 行 |

本批**无本库侧缺失**：1,591 个计划文件全部落盘并校验通过，未触发任何 `source_url` 补取。

---

## 9. 最终 git 状态与 diff 摘要

```
$ git rev-parse HEAD
b49b886fb990e7ab34d5882c018be83a8117cb4a
$ git symbolic-ref -q HEAD
refs/heads/feat/batch7-10chars        # 非 detached HEAD

$ git status --porcelain
 M README.md
 M manifest.json
?? characters/brume/
?? characters/cornerstone/
?? characters/corvus/
?? characters/dikke/
?? characters/everecho/
?? characters/hedone/
?? characters/igor/
?? characters/ms._stranger/
?? characters/narcissus/
?? characters/ulrich/

$ git diff --stat
 README.md     |   148 +-
 manifest.json | 20821 +++++++++++++++++++++++++++++++++++++++++++++++++++++++-
 2 files changed, 20957 insertions(+), 12 deletions(-)

$ git diff --numstat
141     7       README.md
20816   5       manifest.json
```

- 新增 10 个角色目录共 1,591 文件 / 385,846,316 B 仍为未跟踪状态（按要求未 `git add`、未 commit、未 push、未打 tag）。
- 工作区未处于 merge / rebase / bisect；无 WIP 提交。
- 可提交范围即上列 12 项（10 个新目录 + `manifest.json` + `README.md`），建议 commit message：`feat(batch7): add 10 characters / 30 skins`。

---

## 10. 脚本与可复现性

校验脚本（均在仓库外，不进入提交）：
- `/home/trae/casepet-batch7/audit2.py`：`files.jsonl` ↔ 磁盘逐文件字节/sha256 对账、`character.json` 字段与计数自校验（0 问题）
- `/home/trae/casepet-batch7/audit_manifest.py`：`manifest.json` 全量校验（旧条目 `==` 比较、新条目逐字段、79 条映射、尺寸与 sha 实测，0 错误）
- `/home/trae/casepet-batch7/audit_models.py`：Live2D 引用闭包、moc3 魔数/版本、Spine atlas 与贴图页、全量 WebP 解码（0 错误）
- `/home/trae/casepet-batch7/audit_readme.py`：README 顶部表/合计行/10 小节/模型汇总/六节数字/七节缺失项/版权第 9 条（0 错误）

三项独立审计脚本均输出 0 错误，可作为本报告的可复现证据。
