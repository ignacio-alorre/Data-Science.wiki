### 1- How many observations do we have?

```scala
df.count()
```

### 2- How many features?

```scala
df.columns.length
```

### 3- What are the data types of my features? Are they Numeric or Categorical?
	
```scala
df.select("column1").show()
df.printSchema()
df.show()
```

### 4- For Categorical features (StringType), how many possible values are there?

```scala
//We create a filter
import org.apache.spark.sql.types.{StringType, IntegerType,DoubleType};
val StringColumns = df.schema.fields.filter(x => x.dataType == StringType)

//We filter the columns we are interested in
val StringColumnsDF = df.select(StringColumns.map(x => col(x.name)): _*)

//Now we check the different values this columns may have
StringColumnsDF.columns.map(columnName => StringColumnsDF.groupBy(columnName).agg(count("*").alias("cnt")).orderBy($"cnt".desc))
```

### 5- Do I have a target variable? 

```scala	
df.select("targetColumn").show()
```

### 6- What are the limits of this column?

```scala
 //We create a filter
import org.apache.spark.sql.types.{StringType, IntegerType,DoubleType};
val IntegerColumns = df.schema.fields.filter(x => (x.dataType == IntegerType || x.dataType == DoubleType))

//We filter the columns we are interested in
val IntegerColumnsDF = df.select(IntegerColumns.map(x => col(x.name)): _*)
 
//To show the min, max and average of each numerical column
val res = IntegerColumnsDF.columns.map(columnName =>  df.agg(min(columnName), max(columnName)).show())

//Another option with more information
val res = IntegerColumnsDF.columns.map(columnName =>  df.describe(columnName ).show(false))
```

### 7- Do I have null values in any column?

