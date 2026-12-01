---
name: "cnki-skills"
display_name: "知网文献研究助手"
display_name_en: "CNKI Literature Research"
description: "Search and screen CNKI literature, read source evidence, download authorized papers, export citations and research tables, and resume tasks. Optional paid Jev screening is disabled by default."
description_zh: "知网检索、文献筛选、原文证据、下载、引用和研究表格导出，支持断点续跑；内置 Jev 辅助筛选，默认关闭。"
description_en: "CNKI search, evidence-based screening, authorized downloads, citation and research table exports, and resumable tasks. Optional paid Jev is off by default."
version: "1.0.1"
author: "longkou1988"
---

# 知网文献研究助手（一体化）

这是一个独立安装的技能，包含全部 13 个内部模块。只需上传此 ZIP 一次。
所有 cnki-* 名称均指本包内置模块，不需要另行安装同名技能，也不要触发安装器。

## 路径与按需读取

以本 SKILL.md 所在目录为包根目录。先定位本文件的实际安装路径，再执行脚本。
下表是内置模块入口；按任务阶段读取对应说明文档，不要一次加载全部文件。
模块之间的 cnki-* 名称引用在本包内解析；模块内相对链接以该文档所在目录为基准。
脚本命令使用从包根目录推导的绝对路径，不假设当前工作目录就是安装目录。

| 任务 | 内置说明（相对包根目录） |
|---|---|
| 完整研究流程与浏览器访问规则 | [cnki-researcher](references/cnki-researcher.md) |
| 基础检索 | [cnki-search](references/cnki-search.md) |
| 高级检索 | [cnki-advanced-search](references/cnki-advanced-search.md) |
| 结果提取与去重 | [cnki-parse-results](references/cnki-parse-results.md) |
| 翻页与排序 | [cnki-navigate-pages](references/cnki-navigate-pages.md) |
| 题录、摘要与全文阅读 | [cnki-paper-detail](references/cnki-paper-detail.md) |
| 期刊浏览 | [cnki-journal-browse](references/cnki-journal-browse.md) |
| 下载与文件验证 | [cnki-download](references/cnki-download.md) |
| 引用导出与转换 | [cnki-export](references/cnki-export.md) |
| 文献筛选 | [cnki-screening](references/cnki-screening.md) |
| 实证研究对照 | [cnki-evidence-table](references/cnki-evidence-table.md) |
| 台账、续跑与表格导出 | [cnki-resume](references/cnki-resume.md) |
| Jev 辅助初筛（默认关闭，调用付费） | [cnki-jev](references/cnki-jev.md) |

## 工作流程

1. 涉及网站访问或完整研究任务时，先读取 references/cnki-researcher.md，遵守其中的国内站入口、授权浏览器、证据与失败处理规则。
2. 确认研究问题、时间范围和筛选标准；冻结实际检索结果，保留原始排序、链接及排除记录。
3. 按需读取检索、筛选、详情和导出模块；所有内置模块已经包含在本包内。
4. 涉及筛选表、实证对照或续跑时，共用 cnki-resume 的同一任务台账。读取 references/cnki-resume-schema.md，再运行 workflow.py。
5. 判断依据必须来自实际题名、摘要或全文；缺失信息保留未知。摘要不能冒充全文，程序检查不能证明学术结论正确。
6. 结束时交付所请求的结果和文件，明确未完成项、证据层级与访问限制。

## 程序位置

- 台账和表格：`scripts/workflow.py`
- 引用转换：`scripts/convert.py`
- Jev 决策：`scripts/decide.py`
- Jev 默认关闭配置：`references/cnki-jev-config.example.json`

Python 3.9+，上述程序仅使用标准库。知网访问仍需用户环境中可用的授权浏览器工具。
登录或验证码由用户处理；不绕过访问限制，不购买论文，不导出凭据。

## Jev 开关与费用

Jev 模块虽然包含在安装包中，但默认不启用，也不需要密钥才能使用基础功能。
用户明确选择 Jev 后才读取 references/cnki-jev.md，按已授权范围配置付费调用预算、次数上限及题名/摘要发送许可。
密钥仅从 TYPESAFE_API_KEY 环境变量读取，不写入包、对话或研究台账。
`off` 不调用；`shadow` 与 `assist` 均可能产生费用。本地美元预算为估算，不是服务商账单硬上限。
排除和疑难项交回复核；所有最终筛选结论保留真实原文摘录与理由。
API 不可用或预算不足时遵守配置的回退或暂停策略，不自动付费重试。

## 验证范围

此包保留原有程序，并重新组织内部入口；ZIP 结构、内置链接及离线程序可进行本地验证。
平台解析是否通过以实际上传结果为准；不宣称已完成真实 Jev 付费接口或中文文献准确率验证。

## 上传包结构

此包仅包含根目录文件以及 references/、scripts/ 下的文件，不包含更深的目录或嵌套 ZIP。直接上传本 ZIP，无需解压后重新压缩。
