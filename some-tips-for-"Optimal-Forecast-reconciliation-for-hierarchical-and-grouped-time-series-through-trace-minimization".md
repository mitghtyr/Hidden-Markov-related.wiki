# Paper source 
 Firstly the paper is available from the following url:

[Paper](https://robjhyndman.com/publications/mint/)

# Main ideas of the paper

This paper aims to deal with hierarchy and grouped time series data with reconciliation conditions. For example, the paper use the Australis travel data, and it has 7 states, 27 zones and 76 regions, so the travel data over different regions must equal that over zones, furtherly equal that over states, and over the whole country.

We can't merely sum over these forecast based on these regions, alternatively, the paper adopted a concept as `base forecast`, which is the forecast over all levels of hierarchy.

If yt is m-vector containing all observation at time t, bt is n- vector of the most disaggregated observations(lower hierarchy level), then yt=S*bt.

Let y^t(h) denotes the h-step base forecast, they should be unbiased, then the reconciliation forecast is 

y~t(h)=SPy^t(h), and it is required that SPS=S by the unbiased assumption.

so e^t(h)=y_{t+h}-y^t(h) is the error of base forecast .

And epsilon~t(h)=y^t(h)-y~t(h)is the coherency error.

And the paper based on the variance matrix of  e^t(h)=y_{t+h}-y~t(h) and decompose it to decrease the computation.

Sinse SPS=S, the Wh=var(e^t(h)) is sigular and have some difficulty to get is inv, and the paper gives ways to solve it.

The new forecast propsed in the paper is MinT, it will minimize (y^t(h)-y1)'Wh^{-1}(y^t(h)-y1)




The paper also prove that the forecast based on MinT is at least no worse than base forecast.

there are several vays to estimate `Wh`, and under different cases, the model will be OLS or WLS and so on. If Wh=KhW^1 then it is MinT in-sample modle,  and if Wh=KhW^1,D, it is MinT shrink model. 

# Simulation

The article gives some cases for simulation :

* correlation structrue between series;

* large hierarchy and grouped

* seasonal component

Under all simulation, the paper compare the RMSE of forecasts from all these methods: bottom-upper,OLS, WLS,MinT-insample,MinT-Shrink, and the base. Finally, it turns out that MinT performs satisfyingly well.
# Real data set 
And finally the real data set: Austrilia travel data with geograpy hierachy and travel reasons: holiday,visiting friends and family bussiness and other.

The data is both hierarchy and grouped, it also exhibits seasonal pattern, and have spacial correlation in geography series. However the sample  variance matrix is not positively definite due to the poor number in each time series, so it used the MinT-Shrink rather than Mint-insample here.

Finally it gives forecast for the future travel information for each series, including the upper series and the bottom series.

# Tools in R

mainly `forecast` and `hts`

# Further question

What is ARIMA base forecast and ETS forecast?

Maybe I should implement the code someday?[Oh poor me, when can I have free time to do it...]





