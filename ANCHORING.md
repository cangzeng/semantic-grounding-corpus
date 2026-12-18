# ANCHORING — 引用格式 / citation format

登记行的 source_anchor 字段统一使用文本轨（text track）：

    semantic-grounding-corpus/attachments/text/ATT-NN.md@<full-commit-sha>:"<引用文本前 8-16 字前缀>"

- commit-sha 给出版本锚（L0 的位置与版本两项齐备）；
- 引用前缀给出段内定位，便于人工核读；
- 若引用跨段落，用 "|" 连接多个前缀；
- 本格式同时适用于中英双语登记行的 source_anchor_zh。

## 双轨核读 / two-track verification

文本轨只是 PDF 的逐字抽取，不是独立权威。一条锚点成立需三步：

1. 按 commit-sha 取回 `attachments/text/ATT-NN.md`，定位引用前缀；
2. 回到同 commit 的 `attachments/ATT-NN.pdf`，按该前缀在原 PDF 中核读；
3. 用 MANIFEST.txt 对应行验证 PDF 的 sha256（文本轨另有自己的 sha256 行）。

前缀在文本轨存在但 PDF 中找不到 ⇒ 抽取错误，登记为债务，锚点判 `filed` 不可闭合。
三步齐全才算 L0 可验。

## theory-of 映射 / provenance mapping

This table records lineage, not equivalence. A downstream row may cite the source for the shape of a field; the row's claim remains the row's own.

| source | downstream shape |
|---|---|
| ATT-0A The Fibre Structure of Conditional Evidence | vacuity chain: premise-consumption status (`recorded` vs `proven`); source-scan decidable in O(\|D\|·\|T\|) (Thm 7.4); sharpness bound sits at Π⁰₂ (Thm 8.3) |
| ATT-0B The Arithmetic Hierarchy of Evidence Spectra | spectrum triple (`limit_hierarchy`, `modulus_degree`, `channel_bound`); `first_close ⟺ modulus_degree == 0` (Thm 3.1); modulus is not an encoding invariant (Thm 8.2) → bare-mileage lint |
| ATT-0C Stability of Meaning and the Separation of Criteria | criterion separation under rewriting: confluence is a critical-pair obligation, not an adjective (Thm 1, Thm 9) → `confluence-scope.json` + `confluence_gate.py`; undecidability / required extra-system induction / in-system undefinability (Thm 6, 7, 8) → residue codes `NO_DECIDER` / `NO_META_RESOURCE` / `NO_EXPRESSION`; observation bounds the candidate family but locating needs another source (Thm 10, Prop 4) → `correction_set` slot in `agent-physics-ledger` |
| ATT-0D The Explicit Installation of Discriminative Demand | discriminative demand as the variable behind three layers: without an installed demand the optimal set saturates along the indistinguishability relation and convergence cannot be told from collapse from inside the criterion (Thm 1); a coupling term bounds the discriminative deficit by (J(r0) − L*)/λ, with no new parameter (Thm 2, Cor. 2.1); provenance decay δ > 0 makes the rule count grow without bound and throughput decay as O(1/t) (Thms 3, 4); a self-issued verdict has likelihood ratio 1 under a symmetric strategy space (Thm 5); three-valued semantics is strictly better than forced binary under asymmetric costs, the advantage growing linearly in the unmeasurable fraction (Thm 6); a tamper-evident append-only provenance ledger makes δ effectively zero and detects drift by W → 1 + δ/μ0 (Thm 7); five verdict-grammar rules (Rules I–V) matched item-by-item to the review framework |
| ATT-13 The Trust Surface as a Computational Base | trust-surface five-element oracle set, no 4-subset covers (Thm 3.3); understanding debt same order as prefix complexity (Thm 4.3), recordable not estimable; alignment failure is meager, not empty (Thm 6.2) |
| ATT-09 The Suspension State Machine | row schema: fields, three-valued state, budget tuple t,L,k,E |
| ATT-01 Millennium Problems under Three-Layer Review | BACKEND-FAITHFULNESS stratification |
| ATT-12 Statement Alignment | Γ undecidability theorem family |
| ATT-05 The Exchange Rate of Truncation | physics-ledger frozen window |
| ATT-07 Computable Zeta Function | falsification refutation shape |
| ATT-10 The Trust Surface | Judgment 0 leakage table |
| ATT-02 Grammar Preservation | Judgment 0 Corollary 2 |

Reading rule: the mapping is a provenance statement; it does not upgrade any `programmatic` statement into a theorem.
