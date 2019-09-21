2019.09.21 Saturday

***I fail to show these Latex equations, maybe I will tried next time.***

The article is "The importance of Being Clustered: Uncluttering the Trends of Statistics from 1970 to 2015." And the authors are Anderlucci, Montanari and Viroli.

The official url for the article is [article](https://projecteuclid.org/euclid.ss/1563501642)

Generally speaking, it's an interesting article since it gives a special perspective to the development of the statistics subject. They use clustering to analyze the articles on the five prestigous statistical journals and draw some conclusions about the main topics of  statistcial research and its revolution.

And there main steps towards their aims can be summaried as follows:

#step 1:

Choose these five journals:` The Annals of Statistics`, `Biometrika`, `Journal of the American Statistical Association`, 
`Journal of the Royal Statistical Society, Series B` and `Statistical Science`.

Data declaration: the information in *titles* and *abstracts*, use the original form of words, remove numbers and adverbs.

##some technical methods and their aim :

### Inverse document frequency:

![](http://latex.codecogs.com/gif.latex?\IDF(term)=log(\\frac{n_{total}}{n_{term_included}})


In order to add more importance to those words appear in the article but are rare.


###Cosine similarity as distance


Transform from density based estimation to distance-based clustering models, and helps to cope with the situation with large numbers of variables and extreme spasity.

It is defined as follows:

![](http://latex.codecogs.com/gif.latex?\d(x,y)=1-\\frac{\\sum_{h=1}^{p}x_hy_h}{\\sqrt{\\sum_{h=1}^{p}x_h^2}\\sqrt{\sum_{h=1}^{p}y_h^2}}


where $x_h,y_h$ denotes the frequency of word h in article x and y.

***thoughts: in the paper it says that the definition of cosine distance won't be influenced by sparcity, however I remember the resaerch I did in college tells that it will be largely influenced and a better solution is the boost similarity? ***

###Shannon's entropy

![](http://latex.codecogs.com/gif.latex?\H_{h}=-\\sum_{j=1}^{n} \\frac{f_{j h} log f_{j h}}{log n}, \\quad 0 \\leq H_{h} \\leq 1, \\quad h=1, \\ldots, p


it is used to illustrate rareness of word in all articles and if it is close to zero then it is very rare(the cutoff line in the article is 0.4).

***the cutoff line is decided bu the median of max and min $H_h$, does it matters? besides, after the cutoff, the number of words declined largely, is it ok?***
 
###cohesion index

![](http://latex.codecogs.com/gif.latex?\C_i=\\sqrt{1-(\\overline{d_i})^2}



which is used to illustrate the homogeneity of a certain group.

###semi-supervised  mixtures 

It is introduced here:[semi-supervised mixture guassian model](https://arxiv.org/abs/1906.09333)

in  order to solve problems in a forward evolution perspective.

##some packages uesd :

R: RefManageR;textmatrix in library lsa; 


#Step 2:

define the probability density function for the ducument y:

![](http://latex.codecogs.com/gif.latex?\f(y;\\xi,\\lamda)=\\phi(\\lamda)e^{-\\lamdad(y,\\xi)}

where the  ![](http://latex.codecogs.com/gif.latex?\\lamda \\geq 0

is the precision parameter, and ![](http://latex.codecogs.com/gif.latex?\\phi(\\lamda)

makes the f functon is a proper density function;

it follows the modified Bessel function of the first kind and order p/2-1. And thus the density follows von Mises-Fisher distribution, which is largely used in information retribal commuity.
 
#Step 3:

define the inconsistant rate as 

![](http://latex.codecogs.com/gif.latex?\\alpha=Pr(z_i \\neq 1|y,d_i)

which means the probability of not allocating the component to which it has minimum distance.

Then the relation between $\lamda and \alpha$ can be expressed as 

![](http://latex.codecogs.com/gif.latex?\\alpha=\\frac{\\sum_{i=1}^{k}\\pi_ie^{-\\lamda(d_i-dj)}-\\pi_j}{\\sum_{i=1}^{k}\\pi_ie^{-\\lamda(d_i-dj)}}


where j is the nearest class for document y, then they set the K=25 and allocate these K classes with initiate probabilities $\pi_i$.


Therefore, we can calculate $\lamda$ given $alpha$ in the EM step.


#K-cluter 

Calculate the log likelihood function :

![](http://latex.codecogs.com/gif.latex?\l_c(\\xi,\\pi;y,z)=\\sum_{j=1}^{n}\\sum_{i=1}^{K}z_{ij}(log(\\pi_i+log\\phi(\\lamda)-\\lamda d(y_j,\\xi_i)))


where 

![](http://latex.codecogs.com/gif.latex?\z_{ij}=\\frac{\\pi_ie^{-\\lamda d(y_j,\\xi_i)}}{\\sum_{i=1}^{K}\\pi_ie^{-\\lamda d(y_j,\\xi_i)}}

then begin the EM algorithm and renew 

![](http://latex.codecogs.com/gif.latex?\z_{ji},\\lamda,\\xi_i,\\pi_i.

#results

By clustering, the article sorts the top 25 groups for each journal, and listed those hot words for each group in order to focus on its themes. Then they find the nearest article for each group.

***the cardinal sample selection can also be changed? does the nearest means best? I remember it's a revised way to de-compose the similarity matrix and then choose the ... choose what ? I forgot.***

#dynamic clustering

Then the authors march into the research of the revolution of these classes.

Set at time t, the classification result is $c_t$, and all these n articles are sorted into $k_t$ groups, and at the next time t+1, calculate the number of all the article which are classified from class $u$ to $v$, then we can have a table with dimension($k_t,k_{t+1}$)
.

Furtherly, set 

![](http://latex.codecogs.com/gif.latex?\f_{uv}=\\frac{n_{uv}}{\\sum_{v=1}^{k_{t+1}}}

 to be the migaration from u to v. 

##the revolution

if the articles in a group transforms to a single group with more than 0.4, we consider is as survived.

##choose the number of groups at each time

calculate the $\lamda$ at all $k=2,...,20$ at $\alpha=0.05$, then average these $\lamda s$ and calculate AIC/BIC for each k, then obtain the optimal K at each time step.
 
 ***the log likelihood function is too complicated, but the main idea should be : at each time t, not just use the articles published up to t, we will project these old articles to new time cases. since at each time t, we use different numbers of variables(words), so we need to drop old variables and add new variables at each time step.***
 
 ##results
 
Finally, it concludes that some groups pertains and some merges, some are included by large groups which are hot topics nowadays.
 
 ***I just wonder is it possible to predict the future revolution? however it use the semi-supervised method and all the data are revised  at next time step, is is possible to do the prediction? Maybe it's restricted to analyze the historical data, since it doesn't provide a way to predict new words, not to mention the new class. But overall, I appreciate this research, since it provides some new insights into the development of statistical topics, and the method in the article are helpful to my learning, thanks for your efforts, dear authors.***

