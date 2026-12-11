# SavingPot 的 Obsidian 方案

> 一份博客式的配置记录：任务勾选即归档、类 VSCode 的文件树、按钮化操作、嵌入更干净。

这个仓库记录我在用的 Obsidian 插件、CSS 片段和搭配方式，**不发布 Release**——可安装的产物都在各自项目的 Releases 里。自研项目里，任务归档和隐藏嵌入标题两个仓库以 git submodule 的方式挂在这里，方便对照配置和统一升级；其余自研项目只在 README 里介绍。

## 方案总览

| 模块 | 项目 | 作用 |
|---|---|---|
| 任务归档 | [To-Do to Done Mover (Indent)](https://github.com/SavingPot/obsidian-todo-done-mover-indent)（自研） | 勾选完成，任务立刻进 `DoneList` |
| 日记入口 | [Mobile Daily Note Quick](https://github.com/SavingPot/obsidian-mobile-daily-note-quick)（自研） | 手机端一键打开今日日记，可设为启动时自动打开 |
| 任务反馈 | Checkbox Sounds | 勾选时播放完成音效 |
| 任务来源 | DidaSync | 滴答清单 / TickTick 与笔记同步 |
| 文件浏览 | Neat File Tree | VSCode 风格的缩进线、目录头、顶层目录配色 |
| 文件图标 | Iconize（`obsidian-icon-folder`） | 给文件夹和文件加图标 |
| 交互控件 | Meta Bind | 笔记内按钮、输入框、下拉选择、开关 |
| 标注 | Callout Studio | 自定义 callout：`idea` / `nice` / `happy` / `tomato` |
| 嵌入阅读 | [Hide Embed Title](https://github.com/SavingPot/obsidian-hide-embed-title)（自研） | 隐藏嵌入笔记顶部的文件名标题 |

## 各组件

### To-Do to Done Mover (Indent)

勾选任务后立刻移动到 `DoneList`，插在最后一条列表项后面，缩进和列表格式都跟着最后一条走（`6.` → `7.`，`-` / `*` / `+` 保持一致）。支持路径黑/白名单和完成日期开关。

安装：

1. 从 [Releases](https://github.com/SavingPot/obsidian-todo-done-mover-indent/releases) 下载 `main.js` 和 `manifest.json`
2. 放到 `.obsidian/plugins/todo-done-mover-indent/`
3. 重载 Obsidian，在「设置 → 第三方插件」启用

也可以用 BRAT 添加 `SavingPot/obsidian-todo-done-mover-indent`。

推荐配置：

| 设置 | 推荐值 |
|---|---|
| 自动模式 | 开 |
| Done 区标题 | `DoneList` |
| 任务格式 | `Auto` |
| 附加完成日期 | 关 |
| 路径过滤模式 | `Whitelist` |
| 目录 / 文件 | `<你的日记目录>` |

### Mobile Daily Note Quick

手机端打开今日日记的快捷入口，两个功能互相独立，可以分别开关：

- **顶栏按钮**：手机顶栏按钮组里多一个日历图标，点一下打开今天的日记
- **启动时自动打开**：每次打开 Obsidian（手机端）自动进今天的日记

两者都只调用核心「日记」插件自己的命令 `daily-notes`（就是侧边栏那个日历图标背后的同一段代码），所以文件夹、日期格式（如 `YYYY-MM-DD`）、模板全部沿用核心插件的设置，不需要再配一遍；日记不存在时也会按同样的规则自动创建。

安装：

1. 克隆仓库并构建：

```bash
git clone https://github.com/SavingPot/obsidian-mobile-daily-note-quick.git
cd obsidian-mobile-daily-note-quick
npm install
npm run build
```

2. 把 `main.js` 和 `manifest.json` 放到 `<你的 vault>/.obsidian/plugins/mobile-daily-note-quick/`
3. 重载 Obsidian，在「设置 → 第三方插件」启用

也可以直接把这两个文件复制到手机 vault 的对应目录，等同步完成再重启 Obsidian。

> 只在手机端（含平板）生效。桌面端不注册命令、不显示设置页，启用它没有任何效果——桌面端本来就有核心「日记」自带的日历图标。

可选配置（设置页只在手机端出现）：

| 设置 | 推荐值 | 说明 |
|---|---|---|
| 显示顶栏按钮 | 开 | 关掉不影响启动时自动打开 |
| 启动时自动打开今日日记 | 按习惯 | 会占用当前标签页，覆盖上次停留的笔记 |
| 按钮位置 | 最左侧 | 也可改成最右侧 |
| 图标 | `calendar-days` | 任何 Lucide 图标 ID，如 `calendar`、`notebook-pen` |

### Checkbox Sounds

勾选复选框时播放一个完成音效，让「打勾」这件事有即时反馈，配合上面的自动归档，勾选的动作感会强很多。

- 安装：社区插件市场搜索 **Checkbox Sounds**
- 可选：在插件设置里换音效、调音量
- 和自动归档不冲突：音效是勾选时播放，移动发生在同一瞬间

### DidaSync

把滴答清单 / TickTick 的任务同步到 vault，用来做任务收集箱：手机上随手记，回到 Obsidian 再整理进日记。

- 安装：社区插件市场搜索 **DidaSync**
- 工作方式：插件把数据缓存到 `.obsidian/plugins/dida-sync/data.json`，笔记里可以只读引用
- 隐私：`accessToken`、`refreshToken`、`mcpToken` 都只存在本地缓存，**不要提交到任何仓库**
- 建议把 `data.json` 加进 `.gitignore`，同步间隔按自己习惯设置

### Neat File Tree

把左侧文件浏览器做成 VSCode 的样子：目录层级有缩进引导线、顶层目录有强调色、滚动时目录名吸顶。

- 安装：社区插件市场搜索 **Neat File Tree**
- 适合文件层级较深、目录较多的 vault
- 和 Iconize 叠加使用时，图标会显示在目录名左侧

### Iconize（`obsidian-icon-folder`）

给文件夹、文件、甚至文本片段加图标，把顶层目录做出视觉区分。

- 安装：社区插件市场搜索 **Iconize**
- 用法：右键文件夹 → Iconize → 选图标；也可以按目录批量设置
- 建议只给顶层目录和常用入口配图标，避免图标过多反而干扰

### Meta Bind

在笔记里生成真正可点的按钮、输入框、下拉框和开关，把「记录」变成「操作」。

- 安装：社区插件市场搜索 **Meta Bind**
- 常用场景：笔记里的下拉选择、习惯打卡按钮、一键运行 QuickAdd 命令

内联下拉菜单示例：

```markdown
选项：`INPUT[inlineSelect(option(选项 A), option(选项 B), option(选项 C)):字段名]`
```

按钮示例（`command` 换成自己的命令 ID）：

````markdown
```meta-bind-button
label: 新建今日日记
icon: plus
style: primary
action:
  type: command
  command: quickadd:choice:你的命令ID
```
````

### Callout Studio

用图形界面管理 callout：自定义类型、图标、明暗模式配色和别名，不用手写 CSS。

- 安装：社区插件市场搜索 **Callout Studio**
- 配置：在插件设置里新增类型，选图标和颜色；light / dark 可以分别配色
- 支持别名，例如 `[!bulb]` 等同 `[!idea]`

我在用的四个自定义 callout：

| id | 显示名 | 图标 | 颜色 | 用途 |
|---|---|---|---|---|
| `idea` | Idea | 灯泡 | 黄 | 想法、灵感 |
| `nice` | Nice | 拉炮 | 绿 | 今日高光、值得记住的完成 |
| `happy` | Happy | 笑脸 | 青 | 开心的事 |
| `tomato` | tomato | 🍅 | 橙 | 番茄钟 / 时间块 |

块级用法：

```markdown
> [!idea] 一个想法
> 内容

> [!nice] 今日高光
> 内容

> [!happy] 开心的事
> 内容

> [!tomato] 今日
> ![[某个看板]]
```

行内用法：

```markdown
给今日高光打上 [!nice]，给开心的事打上 [!happy]。
```

别名：`[!bulb]` = `[!idea]`；`[!best]`、`[!better]`、`[!congrat]` = `[!nice]`。

### Hide Embed Title

隐藏 `![[笔记]]` 嵌入块顶部的文件名标题，只保留内容，适合把笔记当卡片嵌进其他页面。

- 安装：下载 [hide-embed-title.css](https://github.com/SavingPot/obsidian-hide-embed-title/releases/latest/download/hide-embed-title.css)，放到 `.obsidian/snippets/`
- 启用：「设置 → 外观 → CSS 代码片段」刷新后打开开关
- 只影响嵌入块，不影响正常打开的笔记

## 目录结构

```text
obsidian-solutions/
├── AGENTS.md                # 仓库约定（面向 AI / 协作者）
├── README.md                # 本文件
├── LICENSE                  # 文档许可
├── todo-done-mover-indent/  # submodule：任务归档插件
└── hide-embed-title/        # submodule：隐藏嵌入标题
```

克隆时带上子模块：

```bash
git clone --recursive https://github.com/SavingPot/obsidian-solutions.git
```

已经克隆过的：

```bash
git submodule update --init --recursive
```

其余插件都是社区插件，直接在 Obsidian 里安装，不放在本仓库里；自研的 Mobile Daily Note Quick 也只做介绍，没有挂 submodule。

## 为什么没有 Release

这个仓库的角色是「记录和说明」，不是可安装的产物：

- 插件和 CSS 片段有各自的仓库与 Release，版本和变更记录都在那边
- 文档改动频繁且没有兼容性概念，打 tag 只会制造噪音
- 想用这套方案的人，按 README 安装对应插件即可，不需要下载本仓库

## 许可证

- 插件 `todo-done-mover-indent`：GPL-3.0-only
- 插件 `mobile-daily-note-quick`：MIT
- CSS 片段 `hide-embed-title`：MIT
- 本仓库文档：MIT

各子模块保留自己的许可文件，以各自仓库为准。
