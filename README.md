# How Many Symbols Does Private Best-Arm Identification Need?

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/private-best-arm-report-size.html) | [DOI](https://doi.org/10.5281/zenodo.25682741)

When each reward must be reported privately, how many symbols does a learner need to identify the best arm efficiently?

For bounded rewards, the learner can choose both the arm and the reporting channel before each new observation. In the fixed-confidence limit, restricting reports to s symbols instead of allowing arbitrary locally private messages increases the worst instance-wise sample complexity ratio by a factor of order 1 + ε/s, where ε is the privacy budget and s is at least two. Two arms already exhibit this penalty. On finite reward grids, randomized response on ordered intervals with a revealed choice of partition attains the two-arm optimum and comes within a factor of two for more arms.

Keywords: best-arm identification, local differential privacy, fixed confidence, private bandits, one-bit feedback, sequential experimental design

[Supplementary material](supplement.zip)
