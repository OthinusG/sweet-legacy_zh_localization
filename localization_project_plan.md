# 《甜蜜遗产 ～我与她的无名点心～》汉化工程计划

目标是完成 35,356 条脚本文本和 82 条系统文本的简体中文汉化。脚本文本包含 35,311 条对白和 45 条选项。

## 分段与验收

- 按译稿原顺序分批，每批最多 1,000 条，在 `SCRIPT` 文件及原始块边界切分。范围从 1 起算，含首尾。正文序号对应 JSONL 行号，系统序号对应 `entries` 的位置。
- 领取批次后，用范围链接和首末 ID 定位。已有译文先校对，空项补译。每批翻译前和审校时都须对照[正式术语表](analysis/glossary.json)。遇到歧义时，查阅[术语核对说明](analysis/glossary_notes.md)与[候选术语证据](analysis/glossary_candidates.json)，结合日文前后文核对原意、语气和选项对应关系。
- 按条目 ID 核对[待审人工修订](analysis/editorial_overrides.json)，确认符合语境后再采纳。系统文本同时核对[编辑变更](analysis/system_editorial_changes.json)和[审校记录](analysis/system_editorial_qa.json)。在修改索引中记录采纳的修订和未解决的分歧。
- 正文只编辑 `target`，系统只编辑 `translation`。保留 ID、原文、顺序、原控制指令和页面结构。正文每行最多 18 个可见字符，按原槽位字节预算校验回灌。
- 批次须译文填满、完成审校并通过结构检查后方可验收。下表为 2026-11-28 的填写快照。实际变更、验收及提交见[修改索引](localization_modification_index.md)。

## M1 — 系统界面

| 批次 | 范围 | 首末 ID | 译文已填 | 状态 |
| --- | --- | --- | ---: | --- |
| M1-01 | [1–82](data/translation/system_text.json) | `ELF_000A6AA0` → `ELF_000A82D8` | 82/82 | 待审校 |

## M2 — 前段脚本 SCRIPT00–SCRIPT18

