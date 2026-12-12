# CORPUS INTAKE — 2026-12-12

本文件记录 2026-12-12 这一批语料的收录与改造，以及每一条候选问题停在哪一档。
它不主张任何命题；命题状态在登记册。

## 1. 本批收录（semantic-grounding-corpus）

新增三篇，编号 0A / 0B / 13，来源 `F:\投稿\101\物理\555\1110语义落地GRO-F- git` 下的同名 PDF。

| 附件 | 页数 | PDF 字节 | 文本轨字符 | 论文自报行数 |
|---|---|---|---|---|
| ATT-0A | 38 | 829,619 | 86,745 | 22 行，proved 22 / measured 0 / programmatic 0 |
| ATT-0B | 51 | 776,468 | 103,733 | 23 行，proved 23 / measured 0 / programmatic 0 |
| ATT-13 | 43 | 778,656 | 86,270 | 18 行，proved 18 / measured 0 / programmatic 0 |

三篇的 PDF 逐字节复制自源文件；文本轨由 PyMuPDF 抽取，仅作定位。MANIFEST.txt 由 24 行扩到 30 行，
四个仓合计 98 行全部重算通过（0 失配）。

编号说明：0A/0B 是在 1 之前成文的支线，故取 0A/0B 而不占用 1–13；13 是 10 的续篇。

## 2. 三仓改造

三个论文仓此前只有 README 导航框，缺 corpus 四件。本批补齐为同一结构（README 双轨段 +
AGENT-FACING + ANCHORING + MANIFEST + attachments/pdf 与 attachments/text 双轨）。

| 仓 | 语料类型 | 篇数 | attachments/PDF | 文本轨 | MANIFEST 行 |
|---|---|---|---|---|---|
| Gravity-is-Not-a-Fundamental-Force | semantic-grounding | 14（A–N） | 14 | 14 | 28 |
| NP-Complexity-Reduction | negative-information | 10（A–J） | 10 | 10 | 20 |
| Quantum-Dimension-Field | constraint-failure | 10（A–J） | 10 | 10 | 20 |

三仓的 PDF 均由根目录移入 `attachments/ATT-<L>.pdf`（Gravity 用 `git mv` 保留历史；NP/QDF 无本地
git 史，直接移动）。文件名解析统一按字母 A–N，不依赖中文标题。

类型差异只写在定位句上（README 双轨段第一行 + AGENT-FACING 第一段），结构完全同构；这是有意的——
三类语料的差别在"读它来干什么"，不在文件形状。

## 3. 候选问题与成熟度（附件 §2 四档）

没有一条到达成品（ADMISSIBLE）。原因是同一条：**没有任何一条的引文在文本轨与 PDF 轨双边定位过**，
因此全部停在 `filed`。逐条：

| 编号 | 仓/册 | 命题 | 档位 | 缺什么 |
|---|---|---|---|---|
| SG-03 | 13 / math | 信任面五元极小性的有限枚举复算 | **半成品上限**（最接近成品） | 需把五种失效模式写成可枚举对象 + 预注册 witness；论文只在本模型下证明 |
| SG-05 | 0A / 非卡 | 证书来源 / 深等价登记 / 误差 sharpness | 协议债 | 三者都不是有限枚举问题，不能进行 |
| SG-04 | 0B / 字段 | mass gap 的 m 分量未定义 | 字段合法性注记 | 不是问题，是"未定义合法"的证据 |
| NQ-03 | NP / math | J 的精确边界作标定点 | 半成品上限 | 需 J 的有限对象族与枚举顺序 |
| NQ-01/02/04 | NP | 容量边界/阻碍定理/共享桥接假设 | 前置登记 | 引文未定位；NQ-04 属编辑归档任务 |
| GQ-01…05 | Gravity / physics | Djoint、B1+M-gw、S1+N8/N9、24 项、d_N=4 桥接 | 前置登记（物理册需四件套） | 缺 frozen_window / tolerance_band / direction / cut |
| QQ-01…05 | QDF / physics | 守恒边界、噪声带、插值刚性、可判定账本、跨尺度窗口 | 前置登记 | 同上；QQ-04 可能是 harness 而非问题 |

**没有任何一条被记成"可跑"**。这是有意为之：附件 §2.4 明确"凡 2.3 前提不满足却写成可跑，按假闸处理"。

## 4. 本批没做到的事（逐条点名）

1. **全文未读**。本轮只读了 README 表与三篇新论文的少数段落（0A §10.2、0B §10.2/§9.5、13 §8.3/§9.2）。
   所有 `[TBD]` 引文前缀都是由此而来。
2. **三册未落行**。`agent-math-ledger` / `agent-physics-ledger` / `falsification-ledger` 三册都没有新增
   行。理由：落行需要引文双轨定位 + 行内六字段，两者都缺。
3. **推送未完成**。见 §5。

## 5. 推送状态（重要，别当成已完成）

本地四仓内容齐备并已逐行自校验，但**远端未更新**。两个独立原因：

- `GH_TOKEN` 有效（`GET /user` 返回 `cangzeng` / 66991650），但**全局只读**：对 `semantic-grounding-corpus`、
  `agent-math-ledger`、`judgment-factory` 三个仓做 contents 写探针，全部 403
  `Resource not accessible by personal access token`；git push 同样 `Permission denied`。
- `github.com` 主站当前被重置（`ConnectionResetError WinError 10054`，连续 6 次、每次约 15–20 秒超时），
  网页上传路径也走不通；`api.github.com` 仍可达（0.6 秒）。

因此：内容用 git-data API 拉取与本地构建完成，推送等下列任一条件先满足——

- 一个对目标仓有 `contents: write` 的 token，或
- `github.com` 可达且浏览器已登录 GitHub（网页上传）。

两条件任一成立，`D:\Doubao工作区\2026-12-12\corpus\` 下四个目录即可原样推送，无需重建。

## 6. 复现

    D:\Doubao工作区\2026-12-12\
      corpus_add.py        # 0A/0B/13 → ATT-0A/0B/13（复制 + 文本抽取）
      corpus_manifest.py   # semantic-grounding MANIFEST 重生成
      corpusify.py         # 三个论文仓的 corpus 化（参数：目录/类型/仓名）
      corpus_verify.py     # 四仓 MANIFEST 全量重算
      api_fetch_repo.py    # github.com 不可达时用 git-data API 取整仓
