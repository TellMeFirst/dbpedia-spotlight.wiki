This page describes the implementations of Explicit Semantic Analysis and Latent Semantic Analysis for DBpedia-Spotlight. Both of these techniques try to capture latent (non-explicit) associations between terms and documents in a corpus, albeit in quite different ways. Both techniques are also useful in eliminating noise from data and compressing large corpora.

##Latent Semantic Analysis(LSA)
LSA uses the Singular Value Decomposition (SVD) to greatly reduce the dimensions in a matrix by 'folding' similar dimensions together. One problem with using I used the Mahout SSVD  