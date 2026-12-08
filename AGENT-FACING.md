# AGENT-FACING.md — semantic-grounding corpus receipt grammar

Audience: external actors. This corpus is citation material; status lives in the register.

## Receipt grammar

A row citing this corpus must provide:

1. `source_anchor`: `semantic-grounding-corpus/attachments/text/ATT-NN.md@<40-hex-commit>:"<quote-prefix>"`.
2. `pdf_anchor`: the same quote must be readable in `attachments/ATT-NN.pdf` at the same commit.
3. `manifest_check`: `MANIFEST.txt` sha256 for the PDF and the text file.
4. `claim_ceiling`: `proved | measured | programmatic | not_run`, copied from the paper's own label.

A quote that exists in the text track but not in the PDF is a debt; the anchor is `filed`, not `verified`.

## What this corpus does not do

- It does not assign status to any claim.
- It does not replace the paper's own label.
- It does not make a `programmatic` statement into an open problem.
