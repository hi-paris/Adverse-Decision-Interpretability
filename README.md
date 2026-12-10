# Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Use

Albert Dorador, Christophe Pérignon, Flore Sentenac (Hi! PARIS and HEC Paris)

Current regulatory frameworks emphasize transparency in high-stakes decision-making. However, recent advances in frontier artificial intelligence have increased the performance cost of relying exclusively on inherently interpretable models. To address this, we introduce Adverse Decision Interpretability, the principle that decisions denying access to essential resources or opportunities must be inherently interpretable, whereas favorable decisions need not. This asymmetry reflects the direct threat adverse decisions pose to fundamental rights. We operationalize this principle through a sequential model-routing system in which a black-box model can overturn provisional adverse decisions made by an interpretable model but cannot reverse favorable ones. The system satisfies five core properties supporting regulatory compliance, preserving decision-making coherence, and limiting override risks. On average, it recovers 53.6\% of the predictive advantage of the black-box model.

## A Model-Routing Framework for Adverse Decision Interpretability

<div align="center">
<img src="https://github.com/hi-paris/Adverse-Decision-Interpretability/blob/main/figures/Figure1.png" alt="Model-routing framework for adverse decision interpretability" width="100%" style="display: block; margin: auto;" />
</div>

Panel A displays the sequential model-routing system. Panel B illustrates when black-box predictions overturn provisional adverse decisions (bottom-right quadrant) while preserving the inherent interpretability of all final adverse decisions. Panel C illustrates the models' compliance with the Adverse Decision Interpretability principle and the predictive performance gap between the white-box and black-box models, as well as the performance recovered by the hybrid approach (H).

Interestingly, we find that the loan applicants that benefitted from the second-chance mechanism that our framework provides are in general not riskier:

<div align="center">
<img src="https://github.com/hi-paris/Adverse-Decision-Interpretability/blob/main/figures/Figure2.png" alt="Default rates across decision regions" width="100%" style="display: block; margin: auto;" />
</div>

In the figure above, each quadrant defines a joint acceptance-rejection region for the white-box (W) and black-box (B) models, reporting empirical default rates across the six datasets.

## Main Results

Mean economic cost across six credit-scoring datasets (sample size $n$, $p$ features), evaluated via 10-times-repeated 5-fold cross-validation under a cost ratio of 10. Override counts are computed relative to the test-set population (20% of $n$), averaged over 50 folds and rounded to the nearest integer. **Bold** values denote a *non*-statistically significant difference from TabICL, while $\dagger$ indicates a statistically significant improvement over Logistic Regression. **Recovery** is the percentage of the expected-cost reduction from Logistic Regression to TabICL captured by the Hybrid rule, $100 \times (C_{\text{Logistic}} - C_{\text{Hybrid}}) / (C_{\text{Logistic}} - C_{\text{TabICL}})$.

| Dataset | $n$ | $p$ | Default | Logistic | TabICL | Hybrid | Recovery | Overrides |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Australian Credit](https://archive.ics.uci.edu/dataset/27/credit+approval) | 653 | 15 | 44.5% | 0.425 | 0.368 | **0.381**† | 77.0% | 9 (6.6%) |
| [Boston HMDA](https://cran.r-project.org/web/packages/Ecdat/index.html) | 2,380 | 10 | 12.0% | 0.536 | 0.515 | **0.525**† | 53.9% | 19 (3.9%) |
| [XPER Car Loan](https://github.com/hi-paris/XPER/tree/main/XPER/datasets/XPER_car_loan) | 7,440 | 8 | 20.0% | 0.685 | 0.672 | **0.681** | 28.7% | 44 (3.0%) |
| [Cobranded](https://www.kaggle.com/datasets/thedevastator/predicting-co-branded-credit-card-defaults-in-re) | 14,505 | 41 | 20.2% | 0.568 | 0.555 | **0.560**† | 63.2% | 87 (3.0%) |
| [Taiwan Credit](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) | 30,000 | 20 | 22.1% | 0.728 | 0.679 | 0.705† | 47.3% | 531 (8.9%) |
| [HackerEarth50](https://www.hackerearth.com/problem/machine-learning/bank-fears-loanliness/) | 50,000 | 31 | 19.5% | 0.631 | 0.355 | 0.489† | 51.6% | 2,480 (24.8%) |

## Citation

If you find this code or framework useful in your research, please cite our preprint:

```bibtex
@misc{DoradorPerignonSentenac2026,
  title         = {Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Use},
  author        = {Dorador, Albert and Pérignon, Christophe and Sentenac, Flore},
  year          = {2026},
  eprint        = {2612.07865},
  archivePrefix = {arXiv},
  primaryClass  = {cs.LG},
  url           = {[https://arxiv.org/abs/2612.07865](https://arxiv.org/abs/2612.07865)}
}
```

[Preprint](https://arxiv.org/abs/2612.07865)
