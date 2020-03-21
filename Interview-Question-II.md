### Given a dataset containing continuous and discrete variables, one wants to train an unsupervised clustering method. Which statement is true:

* A k-means algorithm can be applied to the current dataset
* A k-means algorithm can be applied after casting the discrete variables to integer ones
* Hierarchical clustering with Euclidean distance can be applied to the current dataset
* Hierarchical clustering with Gower distance can be applied to the current dataset

### You are clustering a dataset with 150 observations and 4 variables. What is generally not considered good practice when applying the k-means algorithm?

* Initialize using 1 random centroid
* Initialize using 30 random centroid
* Scale (standarize) all features
* Fitting a ridge regression model

### A silhouette plot is often used to evaluate clustering methods. What does it mean if the silhouette coefficient of an observation is 0.9?

* The variance within the cluster of this observation is high
* The variance within the cluster of this observation is low
* The observation is closer to its own cluster than to other clusters
* The observation is on the border between different clusters

### A popular technique to improve accuracy is to combine multiple models. For example, one could first make three predictions based on three different classification models, then combine these three predictions using e.g. a majority vote. Which statement is true regarding ensemble methods?

* This method generally boosts accuracy when uncorrelated predictions are combined
* This method is robust against overfitting
* Combining predictions from different types of models is not possible
* Combined models are generally easier to deploy in a production setting

### Logistic Regression and Decision Tree can both be used for classification problems. Which statement is true?

* Logistic Regression cannot be used for nonlinear classification problems
* Standarizing variables generally has no effect on the performance of a decision tree model
* The first split of a decision tree always occurs on the most important variable
* Decission tree models always work better due to their robust nature

### You are working on a classification model to predict credit fraud. Your training set contains data with an oversampled minority class (fraud). Which approach is not recommended?

* Explore the distributions of the available variables
* Use stratified k-fold cross-validation technique
* Evaluate performance using the direct output of k-fold cross-validation
* Fine-tuning hyper parameters

### What is not true about using a support vector machine (SVM) algorithm to solve a classification problem

* The choice of the kernel influences the performance of an SVM model
* SVM finds decision boundaries that separate the classes with large distances (margin)
* The loss function of SVM is convex and has a global minimum
* SVM is not suited for finding nonlinear decision boundaries

### You are working on a high dimensional problem with 5000 rows (observations) and 900 columns  (variables). 50% of the rows, and 60% of the columns contain missing values. Which approach will you not choose?

* Clean up the data by removing rows with missing data
* Impute missing data using nearest neighbors
* Impute missing data using median values
* Add extra features as indicators for missing values

### Which statement is false when comparing the random forest algorithm with gradient boosting methods?

* Both are ensemble methods
* Both use a learning rate to minimize the loss function
* Gradient boosting methods typically use shallower trees than random forest
* With random forest, each tree is trained independently from the others

### What statement is generally not true about the curse of dimensionality?

* The amount of observations needed to correctly fit a high dimensional model is related to the number of input variables
* The sparser the feature space the more difficult it is to create a good classifier
* The challenge posed by the curse of dimensionality is inversely related to the effective dimensionality of the problem
* A high dimensionality makes it more difficult to robust fit clustering model

 