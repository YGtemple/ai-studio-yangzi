# AI 影视创作工作室 · Yangzi

我把从创意、剧本到资产、分镜和视频提示词的工作方法整理成这套工程包。使用时先确定当前要解决的阶段，再调用对应技能，让一个项目沿着同一套创作约定往前走。

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [00-开始使用.md](00-%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8.md) | 第一次使用：安装、选择入口与开始创作 |
| [skills/](skills/) | 11 个主 Skill 及分支工作流 |
| [project-template/](project-template/) | 项目起始模板 |
| [scripts/install_course.py](scripts/install_course.py) | 跨平台安装脚本 |
| [scripts/安装课程包.ps1](scripts/%E5%AE%89%E8%A3%85%E8%AF%BE%E7%A8%8B%E5%8C%85.ps1) | Windows 安装入口 |
| [AGENTS.md](AGENTS.md) | 工作流路由与项目约定 |

## 使用方法

我会把课程包和拍片工程分开放。先看[开始使用](00-开始使用.md)，在仓库根目录按自己的环境选一个入口：

- **Windows**：用 PowerShell 运行 `./scripts/安装课程包.ps1`。
- **macOS / Linux**：运行 `python3 scripts/install_course.py`。
- **没有全局技能目录**：让能读取本地文件的工具先读[创作导航](skills/ai-film-router/SKILL.md)，再按当前任务读取对应技能。

### 从一句话开始

比如，我会在新项目里这样写：

> 我要做一部 60 秒的竖屏悬疑短片。一个修表匠收到一块明天才会寄出的表。先帮我写出故事梗概，给两个不同的结尾，等我选定后再写剧本。

我会先用[故事梗概](skills/film-synopsis/SKILL.md)确定人物想要什么、阻力在哪里。如果手里已经有剧本，就把现有稿件交给导航，说明哪些台词要保留、哪些[角色资料](skills/film-characters/SKILL.md)还要补。需要改写时再进入[剧本阶段](skills/film-screenplay/SKILL.md)。

## 当前状态

V3.3 系列包含 11 个主技能和 71 个分支工作流。最近一次修订见 [V3.3.1 热修说明](V3.3.1-热修说明.md)。生成图片、视频和配音需要另外配置工具。每个阶段我都会先确认稿件，再用它做下一步。

## 参考与许可

我把各阶段使用的参考资料和方法来源分别放在对应技能里：[梗概](skills/film-synopsis/references/source.md) · [人物](skills/film-characters/references/source.md) · [剧本](skills/film-screenplay/references/source.md) · [表演](skills/film-acting/references/source.md) · [分镜与视频提示词](skills/film-cinedance/references/source.md)。
