# What is and why you need to know what is step size tunning <br />
It is good practice to run MCMC diagnostic before looking at posterior distributions, although in most cases you will stumble on need to diagnose after checking posteriors. If your posterior looks like this you eithe have not enough step or wrnolgy tune chain.
![image](https://user-images.githubusercontent.com/45295406/213859228-8dbf752d-8c3c-432a-a3d4-2fd33d0f1863.png)
Before discusing step size tunning firts we need to understand how step is proposed.
* Gaussian throw - random number drawn from Gauss dsitirubtion starting at previouis step muliplied with spread equal to parmaeter error
* Correlated throw - the proposed step for two correlated parameters should be more likely to change direction in the same way, hence we inlcude correaltion using Cholesky matrix
* Individual step scale - user selected value for each parameter by a default =1
* Global step scale - user selected value same cor all parmaeters in a given covariance class. For example value is the same for all xsec based parmeaters.

## MCMC diagnostic <br />


## Global Step Scale <br />

According to **[3]** (Section 3.2.1), global step size should be equal to 2.38^2/N_params. Keep in mind this refers to global step scale for a given covariance object like xsec covariance or detector covariance.

## Adaptive MCMC <br />

## References <br />
[1] <br />
[2] <br />
[3] https://asp-eurasipjournals.springeropen.com/track/pdf/10.1186/s13634-020-00675-6.pdf  <br />

If you have complaints blame: Kamil Skwarczynski