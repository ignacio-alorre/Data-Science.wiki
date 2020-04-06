## What is SVM?

Support Vector Machines are a type of supervised machine learning algorithm that provides analysis of data for classification and regression analysis, however it is mostly used for classification. We carry out plotting in the n-dimensional space. Value of each feature is also the value of a specific coordinate. Then, we find the ideal hyperplane that differentiates between the two classes.

The support vectors are the coordinate representations of individual observation. It is a frontier method for segregating the two classes.

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm1.png" alt="svm1" width="800"/>

## How does SVM work?

The basic principle behind the working of Support vector machines is simple – Create a hyperplane that separates the dataset into classes. For example, let's suppose that for a given dataset, you have to classify red squares from blue circles. Your goal is to create a line that classifies the data into two classes, creating a distinction between red triangles and blue circles.

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm2.png" alt="svm2" width="800"/>

While one can hypothesize a clear line that separates the two classes, there can be many lines that can do this job. Therefore, there is not a single line that you can agree on which can perform this task. In the image below there are two possible lines which can differentiate between the two classes.

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm3.png" alt="svm3" width="800"/>

Among the two given options, we can see it lies too close to the red class, so it does not provide a proper generalization. So the read line would be more generic approximation. However we should try to find the Optimal Hyperplane that divides these two classes. The steps SVM follow are:

* **1**- Finding the **points that lie closest to both the classes**. These points are known as **support vectors** (In the image below are the elements in bold). 

* **2**- Finding the proximity between our dividing plane and the support vectors. The two parallel green lines help to visualize the distance between the two classes. The **distance between the points and the dividing line** is known as **margin**

* **3**- The aim of an SVM algorithm is to maximize this very margin. When the margin reaches its maximum, the hyperplane becomes the optimal one (Yellow line).

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm4.png" alt="svm4" width="800"/>

The SVM model tries to enlarge the distance between the two classes by creating a well-defined decision boundary. In the above case, our hyperplane divided the data. While our data was in 2 dimensions, the hyperplane was of 1 dimension. For higher dimensions, say, an n-dimensional Euclidean Space, we have an n-1 dimensional subset that divides the space into two disconnected components.

## How to implement SVM in Python?

* **1-** Importing the libraries that we will be using in the implementation of SVM in our project

```python
import pandas as pd
import numpy as np                            #DataFlair
import matplotlib.pyplot as plt
from matplotlib.colors import ListedColormap
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

%pylab inline
```

* **2-** Loading and reshaping one dataset. In this example is the iris dataset, which contains among other things information of the length and width of flower petals.

```python
pylab.rcParams['figure.figsize'] = (10, 6)

iris_data = datasets.load_iris()

# We'll use the petal length and width only for this analysis
X = iris_data.data[:, [2, 3]]
y = iris_data.target

# Input the iris data into the pandas dataframe
iris_dataframe = pd.DataFrame(iris_data.data[:, [2, 3]],
                  columns=iris_data.feature_names[2:])

# View the first 5 rows of the data
print(iris_dataframe.head())

# Print the unique labels of the dataset
print('\n' + 'Unique Labels contained in this data are '
     + str(np.unique(y)))
```

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm5.png" alt="svm5" width="800"/>

* **3-** In the next step we split the data into training_set and test_set using the ```train_test_split()``` function.

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=0)

print('The training set contains {} samples and the test set contains {} samples'.format(X_train.shape[0], X_test.shape[0]))
```

* **4-** Visualizing the data. We can see in the image below that one of the classes is linearly separable

```python
markers = ('x', 's', 'o')
colors = ('red', 'blue', 'green')
cmap = ListedColormap(colors[:len(np.unique(y_test))])
for idx, cl in enumerate(np.unique(y)):
    plt.scatter(x=X[y == cl, 0], y=X[y == cl, 1],
           c=cmap(idx), marker=markers[idx], label=cl)
```

Output

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm6.png" alt="svm6" width="800"/>

* **5-** Scaling our data to ensure that all of our data-values lie on a common range such that there are no extreme values.

```python
standard_scaler = StandardScaler()
#DataFlair
standard_scaler.fit(X_train)

X_train_standard = standard_scaler.transform(X_train)
X_test_standard = standard_scaler.transform(X_test)

print('The first five rows after standardisation look like this:\n')
print(pd.DataFrame(X_train_standard, columns=iris_dataframe.columns).head())
```

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm7.png" alt="svm7" width="800"/>

* **6-** Implementing the SVM model. We will make use of the SVC function provided by sklearn library. In this instance, we will select our kernel as 'rbf'

```python
#DataFlair
SVM = SVC(kernel='rbf', random_state=0, gamma=.10, C=1.0)
SVM.fit(X_train_standard, y_train)

