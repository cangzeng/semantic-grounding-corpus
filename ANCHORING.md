# ANCHORING — 引用格式 / citation format

登记行的 source_anchor 字段统一使用：

    semantic-grounding-corpus/attachments/ATT-NN.md@<full-commit-sha>:"<引用文本前 8-16 字前缀>"

- commit-sha 给出版本锚（L0 的位置与版本两项齐备）；
- 引用前缀给出段内定位，便于人工核读；
- 若引用跨段落，用 "|" 连接多个前缀；
- 本格式同时适用于中英双语登记行的 source_anchor_zh。

## 核读程序 / verification procedure

1. 按 commit-sha 取回附件文件（版本锁定，不受 main 后续改动影响）；
2. 在文件中定位引用前缀，逐字核对；
3. 用 MANIFEST.txt 对应行的 sha256 验证文件未被篡改。

三步分别锁定：版本（commit）、段落（前缀）、字节（sha256）。
三者齐全才算 L0 可验；缺任一项的锚点登记为 `filed` 但不可闭合。
