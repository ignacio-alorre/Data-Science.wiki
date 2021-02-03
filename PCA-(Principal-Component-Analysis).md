## What is PCA?

Is an **unsupervised linear dimensionality reduction algorithm by feature extraction**. It is used to find a more meaningful coordinate system for our data and works based on covariance matrix to find the most relevant features in our feature space.

When you have so many variables in a dataset you are in danger of overfitting your model to your training data. It is better to focus only on a few of them which may be the most relevant. By reducing the dimension of your feature space, you have fewer relationships between variables to consider and you are less likely to overfit your model.

This process is called **dimensionality reduction**. There are many ways to achieve dimensionality reduction, but most of these techniques fall into one of the two classes:

* Feature Elimination
* Feature Extraction

### <u>Feature Elimination</u>
Consist on reducing the feature space by eliminating features. 

* **Advantages**: Simplicity and maintaining interpretability of your variables.
* **Disadvantages**: You will gain no information from those variables you've dropped.

### <u>Feature Extraction</u>
Say we have 10 independent variables. In feature extraction, we create 10 "new" independent variables, where each "new" independent variable is a combination of each of the 10 "old" independent variables. However we create these new independent variables in a specific way and order these new variables by how well they predict our dependent variables.

Next step would be to start reducing the dimension of the feature space. We will keep as many of the new independent variables as we want, but we drop the "least important ones". Since we ordered the new variables by how well they predict our dependent variable, we will know which variable is the most important and the least important. However, since these new independent variables are combinations of our old ones, we are still keeping the most valuable parts of our original 10 variables.

Principal component analysis is a technique for feature extraction — so it **combines** our **input variables** in a specific way, then we can **drop the “least important” variables** while still retaining the most valuable parts of all of the variables! As an added benefit, each of the **“new” variables** after PCA are all **independent of one another**

## When should I use PCA?

* You want to reduce the number of variables, but aren't able to identify variables to completely remove from consideration

* You want to ensure your variables are independent of each other

* It is not a problem for you to make the independent variables less interpretable

* If you want to have a better visualization. When we cannot get a good visualization due to high number of dimensions we use PCA to reduce it into a shadow of 2D or 3D features (or even more but convenient enough for better parallel coordinates or Andrew Curve, e.g. when you transfer 100 features into 10 features you cannot still depict it as 2D or 3D but you can get a much better Andrew Curve)

* To get a different perspective. Maybe you don’t have any of these motivations but you merely need to improve your knowledge on your data. CPA can give you the best linearly independent and different combinations of features so you can use to describe your data differently.

- Seems to be useful for Regression and Classification algorithms

## Implementation of PCA in Python

**<u>1- Imports and generating Test/Train datasets</u>**<br>

```python
# importing required libraries 
import numpy as np 
import matplotlib.pyplot as plt 
import pandas as pd 

from sklearn.model_selection import train_test_split 
from sklearn.preprocessing import StandardScaler 
from sklearn.decomposition import PCA 

# importing or loading the dataset 
dataset = pd.read_csv('wines.csv') 
  
# distributing the dataset into two components X and Y 
X = dataset.iloc[:, 0:13].values 
y = dataset.iloc[:, 13].values 

# Splitting the X and Y into the Training set and Testing set 
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size = 0.2, random_state = 0) 
```
Original values of ```X_train``` (11 features):

<img src="/ignacio-alorre/DataScience/blob/master/_img/pca/pca_outp1.png" alt="pca1" width="500"/><br>


**<u>2- Pre-processing features with [StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)<u>**<br>

This will standardize features by removing the mean and scaling to unit variance. The standard score of a sample x is calculated as:

```
z = (x - u) / s
```

Where ```u``` is the **mean** of the training samples or zero if ```with_mean=False```, and ```s``` is the **standard deviation** of the training samples or one if ```with_std=False```.

Centering and scaling happen independently on each feature by computing the relevant statistics on the samples in the training set. Standardization of a dataset is a common requirement for many machine learning estimators: they might behave badly if the individual features do not more or less look like standard normally distributed data.

```python
# Preprocessing part using StandarScaler 
sc = StandardScaler() 
  
X_train = sc.fit_transform(X_train) 
X_test = sc.transform(X_test)
```

Values of ```X_train``` after applying the ```StandarScaler``` (13 features standarized):

<img src="/ignacio-alorre/DataScience/blob/master/_img/pca/pca_outp2.png" alt="pca2" width="500"/><br>

**<u>3- Applying PCA algorithm</u>**<br>

Reducing the number of features of the Training and Testing dataset to 2 

```python
# Applying PCA function on training and testing set of X component 
pca = PCA(n_components = 2) 
  
X_train = pca.fit_transform(X_train) 
X_test = pca.transform(X_test) 
  
explained_variance = pca.explained_variance_ratio_
```

Values of ```X_train``` after reducing the original the ```StandarScaler``` (2 features):

