## Model Simplification

The principle of parsimony (Occam's razor) requires that the model should be as simple as possible. This means that the model should not contain any redundant parameters or factor levels. We achieve this by fitting a maximal model then simplifying it by following one or more of these steps:

* Remove non-significant interaction terms
* Remove non-significant quadratic or other non-linear terms
* Remove non-significant explanatory variables
* Group together factor levels that do not differ from one another
* Amalgamate explanatory variables that have similar parameter values
* Set non-signigicant slopes to zero within ANCOVA

The simplification needs to make good scientific sense and do not lead to significant reductions in explanatory power.

**<u>Saturated Model</u>**

* One parameter for every data point
* *Fit*: Perfect
* *Degrees of freedom*: None
* *Explanatory power of the model*: None

**<u>Maximal Model</u>**

* Contains all (p) factors, interactions and covariates that might be of any interest. Many of the model's term are likely to be insignificant
* *Degrees of freedom*: ```n-p-1```
* *Explanatory power of the model*: It depends

**<u>Minimal Adequate Model</u>**

* A simplified model with ```0 ≤ p' ≤ p``` parameters
* *Fit*: less than the maximal model, but not significantly so
* *Degrees of freedom*: ```n - p' -1```
* *Explanatory power of the model*: ```r^2 = SSR/SST```

**<u>Null Model</u>**

* Just 1 parameter, the overall mean y
* *Fit*: none; SEE=SST
* Degrees of freedom: ```n-1```
* Explanatory power of the model: none

### The steps involved in model simplification

With large numbers of explanatory variables, and many interactions and non-linear terms, the process of model simplification can take a very long time. But this is time well spent because it reduces the risk of overlooking an important aspect of the data. It is important to realise that there is no guaranteed way of finding all the important structures in a complex data frame.

**<u>1- Fit the maximal model</u>**

Fit all the factors, interactions and covariates of interest. Note the residual deviance. If you are using Poisson or binomial errors, check for overdispersion and rescale if necessary

**<u>2- Begin model simplification</u>**

Inspect the parameter estimates using *summary*. Remove the least significant terms first, using *update-*, starting with the highest order interactions

**<u>3- If the deletion causes an insignificant increase in deviance</u>**

Leave that term out of the model<br>
Inspect the parameter values again<br>
Remove the least significant term remaining<br>

**<u>4- If the deletion causes a significant increase in deviance</u>**

Put the term back in the model using update + . These are the statistically significant terms as assessed by deletion from the maximal model

**<u>5- Keep removing terms from the model</u>**

Repeat steps 3 or 4 until the model contains nothing but significant terms<br> 
This is the minimal adequate model<br>
If none of the parameters is significant, then the minimal adequate model is the null model




**Sources**

* http://www3.imperial.ac.uk/pls/portallive/docs/1/1171924.PDF