print('Accuracy of our SVM model on the training data is {:.2f} out of 1'.format(SVM.score(X_train_standard, y_train)))
print('Accuracy of our SVM model on the test data is {:.2f} out of 1'.format(SVM.score(X_test_standard, y_test)))
```

* **7-** Visualizing the SVM model. We will create a custom plotting function as follows:

```python
import warnings

def versiontuple(version):
   return tuple(map(int, (version.split("."))))

def decision_plot(X, y, classifier, test_idx=None, resolution=0.02):

   # setup marker generator and color map
   markers = ('s', 'x', 'o', '^', 'v')
   colors = ('red', 'blue', 'green', 'gray', 'cyan')
   cmap = ListedColormap(colors[:len(np.unique(y))])

   # plot the decision surface
   x1min, x1max = X[:, 0].min() - 1, X[:, 0].max() + 1
   x2min, x2max = X[:, 1].min() - 1, X[:, 1].max() + 1
   xx1, xx2 = np.meshgrid(np.arange(x1min, x1max, resolution),
                 np.arange(x2min, x2max, resolution))
   Z = classifier.predict(np.array([xx1.ravel(), xx2.ravel()]).T)
   Z = Z.reshape(xx1.shape)
   plt.contourf(xx1, xx2, Z, alpha=0.4, cmap=cmap)
   plt.xlim(xx1.min(), xx1.max())
   plt.ylim(xx2.min(), xx2.max())

   for idx, cl in enumerate(np.unique(y)):
      plt.scatter(x=X[y == cl, 0], y=X[y == cl, 1],
              alpha=0.8, c=cmap(idx),
              marker=markers[idx], label=cl)
```

Which will be invoked:

```python
decision_plot(X_test_standard, y_test, SVM)
```

Output

<img src="/ignacio-alorre/DataScience/blob/master/_img/svm/svm8.png" alt="svm8" width="800"/>


## Advantages and Disadvantages of Support Vector Machine

### Advantages of SVM

* **Guaranteed Optimality**: Due to the nature of Convex Optimization, the solution will always be global minimum not a local minimum.

* **Abundance of Implementations**: We can access it conveniently, be it from Python or Matlab.

* **Works with linearly and non-linearly separable data**. Linearly separable data is the hard margin whereas non-linearly separable data poses a soft margin.

* **Provides compliance to the semi-supervised learning models**. It can be used in areas where the data is labeled as well as unlabeled. It only requires a condition to the minimization problem which is known as the Transductive SVM.

* Feature Mapping used to be quite a load on the computational complexity of the overall training performance of the model. However, with the help of Kernel Trick, SVM can carry out the feature mapping using simple dot product.

### Disadvantages of SVM

* **It is incapable of handling text structures:** This leads to loss of sequential information and thereby, leading to worse performance.

* **Vanilla SVM cannot return the probabilistic confidence:** This value is similar to logistic regression. This does not provide much explanation as confidence of prediction is important in several applications.

* **Too many choices of the kernel:** This is perhaps the biggest limitation of the support vector machine. Considering so many kernels present, it becomes difficult to choose the right one for the data. ??  Not sure why bad??

## How to tune SVM Parameters?

**<u>Kernel</u>**

Kernel in the SVM is responsible for transforming the input data into the required format. Some of the kernels used in SVM are linear, polynomial and radial basis function (RBF). For creating a non-linear hyperplane, we use RBF and Polynomial function. For complex applications, one should use more advanced kernels to separate classes that are nonlinear in nature. With this transformation, one can obtain accurate classifiers.

**<u>Regularization</u>**

We can maintain regularization by adjusting it in the Scikit-learn’s C parameters. C denotes a penalty parameter representing an error or any form of misclassification. With this misclassification, one can understand how much of the error is actually bearable. Through this, you can nullify the compensation between the misclassified term and the decision boundary. With a smaller C value, we obtain hyperplane of small margin and with a larger C value, we obtain hyperplane of larger value.

**<u>Gamma</u>**

* **Lower** value of **Gamma** will create a loose fit of the training dataset. 
* **High** value of **Gamma** will allow the model to get fit more appropriately. 

A low value of gamma only provides consideration to the nearby points for the calculation of a separate plane whereas the high value of gamma will consider all the data-points to calculate the final separation line.

## Applications of SVM

* **Face Detection**: Are capable of classifying images of persons in an environment by creating a square box that separates the face from the rest.

* **Text and hypertext categorization**: SVMs can be used for document classification in the sense that it performs the text and hypertext categorization. Based on the score generated, it performs a comparison with the threshold value.

* **Bioinformatics**: In the field of bioinformatics, SVMs are used for protein and genomic classification. They can classify the genetic structure of the patients based on their biological problems.

* **Handwriting recognition**: Another area where support vector machines are used for visual recognition is handwriting recognition

**Sources**

* https://data-flair.training/blogs/svm-support-vector-machine-tutorial/