<img src="/ignacio-alorre/DataScience/blob/master/_img/pca/pca_outp3.png" alt="pca3" width="200"/><br>


<details>
  <summary>Continuation with a Use Case</summary>

**<u>4- Fitting Logistic Regression To the training set</u>**<br>

```python
# Fitting Logistic Regression To the training set 
from sklearn.linear_model import LogisticRegression   
  
classifier = LogisticRegression(random_state = 0) 
classifier.fit(X_train, y_train)
```
  
**<u>5- Fitting Logistic Regression To the training set</u>**<br>

```python
# Predicting the test set result using predict function under LogisticRegression  
y_pred = classifier.predict(X_test) 

# making confusion matrix between test set of Y and predicted value. 
cm = confusion_matrix(y_test, y_pred)
pd.DataFrame(cm)
```

<img src="/ignacio-alorre/DataScience/blob/master/_img/pca/pca_outp6.png" alt="pca6" width="200"/><br>

**<u>6- Scatter Plot of the Classifier (Train and Test Datasets)</u>**<br>

```python
# Scatter plot with the observations classified
def scatter_plot_distribution(X_set, y_set, ptitle):
    
    X1, X2 = np.meshgrid(np.arange(start = X_set[:, 0].min() - 1, 
                         stop = X_set[:, 0].max() + 1, step = 0.01), 
                         np.arange(start = X_set[:, 1].min() - 1, 
                         stop = X_set[:, 1].max() + 1, step = 0.01)) 

    plt.contourf(X1, X2, classifier.predict(np.array([X1.ravel(), 
                 X2.ravel()]).T).reshape(X1.shape), alpha = 0.75, 
                 cmap = ListedColormap(('yellow', 'white', 'aquamarine'))) 

    plt.xlim(X1.min(), X1.max()) 
    plt.ylim(X2.min(), X2.max()) 

    for i, j in enumerate(np.unique(y_set)): 
        plt.scatter(X_set[y_set == j, 0], X_set[y_set == j, 1], 
                    c = ListedColormap(('red', 'green', 'blue'))(i), label = j) 
    
    plt.title(ptitle)
    plt.xlabel('PC1') # for Xlabel 
    plt.ylabel('PC2') # for Ylabel 
    plt.legend() # to show legend 

    # show scatter plot 
    plt.show() 
```

Output for the ```Training Dataset```

```python
scatter_plot_distribution(X_train, y_train, 'Logistic Regression (Training set)')
```

<img src="/ignacio-alorre/DataScience/blob/master/_img/pca/pca_outp4.png" alt="pca4" width="500"/><br>


Output for the ```Testing Dataset```

```python
scatter_plot_distribution(X_test, y_test, 'Logistic Regression (Test set)')
```

<img src="/ignacio-alorre/DataScience/blob/master/_img/pca/pca_outp5.png" alt="pca5" width="500"/><br>

</details>

[PCA Template](https://github.com/ignacio-alorre/Data-Science/blob/master/Templates/PCA.py)

## Why does PCA work?

A technical explanation of what happens in PCA internally

* 1- Calculating a covariance matrix that summarizes how our variables all relate to one another.

* 2- Breaking this matrix down into two separate components: **direction** and **magnitude**. We can then understand the “directions” of our data and its “magnitude” (or how “important” each direction is). In the image below we see two directions, the ```green``` and the ```red``` direction. Given how dots are arranged, it is easy to understand why the ```red direction``` looks more important than the ```green direction``` 

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/pca1.png" alt="pca1" width="300"/>

* 3- Transforming our original data to align with these most relevant directions (which are combinations of our original variables). In the image below we have the same exact data, but transformed so that the x-axis and y-axis are now the ```red direction``` and ```green direction```.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/pca2.png" alt="pca2" width="300"/>

* 4- By identifying which direction is more important we can compress or project our data into a smaller space by dropping the directions that are the "least important"

**To Summarize**: By projecting our data into a smaller space, we’re reducing the dimensionality of our feature space… but because we’ve transformed our data in these different “directions,” we’ve made sure to keep all original variables in our model!

[More detailed...](https://towardsdatascience.com/a-one-stop-shop-for-principal-component-analysis-5582fb7e0a9c)


## Alternatives to PCA - TODO

PCA is exactly the same as the SVD but is less efficient and thus nobody should ever use it

https://www.quora.com/How-is-PCA-using-EVD-different-from-PCA-using-SVD [incog]

backward elimination wrapping method

Heatmaps
t-SNE Plots
Multi-Dimensional Scaling (MDS)

**Sources**
* https://towardsdatascience.com/a-one-stop-shop-for-principal-component-analysis-5582fb7e0a9c
* https://www.quora.com/When-and-where-do-we-use-PCA
* https://www.geeksforgeeks.org/principal-component-analysis-with-python/
* https://www.youtube.com/watch?v=HMOI_lkzW08 (StatQuest)
* https://www.youtube.com/watch?v=FgakZw6K1QQ (StatQuest)