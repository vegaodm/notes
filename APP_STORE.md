# App Store 提交文案

App Store Connect 的提交材料。这个文件没有任何东西生成，所以版本行和 `project.yml`、`index.html`、`support.html`、`CHANGELOG.md` 一样要手动改：五处一起改，上传构建后把下面的 What's New 贴进版本页。

- **版本：** 1.9.2 (Build 2)
- **主语言：** English (U.S.)，文末附 zh-Hans 版本；**App 界面另有法语与德语**
- **本次改动范围：** macOS 交互修复：New Idea 改为可移动窗口，日期/时间插入不再卡死；预览、标签、存储诊断与方块视图的文件夹可正常操作；正文光标回到顶部，新增 ⌘A 全选与 Delete 删除。iOS 行为、数据 schema 与备份格式均未变。

## What's New（新版本内容，en-US）

App Store Connect → Version 1.9.2 → **What's New**（待随本次提交贴入版本页）。558 字符（上限 4000）。

```
This update makes the macOS app easier to work in.

- New Idea now opens in its own window you can move and resize. The date and time buttons no longer freeze the editor.
- Preview, tags, storage diagnostics, and folders in the tile grid now open at a usable size; one folder tile opens one folder.
- The editor places the caret at the top of an empty note, and the title field no longer wastes space.
- Command-A selects the ideas on screen and Delete removes the selected ones after confirmation.

The notes, backup format, and iOS behaviour are unchanged.
```

## What's New（zh-Hans，可选本地化）

194 字符。若 zh-Hans 本地化还没建，这一段可以先不用。

```
这次更新主要改善 Mac 版体验。

- 「新想法」改为独立的、可移动和调整大小的窗口；点日期/时间不再卡住编辑器。
- 预览、标签、存储诊断和方块视图中的文件夹都能正常显示；点一个文件夹只打开这一个。
- 空笔记的光标回到正文顶部，标题栏也不再占用正文空间。
- Command-A 全选当前列表中的想法，Delete 在确认后删除所选。

笔记数据、备份格式和 iOS 行为没有变化。
```

## Promotional text（推广文本，可选）

只在版本待发布时显示，上限 170 字符。**本次不改推广文本。** 这一版是五处手感修正，写进推广语反而显得小；描述里已经补上。

## Description（描述，en-US）

**本次不变，不需要重新粘贴**。1.9.0 已经把撤销/重做、字符与词数、Tab 缩进、上一条/下一条写进正文与 FEATURES；1.9.2 只修 Mac 交互，仍被现有 “Row and tile layouts, iPad split view, folding-screen aware” 等条目覆盖。3869 字符（上限 4000）。

```
Notes & Ideas is a local-first notebook: no account, no sign-in, no cloud sync, no tracking. Every note lives in a file on this device.

TWO SPACES
Notes & Ideas is for the loose material — the thought you do not want to lose, the paragraph you keep rewriting. Project is for work that has a shape: top-level folders are projects, folders inside them are subfolders, and notes are the leaves. Each project shows its status (Active, On Hold, Done). Both spaces share Archive, Trash, tags and search, and their lists never mix.

WRITE IN MARKDOWN, READ IT AS A PAGE
The editor gives you a formatting row for headings, bold, italic, strikethrough and lists, plus one-tap buttons that insert today's date or the current time at the caret. Undo and redo, and a counter showing characters and words, sit alongside them; Tab nests a list item and Shift-Tab brings it back; and a bar at the bottom steps to the previous or next idea without going back to the list. Notes are plain Markdown, and the full-screen preview renders headings, paragraphs, lists, task lists (a bullet, a space, then `[ ]`), quotes, dividers, tables with per-column alignment, and code blocks with syntax highlighting. Pinch to zoom into a detail; a Fit control zooms out until the whole page fits on screen, so a wide table or a long code line is never chopped off at the edge.

FIND IT AGAIN
Search covers titles, bodies, tags and folder paths, and inside a project it can stay in the folder you are in. Matched words are marked in the list, the number of results is shown, and the order can be last edited, date created or title. Each tag keeps the same color everywhere, so a filter row reads at a glance. Pin the notes you keep coming back to, and choose rows or tiles for the list. On a folding screen the layout holds a gap at the fold instead of putting a column — or the preview — across it.

YOURS, AND PORTABLE
Write a full JSONL backup of every note, tag and folder, and import it on another device — including backups written by earlier versions of the app. A single note can leave the app too: press and hold it to share or copy it as Markdown. And anything can come in: the share sheet turns a link or selected text from another app into a note. Deleting is reversible: a deleted note waits in Trash until you delete it for good or restore it.

BUILT NOT TO LOSE DATA
If the local database ever fails to open, the app explains what happened and offers to restore an earlier copy or set the current one aside, instead of showing you an empty list. It never deletes your notes to fix a problem. Unsaved writing is kept too: if the app is closed while you are editing, the draft comes back the next time you open that note.

FEATURES
- Fully offline: no accounts, no analytics, no network requests
- Markdown editing with a zoomable, full-screen preview
- Projects, subfolders, and project status
- Tags with stable colors and tag filters, pins, Archive and Trash
- Search across titles, bodies, tags and folder paths
- Row and tile layouts, iPad split view, folding-screen aware
- Capture from Shortcuts, Siri, the app icon, Command-N, or the share sheet
- Home Screen and Lock Screen widgets, and a Control Center button
- A weekly automatic backup you can copy from the Files app
- Tick tasks by tapping their box, find within a note, and list items that continue on Return
- Undo and redo, characters and words, Tab to nest a list, and stepping between ideas
- Markdown folder import and export, with the folder tree kept
- Share or copy a note as Markdown
- Bulk move, archive, delete, restore, and delete forever
- Manual order for projects and folders
- Full JSONL backup and import, including from earlier versions
- Dynamic Type, VoiceOver labels, light and dark appearance
- English, French, and German
- iOS 26 or later

Privacy policy: https://vegaodm.github.io/notes/index.html
```

