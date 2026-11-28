# Sweet Legacy 文本工作区

> **已作废，仅作历史存档。** 翻译与验收以[汉化分段计划](../localization_project_plan.md)为准。

2026-11-27交接冻结：正文3,891/35,356条已译，系统82/82条；后台已停止。完整要求和续作命令以根目录交接档案.md为准。

- script_text.jsonl是完整日文源表；不要把它误作当前中文译文。
- zh/script_text.jsonl是当前正文中文，写入target字段；空项仍待翻译。
- zh/system_text.json是当前82条系统中文，字段名translation。
- glossary.json是正式人名/术语；glossary_candidates.json和glossary_notes.md提供原文证据。
- editorial_overrides.json有12条待审阅合并的人工修订，目前未修改当前译文。
- response_cache保留接口返回的已校验子集；暂停后恢复检查已经做完。
- request_control.json当前paused=true。后续续译推荐sl_translate_v3.py，依赖v1/v2，不能删除这两个模块。
- 进度和37项上下文审阅提示见../handoff/progress.json。

## 文本格式与约束

26份SCRIPT、292个块提取35,356条：正文35,311条、选项45条，原文530,636字符。每条ID由资源名、块号及原偏移组成。只改目标字段，保留id/source/source_hex/容量/偏移等元数据。

正文每行最多18个可见字符，原有正文组最多4行；ASCII、空格和标点也各计1字。必须同时满足capacity_bytes，不得添加NUL、换行、制表符或新的控制标签。翻译应结合相邻行，但不改原指令和页结构。

二进制是CP932/Shift-JIS。正文D9、选项DD立即数载荷按2字节对齐；工具保持原字节槽，短译文NUL补齐，所有跳转位置不变。变长跳转重定位尚未实现，超长译文会报错。

## 续译与检查

密钥只从进程环境变量SL_TRANSLATE_API_KEY读取。v3自动应对HTTP429并共享冷却；同一目标只启动一个写入进程。要续译，先将request_control.json的paused改为false。

~~~powershell
python -B -u -X utf8 tools/sl_translate_v3.py translation/zh/script_text.jsonl --base-url https://xn--ai-xg4e312c.com --model gemini-3.8-flash-high --glossary translation/glossary.json --concurrency 8 --batch-size 40 --timeout 240 --max-tokens 24576 --max-line-chars 18
python -B -X utf8 tools/sl_text_qa.py translation/zh/script_text.jsonl translation/zh/system_text.json --glossary translation/glossary.json --output translation/zh/final_qa.json --check
~~~

上述QA会把未译项列为错误，当前尚未全译，因此非零退出是预期。术语不在同一行可能是跨行，不应机械替换。简繁可使用OpenCC另存规范化结果；不能以自动检测代替语义审校。

正文回写应与全量最终字库使用同一font_map；推荐根目录交接档案中的sl_build联合构建命令，并显式传入translation/zh下两个译文文件。全部字体使用用户的思源黑体，模拟器测试只由用户本人完成。

## 保留的证据

manifest.json记录源块SHA256和大小；coverage_report.json核对至少3个连续SJIS双字节字符的覆盖；page_audit.json证明连续正文组最多4行。旧build/script_roundtrip测试副本已经清理，等价原文回环与联合构建报告仍保留在font/integration_review8及decoded下。