This will return an array with a pair(columnName, # nulls)

```scala
val NumberNulls = df.columns.map(columnName => (columnName,df.filter(df(columnName).isNull || df(columnName) === "" || df(columnName).isNaN).count))
```

### 8- Calculate the 80 percentile of the numeric columns

A percentile is a measure used in statistics indicating the value below which a given percentage of observations in a group of observations fall. For example, the 80th percentile is the value (or score) below which 80% of the observations may be found.

```scala
df.stat.approxQuantile("columnName", Array(0.8), 0.1)
```

The third parameter is the relativeError: The relative target precision to achieve (greater than or equal to 0). If set to zero, the exact quantiles are computed, which could be very expensive. The smaller the value of relativeError the more expensive is the calculation

```scala
 //We create a filter
val IntegerColumns = df.schema.fields.filter(x => (x.dataType == IntegerType || x.dataType == DoubleType))

//We filter the columns we are interested in (the numeric values)
val IntegerColumnsDF = df.select(IntegerColumns.map(x => col(x.name)): _*)
 
//To show the percentile of each column
val res = IntegerColumnsDF.columns.map(columnName =>  
df.stat.approxQuantile(columnName, Array(0.8), 0.1))
```
	
### 9- Average and median to describe central tendency

It is necessary to point out that the median is basically the 50th percentile. So we will have:

```scala
 //We create a filter
val IntegerColumns = df.schema.fields.filter(x => (x.dataType == IntegerType || x.dataType == DoubleType))

//We filter the columns we are interested in
val IntegerColumnsDF = df.select(IntegerColumns.map(x => col(x.name)): _*)
 
//To show the average of each numerical column
val res = IntegerColumnsDF.columns.map(columnName =>  (df.agg(avg(columnName),
df.stat.approxQuantile(columnName, Array(0.5), 0.1)).show())
```

### 10- Covariance and Correlation among features

Covariance is a measure of how two variables change with respect to each other. A positive number would mean that there is a tendency that as one variable increases, the other increases as well. A negative number would mean that as one variable increases, the other variable has a tendency to decrease. The covariance can be calculated like this:

```scala
df.stat.cov('rand1', 'rand2')
0.009908130446217347

df.stat.cov('id', 'id')
9.166666666666666
```

The covariance of the two randomly generated columns is close to zero, while the covariance of a column with itself is very high. However this value of 9.17 might be hard to interpret.

Correlation is a normalized measure of covariance that is easier to understand, as it provides quantitative measurements of the statistical dependence between two random variables.

```scala
df.stat.corr('rand1', 'rand2')
0.14938694513735398

df.stat.corr('id', 'id')
1.0
```

How to interpret correlation

In statistics, the correlation coefficient r measures the strength and direction of a linear relationship between two variables on a scatterplot. The value of r is always between +1 and –1. A positive number would mean that there is a tendency that as one variable increases, the other increases as well. A negative number would mean that as one variable increases, the other variable has a tendency to decrease. To interpret its value, see which of the following values your correlation r is closest to:

  * Exactly –1. A perfect downhill (negative) linear relationship. For example the correlation between a variable and its own negative: df.stat.corr("num","numNeg")
  * –0.70. A strong downhill (negative) linear relationship
  * –0.50. A moderate downhill (negative) relationship
  * –0.30. A weak downhill (negative) linear relationship
  * 0. No linear relationship
  * +0.30. A weak uphill (positive) linear relationship
  * +0.50. A moderate uphill (positive) relationship
  * +0.70. A strong uphill (positive) linear relationship
  * Exactly +1. A perfect uphill (positive) linear relationship. For example the correlation of a variable with itself will always return +1.
	
### 11- Cross Tabulation (Contingency Table)

Cross Tabulation provides a table of the frequency distribution for a set of variables. Cross-tabulation is a powerful tool in statistics that is used to observe the statistical significance (or independence) of variables. In Spark 1.4, users will be able to cross-tabulate two columns of a DataFrame in order to obtain the counts of the different pairs that are observed in those columns. Here is an example on how to use crosstab to obtain the contingency table.

```scala
val customers = Array("Alice", "Bob", "Mike","Charly")
val customersLen = customers.length 
val items = Array("milk", "bread", "butter", "apples", "oranges")
val itemsLen = items.length 
val size = (customersLen*itemsLen)-1

val dfCustItem = (for(i <- 0 to size ) yield(customers (i % customersLen ),items(i % itemsLen ))).toDF("customer","item")

customer	   item
   Alice	  milk
     Bob	  bread
    Mike	 butter
  Charly	 apples
   Alice	oranges
     Bob	   milk
    Mike	  bread
  Charly	 butter
   Alice	 apples
     Bob	oranges
    Mike	  milk
  Charly	  bread


```scala
dfCustItem .stat.crosstab("customer", "item").show()
```

Since we did the cartesian product, we will have a table where each combination occurs once

```
+-------------+------+-----+------+----+-------+
|custo_item   |apples|bread|butter|milk|oranges|
+-------------+------+-----+------+----+-------+
|      Bob    |     1|    1|     1|   1|      1|
|     Mike    |     1|    1|     1|   1|      1|
|    Alice    |     1|    1|     1|   1|      1|
|   Charly    |     1|    1|     1|   1|      1|
+-------------+------+-----+------+----+-------+
```

Now let's check another example where we can compare the relationship between how old the model is
and how often the flights of this model are delayed.

```scala
val modelDelay = Seq(
  ("newModel","onTime"),
  ("oldModel","delayed"),
  ("oldestModel","cancelled"),
  ("newModel","onTime"),
  ("oldModel","onTime"),
  ("oldestModel","delayed"),
  ("oldestModel","delayed"),
  ("oldModel","onTime"),
  ("newModel","onTime"),
  ("oldestModel","delayed"),
  ("oldModel","delayed"),
  ("oldestModel","cancelled"),
  ("newModel","delayed")
).toDF("model","status")

modelDelay .stat.crosstab("model", "status").show()
```

```
+--------------+----------+--------+-------+
|model_status  | cancelled| delayed| onTime|
+--------------+----------+--------+-------+
| oldestModel  |         2|       3|      0|
| newModel     |         0|       1|      3|
| oldModel     |         0|       2|      2|
+--------------+----------+--------+-------+
```


### 12- Frequent Items

Figuring out which items are frequent in each column can be very useful to understand a dataset.
The second parameter indicates the limit. For example 0.6 means values which appear over the 
60% of the times in the corresponding column.

```scala
val modelYear = Seq(
  ("Boeing 777","2018"),
  ("Boeing 777","2016"),
  ("Boeing 777","2016"),
  ("A380-800","2015"),
  ("A380-800","2017"),
  ("Boeing 777","2016"),
  ("Boeing 777","2016"),
  ("A380-800","2015"),
  ("A380-870","2015"),
  ("Boeing 777","2016"),
  ("Boeing 777","2014"),
  ("Boeing 777","2016"),
  ("A380-860","2016")
).toDF("model","year")


val freq = modelYear .stat.freqItems(Array("model", "year"), 0.6).show
```

```
+------------------+----------------+
|model_freqItems   |  year_freqItems|
+------------------+----------------+
|   [Boeing 777]   |      [2016]    |
+------------------+----------------+
```

###13- Calculate the value of one column based on the value of another one

Let's calculate the average delay for each hour of the day, or for each month of the year
Later we can flag this into categories, for example 1, 2 and 3. Each one will imply a higher risk of delay.

```scala
val df = sc.parallelize(Seq(
(1, "2018-05-14", 12),
(2, "2018-07-20", 2),
(3, "2018-08-14",20),
(4, "2018-08-22",25),
(5, "2018-05-14",10),
(6, "2018-11-28",2),
(7, "2018-11-03",6),
(8, "2018-11-27",3),
(9, "2018-05-14",15),
(10, "2018-07-22",6)
)).toDF("n", "s", "d")

val monthDF = df.withColumn("month",substring($"s", 6, 2))

val avgDel = monthDF.groupBy("month").agg(avg($"d").alias("avgDelay")).orderBy($"avgDelay".desc)
```

```
+-----+----------------+
|month|        avgDelay|
+-----+----------------+
|  08 |            22.5|
|  05 |            12.3|
|  07 |             4.0|
|  11 |             3.6|
+-----+----------------+
```

So with this information we can make three categories during Feature Engineering to evaluate the risk of a flight to be delayed based on the month. 

Sources:

* http://www.dummies.com/education/math/statistics/how-to-interpret-a-correlation-coefficient-r/