写法上的两条约束（下次改也按这两条）：

- **每一句都能在 App 里指给审核看。** 描述里的项目状态（Active / On Hold / Done）是文件夹行上的 `ProjectStatusBadge`；「失败的数据库不 fatalError」是 `StoreRecoveryView`；「不跨折痕」是本次的 `ScreenDivision`。不写没有对应代码的承诺（例如锁、密码、同步）。
- **不说“绝不访问网络”。** App 自己没有请求，但 Data 菜单 → `About` 里有一个指向隐私政策的 `Link`（交给 Safari 打开），所以写的是 “no network requests” 而不是对网络的全称断言。

## Description（zh-Hans）

**本次不变，不需要重新粘贴**（与 en-US 相同）。1429 字符。若 zh-Hans 本地化还没建，这一段可以先不用。

```
《Notes & Ideas》是一本本地优先的笔记本：没有账号、不用登录、不同步云端、不做跟踪。每一条笔记都只是这台设备上的一个文件。

两个空间
「Notes & Ideas」放零散的想法——不想丢掉的念头、反复改写的那一段；「Project」放有形状的工作：顶层文件夹是项目，里面的文件夹是子文件夹，笔记是叶子，每个项目还带状态（进行中 / 暂缓 / 已完成）。两个空间各自成列，共用 Archive、Trash、标签与搜索。

用 Markdown 写，按整页读
编辑器有一排格式按钮（标题、粗体、斜体、删除线、列表），最前还有一键插入当前日期与当前时间的两个按钮；旁边是撤销、重做，以及同时显示字符数与词数的计数。按 Tab 可以缩进列表项、⇧Tab 退回；编辑器底部可以翻到上一条 / 下一条。笔记就是纯 Markdown，全屏预览能渲染标题、段落、列表、任务列表（项目符号后加空格再写 `[ ]`）、引用、分隔线、带列对齐的表格，以及带语法高亮的代码块。双指可以放大看细节；「适合整页」会一直缩到整页都进屏，宽表格和长代码行不会被屏幕边缘截掉。

再找回来
搜索覆盖标题、正文、标签与文件夹路径，在项目里还可以只搜当前文件夹。列表会标出命中的文字、显示结果条数，排序可以按最近编辑、创建日期或标题。每个标签在任何位置都是同一个颜色，筛选行一眼能读。常看的笔记可以置顶，列表可以在行视图与方块视图之间切换。折叠屏上，布局会在折痕处让出一格，而不是把一列——或整页预览——压在折痕上。

是你的，也带得走
整库可以写成 JSONL 备份，在另一台设备上导入——包括旧版本 App 写出来的备份。单条笔记也带得走：长按即可分享或复制为 Markdown。反过来同样成立：分享面板可以把别的 App 里的链接或选中的文字直接存成一条笔记。删除是可逆的：删掉的笔记会留在 Trash，直到你彻底删除或恢复。

尽量不让数据丢
万一本地数据库打不开，App 会说明原因，并提供「恢复早期副本」或「把当前数据库挪到一边」的选项，而不是直接给你一个空列表；它不会为了修问题去删你的笔记。没保存的编辑也留得住：写作中被关掉，下次打开这条笔记会把草稿放回来。

- 完全离线：没有账号、没有统计、没有网络请求
- Markdown 编辑 + 可缩放的全屏预览
- 项目、子文件夹与项目状态
- 标签稳定配色与筛选、置顶、Archive 与 Trash
- 覆盖标题、正文、标签、文件夹路径的搜索
- 行视图 / 方块视图、iPad 分栏、折叠屏适配
- 从快捷指令、Siri、主屏图标、⌘N 或分享面板直接记录
- 主屏与锁屏小组件，以及控制中心按钮
- 每周自动备份，可在「文件」App 中拷走
- 点方括号勾选任务、笔记内查找、回车续写列表
- 撤销与重做、字符/词数、Tab 缩进、上一条/下一条
- Markdown 文件夹导入导出，保留目录结构
- 单条笔记分享或复制为 Markdown
- 批量移动 / 归档 / 删除 / 恢复 / 彻底删除
- 项目与文件夹可手动排序
- 整库 JSONL 备份与导入，也接受旧版本的备份
- Dynamic Type、VoiceOver 标签、深浅色外观
- 英语、法语与德语界面
- 需要 iOS 26 或更高版本

隐私政策：https://vegaodm.github.io/notes/index.html
```

