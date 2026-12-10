# Transparent Where It Matters Most: Combining Interpretable and Black-Box AI for High-Stakes Use

Albert Dorador, Christophe Pérignon, Flore Sentenac (Hi! PARIS and HEC Paris)

Current regulatory frameworks emphasize transparency in high-stakes decision-making. However, recent advances in frontier artificial intelligence have increased the performance cost of relying exclusively on inherently interpretable models. To address this, we introduce Adverse Decision Interpretability, the principle that decisions denying access to essential resources or opportunities must be inherently interpretable, whereas favorable decisions need not. This asymmetry reflects the direct threat adverse decisions pose to fundamental rights. We operationalize this principle through a sequential model-routing system in which a black-box model can overturn provisional adverse decisions made by an interpretable model but cannot reverse favorable ones. The system satisfies five core properties supporting regulatory compliance, preserving decision-making coherence, and limiting override risks. On average, it recovers 53.6\% of the predictive advantage of the black-box model.

<div align="center">
<img src="https://github.com/hi-paris/Adverse-Decision-Interpretability/blob/main/figures/Figure1.png" alt="Model-routing framework for adverse decision interpretability" width="100%" style="display: block; margin: auto;" />
</div>
