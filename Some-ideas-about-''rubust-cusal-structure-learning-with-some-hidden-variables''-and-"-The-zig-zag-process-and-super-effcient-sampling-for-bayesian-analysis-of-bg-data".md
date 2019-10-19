# Article source 

Firstly, the whole article is available from the url:
[Article](https://rss.onlinelibrary.wiley.com/doi/full/10.1111/rssb.12315)

# Main ideas sorting

## Aim

Firstly, the authors want to explore the causal effects between some nodes in a directed acyclic(can't form a circle) graph(DAG), however, there are some hidden nodes(hidden variables) that influence the relationship, so to analyze the corelation  between does not mean simply only considering these observed variables.

For instance, the expression of genes will influence the expression of protains in a cell, we may know from some research that these protains are influenced by some genes, however, we can't claim that other genes have no effect on these protains, so these unknown genes are hidden variables in this example.

To estimate the causal effects between observed variables, we should first give a joint distribution of observed variates and hidden variates, and in this article, it considers two settings. The first is under sub-guassian distirbution and the other is under transelliptical distribution.

Sub-guassian distribution is a distribution with parameter sigma^2 and EX=0, satisfying E{exp(tX)}<=exp(t^2*sigma^2/2), which means its tail decays as fast as the tails of a guassian distribution.

 And the transelliptical distibution comes from an elliptical distribution proposed by (Hau and lIU 2017), X~mu+xiAU,U is uniformly distributed, and Sigma=AA^T,xi is a random variable independent with U, we write X~epsilon(mu,Sigma,xi), and we have the conclusion that the linear tranform of an elliptical distribution is still an elliptical distibuton.

If there exsits a series of strictly increasing function f1,f2,...,fp, such that (f1(X1),...,fp(Xp))~epsilon(0,Sigma,xi), diag(Sigma)=Ip,P(xi=0)=0, then X~Tepsilon(Sigma,f1,..,fp), which is a transellptical distribution.



## Methods and algotithm

Under these two settings, the paper proposed two corresponding algorithm to estimate C0, and compare the precision of recovery of skeleton and presicion of estimating total causal effects.

* use LRpS+GES for first setting ,and use IAD to explore causal effects.

In which, the LRpS is the low rank plus sparse method to estimate Sigma and L, Sigma^(-1)=K0-L. And GES is the greedy equivalence search algorithm to output C0.

And use BIC or cross validaion for choosing tuning parameters.

* use Kendall-LRpS+GES for second setting.

This is confusin, since I don't understand how to deal with the estimate of f in this algotithm...





## comparison

This paper conpares its two-staged method with other algorithms, like simply GES and PCA+GES,NSDIST(the neiborhood selection-discrete improing search with tabu approach by Han 2016),PEER(probability estimated expression residuals)+GES.

For setting 2, it also compares with RFCI+LV, random and empty, which means generte graphs from RFCI(really fast causal inference algorithm by Colombo 2012) algorithm or randomly or not at all.

And by comparing under different n ,h(number of hidden variates) and inc(L)(the incoherence of L which may be related with sparcity of the data), the paper concludes that their mathod outperforms other methods in most cases, especially under bigger h. However, the LRpS+GES method does not show preference to RFCI+LV under sparse data, but compared to other models it's ralatively good. The analysis about RFCI and LV is illustrated in Malinsky and Spirtes 2017.

Under gene data, a regulatory net work in ovarian cancer, since the number of genes is 501 andumber of cells is 247, so use BIC rather than CV[why]?
 
It verifies that under causal directed edge between transcript factor and targets, the method proposed has superior performance. 
## softeware tools

R package `pcalg` for GES, `ida` fucntion.

## conclusion

# Questions

* so use BIC rather than CV[why]?

* In the case of gene data, how to compare? ROC? So it will estimate the C0 from data, then  judge whether a certain protain is predicted to be expressed or not under an estimated graph?

* the article analyze the computation complexity, and I think particularly for setting 2, the algorithm will take large compution cost.

# The "zig-zag process and super-efficent sampling for big data"

## the article source

The article is availble from 

[zig-zag](https://projecteuclid.org/euclid.aos/1550026838)

## new concpts

This article is full of new concepts alien to me, so I just sketch some ideas interesting and understandable to me.

* It proposed a zig-zag method for MCMC sampling, since MCMC will evaluted all its samples in each iteration, so it will take large computaion ocst under big data case, so sub-sampling is adopted. Together with zig-zag process, it will bring error-free sampling results and furtherly with controling variates to reduce the computational bound, the algorithm can be both error-free and computaional fast. comparing with other algorithm, like Consensus and SGLD, it outperforms to sample from nonidentifiable logistic regreesion example.

## Problems to read this article

Since I know little about sampling and related terminology, it's extremely hard for me to read this article, and to be honest, I still have no idea about what is zig-zag process, and not to mention how it is used to sample from a given distribution.....

However, fortunately, I at least learned what the core idea of subsampling is and understand the shotrback of conventional MCMC, and its potential to substitute the reverisible markov chain with irreversible markov chain, which will bring improvment in large data case. But it may be hard to step forward, maybe I should left this paper for later, and I hope next year I'm able to struggle through this article.....