## Keywords（关键词，en-US）

**本次未改动，不需要重新粘贴。** 90 字符（上限 100，逗号分隔，**不写空格**，空格也是字节）。App Store Connect → **App Store** → 版本信息 → Keywords。

```
markdown,journal,writing,offline,private,no account,tag,folder,project,export,backup,to-do
```

- **不重复 App 名称里的词。** `notes`、`ideas` 已经在名称字段里，再占关键词位是浪费；`notetaking` 这类合成词也没进列表，它要占 10 个字符，而 `journal`、`writing` 各自能盖住一类搜索。
- **只放能覆盖真实功能的词。** `markdown`、`project`、`tag`、`folder`、`export`、`backup` 对应界面上真实存在的功能；`offline`、`private`、`no account` 是这类 App 最常被搜的几个词。
- **不要放竞品品牌名**，会被拒审。

## Keywords（zh-Hans）

**本次未改动，不需要重新粘贴。** 38 字符。

```
笔记,想法,markdown,项目,标签,离线,导出,备份,写作,待办,清单
```

## Screenshots（截图）

**主屏小组件截图需要重拍。** 这一版改的正是它看得见的几处：标题行左侧出现 `Notes & Ideas`、右侧出现铅笔新建按钮；列表从 2–3 条变成 4 条最近添加的想法，字号明显加大。锁屏小组件没变。

编辑器截图仍是 1.9.0 的新外观（撤销/重做、`字符数 · 词数`、键盘收起时的翻页栏）；如果商店页还没换，也必须补上。1.6.0 欠的两张小组件截图一并记在这里。

**Mac 截图需要重拍或补交**：New Idea 从 sheet 改成独立窗口，macOS 的方块卡片有浅色背景，Grid 文件夹改为单独打开；存储诊断只保留记录数与清理入口。旧的 Mac 截图若还有固定面板或整组蓝色选中的文件夹，已与界面不符。

## App Privacy / 年龄分级 / URL

