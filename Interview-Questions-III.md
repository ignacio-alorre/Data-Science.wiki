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

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/histBox.png" alt="histBox" width="800"/>

While boxplots and histograms are visualizations used to show the distribution of the data, they communicate information differently.

* **Histograms** are bar charts that show the frequency of a numerical variable’s values and are used to approximate the probability distribution of the given variable. It allows you to quickly understand the shape of the distribution, the variation, and potential outliers.

* **Boxplots** communicate different aspects of the distribution of data. While you can’t see the shape of the distribution through a box plot, you can gather other information like the quartiles, the range, and outliers. Boxplots are especially useful when you want to compare multiple charts at the same time because they take up less space than histograms.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/boxplot.png" alt="boxplot" width="800"/>

### Describe different regularization methods, such as L1 and L2 regularization?

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/L1L2.png" alt="L1L2" width="800"/>

Both L1 and L2 regularization are methods used to reduce the overfitting of training data. Least Squares minimizes the sum of the squared residuals, which can result in low bias but high variance.

L2 Regularization, also called ridge regression, minimizes the sum of the squared residuals plus lambda times the slope squared. This additional term is called the Ridge Regression Penalty. This increases the bias of the model, making the fit worse on the training data, but also decreases the variance.

If you take the ridge regression penalty and replace it with the absolute value of the slope, then you get Lasso regression or L1 regularization.

L2 is less robust but has a stable solution and always one solution. L1 is more robust but has an unstable solution and can possibly have multiple solutions.

StatQuest has an amazing video on Lasso and Ridge regression [here](https://www.youtube.com/watch?v=NGf0voTMlcs)

### Neural Network Fundamentals

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/nn.png" alt="nn" width="800"/>

A neural network is a multi-layered model inspired by the human brain. Like the neurons in our brain, the circles above represent a node. The blue circles represent the input layer, the black circles represent the hidden layers, and the green circles represent the output layer. Each node in the hidden layers represents a function that the inputs go through, ultimately leading to an output in the green circles. The formal term for these functions is called the sigmoid activation function.

If you want a step by step example of creating a neural network, check out Victor Zhou’s article [here](https://towardsdatascience.com/machine-learning-for-beginners-an-introduction-to-neural-networks-d49f22d238f9)

If you’re a visual/audio learner, 3Blue1Brown has an amazing series on neural networks and deep learning on YouTube [here](https://www.youtube.com/watch?v=aircAruvnKk)

### What is cross-validation?

Cross-validation is essentially a technique used to assess how well a model performs on a new independent dataset. The simplest example of cross-validation is when you split your data into two groups: training data and testing data, where you use the training data to build the model and the testing data to test the model.

### How to define/select metrics?

There isn’t a one-size-fits-all metric. The metric(s) chosen to evaluate a machine learning model depends on various factors:

* Is it a regression or classification task?
* What is the business objective? Eg. precision vs recall
* What is the distribution of the target variable?

There are a number of metrics that can be used, including adjusted r-squared, MAE, MSE, accuracy, recall, precision, f1 score, and the list goes on.

More about this in (‘How to Evaluate Your Machine Learning Model with Python Code’)[https://towardsdatascience.com/how-to-evaluate-your-machine-learning-models-with-python-code-5f8d2d8d945b]

### Explain what precision and recall are

* **Recall** attempts to answer “What proportion of actual positives was identified correctly?”

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/recall.png" alt="recall" width="800"/>


* **Precision** attempts to answer “What proportion of positive identifications was actually correct?”

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/precission.png" alt="precission" width="800"/><br>

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter3/recallprecs.png" alt="recallprecs" width="800"/>
**Sources**

* https://towardsdatascience.com/over-100-data-scientist-interview-questions-and-answers-c5a66186769a