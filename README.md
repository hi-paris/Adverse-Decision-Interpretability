# Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Use

Albert Dorador, Christophe Pérignon, Flore Sentenac (Hi! PARIS and HEC Paris)

Current regulatory frameworks emphasize transparency in high-stakes decision-making. However, recent advances in frontier artificial intelligence have increased the performance cost of relying exclusively on inherently interpretable models. To address this, we introduce Adverse Decision Interpretability, the principle that decisions denying access to essential resources or opportunities must be inherently interpretable, whereas favorable decisions need not. This asymmetry reflects the direct threat adverse decisions pose to fundamental rights. We operationalize this principle through a sequential model-routing system in which a black-box model can overturn provisional adverse decisions made by an interpretable model but cannot reverse favorable ones. The system satisfies five core properties supporting regulatory compliance, preserving decision-making coherence, and limiting override risks. On average, it recovers 53.6\% of the predictive advantage of the black-box model.

Below we provide a visual summary of our proposed model-routing framework for adverse decision interpretability.

<div align="center">
<img src="https://github.com/hi-paris/Adverse-Decision-Interpretability/blob/main/figures/Figure1.png" alt="Model-routing framework for adverse decision interpretability" width="100%" style="display: block; margin: auto;" />
</div>

Panel A displays the sequential model-routing system. Panel B illustrates when black-box predictions overturn provisional adverse decisions (bottom-right quadrant) while preserving the inherent interpretability of all final adverse decisions. Panel C illustrates the models' compliance with the Adverse Decision Interpretability principle and the predictive performance gap between the white-box and black-box models, as well as the performance recovered by the hybrid approach (H).

Interestingly, we find that the loan applicants that benefitted from the second-chance mechanism that our framework provides are in general not riskier:

<div align="center">
<img src="https://github.com/hi-paris/Adverse-Decision-Interpretability/blob/main/figures/Figure2.png" alt="Default rates across decision regions" width="100%" style="display: block; margin: auto;" />
</div>

In the figure above, each quadrant defines a joint acceptance-rejection region for the white-box (W) and black-box (B) models, reporting empirical default rates across the six datasets.
