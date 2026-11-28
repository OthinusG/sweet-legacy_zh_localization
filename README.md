# 甜蜜遗产 ～我与她的无名点心～

《甜蜜遗产 ～我与她的无名点心～》（Sweet Legacy）简体中文汉化项目。

## 汉化进度

截至 2026 年 11 月 28 日，正文已翻译 3,891／35,356 条，系统文本已翻译 82／82 条。译文仍需审校和游戏内验证。

本仓库记录项目进度和协作约定。可安装汉化补丁尚未发布。

## 工程目录

| 目录 | 内容 |
| --- | --- |
| [data/source/](data/source/) | 日文原文、文本槽位和提取清单 |
| [data/translation/](data/translation/) | 正文和系统文本的中日对照工作稿 |
| [data/reference/](data/reference/) | 可直接阅读的日文导出 |
| [analysis/](analysis/) | 术语、人工修订、覆盖率和续译审计 |
| [docs/](docs/) | 原交接说明 |
| [tmp/](tmp/) | 交接时的续译响应缓存和日志 |

`project_config.json` 记录当前数据路径，`request_control.json` 记录续译控制状态。正文只编辑 `target`，系统文本只编辑 `translation`。工程安排见[汉化计划](localization_project_plan.md)。

原交接说明中的命令依赖原工程的 Python 工具和游戏文件，运行时需按当前目录传入数据路径。
