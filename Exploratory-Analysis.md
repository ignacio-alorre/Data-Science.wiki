### Why explore your dataset upfront?

The purpose of exploratory analysis is to "get to know" the dataset. Doing so upfront will make the rest of the project much smoother, in 3 main ways:

  * You’ll gain valuable hints for Data Cleaning (which can make or break your models).
  * You’ll come up with ideas for Feature Engineering (which can take your models from good to great).
  * You’ll get a "feel" for the dataset, which will help you communicate results and deliver greater impact.


However, exploratory analysis for machine learning should be quick, efficient, and decisive... not long and drawn out!

You see, there are infinite possible plots, charts, and tables, but you only need a handful to "get to know" the data well enough to work with it.
These are some of the visualizations that provide the biggest bang for your buck.

### Basic questions which needs to be addressed:

* How many observations do you have?
* How many features do you have?
* What is the data type of the features?
* Which is the target variable?

Also good to extract some example values for each of the features. The purpose of displaying examples from the dataset is to get a qualitative feel for the dataset.

* Do the columns make sense?
* Do the values in those columns make sense?
* Are the values on the right scale?
* Is missing data going to be a big problem based on a quick eyeball test?

### Plot Numerical Distributions

Plot the distribution of your numeric features. A quick and dirty grid of histograms is enough to understand the distributions. For example:

* Distribution that are unexpected
* Potential outliers that don't make sense
* Features that should be binary
* Boundaries which don't make sense
* Potential measurement errors (duration features with negative values)

At this point, you should start making notes about potential fixes you could make later during ```Data Cleaning```. Besides, in case you see potential problems in the data, it is time to ask the client or stakeholder about the nature of that data.

<img src="/ignacio-alorre/DataScience/blob/master/_img/dataexplor/img1.png" alt="img1" width="600"/>

### Plot Categorical Distributions

Categorical features cannot be visualised through histograms. Instead you can use bar plots. In particular you want to look for sparse classes, which have a very small number of observations of a particular value.

<img src="/ignacio-alorre/DataScience/blob/master/_img/dataexplor/img2.png" alt="img2" width="600"/>

In the image above we can see some classes in the feature ```exterior_walls``` have not many values. This classes tend to be problematic when building models since:

* In the best case, they don't influence the model much
* In the worst case, they can cause the model to be overfit

### Plot segmentations

Useful to observe the relationship between categorical features and numeric features. Box plots allow you to do so

<img src="/ignacio-alorre/DataScience/blob/master/_img/dataexplor/img3.png" alt="img3" width="600"/>

Here are a few insights you could draw from the previous chart:

* The median transaction price (middle vertical bar in the box) for single-family homes was much higher than for Apartments/Condos/Townhomes
* The min and max transaction prices are comparable between the two classes
* In fact, the round-number min ($200k) and max ($800K) suggest possible data truncation, which is very important to remember when assessing how much you can generalize your models later.

### Study Correlation

Correlation allow you to look at the relationship between numeric features and other numeric features

Correlation is a value between -1 and 1 that represents how closely two features move in unison. You don't need to remember the math to calculate them. Just know the following intuition:

* Positive correlation means that as one feature increases, the other increases. E.g. a child's age and his height
* Negative correlation means that as one feature increases, the other decreases. E.g. hours spent sutdying and number of parties attended
* Correlations near -1 or 1 indicate a strong relationship
* Those closer to 0 indicate a weak relationship
* 0 indicates no relationship

Correlation heatmap help you visualize this information. Here's an example (All correlations were multiplied by 100)

<img src="/ignacio-alorre/DataScience/blob/master/_img/dataexplor/img4.png" alt="img4" width="600"/>

In general, you should look out for:

* Which features are strongly correlated with the target variable
* Are there interesting or unexpected strong correlations between other features?


### Five Number Summary

Five Number Summary Contains following information

* **Min** - Minimum value of the column
* **First Quantile** - The 25% th data
* **Median** - Middle Value
* **Third Quartile** - 75% of the value
* **Max** - maximum value


