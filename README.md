# How Many Symbols Does Private Best-Arm Identification Need?

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/private-best-arm-report-size.html) | [DOI](https://doi.org/10.5281/zenodo.25708495)

How many symbols must a locally private reward report contain to identify the best arm at nearly optimal sample cost?

When each report uses at most s symbols and the privacy budget is ε, the worst sample cost relative to unrestricted private reporting grows as 1 + ε/s. Two arms suffice to witness this loss even when the learner designs a new private channel after every observation. A separate result treats a single compression scheme required to preserve the Kullback–Leibler divergence of every pair of input laws. For exp(ε) ≥ 3 the optimal worst fractional loss is of order min{1, √(exp(ε)/s)}. Matching bounds also quantify how accurately a short public-randomness protocol can simulate the original channel.

Keywords: local differential privacy, best-arm identification, channel compression, KL divergence, communication constraints

[Supplementary material](supplement.zip)