| 批次 | 范围 | 首末 ID | 译文已填 | 状态 |
| --- | --- | --- | ---: | --- |
| M2-01 | [1–857](data/translation/script_text.jsonl#L1-L857) | `SCRIPT00:000:00066E` → `SCRIPT00:001:00942C` | 857/857 | 待审校 |
| M2-02 | [858–947](data/translation/script_text.jsonl#L858-L947) | `SCRIPT01:000:000584` → `SCRIPT01:000:001D02` | 90/90 | 待审校 |
| M2-03 | [948–1306](data/translation/script_text.jsonl#L948-L1306) | `SCRIPT02:000:000628` → `SCRIPT02:000:006A5E` | 240/359 | 补译与审校 |
| M2-04 | [1307–1555](data/translation/script_text.jsonl#L1307-L1555) | `SCRIPT03:000:00056C` → `SCRIPT03:000:004B0E` | 249/249 | 待审校 |
| M2-05 | [1556–1594](data/translation/script_text.jsonl#L1556-L1594) | `SCRIPT04:000:0004E8` → `SCRIPT04:000:000E6E` | 39/39 | 待审校 |
| M2-06 | [1595–2174](data/translation/script_text.jsonl#L1595-L2174) | `SCRIPT05:000:000612` → `SCRIPT05:003:00141C` | 540/580 | 补译与审校 |
| M2-07 | [2175–2558](data/translation/script_text.jsonl#L2175-L2558) | `SCRIPT06:000:000576` → `SCRIPT06:001:00441A` | 384/384 | 待审校 |
| M2-08 | [2559–2620](data/translation/script_text.jsonl#L2559-L2620) | `SCRIPT07:000:0004CE` → `SCRIPT07:001:0012E8` | 62/62 | 待审校 |
| M2-09 | [2621–3134](data/translation/script_text.jsonl#L2621-L3134) | `SCRIPT08:000:0005D4` → `SCRIPT08:002:0007D8` | 434/514 | 补译与审校 |
| M2-10 | [3135–3737](data/translation/script_text.jsonl#L3135-L3737) | `SCRIPT09:000:0005B2` → `SCRIPT09:002:00278A` | 482/603 | 补译与审校 |
| M2-11 | [3738–3912](data/translation/script_text.jsonl#L3738-L3912) | `SCRIPT10:000:0005E8` → `SCRIPT10:001:001D44` | 135/175 | 补译与审校 |
| M2-12 | [3913–4066](data/translation/script_text.jsonl#L3913-L4066) | `SCRIPT11:000:0004E4` → `SCRIPT11:002:000850` | 154/154 | 待审校 |
| M2-13 | [4067–4125](data/translation/script_text.jsonl#L4067-L4125) | `SCRIPT12:000:000598` → `SCRIPT12:002:0008A6` | 40/59 | 补译与审校 |
| M2-14 | [4126–4177](data/translation/script_text.jsonl#L4126-L4177) | `SCRIPT13:000:00054C` → `SCRIPT13:002:0007C4` | 52/52 | 待审校 |
| M2-15 | [4178–4200](data/translation/script_text.jsonl#L4178-L4200) | `SCRIPT14:000:000524` → `SCRIPT14:002:00088C` | 0/23 | 待译 |
| M2-16 | [4201–4294](data/translation/script_text.jsonl#L4201-L4294) | `SCRIPT15:000:0004F2` → `SCRIPT15:003:000CD8` | 94/94 | 待审校 |
| M2-17 | [4295–4409](data/translation/script_text.jsonl#L4295-L4409) | `SCRIPT16:000:00052E` → `SCRIPT16:011:0005A8` | 0/115 | 待译 |
| M2-18 | [4410–4521](data/translation/script_text.jsonl#L4410-L4521) | `SCRIPT17:000:000524` → `SCRIPT17:005:0005B0` | 39/112 | 补译与审校 |
| M2-19 | [4522–4554](data/translation/script_text.jsonl#L4522-L4554) | `SCRIPT18:000:0004E2` → `SCRIPT18:001:000E16` | 0/33 | 待译 |

## M3 — 后段脚本 SCRIPT19–SCRIPT25

| 批次 | 范围 | 首末 ID | 译文已填 | 状态 |
| --- | --- | --- | ---: | --- |
| M3-01 | [4555–5378](data/translation/script_text.jsonl#L4555-L5378) | `SCRIPT19:000:00067C` → `SCRIPT19:006:003152` | 0/824 | 待译 |
| M3-02 | [5379–6080](data/translation/script_text.jsonl#L5379-L6080) | `SCRIPT19:007:0006B6` → `SCRIPT19:009:004E5A` | 0/702 | 待译 |
| M3-03 | [6081–7020](data/translation/script_text.jsonl#L6081-L7020) | `SCRIPT19:010:0006A4` → `SCRIPT19:017:00323E` | 0/940 | 待译 |
| M3-04 | [7021–7945](data/translation/script_text.jsonl#L7021-L7945) | `SCRIPT19:018:000690` → `SCRIPT19:032:0012F2` | 0/925 | 待译 |
| M3-05 | [7946–8943](data/translation/script_text.jsonl#L7946-L8943) | `SCRIPT19:033:0005FE` → `SCRIPT19:042:001344` | 0/998 | 待译 |
| M3-06 | [8944–9936](data/translation/script_text.jsonl#L8944-L9936) | `SCRIPT19:043:00068C` → `SCRIPT19:044:009926` | 0/993 | 待译 |
| M3-07 | [9937–10011](data/translation/script_text.jsonl#L9937-L10011) | `SCRIPT19:045:000504` → `SCRIPT19:045:00167E` | 0/75 | 待译 |
| M3-08 | [10012–10892](data/translation/script_text.jsonl#L10012-L10892) | `SCRIPT20:000:00075C` → `SCRIPT20:007:004710` | 0/881 | 待译 |
| M3-09 | [10893–11884](data/translation/script_text.jsonl#L10893-L11884) | `SCRIPT20:008:000702` → `SCRIPT20:010:00A086` | 0/992 | 待译 |
| M3-10 | [11885–12848](data/translation/script_text.jsonl#L11885-L12848) | `SCRIPT20:011:000572` → `SCRIPT20:016:004AE0` | 0/964 | 待译 |
| M3-11 | [12849–13733](data/translation/script_text.jsonl#L12849-L13733) | `SCRIPT20:017:0005AC` → `SCRIPT20:029:0015EC` | 0/885 | 待译 |
| M3-12 | [13734–14578](data/translation/script_text.jsonl#L13734-L14578) | `SCRIPT20:030:0005F8` → `SCRIPT20:034:0072FC` | 0/845 | 待译 |
| M3-13 | [14579–15026](data/translation/script_text.jsonl#L14579-L15026) | `SCRIPT20:035:000708` → `SCRIPT20:036:001740` | 0/448 | 待译 |
| M3-14 | [15027–16002](data/translation/script_text.jsonl#L15027-L16002) | `SCRIPT21:000:0005B0` → `SCRIPT21:006:007828` | 0/976 | 待译 |
| M3-15 | [16003–16947](data/translation/script_text.jsonl#L16003-L16947) | `SCRIPT21:007:00070A` → `SCRIPT21:011:002CC2` | 0/945 | 待译 |
| M3-16 | [16948–17700](data/translation/script_text.jsonl#L16948-L17700) | `SCRIPT21:012:0006F6` → `SCRIPT21:017:002730` | 0/753 | 待译 |
| M3-17 | [17701–18471](data/translation/script_text.jsonl#L17701-L18471) | `SCRIPT21:018:000718` → `SCRIPT21:024:0037AC` | 0/771 | 待译 |
| M3-18 | [18472–19365](data/translation/script_text.jsonl#L18472-L19365) | `SCRIPT21:025:0006DE` → `SCRIPT21:033:00267A` | 0/894 | 待译 |
| M3-19 | [19366–20248](data/translation/script_text.jsonl#L19366-L20248) | `SCRIPT21:034:00069C` → `SCRIPT21:041:001CD2` | 0/883 | 待译 |
| M3-20 | [20249–21235](data/translation/script_text.jsonl#L20249-L21235) | `SCRIPT21:042:00051C` → `SCRIPT21:049:0008CC` | 0/987 | 待译 |
| M3-21 | [21236–22049](data/translation/script_text.jsonl#L21236-L22049) | `SCRIPT21:050:0005CC` → `SCRIPT21:055:005984` | 0/814 | 待译 |
| M3-22 | [22050–22378](data/translation/script_text.jsonl#L22050-L22378) | `SCRIPT21:056:0006BA` → `SCRIPT21:057:0015F4` | 0/329 | 待译 |
| M3-23 | [22379–23371](data/translation/script_text.jsonl#L22379-L23371) | `SCRIPT22:000:000558` → `SCRIPT22:007:00397A` | 0/993 | 待译 |
| M3-24 | [23372–24026](data/translation/script_text.jsonl#L23372-L24026) | `SCRIPT22:008:00062E` → `SCRIPT22:010:00179E` | 0/655 | 待译 |
| M3-25 | [24027–25004](data/translation/script_text.jsonl#L24027-L25004) | `SCRIPT23:000:0005A0` → `SCRIPT23:010:0015C4` | 0/978 | 待译 |
| M3-26 | [25005–25645](data/translation/script_text.jsonl#L25005-L25645) | `SCRIPT23:011:000490` → `SCRIPT23:018:00191A` | 0/641 | 待译 |
| M3-27 | [25646–26599](data/translation/script_text.jsonl#L25646-L26599) | `SCRIPT23:019:0006DE` → `SCRIPT23:021:002CAC` | 0/954 | 待译 |
| M3-28 | [26600–27247](data/translation/script_text.jsonl#L26600-L27247) | `SCRIPT23:022:000708` → `SCRIPT23:023:00153A` | 0/648 | 待译 |
| M3-29 | [27248–28197](data/translation/script_text.jsonl#L27248-L28197) | `SCRIPT24:000:0005E4` → `SCRIPT24:011:001F72` | 0/950 | 待译 |
| M3-30 | [28198–29107](data/translation/script_text.jsonl#L28198-L29107) | `SCRIPT24:012:00053E` → `SCRIPT24:024:000818` | 0/910 | 待译 |
| M3-31 | [29108–29418](data/translation/script_text.jsonl#L29108-L29418) | `SCRIPT24:025:000740` → `SCRIPT24:026:0016CC` | 0/311 | 待译 |
| M3-32 | [29419–30275](data/translation/script_text.jsonl#L29419-L30275) | `SCRIPT25:000:0005B0` → `SCRIPT25:005:00336C` | 0/857 | 待译 |
| M3-33 | [30276–31150](data/translation/script_text.jsonl#L30276-L31150) | `SCRIPT25:006:000648` → `SCRIPT25:007:007E90` | 0/875 | 待译 |
| M3-34 | [31151–32145](data/translation/script_text.jsonl#L31151-L32145) | `SCRIPT25:008:0005D8` → `SCRIPT25:011:004B48` | 0/995 | 待译 |
| M3-35 | [32146–33140](data/translation/script_text.jsonl#L32146-L33140) | `SCRIPT25:012:0005C4` → `SCRIPT25:018:001A5A` | 0/995 | 待译 |
| M3-36 | [33141–33949](data/translation/script_text.jsonl#L33141-L33949) | `SCRIPT25:019:000512` → `SCRIPT25:026:001156` | 0/809 | 待译 |
| M3-37 | [33950–34540](data/translation/script_text.jsonl#L33950-L34540) | `SCRIPT25:027:0006C8` → `SCRIPT25:027:00B086` | 0/591 | 待译 |
| M3-38 | [34541–35356](data/translation/script_text.jsonl#L34541-L35356) | `SCRIPT25:028:0006B8` → `SCRIPT25:029:0020F6` | 0/816 | 待译 |

## M4 — 全量文本验收

- [ ] 核对所有批次的填写与验收状态，处理[待审人工修订](analysis/editorial_overrides.json)，并复核跨批次术语和选项。
- [ ] 核对原译文结构、每页行数、控制指令与字节预算。

## M5 — 回灌与实机验收

- [ ] 使用同一份字形映射完成回灌和最终字库，检查剧情对白、分支选项和系统界面。
