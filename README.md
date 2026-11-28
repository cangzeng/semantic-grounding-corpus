# semantic-grounding-corpus — 语料与锚点材料 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL, not a claim board.
Every claim stated in these attachments has its status in the register:
[cangzeng/agent-math-ledger](https://github.com/cangzeng/agent-math-ledger).
Status vocabulary: VERIFIED (certificate-anchored) / FALSIFIED (refutation-anchored) /
SUSPENDED (registered, carrying no evaluation outcome yet — specifically NOT failed).
This repository holds no authority over any claim's status.

**单向依赖 / One-way dependency**: register rows cite INTO this corpus
(`attachments/ATT-NN.md@<commit-sha>:"<quote-prefix>"`); this corpus never points back.
**完整性 / Integrity**: MANIFEST.txt lists sha256 of every attachment file.
**语言 / Language**: source text is Chinese (verbatim); register rows carry statement_en
with translation alignment registered as debt.

## 收录内容 / Contents

语义落地系列大纲之附件 1–12：标题与摘要段，逐字取自
`语义落地大纲.docx`（LaTeX 记号保持原状——语料是源，不是成稿）。
各篇的完整 LaTeX 全文与 PDF 不在本仓；本仓只承担 L0 位置/版本锚定所需的**可引用文本**。

| # | 标题（大纲原文） |
|---|---|
| 01 | 三层审查下的千禧年问题：判据操作化、辖区裁决与解除悬置的条件 |
| 02 | 语法保持与语义悬置：可验证性约束的辖区边界 |
| 03 | 计算与证明边界的联合悬置：证书类型、极性不对称与编码阻碍 |
| 04 | 非确定性的物理地位：量词语义、资源判据与复杂性类重建的模型依赖性 |
| 05 | 截断的汇率：极限可判定性的算术层级与收敛模数证书 |
| 06 | 黎曼假设的算术地位与形式化证明的可信分层：从谓词分离到阅读带宽刚性 |
| 07 | 可计算的 ζ 函数与零点枚举：认证计算、反驳通道的完备性与测度论刻画的平凡化 |
| 08 | 有限验证的极限：单边通道、尾部违背与误差闭合 |
| 09 | 悬置状态机：判定层、登记纪律与成本估计的可靠性判据 |
| 10 | 信任表面：可复现验证如何使信任规模与证明规模解耦 |
| 11 | 证明文本的结构函数：理解债务、覆盖证书与单边无界性 |
| 12 | 陈述对齐：跨语言对应的稠密失效定理与证据分层 |

## 出处声明 / Provenance

本仓 12 个附件由**本机** `F:\投稿\101\物理\555\000语义落地\语义落地大纲.docx`
拆出并重算 sha256（见 MANIFEST.txt）。交付方提供的 `MANIFEST.txt` 中 12 个哈希
（`a7393f46…` 起）属于其沙箱内的另一份文本，那 12 个文件的字节从未交付到本机，
故**不可复现，也不被本仓采用**。本仓只对自己的字节负责；ROW-0018 的完整性悬赏
以本仓 MANIFEST 为基准，而非对方沙箱的哈希。
