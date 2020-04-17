### Label Encode String Class Values

Internally XGBoost models represent all problems as a regression predictive modeling problem that only takes numerical values as input. If your data is in a different form, it must be prepared into the expected format.

We can easily convert the ```string``` values to ```integer``` values using [LabelEncoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html). For a String feature with three possible string values, they would be mapped to integer values (0, 1 and 2)

```python
from sklearn.preprocessing import LabelEncoder

strLabel = dataset[:,10]
# encode string class values as integers
label_encoder = LabelEncoder()
label_encoder = LabelEncoder.fit(strLabel)
label_encoder_lbl = LabelEncoder.transform(strLabel)
```

Scenario where we have several features to be encoded:

```python
# encode string input values as integers
features = []
for i in range(0, X.shape[1]):
	label_encoder = LabelEncoder()
	feature = label_encoder.fit_transform(X[:,i])
	features.append(feature)
encoded_x = numpy.array(features)
encoded_x = encoded_x.reshape(X.shape[0], X.shape[1])
```

### One Hot Encode Categorical Data

The problem of the previous approach is XGBoost may assume that encoded integer values for each input variables have an ordinal relationship. For example cat1 encoded as 0 and cat2 encoded as 1 may be consider the variable have a meaningful relationship as integers, which is wrong.

Using as an example the possible values of a variable named ```breast-quad```, we could get the following enconding:

```python
# 5 possible values of the feature
left-up, left-low, right-up, right-low, central 
# Would generate 5 binary features
1,0,0,0,0
0,1,0,0,0
0,0,1,0,0
0,0,0,1,0
0,0,0,0,1
```

This can be achieved by using the [OneHotEncoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html) class in scikit-learn.

We need to ```label-encode``` a feature, then we can ```one-hot-encode``` it. First we must transform the feature array into a 2-dimensional NumPy array where each integer value is a feature vector with a length 1.

```python
feature = feature.reshape(X.shape[0], 1)
```

We can then create the ```OneHotEncoder``` and encode the feature array.

```python
onehot_enoder = OneHotEncoder(sparse=False, categories='auto')
feature = onehot_encoder.fit_transform(feature)
```

Finally we can build up the input dataset by concatenating the one hot encoded feature, one by one, adding them on as new columns (axis=2)

```python

# encode string input values as integers
encoded_x = None
for i in range(0, X.shape[1]):
	label_encoder = LabelEncoder()
	feature = label_encoder.fit_transform(X[:,i])
	feature = feature.reshape(X.shape[0], 1)
	onehot_encoder = OneHotEncoder(sparse=False, categories='auto')
	feature = onehot_encoder.fit_transform(feature)
	if encoded_x is None:
		encoded_x = feature
	else:
		encoded_x = numpy.concatenate((encoded_x, feature), axis=1)
print("X shape: : ", encoded_x.shape)
```

### Support for Missing Data

XGBoost can automatically learn how to best handle missing data. In fact, XGBoost was designed to work with sparse data, like the one hot encoded data from the previous section, and missing data is handled the same way that sparse or zero values are handled, by minimizing the loss function.

For more information on the technical details for how missing values are handled in XGBoost see Section 3.4 "Sparsity-aware Split Finding" in the paper g values are handled in XGBoost, see Section 3.4 “Sparsity-aware Split Finding” in the paper [XGBoost: A Scalable Tree Boosting System](https://arxiv.org/abs/1603.02754)

One thing you need to take into account is to convert those missing values to the sparse value expected by XGBoost, which is the value zero (```0```)

```python
X[X == '?'] = 0
```

### Risks in adding correlated features

For many machine learning algorithms, using correlated features is not a good idea. It may sometimes make prediction less accurate, and most of the time make interpretation of the model almost impossible. GLM, for instance, assumes that the features are uncorrelated.

Fortunately, decision tree algorithms (including boosted trees) are very robust to these features. Therefore we have nothing to do to manage this situation.



**Source**

* https://machinelearningmastery.com/data-preparation-gradient-boosting-xgboost-python/
* https://xgboost.readthedocs.io/en/latest/R-package/discoverYourData.html