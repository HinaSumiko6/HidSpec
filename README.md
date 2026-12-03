# HidSpec — verified public research artifact

<!-- HIDSPEC_PUBLISHED_PDFS_START -->
## Paper / 论文稿

**HidSpec: Evaluating Large Language Models on Constraint-Program Repair under Hidden Environment Contracts**

中文题目：**HidSpec：隐藏环境契约下的大语言模型约束程序修复评测**

**Author / 作者：Su Bohejun (HITSZ)** · 2026-12-03

**DOI:** [10.5281/zenodo.24768439](https://doi.org/10.5281/zenodo.24768439) · [Zenodo record / 发布页面](https://zenodo.org/records/24768439) · [GitHub PDF downloads](https://github.com/HinaSumiko6/HidSpec/releases/tag/preprint-zenodo-24768439)

| 中文原稿 · Chinese original | English translation · 英文译稿 |
| :---: | :---: |
| <a href="https://github.com/HinaSumiko6/HidSpec/releases/download/preprint-zenodo-24768439/HidSpec_Chinese_v15_20261203.pdf"><img src="docs/papers/zenodo-24768439/HidSpec_Chinese_v15_preview.png" alt="Chinese v15 PDF - first page" width="320"></a> | <a href="https://github.com/HinaSumiko6/HidSpec/releases/download/preprint-zenodo-24768439/HidSpec_English_v7_20261203.pdf"><img src="docs/papers/zenodo-24768439/HidSpec_English_v7_preview.png" alt="English v7 PDF - first page" width="320"></a> |
| **v15 · 47 页** · [下载 PDF](https://github.com/HinaSumiko6/HidSpec/releases/download/preprint-zenodo-24768439/HidSpec_Chinese_v15_20261203.pdf) | **v7 · 65 pages** · [Download PDF](https://github.com/HinaSumiko6/HidSpec/releases/download/preprint-zenodo-24768439/HidSpec_English_v7_20261203.pdf) |

以上为 Zenodo 已发布的两份原 PDF；点击首页预览图或下载链接即可获取。英文稿由中文稿翻译而来，表述不明确时可对照中文原稿。

**Preprint / 预印本：**阶段性研究稿，尚未经同行评审或期刊、会议正式录用。两份 PDF 采用 **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**，与 Zenodo 记录一致；代码与数据的适用许可证见研究材料说明。

<!-- HIDSPEC_PUBLISHED_PDFS_END -->

## Research summary / 研究摘要

HidSpec evaluates how large language models repair constraint programs when the problem statement omits rules enforced by the environment. Models query the feasibility of candidate solutions and revise their programs using the feedback. The benchmark adapts 48 combinatorial problems from DCP-Bench-Open. For each fixed task input, it checks complete feasible-set equivalence over a finite output domain, detecting both invalid solutions accepted and valid solutions rejected; optimization tasks also require matching objective directions and optimal solution sets. Analysis of query and revision traces identifies uninformative repeated queries, conflicts with known feedback, and revision regressions—behaviors termed Enigmatic Black-Box Disarray (EBBD). The accompanying preprint reports experiments with five language models.

HidSpec 评测大语言模型在题面遗漏环境约束时的程序修复能力。模型自行选择候选方案、查询其可行性，并根据反馈修订程序。基准改编自 DCP-Bench-Open 的 48 道组合问题：对每道题的固定输入，在有限输出域内双向核对完整可行解集，识别被误放的违规方案和被误拒的合法方案；优化题还核对优化方向与最优解集。同时，HidSpec 分析查询与修订轨迹，定位无增量重复查询、已知反馈冲突和修订回退等“迷箱失序”（Enigmatic Black-Box Disarray，EBBD）行为。配套预印本报告了五个语言模型的实验。

## Code and experimental data / 代码与实验数据

Download the complete code and experimental data from [Release v2-20261203](https://github.com/HinaSumiko6/HidSpec/releases/tag/v2-20261203).

This repository distributes the reviewed artifact as a ZIP release attachment. The archive contains all **22,084 files** from the verified v2 release. This code/data archive excludes manuscript files and private audit records; the submitted manuscript PDFs are available above.

Archive: `HidSpec_public_20261203_v2.zip`  
SHA-256: `5bdd8ffacedffe111768c03a535860685784601c5382b904a664560864baf91e`

After extraction, read the archive's README and `KNOWN_ISSUES.md` (or `KNOWN_ISSUES.zh-CN.md`). The artifact preserves the historical implementation and documents five known issues.

From the extracted artifact directory, run:

```text
python -B public_verify.py .
```

All 78 offline consistency and integrity checks passed before upload. These checks make no model requests and are not a complete functional re-audit.
