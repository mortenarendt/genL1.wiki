Let X (n,p) be a multivariate set of response variables, and let D (n,m) be an associated design matrix. 
Then the parameter of interest is a set of regression coefficients B which in a least squares sense explain X from D: namely: X = DB + E. Where E is variation not related to the design. 

This formulation can be vectorized on either side, forming a regression problem with a univariate response with a large predictor matrix and a vectorized version of the regression coefficients.

This formulation can be L1 norm penalized in several ways, to achieve parameter sparsity for variable selection, smoothness in the case of variable-wise relatedness (e.g. spectra) and factor contrasts related to levels within design factors. 

In this example, a ONEway anova setup is used based on Raman spectra measured for meat cooked for two hours at four different temperatures. 

 