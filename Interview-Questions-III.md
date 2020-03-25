### What are some of the steps for data wrangling and data cleaning before applying machine learning algorithms?
There are many steps that can be taken when data wrangling and data cleaning. Some of the most common steps are listed below:

* **Data profiling**: Almost everyone starts off by getting an understanding of their dataset. More specifically, you can look at the shape of the dataset with .shape and a description of your numerical variables with .describe().

* **Data visualizations**: Sometimes, it’s useful to visualize your data with histograms, boxplots, and scatterplots to better understand the relationships between variables and also to identify potential outliers.

* **Syntax error**: This includes making sure there’s no white space, making sure letter casing is consistent, and checking for typos. You can check for typos by using .unique() or by using bar graphs.

* **Standardization or normalization**: Depending on the dataset your working with and the machine learning method you decide to use, it may be useful to standardize or normalize your data so that different scales of different variables don’t negatively impact the performance of your model.

* **Handling null values**: There are a number of ways to handle null values including deleting rows with null values altogether, replacing null values with the mean/median/mode, replacing null values with a new category (eg. unknown), predicting the values, or using machine learning models that can deal with null values. Read more here.

* **Other things include**: removing irrelevant data, removing duplicates, and type conversion.

### How to deal with unbalanced binary classification?

There are a number of ways to handle unbalanced binary classification (assuming that you want to identify the minority class):

* Reconsider the metrics that you’d use to evaluate your model, for example accuracy of your model might not be the best metric to look at. The reason is: let’s say 99 bank withdrawals were not fraudulent and 1 withdrawal was. If your model simply classified every instance as “not fraudulent”, it would have an accuracy of 99%! Therefore, you may want to consider using metrics like **precision** and **recall**.

* Another method to improve unbalanced binary classification is by increasing the cost of misclassifying the minority class. By increasing the penalty of such, the model should classify the minority class more accurately.

* Lastly, you can improve the balance of classes by oversampling the minority class or by undersampling the majority class. You can read more about it here.


### What is the difference between a box plot and a histogram?

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/histBox.png" alt="histBox" width="500"/>

While boxplots and histograms are visualizations used to show the distribution of the data, they communicate information differently.

* **Histograms** are bar charts that show the frequency of a numerical variable’s values and are used to approximate the probability distribution of the given variable. It allows you to quickly understand the shape of the distribution, the variation, and potential outliers.

* **Boxplots** communicate different aspects of the distribution of data. While you can’t see the shape of the distribution through a box plot, you can gather other information like the quartiles, the range, and outliers. Boxplots are especially useful when you want to compare multiple charts at the same time because they take up less space than histograms.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/boxplot.png" alt="boxplot" width="800"/>



**Sources**

* https://towardsdatascience.com/over-100-data-scientist-interview-questions-and-answers-c5a66186769a