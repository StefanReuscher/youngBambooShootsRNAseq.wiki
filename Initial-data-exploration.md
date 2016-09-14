### PCA showed replicate effects.

Principal component analysis was used to get a first idea of the transcriptomes in the different tissues. The code to conduct the analyses is found in [PCA_scripts.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/PCA_scripts.R). This file has three sections producing the figures 4A (PCA with data averaged over replicates), figure S1A (PCA with unfitted data) and figure S1B (PCA with fitted data).

Since the position of single samples in a biplot hinted at a replicate effect we used a generalized linear model offered by edgeR when testing for significantly different genes.
The raw count data is read into R and edgeR is used to fit a GLM to the count data. Both, replicate and tissue are used as additive factors. The resulting R object y_glmFit is saved and used as the basis for some downstream analyses. See [DEG_withGLM_script.R](https://github.com/StefanReuscher/youngBambooShootsRNAseq/blob/master/R_scripts/DEG_withGLM_script.R) for how to create this object.

