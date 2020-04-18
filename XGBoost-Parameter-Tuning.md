Parameter tuning is a dark art in machine learning, the optimal parameters of a model can depend on many scenarios. So it is impossible to create a comprehensive guide for doing so.

### Control Overfitting

When you observe high training accuracy, but low test accuracy, it is likely that you encountered overfitting problem

There are in general two ways that you can control overfitting in XGBoost:

* The first way is to directly control model complexity

  * This includes: ```max_depth```, ```min_child_weight``` and ```gamma```

* The second way is to add randomness to make training robust to noise

  * This includes ```subsample``` and ```colsample_bytree```

  * You can also reduce stepsize ```eta```. Remember to increase ```num_round``` when you do so

### Faster training performance

There's a parameter called ```tree_method```, sell it to ```hist``` or ```gpu_hist``` for faster computation

### Handle Imbalanced Dataset

For common cases such as ads clickthrough log, the dataset is extremely imbalanced. This can affect the training of XGBoost model, and there are two ways to improve it.

* If you care only about the overall performance metric (AUC) of your prediction

  * Balance the positive and negative weights via ```scale_pos_weight```

  * Use AUC for evaluation

* If you care about predicting the right probablility

  * In such a case, you cannot re-balance the dataset

  * Set parameter max_delta_Step to a finite number (say 1) to help convergence 

**[TODO]** Enrich with:

https://datascience.stackexchange.com/questions/9364/hypertuning-xgboost-parameters

**Sources**

* https://xgboost.readthedocs.io/en/latest/tutorials/param_tuning.html
* https://datascience.stackexchange.com/questions/9364/hypertuning-xgboost-parameters