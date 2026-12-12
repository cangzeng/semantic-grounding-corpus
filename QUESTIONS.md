# QUESTIONS.md — semantic-grounding corpus, candidate questions

This file lists candidates only. Status is in the register, not here.

## SG-01 (math) — ζ zero configuration: bridging condition

Source: `attachments/text/ATT-08.md`, quote-prefix "whose full validity is an open structural problem".

Question: does the genericity/Baire-category reading transfer to the actual zero configuration of ζ? The paper registers the bridging condition as open; it does not claim the transfer.

Receipt: a proof that the bridging condition holds for the ζ configuration, or an explicit counterexample configuration where it fails.

## SG-02 (math) — alignment under partial recursion

Source: `attachments/text/ATT-12.md`, quote-prefix "If F is relaxed to partial recursive".

Question: does the dense-failure theorem for statement alignment survive when the formalization map F is partial recursive, or when F may call a non-computable oracle? A second form: does it survive if alignment is weakened to non-contradiction under κ?

Receipt: a proof for a named oracle class, or a counterexample showing the theorem fails.

## SG-03 (math, candidate) — every four-element subset fails to cover

Source: `attachments/text/ATT-13.md`, quote-prefix "no four-element subset covers".
Theorem 3.3, labelled `proved` in the paper's own ledger (Tables 9.3/9.4: 18 rows, 18 proved, 0 programmatic).

Question addressed to the register, not to the paper: can five-fold minimality be
re-checked as a finite enumeration — list the five failure modes, enumerate all
2^5 subsets, confirm that exactly the full set covers? The paper proves it only
under its boundary one (rule set frozen, "decidable" in the Turing sense).

Receipt: a checker that enumerates the 32 subsets against the five registered
failure modes, exits 0, and matches a pre-registered witness sha256.
Caveat: such a checker tests the paper's own model, not the paper's theorem. A
green run certifies one finite instance; it does not re-prove minimality.

## SG-04 (field note, not a row) — the mass-gap modulus is undefined by the paper's own admission

Source: `attachments/text/ATT-0B.md`, quote-prefix "this paper does not claim to know its level".
Table 9.16, type A: "inside ∆⁰₂ (form undetermined)".

This is the paper's candour, not an open problem it poses. Its downstream use is
negative: `spectrum.modulus_degree` must accept `undefined` as a legal value, and a
row reporting a modulus for the mass gap is over-claiming. Recorded as a
field-legality note, not as a question.

## SG-05 (protocol debt, not a math row) — the three things 0A leaves open

Source: `attachments/text/ATT-0A.md`, quote-prefix "the three questions left open for later work".

The three are: how to obtain a lower-bound certificate; how to register a deep
equivalence; how to bound the sharpness of an error (Π⁰₂-complete, Theorem 8.3).
None is a finite-enumeration question, so none can enter `agent-math-ledger` as a
runnable card. Recorded as protocol debt: what the register would need in order to
turn each into a card. Do not dress any of them as a math question.

## Measurement note (not a row)

`ATT-11` §6–§7 gives an open upper-bound reading for a formalized RH library. It is a measurement/registration object, not a theorem; it is recorded here as a note, not as a math row.
