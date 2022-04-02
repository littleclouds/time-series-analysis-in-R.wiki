![image](https://user-images.githubusercontent.com/36187672/161397553-f453209d-8b92-46c4-863e-e52398de521f.png)

# Welcome to the time-series-analysis-in-R wiki!

Firstly we will install some packages which we will use to perform time series analysis.
`install.packages("tseries")`
`install.packages("forecast")`
`install.packages('readxl)`

Second step is to library all the pacakages. This is an important step. 
`library(tseries)`
`library(forecast)`
`library(readxl)`

Now we will import the excel sheet we have. This sheet is of GDP,PCI,PCE of a random country.
We can import it by using commands or directly using _import dataset_ option in the R studio.

[download file](https://docs.google.com/spreadsheets/d/1pRTTPypoT9JqRZMeYET7bDAXRQLSW9cz/edit?usp=sharing&ouid=104485448320612988511&rtpof=true&sd=true)

`attach(time_series_data)`

File is ready to use.

## Box Jinkension methodlogy- it is four step procedure.
#1. what is the identification
#2. estimation
#3. digaonstic checking
#4. forecasting

## identification
### Unit root Test- Dickey Fuller test
First step in time series analysis is checking if the said variable is affected with non- stationarity
unit root test is done via Augumented Dickey Fuller test using Tau statistics. 
Using tseries package, calculated using ADF test

#### step1. 
is to see whether variable is stationary or not stationary. 

`plot(time_series_data$GDP...2)`

`plot.ts(GDP...2)`

![Rplot09](https://user-images.githubusercontent.com/36187672/161396755-37be6553-8f51-4ad0-af25-e865681e4b6d.jpeg)


we find that mean and variance are shifting
now to do same thing we will undergo ADF test

`adf.test(GDP...2)`

**result:-**
> Augmented Dickey-Fuller Test

> data:  GDP...2

> Dickey-Fuller = -2.7352, Lag order = 4, p-value = 0.2738

> alternative hypothesis: stationary

at 5% we are geting p= 0.2738 which is greater han 0.05. So, we will accept null hypotheseis i.e. there is a presence of unit root data is non stationary.

#### step 3.
in order to remove the non stationarity from the data, we will take lagged difference. in lagged difference we simply subtract the current data with its previous value. in such a way we may be are able to create a stationary. but we need to understand that it is not always that we get a stationary data after one time lagged difference.
When data  series is non priced data we will take simple difference data. otherwise, log difference of data. In this we are using GDP data which is priced data so we will take log difference.

`RGDP= diff(log(GDP...2))`

Thus we create a new variable to stores lagged values of GDP. After creating we will again test for stationarity to confirm.

`adf.test(RGDP)`

**result**
> Augmented Dickey-Fuller Test

> data:  RGDP

> Dickey-Fuller = -3.5716, Lag order = 4, p-value = 0.04058

> alternative hypothesis: stationary

At 5% we get p value less tha 0.05 so we have stationary data.

graphically we can plot and see

`plot.ts(RGDP)`

![Rplot](https://user-images.githubusercontent.com/36187672/161396780-60df5fcd-81ed-45dd-a340-30d5ea30f7e3.jpeg)

we find mean is common across the plot. This means we have converted non stationary data into stationary data.


## Estimation
this is about estimating the values using different models. 

Auto Regression model-when the lag value decide the futurestic value
AR1(one time lag),AR2(two time lag)
current situation also needs to be acknowledge.

Moving Average- when we forecast using error term and its lagged values.
MA(lagged of Ui)
current development will be considered in error term Ui

For correct analysis both AR-MA will be used. we use past values and future values.

ARIMA i stands for integeated, integrated at what level.
1. if original i=0 if level stationary
2. if i = 1 then stationary at level 1
3. if i = 2 then staionary  at level 2

ARIMA(1(laged values considered), 1(level of intergation at what level), 1(error term ka one time lag))
IT INCLUDESS
* AR model auto regresssion. this includes lagged values.
* MA model moving avg. it uses error term lagged values.
* ARIMA includes both lagged and error terms. this includes stationary condition.(must)

### step 1
How to decide which lagged values to be considered. i.e first lagged or second lagged?? it will AR1,2,3.
similary for MA1,2,3 which error term will you use. i.e MA1,2,3 where MA3 is thrid time lagged.
If u r considering both AR&MA which AR or MA are being considered then we will se lagged value affecting significantly.
how to decide which variable?
We will ACF and partial CF. If we consider all the variable are impacting than we will use auto correlation. But if we want to which one in particular is impact then we will use partial correlation. Normally for AR, we use PACF, i.e partial correlation function. for MA we use acf

corlogram plots lagged variable and autocorrelation. we plot corologram distribution to find which model to be used.

`acf(time_series_data$GDP...2, plot= T)`

![acf gdp](https://user-images.githubusercontent.com/36187672/161397030-bdd2be11-52e0-4a8c-9344-4cf59189681d.jpeg)



`pacf(time_series_data$GDP...2, plot = T)`

![pacf gdp](https://user-images.githubusercontent.com/36187672/161397038-b56855f1-5d88-477f-a271-50b0aef47bd5.jpeg)


(type of model) - (pattern of acf) - (pattern of pacf)
* AR(p) - there should be expotential decay. That is decline as values goes on. - there should be significant spike lag p.
* MA(q) - there should be significant spike lag q. - there should be expotential decay or with damp.
* ARMA(p,q)- when there in expotential decay.- expotential decay in both cases.

In realtity, we may not get fully exopotential and spikes. So, we will use Ui(error term). 

in the GDPseries we find acg is damping and pacf is spike. Hence appropriate model is AR(p) i.e Auto regression
but we will perform ACF on lagged difference RGDP

`acf(RGDP)`

![pacf rgdp](https://user-images.githubusercontent.com/36187672/161397041-ab5bdf57-da0a-4a28-8469-8d203f09fd53.jpeg)


`pacf(RGDP)`

![rgdp acf](https://user-images.githubusercontent.com/36187672/161397049-3429db5b-bccc-44d2-98ba-3fb4c921ba7a.jpeg)


We find spikes in both. this doesnt matches our points. so we will use ARIMA 
if all the lagged values are affecting than its non staionary. 
we will take all the lagged value which are over or touchig the blue line in the ACF.

### step 2.
now after doing ACF and getting which model to use, we will perform estimation with RGDP, which is our lagged variable.
`auto.arima(RGDP)`

**result**
> Series: RGDP 
> ARIMA(1,0,0) with non-zero mean 

> Coefficients:
>          ar1    mean
>       0.2783  0.0060
> s.e.  0.1031  0.0014

> sigma^2 estimated as 9.136e-05:  log likelihood=282.1
> AIC=-558.21   AICc=-557.92   BIC=-550.81

we have found ARIMA( 1,0,0) to be used for model. and estimates are 0.273 and 0.060.

## Diganostic
conditions for diganostic checking. To perform diganostic checking we will measure error term relationship with lagged variable. 
if they are connected there is error in model. 

1.residual should be independent/ not be correlated
2.residuals should have zero mean
3.residual are normlly distributed.

### step 1.
`modelDGDP = arima(RGDP, order = c(1,0,0))`
`residual = residuals(modelDGDP)`
by this we are trying to find if iany

`acf(residual)`
no immedieate correlation was found with residual and lagged variable. 7th line in the corlogram touches the blue line. we can see its not an immediate line. hence our data is free of any residuals.

![recidual acf](https://user-images.githubusercontent.com/36187672/161397080-7674b7bc-203d-42cc-b25e-603ad84f11fd.jpeg)


`plot(residual)`
we find mean is zero

![residual](https://user-images.githubusercontent.com/36187672/161397085-c7faf5e2-de68-4f65-8268-9fa664242a7f.jpeg)


`gghistogram(residual)`
we find that it has normal bell shape curve

![residual histogram](https://user-images.githubusercontent.com/36187672/161397090-08dfafb4-3908-4582-aced-3dcd29ab4df0.jpeg)


hence model is fit for forecasting purpose.

## Forecasting
final and import part is to forecast. To do so we will perform forecasting pon the dGDP which is our model we created using lagged variables.

`forecaste dGDP`
`fDGDP = forecast(modelDGDP, h = 10)`
`fDGDP`

in this is we get future values at point, and at confidence intervals. These values are in log. we need to take  antilog of fDGDP to reach GDP and forecaste it.

in other way we can also do this to forecast- 
`futureV <- forecast(GDP, h= 10, level=c(99.5))`
`plot(futureV)`

![forecaste gdp](https://user-images.githubusercontent.com/36187672/161397235-1801fa5f-8443-403d-9afa-f9f9494eaecb.jpeg)


`futureV <- forecast(modelDGDP, h= 10, level=c(99.5))`
`plot(futureV)`

![model dgdp forecaste](https://user-images.githubusercontent.com/36187672/161397244-8f5dab95-f276-4462-a85d-090af749cd2b.jpeg)


ARIMA is mean concerned. VAR is variance concerned  model. so if data series has constant mean we can use Arima



