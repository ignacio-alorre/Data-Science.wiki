## Introduction to Boosted Trees

### Decision Tree Ensembles

The model choice of XGBoost is decision tree ensembles. The tree ensemble model consists of a set of classification and regression trees (CART). In the following example of a CART that classifies whether someone will like a hypothetical computer game X.

img

We classify the members of a family into different leaves, and assign them the score on the corresponding leaf. A CART is a bit different from decision trees, in which the leaf only contains decision values. In CART, a real score is associated with each of the leaves, which gives us richer interpretations that go beyond classification. 

Usually a single tree is not strong enough to be used in practice. What is actually used is the ensemble model, which sums the prediction of multiple trees together.

img

In the image above we have an example of a tree ensemble of two trees. The prediction score of each individual tree are summed up to get the final score

**Random Forests** and **Boosted Trees** are really the same models; the difference arises from how we train them. This means that, if you write a predictive service for tree ensembles, you only need to write one and it should work for both random forests and gradient boosted trees. 

### Tree Boosting

How should we train the trees? As always for supervised learning models: *define an objective function and optimize it!*

**Additive Training**

The first question we want to ask: what are the parameters of trees? You can find that what we need to learn are those functions, each containing the structure of the tree and the leaf scores. Learning tree structure is much harder than traditional optimization problem where you can simple take the gradient.

It is intractable to learn all the trees at once. Instead, we use an additive strategy: fix what we have learned, and add one new tree at a time.

IT remains to ask: which tree do we want at each step? a natural thing is to add the one that optimizes our objective.

XGBoost supports custom loss functions. We can optimize every loss function, including logistic regression and pairwise ranking, using exactly the same default solver.

**Model Complexity**

Too long, better pick up this from somewhere else

///////////////////////////////////









**Sources**

* https://xgboost.readthedocs.io/en/latest/index.html