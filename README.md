# Six research drafts on the critical Harper operator

**Yunkang Wang (王赟康)**<br>
School of Geological Engineering and Geomatics, Chang'an University, Xi'an, China

[中文导读](README.zh-CN.md) · [BibTeX for each paper](papers.bib) · [PDF checksums](SHA256SUMS.txt)

The critical almost Mathieu operator has a spectrum whose geometry depends on the arithmetic of the frequency. These six manuscripts explore that geometry, the distribution of spectral mass and the evolution of wave packets.

## Author's statement

**These six manuscripts report my independent research on the critical Harper operator, conducted with the assistance of generative AI.** I set the research direction and chose among approaches at key stages. Under my direction, generative AI developed the proposed mathematical arguments and drafted the manuscripts. OpenAI Codex prepared this revision. The main proofs await independent verification.

By early morning on 20 December 2026 (Beijing time), I had a complete private draft of Paper 01, including a proposed proof of tail invariance. A first draft of Paper 06, presenting the pressure formula, followed later that morning. I had both drafts in hand before I learned of the related preprints by X. Zhan and by W. Y. Liu and coauthors.

I initially planned to work through each argument and check it carefully before circulating the manuscripts. After learning of those preprints, I [released all six drafts together](https://github.com/xingalwang/critical-harper-preprints/releases/tag/v1.0.0) on 23 December, earlier than planned. I will continue to check the arguments and refine the exposition.

## Where to start

[Paper 06](papers/Wang-06-Pressure.pdf) asks how to characterize the typical dimension. [Paper 03](papers/Wang-03-Density.pdf) concerns the dimension of a set carrying the density of states. The difference matters because a measure can concentrate on a small part of its support.

## Manuscripts

### 01 · [Continued-fraction tails and the Hausdorff dimension of the critical Harper spectrum](papers/Wang-01-Tails.pdf)

Can a finite change to a continued fraction change the Hausdorff dimension of the spectrum? This draft gives an alternative argument for tail invariance using orthogonal polynomials and a correspondence that allows more than one matching energy. [PDF · 28 pages](papers/Wang-01-Tails.pdf)

### 02 · [The Harper operator in the finite rotation factor](papers/Wang-02-Cartan.pdf)

The proposed proof of maximal abelianness applies to every irrational frequency. The stronger Cartan conclusion requires the ratio of the logarithms of consecutive convergent denominators to tend to one. [PDF · 21 pages](papers/Wang-02-Cartan.pdf)

### 03 · [The density of states of the critical almost Mathieu operator](papers/Wang-03-Density.pdf)

For almost every frequency, the draft proposes a set of full density-of-states measure with packing dimension zero. The spectrum can still have positive Hausdorff dimension. [PDF · 9 pages](papers/Wang-03-Density.pdf)

### 04 · [When does the critical almost Mathieu spectrum have positive dimension?](papers/Wang-04-Arithmetic.pdf)

The proposed criterion for positive Hausdorff dimension is a finite upper exponential growth rate of the continued-fraction denominators. The paper also studies frequencies with a large constant partial quotient. [PDF · 18 pages](papers/Wang-04-Arithmetic.pdf)

### 05 · [Transport and generalized dimensions for the critical Harper operator](papers/Wang-05-Transport.pdf)

The proposed relation between transport and generalized dimensions covers all positive moment orders for Roth-type frequencies and orders up to two for arbitrary irrational frequencies. A separate example tests the limit of this extension. [PDF · 24 pages](papers/Wang-05-Transport.pdf)

### 06 · [A pressure formula for the critical almost Mathieu spectrum](papers/Wang-06-Pressure.pdf)

The candidate formula identifies typical spectral dimensions with the zero of a pressure built from endpoint weights of finite chains. In the Lebesgue class the proposed bound is strictly below one half. The argument gives no certified decimal value or comparison with 4/9. [PDF · 33 pages](papers/Wang-06-Pressure.pdf)

## Relation to other work

- [X. Zhan](https://hexagonmath.org/2612.05867v1) gives an argument for almost sure constancy of the spectral Hausdorff dimension. [W. Y. Liu, Y. Lv, Y. Qu and P. Wang](https://hexagonmath.org/2612.06447v1) state tail invariance and local equality of Hausdorff dimensions in Theorems 1.1 and 1.2. Paper 01 makes no priority claim for tail invariance or its almost sure consequence.
- [Section 1.5 of Liu et al.](https://hexagonmath.org/pdf/2612.06447v1#page=6) asks for a formula for the common value. Paper 06 uses the actual irrational frequency in the finite chain. Its pressure formula and strict inequality are proposed results.
- [J. Li and J. You](https://arxiv.org/abs/2612.27780v1) obtained the instantaneous second-moment exponent on an explicit set of full measure. Paper 05 discusses an extension to all Roth-type frequencies.

## Version and citation

The title pages give 20 December 2026 as the date of the private drafts. The manuscripts were revised and first made public on 23 December 2026. Some papers share methods, so agreement between them cannot establish correctness. For a specific result, cite the individual manuscript and version using [papers.bib](papers.bib). The [collection record](CITATION.cff) covers all six drafts.
