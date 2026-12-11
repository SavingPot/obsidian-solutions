# AGENTS.md

本文件说明 AI 或协作者在这个仓库里的工作方式。优先级：**用户明确指令 > 本文件 > 其他习惯**。

## 这个仓库是什么

- 这是一份**方案记录 / 博客**：记录 SavingPot 在用的 Obsidian 插件、CSS 片段和配置思路。
- 它不是插件发布仓库，**不需要任何 Release、tag 或版本号**。
- 可安装的产物在各自项目的 Releases 里：
  - [todo-done-mover-indent](https://github.com/SavingPot/obsidian-todo-done-mover-indent)
  - [obsidian-hide-embed-title](https://github.com/SavingPot/obsidian-hide-embed-title)

## 硬性规则

1. **不要创建 Release、tag 或发布工作流**（GitHub Actions、自动打包等）。文档改动直接提交即可。
2. **不要给文档加语义化版本号**，也不要在 README 里写版本历史。
3. **不要修改 submodule 里的代码**。要改插件或片段，去对应仓库改。
4. 升级子模块用 `git submodule update --remote --merge`，然后把新的指针一起提交。

5. 不要写入任何 token、密钥、OAuth 凭据或私人绝对路径。DidaSync 的 token 只存在本地插件缓存里。
6. 第三方项目的作者、版权与许可信息必须保留。
7. 中文优先；插件名、设置项、代码标识符保留英文原文。

## 隐私与通用 README

1. **不要暴露发布者的隐私**。README、示例、截图和提交信息里不要出现个人日程、课程、健康状况、真实笔记内容、私人目录名或本机绝对路径。
2. 示例一律使用通用内容（如 `<你的日记目录>`、`任务 A`），不要照搬作者的真实笔记。
3. 不要提交 token、密钥、OAuth 凭据或 `.obsidian` 下的私人配置。
4. 发现已发布内容泄露隐私时，先改内容，再按需要清理提交历史。

## 写作约定

- `README.md` 是唯一入口。新增内容先在这里加一节，再考虑拆文件。
- 新插件条目至少写清楚：名称、作用、安装方式、可选配置。
- 链接用官方仓库或 Obsidian 插件页，不要凭记忆编 URL；不确定就只写插件名和「社区插件市场搜索」。
- 代码块标注语言：`text` / `bash` / `css` / `markdown` / `yaml`。

## 提交

- 提交信息一句话说明改动，例如：`docs: 加入 Checkbox Sounds 说明`。
- 不需要一个改动一个 commit，也不必每次改动都更新子模块。

## 结构

```text
obsidian-solutions/
├── AGENTS.md              # 本文件
├── README.md              # 方案总览
├── LICENSE                # 文档许可（MIT）
├── todo-done-mover-indent/  # submodule：任务归档插件（GPL-3.0-only）
└── hide-embed-title/        # submodule：隐藏嵌入标题（MIT）
```
