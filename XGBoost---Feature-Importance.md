It is very important to understand your data and do not use your feature importance results blindly, because the default ‘feature importance’ produced by XGBoost might not be what you are looking for.

Assuming that you’re fitting an XGBoost for a classification problem, an importance matrix will be produced. The importance matrix is actually a table with the first column including the names of all the features actually used in the boosted trees, the other columns of the matrix are the resulting ‘importance’ values calculated with different importance metrics





**Sources**

* https://towardsdatascience.com/be-careful-when-interpreting-your-features-importance-in-xgboost-6e16132588e7
* https://datascience.stackexchange.com/questions/12318/how-to-interpret-the-output-of-xgboost-importance