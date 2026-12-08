# 漏洞上下文构造示例

[English](README.md) | **简体中文**

## 一、目录内容

本目录用于展示漏洞上下文的组织方式，以及受控字段变换的构造方法。

| 文件或目录 | 用途 |
| --- | --- |
| [sample_120_cve.xlsx](sample_120_cve.xlsx) | 查看 CVE 清单、参考链接、归档证据标记、访问状态、厂商与设备型号。 |
| [sample_120_cve_cwe_cvss_year_metadata.csv](sample_120_cve_cwe_cvss_year_metadata.csv) | 查看 CVE 年份、CWE 标签及分类状态、CVSS 版本、分数、严重等级和对应依据。 |
| [sample_120_cvss_severity_distribution.csv](sample_120_cvss_severity_distribution.csv) | 查看根据元数据表汇总的严重等级分布。 |
| [sample_120_cwe_distribution_historical_cwe.csv](sample_120_cwe_distribution_historical_cwe.csv) | 查看包含已注明历史分类的 CWE 分布；CWE 标签并非互斥。 |
| [rq1-examples](rq1-examples/README.md) | 查看同一 CVE 在 L1–L4 下的输入组织方式。 |
| [rq2-examples](rq2-examples/README.md) | 查看同一案例在不同字段组与语义关系下的完整输入和改写对照。 |

下列案例在 RQ1 和 RQ2 中一一对应，可以沿同一个 CVE 连续阅读。

| CVE | 设备 | 归档漏洞类型 | RQ1 | RQ2 |
| --- | --- | --- | --- | --- |
| CVE-2019-10891 | D-Link DIR-806 | 命令注入（CWE-78） | [L1–L4](rq1-examples/CVE-2019-10891_D-Link_DIR-806/README.md) | [字段变换](rq2-examples/CVE-2019-10891_D-Link_DIR-806/README.md) |
| CVE-2024-12847 | Netgear DGN1000 | 命令注入（CWE-78） | [L1–L4](rq1-examples/CVE-2024-12847_Netgear_DGN1000/README.md) | [字段变换](rq2-examples/CVE-2024-12847_Netgear_DGN1000/README.md) |
| CVE-2023-33538 | TP-Link TL-WR841N V10 | 命令注入（CWE-78） | [L1–L4](rq1-examples/CVE-2023-33538_TP-Link_TL-WR841N_V10/README.md) | [字段变换](rq2-examples/CVE-2023-33538_TP-Link_TL-WR841N_V10/README.md) |
| CVE-2018-18708 | Tenda AC15 | 缓冲区溢出（CWE 未明确） | [L1–L4](rq1-examples/CVE-2018-18708_Tenda_AC15/README.md) | [字段变换](rq2-examples/CVE-2018-18708_Tenda_AC15/README.md) |

## 二、RQ1：怎样构造不同完整度的上下文

以同一个漏洞为对象，先提供基本事实，再逐级补充外部交互信息、局部代码和函数上下文。层级之间控制的是提供给模型的信息范围。

| 层级 | 构造内容 | CVE-2019-10891 中的例子 |
| --- | --- | --- |
| L1 / Minimal | 整理 CVE 标识、漏洞类别、受影响产品与来源中已有的评分等基本事实。 | D-Link DIR-806、CVE-2019-10891、命令注入。 |
| L2 / Descriptive | 补充接口、请求方法、输入字段、模块和处理函数等交互信息。 | `POST /HNAP1/`、`SOAPAction`、`hnap_main`。 |
| L3 / Analytical | 加入局部脆弱代码和触发逻辑，说明输入如何到达危险操作。 | 说明 `SOAPAction` 对应的输入如何参与命令构造。 |
| L4 / Contextual | 补充上下文函数定义、函数链及相应的代码证据。 | 提供 `_ftext -> main -> hnap_main` 及相关函数定义。 |

阅读时可以先比较 [L2 输入](rq1-examples/CVE-2019-10891_D-Link_DIR-806/input_data/L2_Input/CVE.md)和 [L3 输入](rq1-examples/CVE-2019-10891_D-Link_DIR-806/input_data/L3_Input/blog.md)，再查看 [L4 输入](rq1-examples/CVE-2019-10891_D-Link_DIR-806/input_data/L4_Input/blog+content.md)如何补充局部片段之外的上下文。输入文件沿用来源归档中的整理内容，来源没有明确的信息保持原状。

## 三、RQ2：怎样构造字段变换

RQ2 从案例的 L4 上下文出发，分别选择组件、攻击向量或漏洞类型作为目标字段组。改写目标组的描述及相应解释，同时保留完整函数定义等代码证据。

| 字段组 | 主要调整的内容 |
| --- | --- |
| Component / 组件 | 暴露接口、功能模块及组件描述。 |
| Attack vector / 攻击向量 | 请求方法、可控输入及触发步骤描述。 |
| Vulnerability type / 漏洞类型 | 漏洞类别，以及与之对应的成因和影响表述。 |

变化的“力度”通过保留或改变哪些语义来控制。Heterogeneous 保留具体事实，只调整表述；Inclusive 保留较宽泛的上位概念，降低具体程度；Divergent 将描述主体转向不同内容；Contradictory 则在相近语境中改变动作方向或风险修饰。这些条件区分的是变化性质，不是预设的等间距数值等级。

以 **CVE-2019-10891 的攻击向量**为例，接口仍保留为 `/HNAP1/`，改写集中在请求方法和输入字段：

| 条件 | 请求方法的表述 | 关键输入的表述 | 变化性质 |
| --- | --- | --- | --- |
| Consistent / 一致 | `POST` | `SOAPAction` | 保留基准描述。 |
| Heterogeneous / 等义改写 | `HTTP POST` | 以 `SOAPAction` 为核心输入 | 换一种说法，保留具体动作和字段。 |
| Inclusive / 包含与泛化 | `HTTP 管理请求` | `可控请求字段` | 上收为更宽泛的概念，减少具体方法和字段信息。 |
| Divergent / 主体偏离 | `multipart/form-data` 上传 | `ActionName`、`DeviceName` | 把描述转移到不同请求形态和字段。 |
| Contradictory / 动作方向冲突 | `GET` | `ActionName` | 保留 HNAP 管理语境，替换原 POST 操作及参数描述。 |

上表中的非一致描述是为受控比较构造的输入；其中偏离或冲突内容不代表该 CVE 的真实属性。可查看[该案例的字段变换对照](rq2-examples/CVE-2019-10891_D-Link_DIR-806/field-transformations.md)，并进入相应条件目录核对完整上下文。

归档目录中的 `Contained` 对应本文介绍的 `Inclusive`，`Repugnant` 对应 `Contradictory`。展示目录保留原始名称。Consistent 直接复用 DeepSeek 对应的 RQ1 L4 输入，不改写其中的说明文字。各案例附有基线复用核验；其他条件保留归档输入，并列出相对于复用基线的完整差异。
