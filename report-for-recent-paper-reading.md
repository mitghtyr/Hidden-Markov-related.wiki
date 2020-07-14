# 1. Random Forest related

## (1) Understanding random forest, Phd. paper by Gilles Louppe
A detailed script for an introduction to RF and a review for recent researches.

From decision Tree to the ensemble of results from all decision trees, and finally leads to RF.

Some key points:

* the structure of interested tree-with parent and end[leaf nodes]

* the importance of variables[in space splitting]

* the split of space including the best binary split

* in each partition, calculate y_t, and ensemble these values[like voting] with some mapping and kernel 

* the property of RF algorithm[consistency and reduced MSE]

Code platform:

python sknit-learn:

`RandomForestClassifier` or `RandomForestRegressor`

* Questions:

Bagging, boosting, Multidimensional scaling

## (2) Random Forest, Leo Breiman

Famous paper in RF field, but what a pity that this article is written in a style far beyond my understanding......

# 2. SVM

## (1) A tutorial on support Vector Machine for Pattern Recognition, Christopher J.C. Burges

I jumped over all parts related to pattern recognition but only focus on the SVM part. Basically, this article has a clear introduction to SVM.

* separable linear case

* non-separable linear case

* nonlinear case

these all three cases are basically the same, while the first two are seeking to find a `w` which maximize the distance between two classes, maybe with some tolerance, and the last one aims to find a kernel function in place of `w`.

some key points:

* KKT condition: it is the marginal condition of the optimization problem, I remember I'd learned before, but I totally forgot this terminology.....

* the objection function for non-separable linear case can be reduced to Wolfe dual problem

Question:

KKT condition and Wolfe dual problem
