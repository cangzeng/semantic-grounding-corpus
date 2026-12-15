# CORPUS INTAKE — 2026-12-15 — SG 0C

本文件记录 0C 进 `semantic-grounding-corpus` 这一笔。它不主张任何命题；命题状态在登记册。

## 1. 收录

| 附件 | 页数 | PDF 字节 | 文本轨字符 | 成文日期（纸面） |
|---|---|---|---|---|
| ATT-0C | 40 | 683 630 | 120 324 | December 15, 2026 |

- PDF 逐字节复制自源文件 `F:\投稿\101\物理\555\1110语义落地GRO-F- git                   研究员 1个\Semantic Grounding 0C; Stability of Meaning and the Separation of Criteria….pdf`，sha256 `778030afc0197a29e9ed7beeb3a0e241e1b56e05445e545936f48add90b37bde`
- 文本轨由 PyMuPDF 逐页抽取，仅作定位，sha256 `75b5ca869d141d3829bbe8f8696d1d3093cbf413083e29d5e7491725bde00388`（与 2026-12-12 那批同一方法：只把 CRLF 规整成 LF，其余字符原样）
- MANIFEST.txt 由 30 行扩到 32 行

编号说明：0C 接在 0A/0B 之后，是 0 线的第三篇；不占用 1–13。

## 2. 与登记册的关系（仓库引论文，方向单向）

摘录自 `agent-math-ledger/docs/ECOSYSTEM-MAP.md`，本节只是复述那条单向指针，不新增依据：

| 上游 | 本仓落点 |
|---|---|
| 0C 定理 6 / 7 / 8：不可判定、需超系统归纳、系统内不可定义 | `registry/residue-taxonomy.json` 的 `NO_DECIDER` / `NO_META_RESOURCE` / `NO_EXPRESSION` |
| 0C 定理 1、定理 9：合流要给出临界对，不是形容词 | `registry/confluence-scope.json` + `checker/confluence_gate.py` |
| 0C 定理 10、命题 4：观测给出候选族边界，定位须另有来源 | `agent-physics-ledger` `docs/ROW-SCHEMA.md` 的 `correction_set` 槽（槽在物理仓，本仓只留指针） |

约定照旧：**定理号不得进 schema 字段、不得充当任何一行的证据**，也不得反向作为"本仓已被论文背书"的凭据。

## 3. 本轮没做到的事（逐条点名）

1. **全文未读**。只读了首页与摘要段；正文、定理陈述、附录均未逐段核读。本文件不对 0C 的任何结论做背书。
2. **没有新增登记行**。账本侧三处落点（悬置三码、合流闸、correction_set）是 2026-12-14 那轮施工就位的，本笔只是把被引的原文收进语料仓，不改任何一行。
3. **没有做引文双边定位**。因此 0C 目前只有"被引用"的关系，没有一条 `source_anchor` 可用；任何行若要引 0C，仍须按 ANCHORING.md 的三步现做定位。

## 4. 复现

    python D:\Doubao工作区\2026-12-15\sg-add-0c.py     # 复制 PDF + 抽文本轨 + 打哈希
    python D:\Doubao工作区\2026-12-12\corpus_verify.py  # 全仓 MANIFEST 重算

核对口径：`MANIFEST.txt` 中 PDF 与文本轨各一行，sha256 与本节所记一致；`README` 表、`ANCHORING` 的 theory-of 表各增一行。