2019.10.05 

# basic outline

the article can be reached by the url:
 
![heshiyuan analysis of functional data](https://iopscience.iop.org/article/10.3847/1538-4357/aab0a8)

## Dataset
 This paper used a dataset names SNIa light curves, and it is from some database published before 2012, it may be about  astrophysics, and it's about light's property?

## methodology

This paper mainly used `functional principal component analysis`, 

which looks like follows:


and \phi_k are fixed principle component functions, \beta_k seem to be eigen composition values, and in this paper, by explained proportion, choose K=4 in the end. But actually, what are \phi_k?  They are orthonormal under integral. They are estimated by denoted as a matrix ,and estimate them, here I have a question:

so functions are still estimated in the form of matrix? but how? it seems it will use the information of \beta_k, or by iteration??? I 'm confused...

But head on, then the paper goes on to estimated \beta_k(still my confusion, and it doesn't update \phi_k later...), then decide the number of \phi_k, which is the number of principle components.

## result understanding

the article points out the \beta_k are relevant with the physical properties of light, so the these result s can be used to understand the data. 

Besides, the method can also be used to reduce the dimension of data, since \beta_k can be transformed to be uncorrelated, and the whole model can be decided by these \beta_k, so if we can find minimum of K, which explain much of the data, in this case K=4, then the data will be easy to deal with, similar to the aim of PCA. Besides, in the paper, \beta_B,\beta_V, \beta_R, \beta_I are correlated, which further reduce the dimension.

But compare to other methods, it seems that, the performance of new FPCA method doesn't help much? the outcome are near in prediction, by CV. the model proposed in the article gives smaller residual?

maybe it's enough to have such promotion?



# some methods to notice

Functional PCA? Maybe I should dive into it, what's the difference between PCA and FPCA??

Let's have a look at the wikipedia....

![FPCA](https://en.wikipedia.org/wiki/Functional_principal_component_analysis)


`eigenfunction` seems to be the extension of `eigenvetors`, they are the base of Hibert space, and any function in H can be linear composition of these eigenfunctions.

how to estimate \phi_k?

The eigenfunction estimates can then be obtained by interpolating the eigenvectors.


Then we compare the eigen composition of A and A(t), in the first case, we mainly deal with the cov matrix of two random variables, however, we deal with the cov of two random process in the latter case, and it has infinite dimension t, their prthornomal is defined by integral, and it's main usage is basically the same with the former case.

# some points learned  and some questions

I think my biggest gain from the paper is my FPCA?  But actually I don't understand the paper, since in my understanding, it seems to apply a known method to a classical dataset? Maybe there's some revision to the method, but the basic idea is the same?  Or I don't understand the difficulty in dealing with light data? or its use to explain the physical properties??

