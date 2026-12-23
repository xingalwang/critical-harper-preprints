# 临界 Harper 算子的六篇研究稿

**王赟康（Yunkang Wang）**　长安大学地质工程与测绘学院

[English](README.md) · [分篇引用](papers.bib) · [PDF 校验值](SHA256SUMS.txt)

这六篇稿件研究临界几乎 Mathieu 算子的谱几何、态密度和量子输运。想了解典型谱维数的取值，可先读 [06 压力公式](papers/Wang-06-Pressure.pdf)。想了解谱集和谱测度的区别，可先读 [03 态密度](papers/Wang-03-Density.pdf)。

## 作者声明

**这六篇文稿是我（王赟康）在生成式 AI 辅助下独立开展的研究成果。** 我负责总体研究方向和关键思路的取舍。生成式 AI 在我的指导下推导候选论证并起草稿件，OpenAI Codex 整理了本次修订。各篇主要证明仍待独立核验。

北京时间 2026 年 12 月 20 日清晨，第 01 篇已有完整的私人工作稿，其中包括同尾不变性的候选证明。提出压力公式的第 06 篇初稿也在当天上午完成。两份初稿完成时，我尚未获悉 X. Zhan 和 W. Y. Liu 等人的相关预印本。

我原本打算先逐一理解并仔细核查各篇论证，再向同行公开。得知这些相关工作后，我调整了计划，于 12 月 23 日提前将[六篇工作稿一并公开](https://github.com/xingalwang/critical-harper-preprints/releases/tag/v1.0.0)。我会继续复核论证，完善表述。

## 六篇稿件

### 01　[连分数同尾与谱维数](papers/Wang-01-Tails.pdf)

以正交多项式、双正弦恒等式和允许多重匹配的能量对应，尝试给出同尾不变性的另一条证明。 [英文全文 · 28 页](papers/Wang-01-Tails.pdf)

### 02　[旋转因子中的 Harper 算子](papers/Wang-02-Cartan.pdf)

极大交换性命题覆盖任意无理频率。Cartan 性还要求相邻收敛分母的对数之比趋于一。 [英文全文 · 21 页](papers/Wang-02-Cartan.pdf)

### 03　[态密度测度的零维载集](papers/Wang-03-Density.pdf)

对几乎处处的频率，尝试构造装填维数为零的态密度满测集。整个谱集仍可有正的 Hausdorff 维数。 [英文全文 · 9 页](papers/Wang-03-Density.pdf)

### 04　[谱具有正维数的算术判据](papers/Wang-04-Arithmetic.pdf)

提出正 Hausdorff 维数与连分数收敛分母的上指数增长率有限等价，另研究部分商恒为大整数的情形。 [英文全文 · 18 页](papers/Wang-04-Arithmetic.pdf)

### 05　[相位平均输运与广义维数](papers/Wang-05-Transport.pdf)

拟对 Roth 型频率处理所有正阶矩，对一般无理频率处理至二阶，并考察高阶推广失效的情形。 [英文全文 · 24 页](papers/Wang-05-Transport.pdf)

### 06　[典型谱维数的压力公式](papers/Wang-06-Pressure.pdf)

从有限开链的端点权重构造压力，将典型维数表示为压力的零点。候选证明在勒贝格情形给出严格小于 1/2 的上界，尚无认证小数或与 4/9 的严格比较。 [英文全文 · 33 页](papers/Wang-06-Pressure.pdf)

## 与近期工作的关系

- [X. Zhan](https://hexagonmath.org/2612.05867v1) 已给出谱的 Hausdorff 维数几乎处处为常数的论证。[W. Y. Liu、Y. Lv、Y. Qu 和 P. Wang](https://hexagonmath.org/2612.06447v1) 的定理 1.1 和 1.2 涉及同尾不变性和局部谱维数。第 01 篇不主张同尾结论及其几乎处处推论的首证权。
- [Liu 等第 1.5 节](https://hexagonmath.org/pdf/2612.06447v1#page=6) 提出了如何表示该常数的问题。第 06 篇在有限链中保留原无理频率，提出压力公式和严格上界，两项均待核验。
- [J. Li 和 J. You](https://arxiv.org/abs/2612.27780v1) 已在一个明确的满测集上得到瞬时二阶输运指数。第 05 篇尝试推广到全部 Roth 型频率。

## 版本和引用

各篇首页所列的 12 月 20 日为私人工作稿日期，12 月 23 日为修订及首次公开日期。部分稿件共用方法，彼此吻合不能视为独立验证。引用具体论证时，请使用 [分篇 BibTeX](papers.bib) 中对应的题名和版本号。
