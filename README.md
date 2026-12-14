# P04 · Initial heights, repeated factors and switch positions on two Collatz blocks

**两种 Collatz 块的初值高度、重复片段与切换位置**

Consolidated draft · 合并草稿

[PDF](P04.pdf)　[TeX](main.tex)　[Code · 复算程序](checks/)　[Collection · 九篇合稿](https://github.com/zhouzhenxie/collatz-ab/blob/main/PAPERS.md)

The shortcut Collatz map records O for an odd input and E for an even input. Here A = OOOOEE and B = OOOOOEE. 以 O、E 标记简化 Collatz 映射每步输入的奇偶性。

Choose two nonempty A/B words, the longer of length $D\ge24$. Any legal concatenation of them of total length at least $10D$ blocks requires $x_0>2^{5.4D}$. This bound does not cover switching between the single letters A and B.

固定两个非空 A/B 词，较长词的长度为 $D\ge24$。若把它们合法拼接成总长至少 $10D$ 块的路径，则初值满足 $x_0>2^{5.4D}$。该界不适用于单个字母 A 与 B 之间的切换。

## Reproduction · 复算

The reference in [copycost.tex](copycost.tex) to Lemma 5.1 points to the earlier P08. The copy case is now part of [P08, Lemma 6.1](https://github.com/zhouzhenxie/collatz-ab/blob/main/papers/P08/copycost.tex). The revised proof also treats rational endpoint data.

文中引用的旧 P08 引理 5.1 现对应修订稿引理 6.1 中的重复片段情形。11 个脚本包括[行列式检验](checks/check_gap.py)和[切换位置的投影估计](checks/check_projection.py)。

Run from the repository root with Python 3.12 and assertions enabled. 在仓库根目录执行以下命令，保留 Python 断言。

```sh
sha256sum -c SHA256SUMS --quiet
python3 -B verify_paper.py
```

Use `python3 -B verify_paper.py --build` to check the PDF against the TeX sources with Tectonic and Poppler. 已缓存 TeX 依赖时可加 `--offline` 离线重编。

## Research status · 研究状态

The manuscript discloses generative AI assistance and awaits independent human peer review. Whether one positive integer can generate infinitely many consecutive A/B blocks remains open.

文稿已披露生成式 AI 的使用，尚未经独立人工同行评议。单个正整数能否连续走完无穷多个 A/B 块仍未解决。

[Project · 总仓库](https://github.com/zhouzhenxie/collatz-ab)　[Combined PDF · 合订本](https://github.com/zhouzhenxie/collatz-ab/blob/main/Collatz-AB-nine-papers.pdf)　[Versions · 版本与勘误](https://github.com/zhouzhenxie/collatz-ab/blob/main/docs/VERSIONS.md)
