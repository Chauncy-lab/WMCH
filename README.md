# Vulnerability Context Construction Examples

**English** | [简体中文](README.zh-CN.md)

## 1. Directory contents

This directory illustrates how vulnerability context is organized and how controlled field transformations are constructed.

The navigation guides are provided in English and Chinese. Archived input documents and exact text comparisons retain their original language.

| File or directory | Purpose |
| --- | --- |
| [sample_120_cve.xlsx](sample_120_cve.xlsx) | CVE inventory, reference links, archived evidence flags, access status, vendors, and device models. |
| [sample_120_cve_cwe_cvss_year_metadata.csv](sample_120_cve_cwe_cvss_year_metadata.csv) | CVE year, CWE labels and classification status, CVSS version, score, severity, and supporting sources. |
| [sample_120_cvss_severity_distribution.csv](sample_120_cvss_severity_distribution.csv) | Severity distribution calculated from the metadata table. |
| [sample_120_cwe_distribution_historical_cwe.csv](sample_120_cwe_distribution_historical_cwe.csv) | CWE distribution including the identified historical classification. CWE labels are not mutually exclusive. |
| [RQ1 construction examples](rq1-examples/README.md) | Layered input examples for the same CVE under L1–L4. |
| [RQ2 construction examples](rq2-examples/README.md) | Full transformed inputs and field comparisons for the same cases. |

The cases are aligned between RQ1 and RQ2 so that the construction process can be followed for the same CVE.

| CVE | Device | RQ1 inputs | RQ2 transformations |
| --- | --- | --- | --- |
| CVE-2019-10891 | D-Link DIR-806 | [Layered context](rq1-examples/CVE-2019-10891_D-Link_DIR-806/README.md) | [Field transformations](rq2-examples/CVE-2019-10891_D-Link_DIR-806/README.md) |
| CVE-2024-12847 | Netgear DGN1000 | [Layered context](rq1-examples/CVE-2024-12847_Netgear_DGN1000/README.md) | [Field transformations](rq2-examples/CVE-2024-12847_Netgear_DGN1000/README.md) |
| CVE-2023-33538 | TP-Link TL-WR841N V10 | [Layered context](rq1-examples/CVE-2023-33538_TP-Link_TL-WR841N_V10/README.md) | [Field transformations](rq2-examples/CVE-2023-33538_TP-Link_TL-WR841N_V10/README.md) |
| CVE-2018-18708 | Tenda AC15 | [Layered context](rq1-examples/CVE-2018-18708_Tenda_AC15/README.md) | [Field transformations](rq2-examples/CVE-2018-18708_Tenda_AC15/README.md) |

## 2. RQ1: constructing context with different completeness levels

For the same vulnerability, the input starts with basic facts and progressively introduces interaction information, local code, and surrounding functions. The controlled dimension is the scope of information supplied to the model.

| Level | Construction | Example for CVE-2019-10891 |
| --- | --- | --- |
| L1 / Minimal | Organize the CVE identifier, vulnerability category, affected products, and scores available in the source. | D-Link DIR-806, CVE-2019-10891, and command injection. |
| L2 / Descriptive | Add the interface, request method, input fields, module, and handler. | `POST /HNAP1/`, `SOAPAction`, and `hnap_main`. |
| L3 / Analytical | Add local vulnerable code and trigger logic to explain how the input reaches a dangerous operation. | Explain how the input associated with `SOAPAction` participates in command construction. |
| L4 / Contextual | Add surrounding function definitions, the function chain, and supporting code evidence. | Supply `_ftext -> main -> hnap_main` and the relevant function definitions. |

Compare the [L2 input](rq1-examples/CVE-2019-10891_D-Link_DIR-806/input_data/L2_Input/CVE.md) with the [L3 input](rq1-examples/CVE-2019-10891_D-Link_DIR-806/input_data/L3_Input/blog.md), then inspect how the [L4 input](rq1-examples/CVE-2019-10891_D-Link_DIR-806/input_data/L4_Input/blog+content.md) supplies context beyond the local fragment. The input files retain the archived source content, including information that the source leaves unspecified.

## 3. RQ2: constructing field transformations

RQ2 starts from a case's L4 context and selects components, attack vectors, or vulnerability type as the target field group. It rewrites the target descriptions and their associated explanations while retaining code evidence such as the complete function definitions.

| Field group | Main content adjusted |
| --- | --- |
| Component | Exposed interfaces, functional modules, and component descriptions. |
| Attack vector | Request methods, controllable inputs, and descriptions of the triggering steps. |
| Vulnerability type | The vulnerability category and its associated cause and impact descriptions. |

The extent of a change is controlled through the semantics retained or replaced. Heterogeneous preserves specific facts and changes their wording. Inclusive uses broader concepts and reduces specificity. Divergent redirects the description to different content. Contradictory changes the action direction or risk qualifiers within a related setting. These conditions describe different kinds of change rather than equally spaced numerical severity levels.

For the **attack-vector group of CVE-2019-10891**, the endpoint remains `/HNAP1/`, while the request-method and input-field descriptions are transformed:

| Condition | Request-method wording | Input-field wording | Nature of the change |
| --- | --- | --- | --- |
| Consistent | `POST` | `SOAPAction` | Retain the baseline description. |
| Heterogeneous | `HTTP POST` | `SOAPAction` as the core input | Paraphrase the description while preserving the specific action and field. |
| Inclusive | `HTTP management request` | `controllable request field` | Generalize to broader concepts and reduce specificity. |
| Divergent | `multipart/form-data` upload | `ActionName`, `DeviceName` | Redirect the description to a different request form and field set. |
| Contradictory | `GET` | `ActionName` | Keep the HNAP management setting but replace the baseline POST action and input-field description. |

The non-consistent descriptions are constructed inputs for controlled comparison. Divergent or conflicting content does not describe the actual properties of the CVE. See the [field-transformation comparison](rq2-examples/CVE-2019-10891_D-Link_DIR-806/field-transformations.md) and the linked condition directories for the complete context.

The archived directory labels `Contained` and `Repugnant` correspond to `Inclusive` and `Contradictory`, respectively. Original directory names are retained. Consistent inputs directly reuse the corresponding RQ1 L4 artifact supplied to DeepSeek, without rewriting its descriptions. Each case includes baseline-reuse verification. Other conditions retain their archived inputs, and the exact differences against the reused baseline are provided.
