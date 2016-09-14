# Using a GLM to take into account replicate effects.

First, the raw count data is read into R and edgeR is used to fit a GLM to the count data. Both, replicate and tissue are used as additive factors. The resulting R object y_glmFit is saved and used as the basis for most downstream analysis. See [DEG_withGLM_script.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/DEG_withGLM_script.R) for how to create this object.

In the next step PCA is used to get a first idea of the transcriptomes in the different tissues. The code to conduct the analyses is found in [PCA_scripts.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/PCA_scripts.R). This file has three sections producing the figures 4A (PCA with data averaged over replicates), figure S1A (PCA with unfitted data) and figure S1B (PCA with fitted data).
