### Major types of Algorithms

### Supervised Learning

**What is it?**<br>
This collection of algorithms uses training data and feedback from humans to learn the relationship of given inputs to a given output (eg, how the inputs “time of year” and “interest rates” predict housing prices)

**When to use it?**<br>
You know how to classify the input data and the type of behavior you want to predict, but you need the algorithm to calculate it for you on new data 

**How it works?**<br>
1. A human labels every element of the input data (eg, in the case of predicting housing prices, labels the input data as
“time of year,” “interest rates,” etc) and defines the output variable (eg, housing prices)

2. The algorithm is trained on the data to find the connection between the input variables and the output

3. Once training is complete (typically when the algorithm is sufficiently accurate)the algorithm is applied to new data


### Unsupervised Learning

**What is it?**<br>
An algorithm explores input data without being given an explicit output variable (eg, explores customer demographic data to identify patterns)

**When to use it?**<br>
You do not know how to classify the data, and you want the algorithm to find patterns and classify the data for you

**How it works?**<br>
1. The algorithm receives unlabeled data (eg, a set of data describing customer journeys on a website)

2. It infers a structure from the data

3. The algorithm identifies groups of data that exhibit similar behavior (eg, forms clusters of customers that exhibit similar buying behaviors)

### Reinforcement Learning

**What is it?**<br>
An algorithm learns to perform a task simply by trying to maximize rewards it receives for its actions (eg, maximizes
points it receives for increasing returns of an investment portfolio)

**When to use it**<br>
You don’t have a lot of training data; you cannot clearly define the ideal end state; or the only way to learn about the environment is to interact with it

**How it works**<br>
1. The algorithm takes an action on the environment (eg, makes a trade in a financial portfolio)

2. It receives a reward if the action brings the machine a step closer to maximizing the total rewards available (eg, the highest total return on the portfolio)

3. The algorithm optimizes for the best series of actions by correcting itself over time

### Supervised learning

**Linear regression**
Highly interpretable, standard method for modeling the past relationship between independent input variables and dependent output variables (which can have an infinite number of values) to help predict future values of the output variables

**Use Cases**
* Understand product-sales drivers such as competition prices, distribution, advertisement, etc
* Optimize price points and estimate product-price elasticities

**Logistic regression**
Extension of linear regression that’s used for classifation tasks, meaning the output variable is binary (eg, only black or white) rather than continuous (eg, an infinite list of potential colors)

**Use Cases**
* Classify customers based on how likely they are to repay a loan
* Predict if a skin lesion is benign or malignant based on its characteristics (size, shape, color, etc)

**Linear/quadratic discriminant analysis**
Upgrades a logistic regression to deal with nonlinear problems (those in which changes to the value of input variables do not result in proportional changes to the output variables).

**Use Cases**
* Predict client churn
* Predict a sales lead’s likelihood of closing

**Decision tree**
Highly interpretable classification or regression model that splits data-feature values into branches at decision nodes (eg, if a feature is a color, each possible color becomes a new branch) until a final decision output is made

**Use Cases**
* Provide a decision framework for hiring new employees
* Understand product attributes that make a product most likely to be purchased

**Naive Bayes**
Classification technique that applies Bayes theorem, which allows the probability of an event to be calculated based on knowledge of factors that might affect that event (eg, if an email contains the word “money,” then the probability of it being spam is high)

**Use Cases**
* Analyze sentiment to assess product perception in the market
* Create classifiers to filter spam emails

**Support vector machine**
A technique that’s typically used for classification but can be transformed to perform regression. It draws an optimal division between classes (as wide as possible). It also can be quickly generalized to solve nonlinear problems

**Use Cases**
* Predict how many patients a hospital will need to serve in a time period
* Predict how likely someone is to click on an online ad

**Random forest**
Classification or regression model that improves the accuracy of a simple decision tree by generating multiple decision trees and taking a majority vote of them to predict the output, which is a continuous variable (eg, age) for a regression problem and a discrete variable (eg, either black, white, or red) for classification

**Use Cases**
* Predict call volume in call centers for staffing decisions
* Predict power usage in an electricaldistribution grid

**AdaBoost**
Classification or regression technique that uses a multitude of models to come up with a decision but weighs them based on their accuracy in predicting the outcome

**Use Cases**
* Detect fraudulent activity in credit-card transactions. Achieves lower accuracy than deep learning
* Simple, low-cost way to classify images (eg, recognize land usage from satellite images for climate-change models). Achieves lower accuracy than deep learning

**Gradient-boosting trees**
Classification or regression technique that generates decision trees sequentially, where each tree focuses on correcting the errors coming from the previous tree model. The final output is a combination of the results from all trees

**Use Cases**
* Forecast product demand and inventory levels
* Predict the price of cars based on their characteristics (eg, age and mileage)

**Simple neural network**
Model in which artificial neurons (softwarebased calculators) make up three layers (an input layer, a hidden layer where calculations take place, and an output layer) that can be used to classify data or find the relationship between variables in regression problems

**Use Cases**
* Predict the probability that a patient joins a healthcare program
* Predict whether registered users will be willing or not to pay a particular price for a product

### Unsupervised learning

**K-means clustering**
Puts data into a number of groups (k) that each contain data with similar characteristics (as determined by the model, not in advance by humans)

**Use Cases**
* Segment customers into groups by distinct charateristics (eg, age group). For instance, to better assign marketing
campaigns or prevent churn

**Gaussian mixture model**
A generalization of k-means clustering that provides more flexibility in the size and shape of groups (clusters)

**Use Cases**
* Segment customers to better assign marketing campaigns using less-distinct customer characteristics (eg, product preferences)
* Segment employees based on likelihood of attrition

**Hierarchical clustering**
Splits or aggregates clusters along a hierarchical tree to form a classification system

**Use Cases**
* Cluster loyalty-card customers into progressively more microsegmented groups
* Inform product usage/development by grouping customers mentioning keywords in social-media data

**Recommender system**
Often uses cluster behavior prediction to identify the important data necessary for making a recommendation

**Use Cases**
* Recommend what movies consumers should view based on preferences of other customers with similar attributes
* Recommend news articles a reader might want to read based on the article she or he is reading

**Reinforcement Learning**

**Use Cases**
* Optimize the trading strategy for an options-trading portfolio
* Balance the load of electricity grids in varying demand cycles
* Stock and pick inventory using robots
* Optimize the driving behavior of self-driving cars
* Optimize pricing in real time for an online auction of a product with limited supply