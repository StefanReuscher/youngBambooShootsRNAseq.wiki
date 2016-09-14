# Using a GLM to take into account replicate effects.

The complete workflow can be found in this repo under XXX

First, the raw count data is read into R and edgeR is used to fit a GLM to the count data. Both, replicate and tissue are used as additive factors. The resulting R object y_glmFit is saved and used as the basis for most downstream analysis.