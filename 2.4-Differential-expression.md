#Differentially expressed genes

Pairwise comparisons were made between all possible, non-redundant combination of tissues. Significantly differences were calculated using edgeR'S glmLRT function and P-values were corrected using Bonferoni-Holm corrections. The model used can be described as ~replicates+tissues.

Actual code for this is found in [DEG_withGLM_script.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/DEG_withGLM_script.R).

At this point all relevant information has been generated and results are compiled as described in [compileResults_script.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/compileResults_script.R).