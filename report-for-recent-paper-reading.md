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


## Coding part:

Some notes for the source code of `RandomForestClassifier` or `RandomForestRegressor` :[soucecode](https://github.com/scikit-learn/scikit-learn/blob/fd237278e/sklearn/ensemble/_forest.py#L883)

```{python}
__all__ = ["RandomForestClassifier",
           "RandomForestRegressor",
           "ExtraTreesClassifier",
           "ExtraTreesRegressor",
           "RandomTreesEmbedding"]
def _parallel_build_trees(tree, forest, X, y, sample_weight, tree_idx, n_trees,
                          verbose=0, class_weight=None,
                          n_samples_bootstrap=None):
    return tree
class BaseForest(MultiOutputMixin, BaseEnsemble, metaclass=ABCMeta):
class ForestClassifier(ClassifierMixin, BaseForest, metaclass=ABCMeta):
class ForestRegressor(RegressorMixin, BaseForest, metaclass=ABCMeta):
class RandomForestClassifier(ForestClassifier):
    """
 Examples
    --------
    >>> from sklearn.ensemble import RandomForestClassifier
    >>> from sklearn.datasets import make_classification
    >>> X, y = make_classification(n_samples=1000, n_features=4,
    ...                            n_informative=2, n_redundant=0,
    ...                            random_state=0, shuffle=False)
    >>> clf = RandomForestClassifier(max_depth=2, random_state=0)
    >>> clf.fit(X, y)
    RandomForestClassifier(...)
    >>> print(clf.predict([[0, 0, 0, 0]]))
    [1]
    """
class RandomForestRegressor(ForestRegressor):
class ExtraTreesClassifier(ForestClassifier):
class ExtraTreesRegressor(ForestRegressor):
class RandomTreesEmbedding(BaseForest):
# fit to high dimensional space[embedding]


```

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