- **App Privacy：** 不变，仍是 “Data Not Collected”。分享扩展只往本机数据库写，不发网络请求、不收集任何东西。
- **年龄分级：** 不变。
- **隐私政策 URL：** `https://vegaodm.github.io/notes/index.html`（与 `AboutView.privacyPolicyURL` 一致）。`index.html` 正文未改，`Effective date:` 仍是 October 19, 2026（其版本行已改为 1.9.2 (Build 2)）。
- **支持 URL：** `https://vegaodm.github.io/notes/support.html`。`support.html` 已于 December 7, 2026 更新：版本行改为 `1.9.2 (Build 2)`，补充 Mac 的独立 New Idea 窗口、Command-A / Delete、Grid 文件夹单独打开等说明；小组件一节仍保留最近四条、点哪条开哪条、右上角铅笔打开空白想法，以及保存后刷新。
- **发布状态：** `1.9.1 (Build 1)` 已于 2026-12-05 提交审核，**2026-12-06 通过审核并上架**；`1.9.2 (Build 2)` 为本次待提交版本。构建由 Xcode 编译后直接上传，没有单独导出 IPA，因此没有 IPA 路径可留档。
- **macOS 版本：** 原生 macOS 26 目标与 iOS **共用 bundle ID `com.vega.odm.NotesAndIdeas`**，从而进入现有 App Store Connect 记录；`1.9.2 (Build 2)` 的包待归档上传。Debug/Release 构建与 iOS 全套测试通过，universal、Apple Distribution + Installer 签名、带团队前缀 App Group。Mac 版没有主屏小组件、分享扩展或长按图标快捷动作，菜单里的 New Idea（⌘N）承担快速捕获；iPhone 与 Mac 各自本地存储，靠 JSONL 备份互导，不提供云同步。描述与关键词随同一 App 记录共用，不需要重贴；What's New 与审核备注已改为本次 Mac 交互修复的内容，Mac 截图仍需按上节更新。
- **提交前的机器验证（2026-12-07）：** Debug 与 Release 三个 target 均构建通过；iOS 与 macOS `analyze` 通过；完整 iOS 套件 313/313 通过（306 单元 + 7 UI，UI 用显式 Simulator UDID）；版本从 Release 产物读回 `1.9.2 (2)`，两个扩展与 Mac app 一致；iOS 与 macOS Release `archive` 均成功，产物已在 `/tmp/NotesAndIdeas-1.9.2.xcarchive` 与 `/tmp/NotesAndIdeasMac-1.9.2.xcarchive`；`git diff --stat` 逐文件反查过 `CHANGELOG.md` 的 1.9.2 条目。
- **本版的人工项：** 提交审核即表明构建与版本页信息已填完；描述与关键词不变，不需要重贴。小组件与编辑器截图可能仍是旧图，Mac 截图必须按本版界面更新。审核与上架日期待本版通过后补进 `CHANGELOG.md` 与上面的发布状态。

## App Review notes（审核备注）

```
This build fixes macOS interaction problems. The note data, backup format, and iOS behaviour are
unchanged.

- New Idea is presented in its own movable, resizable window. Inserting today's date or the
  current time no longer blocks the main thread while a language tokenizer loads.
- Preview, tag picker, storage diagnostics, and folder sheets have a minimum size on macOS so
  their controls stay visible. The storage screen intentionally shows only record counts and
  cleanup on macOS; iOS keeps the full file inventory.
- In the tile grid, one folder tile is one control and opens that folder in its own sheet, with
  a single toolbar. The editor embeds NSTextView in a scroll view so an empty note's caret starts
  at the top, and the title field no longer prints a separate label.
- Command-A selects the ideas currently loaded; Delete asks for confirmation before moving them
  to Trash or deleting them forever. Text fields still keep their own selection and delete keys.

No new permissions, no network requests, no analytics, no new data stores; the on-disk schema and
the JSONL backup format are unchanged.

Where to look on macOS: open New Idea from the Idea menu, move and resize the window, insert the
date and time, open Preview and the tag picker, switch to tiles and open one folder, then select
ideas with Command-A and press Delete.
```

## 每次发布的清单

- [x] `project.yml`：`MARKETING_VERSION` → 1.9.2；`CURRENT_PROJECT_VERSION` → 2
- [x] `index.html`：`Version: 1.9.2 (Build 2)`
- [x] `support.html`：`App version: 1.9.2 (Build 2)`、`Page updated: December 7, 2026`
- [x] 本文件：版本行、与本条实际 diff 相符的 What's New；描述/关键词复核后不变
- [x] 描述与关键词不需要重贴（本次没有改这两段）
- [x] `CHANGELOG.md`：带日期的 1.9.2 条目，逐文件反查实际 diff
- [x] Release `build`、`analyze`、完整测试（Simulator UDID 显式指定）
- [ ] 复核并更新 Mac 截图；小组件与编辑器旧截图若仍未替换也记在这里
- [ ] 归档上传构建，把本文件的 What's New 贴入 App Store Connect 版本页
