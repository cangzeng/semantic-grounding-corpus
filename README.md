# semantic-grounding-corpus — 语料与锚点材料 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL, not a claim board.
Every claim stated in these papers has its status in the register:
[cangzeng/agent-math-ledger](https://github.com/cangzeng/agent-math-ledger).
Status vocabulary: VERIFIED (certificate-anchored) / FALSIFIED (refutation-anchored) /
SUSPENDED (registered, carrying no evaluation outcome yet — specifically NOT failed).
This repository holds no authority over any claim's status.

**单向依赖 / One-way dependency**: register rows cite INTO this corpus
(`attachments/text/ATT-NN.md@<commit-sha>:"<quote-prefix>"`); this corpus never points back.
**完整性 / Integrity**: MANIFEST.txt lists sha256 of every file in `attachments/`.
**语言 / Language**: source papers are the English PDFs; `attachments/text/` is a
line-wrapped text extraction of those same PDFs, provided for verbatim quote-location only.
A quote is valid only if it appears in BOTH the extracted text and the PDF it came from.

## 收录内容 / Contents

语义落地系列论文 0A、0B、0C、0D、1–13 的英文 PDF 全文（原样），以及各 PDF 的逐字文本抽取
（供 `source_anchor` 定位；带 PDF 换行的文本保留原状，不重新排版）。
0A/0B 是在 1 之前成文的支线（故取编号 0A/0B，不占用 1–13）；13 是 10 的续篇，
把信任面从"脱钩"推进到"作为计算基的五元极小性"，成文于 2026-12-12。
0C 是 0 线的第三篇：把"意义的稳定性"改写成重写系统的合流/终止问题，并据此把数学确定性与
经验确定性判据分立；成文于 2026-12-15，其结构判据已在账本侧被引用（映射见 ANCHORING.md）。
0D 是 0 线的第四篇：以判别需求（discriminative demand）统合变分层、组织层与结算层，
给出饱和、耦合界、溯源衰减下的规则增殖与吞吐衰减、自结算零权重、三值严格优势与溯源账本免疫/可检测性七条定理，
并写成五条 verdict grammar 规则；成文于 2026-12-18（映射见 ANCHORING.md）。

| # | Paper title (as printed) |
|---|---|
| 0A | The Fibre Structure of Conditional Evidence - Cartesian Lifting, Ordinal Depth, and Linear Non-Vacuity |
| 0B | The Arithmetic Hierarchy of Evidence Spectra - 0'-Computable Moduli, Priority Constructions, and Degree Invariants of Recoding |
| 0C | Stability of Meaning and the Separation of Criteria - Mathematical Certainty and Empirical Certainty from the Perspective of Rewriting Systems |
| 0D | The Explicit Installation of Discriminative Demand - Measure Collapse, Rule Proliferation and Three-Valued Settlement |
| 01 | Millennium Problems under Three-Layer Review: Criterion Operationalisation, Jurisdictional Adjudication, and Conditions for Lifting Suspension |
| 02 | Grammar Preservation and Semantic Suspension: The Jurisdictional Boundary of Verifiability Constraints |
| 03 | Joint Suspension of Computational and Proof Boundaries: Certificate Types, Polarity Asymmetry, and Coding Obstruction |
| 04 | The Physical Status of Nondeterminism: Quantifier Semantics, Resource Criteria, and the Model-Dependence of Complexity-Class Reconstruction |
| 05 | The Exchange Rate of Truncation: The Arithmetic Hierarchy of Limit Decidability and Convergence-Modulus Certificates |
| 06 | The Arithmetic Status of the Riemann Hypothesis and the Credibility Layering of Formalized Proofs: From Predicate Separation to Reading-Bandwidth Rigidity |
| 07 | Computable Zeta Function and Zero Enumeration: Certified Computation, Completeness of the Refutation Channel |
| 08 | The Limits of Finite Verification: One-Sided Channels, Tail Violations, and Error Closure |
| 09 | The Suspension State Machine: Decision Layers, Registration Discipline, and Reliability Criteria for Cost Estimates |
| 10 | The Trust Surface: How Reproducible Verification Decouples the Scale of Trust from the Scale of Proof |
| 11 | The Structure Function of Proof Texts: Understanding Debt, Coverage Certificates, and One-Sided Unboundedness |
| 12 | Statement Alignment: Dense Failure Theorems and Evidence Stratification for Cross-Language Correspondence |
| 13 | The Trust Surface as a Computational Base - Five-Fold Minimality of Consistent Covering Families, the Hierarchy of Understanding Debt, and the Density of Alignment Failure |

## 双轨结构 / Two-track layout

- `attachments/ATT-NN.pdf` — 论文原文，权威引用对象；MANIFEST 记其 sha256。
- `attachments/text/ATT-NN.md` — 从该 PDF 逐字抽取的文本，只做定位用，不独立主张任何命题。

引用行走文本轨，核读时回到 PDF 轨；两轨不一致时以 PDF 为准，并把差异登记为翻译/提取债务。

## 其他语料仓 / Other corpus repositories

- [theoretical-cartography-corpus](https://github.com/cangzeng/theoretical-cartography-corpus)
- [axiom-dynamics-corpus](https://github.com/cangzeng/axiom-dynamics-corpus)
- [negative-information-corpus](https://github.com/cangzeng/negative-information-corpus)
- [constraint-failure-corpus](https://github.com/cangzeng/constraint-failure-corpus)

# theory-of provenance

This corpus is the provenance source of the register's row schema and its evidence vocabulary. The mapping is registered in ANCHORING.md; it is a lineage statement, not a claim of equivalence.

- ATT-0A ↔ vacuity chain (premise-consumption status; source_scan at O(|D|·|T|))
- ATT-0B ↔ spectrum triple (limit_hierarchy, modulus_degree, channel_bound); first_close ⟺ m == 0
- ATT-13 ↔ trust-surface five-element oracle set; understanding-debt ledger
- ATT-09 ↔ row schema (fields, three-valued state, budget tuple t,L,k,E)
- ATT-01 ↔ BACKEND-FAITHFULNESS stratification
- ATT-12 ↔ Γ undecidability theorem family
- ATT-05 ↔ physics-ledger frozen window
- ATT-07 ↔ falsification refutation shape
- ATT-10 ↔ Judgment 0 leakage table
- ATT-02 ↔ Judgment 0 Corollary 2

Reading rule: a downstream row may cite the source paper for the shape of a field, but the row's content is still the row's own claim.

