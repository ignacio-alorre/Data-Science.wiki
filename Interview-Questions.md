### 1- What is Selection Bias?

Selection bias is a kind of **error** that **occurs when the researcher decides who is going to be studied**. It is usually associated with research where the **selection of participants isn’t random**. It is sometimes referred to as the selection effect. It is the **distortion of statistical analysis**, resulting from the method of collecting samples. If the selection bias is not taken into account, then some conclusions of the study may not be accurate.

The types of selection bias include:

* **Sampling bias**: It is a systematic error due to a non-random sample of a population causing some members of the population to be less likely to be included than others resulting in a biased sample.

* **Time interval**: A trial may be terminated early at an extreme value (often for ethical reasons), but the extreme value is likely to be reached by the variable with the largest variance, even if all variables have a similar mean.

* **Data**: When specific subsets of data are chosen to support a conclusion or rejection of bad data on arbitrary grounds, instead of according to previously stated or generally agreed criteria.

* **Attrition**: Attrition bias is a kind of selection bias caused by attrition (loss of participants) discounting trial subjects/tests that did not run to completion.

### 2- What is bias-variance trade-off?

* **Bias**: Bias is an error introduced in your model **due to oversimplification** of the machine learning algorithm. It can lead to **underfitting**. When you train your model at that time **model makes simplified assumptions** to make the target function easier to understand.

Low bias machine learning algorithms:
* Decision Trees
* k-NN
* SVM 

High bias machine learning algorithms:
* Linear Regression
* Logistic Regression

* **Variance**: Variance is error introduced in your model **due to complex machine learning algorithm**, your model learns noise also from the training data set and performs badly on test data set. It can lead to high sensitivity and overfitting.

Normally, as you increase the complexity of your model, you will see a reduction in error due to lower bias in the model. However, this only happens until a particular point. As you continue to make your model more complex, you end up over-fitting your model and hence your model will start suffering from high variance.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/tradeoff.png" alt="tradeoff" width="500"/>

**Bias-Variance trade-off**: The goal of any supervised machine learning algorithm is to have low bias and low variance to achieve good prediction performance. Lets see a few scenarios:

1. The k-nearest neighbour algorithm has low bias and high variance, but the trade-off can be changed by increasing the value of k which increases the number of neighbours that contribute to the prediction and in turn increases the bias of the model.

2. The support vector machine algorithm has low bias and high variance, but the trade-off can be changed by increasing the C parameter that influences the number of violations of the margin allowed in the training data which increases the bias but decreases the variance.

There is no escaping the relationship between bias and variance in machine learning. Increasing the bias will decrease the variance. Increasing the variance will decrease bias.

### 3- What is a confusion matrix?

The confusion matrix is a 2X2 table that contains 4 outputs provided by the binary classifier. Various measures, such as error-rate, accuracy, specificity, sensitivity, precision and recall are derived from it. ```Confusion Matrix```

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/confusionMatrix.png" alt="confusionMatrix" width="350"/>

A data set used for performance evaluation is called a **test data set**. It should contain the correct labels and predicted labels.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/cases.png" alt="cases" width="600"/>

A binary classifier predicts all data instances of a test data set as either positive or negative. This produces four outcomes:

1. **True-positive(TP)** — Correct positive prediction

2. **False-positive(FP)** — Incorrect positive prediction

3. **True-negative(TN)** — Correct negative prediction

4. **False-negative(FN)** — Incorrect negative prediction

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/outclass.png" alt="outclass" width="600"/>

**<u>Basic measures derived from the confusion matrix</u>**

1. **Error Rate** = (FP+FN)/(P+N)

2. **Accuracy** = (TP+TN)/(P+N)

3. **Sensitivity** (Recall or True positive rate) = TP/P

4. **Specificity** (True negative rate) = TN/N

5. **Precision** (Positive predicted value) = TP/(TP+FP)

6. **F-Score** (Harmonic mean of precision and recall) = (1+b)(PREC.REC)/(b²PREC+REC) where b is commonly 0.5, 1, 2.

**Confusion Matrix for Multiclass Classifiers**

Let's analyse an example with 9 possible classes. On the vertial axis we have the actual class. On the horizontal axis we have the predicted class. In the diagonal we have the true positives.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/mcConfMtrx.png" alt="outclass" width="500"/>

For the class 1 above we can now calculate the values for: 

* **tp** = ```137``` -> samples of class 1 and classified as class 1
* **fp** = ```6``` -> (1+2+4) samples of classes 2, 3 and 4, but classified as class 1
* **fn** = ```18``` -> (13+3+1+1) samples of class 1, but classified as classes 2,3,6 and 7
* **tn** = ```581```-> (55+1+6...+2+26) The sum of all the values in the matrix except those in column 1 and row 1

## STATISTICS INTERVIEW QUESTIONS

### 4- What is the difference between "long" and "wide" format data?

In the **wide-format**, a subject's repeated responses will be in a single row, and each response is in a separate column. In the **long-format** each row is a one-time point per subject. You can recognise data in wide format by the fact that columns generally represent groups.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/wlformat.png" alt="wlformat" width="500"/>

### 5- What do you understand by the Normal Distribution?

Data is usually distributed in different ways with a bias to the left or to the right or it can all be jumbled up.

However, there are chances that data is distributed around a central value without any bias to the left or right and reaches normal distribution in the form of a bell-shaped curve.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/norDist.png" alt="norDist" width="500"/>

The random variables are distributed in the form of a symmetrical, bell-shaped curve. Properties of Normal Distribution are as follows:

1. **Unimodal**: one mode

2. **Symmetrical**: left and right halves are mirror images

3. **Bell-shaped**: maximum height (mode) at the mean

4. **Mean, Mode, and Median** are all located in the **center**

5. **Asymptotic**

## 6- What is correlation and covariance in statistics?




=================================================================

=== Dont like much the explanation below===
**Correlation**: Correlation is considered or described as the best technique for measuring and also for estimating the quantitative relationship between two variables. Correlation measures how strongly two variables are related.

**Covariance**: In covariance two items vary together and it’s a measure that indicates the extent to which two random variables change in cycle. It is a statistical term; it explains the systematic relation between a pair of random variables, wherein changes in one variable reciprocal by a corresponding change in another variable.



**Sources**

* https://towardsdatascience.com/getting-the-basics-of-correlation-covariance-c8fc110b90b4
* https://www.edureka.co/blog/interview-questions/data-science-interview-questions/
* https://acadgild.com/blog/covariance-and-correlation