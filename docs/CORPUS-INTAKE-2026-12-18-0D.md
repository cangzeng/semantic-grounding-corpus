# CORPUS INTAKE — 2026-12-18 — SG 0D

本文件记录 0D 进 `semantic-grounding-corpus` 这一笔。它不主张任何命题；命题状态在登记册。

## 1. 收录

| 附件 | 页数 | PDF 字节 | 文本轨字符 | 成文日期（纸面） |
|---|---|---|---|---|
| ATT-0D | 34 | 695 031 | 101 025 | December 18, 2026 |

- PDF 逐字节复制自源文件 `F:\投稿\101\物理\555\1110语义落地GRO-F- git                   研究员 5个，   1结束了\Semantic Grounding 0D - The Explicit Installation of Discriminative Demand - Measure Collapse, Rule Proliferation and Three-Valued Settlement.pdf`，sha256 `0db81a6a1a7e81f230324428d250ee6e9ff7cba72e9a44d4a85c0064a753ec1a`
- 文本轨由 PyMuPDF 逐页抽取，仅作定位，sha256 `ce4786032480a320195c49be61bc38e3222202c4782591c93d1ad95e9ddd7941`（与 0C 同一方法：只把 CRLF/CR 规整成 LF，其余字符原样；102 084 字节，101 025 字符）
- MANIFEST.txt 由 32 行扩到 34 行

编号说明：0D 接在 0A/0B/0C 之后，是 0 线的第四篇；不占用 1–13。

## 2. 与登记册的关系（仓库引论文，方向单向）

0D 的三层结构判据按谱系记入 `ANCHORING.md` 的 `ATT-0D` 行，本文件只重述该行的定位，不新增依据：

| 层次 | 0D 的陈述 | 本仓/下游可引形状 |
|---|---|---|
| 变分层 | Theorem 1 饱和；Theorem 2、Cor. 2.1 耦合界与零参数干预 | 判据视域外的差异不可由判据自身检测；判别需求以耦合项安装后亏空以 (J(r0) − L*)/λ 为界 |
| 组织层 | Theorems 3、4 溯源衰减与吞吐衰减 | δ > 0 时规则数无界线性增长、吞吐 O(1/t)；δ = 0 时收敛到 N(0)+λ/μ0 |
| 结算层 | Theorems 5、6、7 | 自结算判词似然比恒为 1；三值语义在不对称代价下严格优于强制二值；防篡改溯源账本使 δ 有效为零并以 W → 1 + δ/μ0 检测漂移 |
| 规则层 | Rules I–V verdict grammar | 五条规则为 programmatic 约定，与三层审查框架的组成件逐项对应 |

约定照旧：**定理号不得进 schema 字段、不得充当任何一行的证据**，也不得反向作为"本仓已被论文背书"的凭据。本笔不新增登记行，不改 `QUESTIONS.md`。

## 3. 本轮没做到的事（逐条点名）

1. **全文未逐段核读**。本轮核读了 PDF 的目录、摘要、定理陈述、第 9 节陈述账本与证伪登记、第 8.3 节开放问题；正文证明细节、附录脚本与参考文献未逐条核读。本文件不对 0D 的任何结论做背书。
2. **没有新增登记行**。本笔只是把论文原件与文本轨收进语料仓，不改任何登记册条目。
3. **没有做引文双边定位**。0D 目前只有"被收录"的谱系关系，没有一条 `source_anchor` 可用；任何行若要引 0D，仍须按 ANCHORING.md 的三步现做定位。
4. **QUESTIONS.md 未改**。0D §8.3 列出三条开放问题（Theorem 4 的吞吐衰减时间常数预测区间、高频低延迟下弃权代价的界、把 δ 压到可忽略的公共锚定工程充分判据），本笔未将其登记为 SG 候选，留给后续。

## 4. 复现

    python D:\Doubao工作区\2026-12-18\semantic-grounding-0D\sg-add-0d.py
    python D:\Doubao工作区\2026-12-18\semantic-grounding-0D\corpus_verify.py

核对口径：`MANIFEST.txt` 中 PDF 与文本轨各一行，sha256 与本节所记一致；`README` 表、`ANCHORING` 的 theory-of 表各增一行。