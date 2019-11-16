# article source
Firstly Sun's paper can be reached [here](https://www.researchgate.net/publication/228421713) and Dai's paper is [here](https://www.semanticscholar.org/paper/Functional-boxplots-for-multivariate-curves-Dai-Genton/2df1d9fd7b7c906547f2fcc49764697b05e7f042)

# main tips

For time concern, I only cover some main points for the article.

## definition for `functional data`.

Functional data consists of N functions f_i(t), 1<=i<=N, each follows a stochastic process, say, S(t). The obseved data can be discrete, like t1, t2, ... ,tk.

For instance, the sea level data in recent 10 years were detected monthly, so each year the true sea level follows a random process and is a function of time, however considering the time and budget cost, we only detected it monthly, and our data shoul also be recorded in a time order, in order not to break its time pattern and continuity properties.

* tips: functional data should be distinguished from multi-dimension data, since the data above could also be saved in a form of two-way table, `year` and `month`. but since we regard `month` as variables, then we loss the time order of data, which we don't anticipate to see.

## definition for `band depth`

Let `J` be the index from t=2,...N, the number of curves that sketch the boundary of all f_i(t), re-order the data by calculating:

for given f(t):
BDJ(y,p)=sum_{j=2}^{j=J}(P(G(y) in B(y1,...yj)));

where G(y) is {t,f(t),t in support}, and P(G(y) in B(y1,...yj)) is actually the probability of there are j G(yj) cover G(y), so the larger the BDJ, the closer f(t) is to the median.

* depth is actually a measure of how close a f(t) is to the median.

In sample case, BDJ can be calculated by :

BDJ(y,p)=sum_{j=2}^{j=J}(1(G(y) in B(y1,...yj)))/C_N^j;

that is to count how many B(y1,...yj) cover G(y); But for simplicity, we only need to take J=2.

## definition for functional boxplot

So just set BDJ as a statistics and order them and plot boxplot, we can ob tain 50% region for functional data, which looks like a band, and we can also set 1.5 times of the width of band to select out the outliers.

## aim for functional box plot

### data trend

To seek for robust estimate for median or variance and etc.

### detect outliers for magnitude outliers and shape outliers

Can also seek outliers that have extremely larger values or have different distribution from the most other data.

## Data and simulation

Some pictures and use for different kind of functional data, including spacio data of American weather data. The perform relatively satisfying.

# some tips for Dai's paper.

## main aim

Aim for multivariate data, and plot there functional box plot.

## tips and confusions

Actually I don't see any points in this article, that may due to lack of time and concentration, however, I can't make sense how to do it after reading it. Since given two variables, which have different functional pattern, then apart form plot them departurely, I can't find any difference from the result when consider them together, the pics are the same???

But I guess that's because this article use video or media to show the varying process which is not supported by google chrome...May be I should re-read is later.