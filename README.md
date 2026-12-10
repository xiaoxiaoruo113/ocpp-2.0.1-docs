# OCPP 2.0.1 规范原文与中文译本

Open Charge Point Protocol 2.0.1 的官方英文文档，以及在此基础上整理的中文译本，
用于学习和测试对接。配套的 OCPP 1.6 资料在 [ocpp-1.6-docs](https://github.com/xiaoxiaoruo113/ocpp-1.6-docs)。

> 英文原件由 Open Charge Alliance（OCA）发布，版权归 OCA 所有。
> 中文译本**不是** OCA 官方译本，仅供内部学习参考。使用前请先读下面的「许可与版权」。

## 目录

| 路径 | 内容 |
| --- | --- |
| `original/` | 官方英文原件：Part 0 / 1 / 2（规范、附录、勘误表）/ 4，以及 2.0 到 2.0.1 的变更说明 |
| `original/json-schemas/` | 官方 JSON 报文 schema，128 个文件的解包版本 |
| `translation-zh/` | 中文译本：7 份逐页重排版 PDF，带书签目录 |

## 中文译本

| 文件 | 页数 | 书签 | 对应原件 |
| --- | ---: | ---: | --- |
| OCPP 2.0.1 核心规范.pdf | 430 | 876 | `OCPP-2.0.1_part2_specification.pdf`（原文 459 页） |
| OCPP 2.0.1 附录.pdf | 51 | 85 | `OCPP-2.0.1_part2_appendices v1_2.pdf` |
| OCPP 2.0.1 勘误表.pdf | 77 | 194 | `OCPP-2.0.1_part2_errata v1_0.pdf` |
| OCPP 2.0.1 第 0 部分 引言.pdf | 13 | 36 | `OCPP-2.0.1_part0_introduction.pdf` |
| OCPP 2.0.1 第 1 部分 架构与拓扑.pdf | 30 | 33 | `OCPP-2.0.1_part1_architecture_topology.pdf` |
| OCPP 2.0.1 第 4 部分 OCPP-J 规范.pdf | 22 | 55 | `OCPP-2.0.1_part4_ocpp-j-specification.pdf` |
| OCPP 2.0 到 2.0.1 变更说明.pdf | 13 | 31 | `Changelog OCPP 2.0 - 2.0.1.pdf` |

译文页数少于原文是排版差异（中文单行信息量更大），章节与表格没有删减。

## 翻译约定

- 报文名、字段名、枚举值、类型定义（`CiString[40]` 之类）保持英文原样，只翻译正文。
- 规范力度词按 RFC 2119 处理：SHALL → 应，SHOULD → 宜，MAY → 可以，MUST NOT → 不得。
- 术语与已交付的 1.6 中译本保持一致：Charging Station = 充电桩，CSMS = 中央系统，
  EVSE = 电动汽车供电设备，Transaction = 交易，Reservation = 预留。
- 示意图按原样裁切保留，框内文字仍是英文，只有图题译成中文。
- 原文 PDF 自带的书签层级有少数编号瑕疵（例如 B 系列小节里的「2.3.」被标成与 B 系列同级），
  译本照原文保留，未擅自改动结构。

## 完整文档边界

OCA 发布的 2.0.1 规范共四部分，本仓库全部收录：

- **Part 0**：引言，说明 2.0.1 的定位与文档结构。
- **Part 1**：架构与拓扑，讲清 CSMS、充电桩、本地控制器、EVSE 之间的关系。
- **Part 2**：规范主体，含全部用例与要求、报文定义、组件与变量模型、附录和勘误表。
- **Part 4**：OCPP-J（JSON over WebSockets）实现指南。

另外收录了 OCPP 2.0 到 2.0.1 的变更说明，用来看两版之间改了什么。

## 使用建议

1. 先读 `OCPP 2.0.1 第 0 部分 引言.pdf` 和 `第 1 部分`，建立角色与拓扑的整体印象。
2. 实现某个报文时查 `核心规范` 里对应的用例章节，同时打开
   `original/json-schemas/` 里同名的 `*Request.json` / `*Response.json` 核对必填项。
3. 2.0.1 用「组件 / 变量」替代了 1.6 的配置键，迁移类问题优先查 `附录`。
4. 判断字段该不该发、值域是什么，以 schema 为准；译文只作辅助。

## 许可与版权

英文原件采用 [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/legalcode)：
允许原样转载并署名，**不允许分发改编版本**。

因此：

- `original/` 是原件的完整副本，转载符合 CC BY-ND 的「原样分享 + 署名」条件。
- `translation-zh/` 是原件的演绎作品（翻译即改编），严格来说**不在** CC BY-ND 允许分发的范围内。
  本仓库把它放在公开位置，是仓库所有者自己的判断和风险承担；
  如需再分发、商用或对外发布，请先向 OCA 取得授权，或改用官方译本。
