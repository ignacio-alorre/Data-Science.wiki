The first step is defining the problem

## Informal description

Describe the problem with simple terms. This can be used as an starting point to highlight the areas you need to fill. For example: **I need a program that tell me which tweets will get retweets**

## Formalism

Based on Tom Mitchelle's definition of machine learning, which reads:

**A computer program is said to learn from experience E with respect to some class of task T and performance measure P. if its performance at task in T, as measured by P, improves with experience E.**

Now, use this formalism to define the T, P, and E for your problem. For example:

* Task (T): Classify a tweet that has not been published as going to get retweets or not.
* Experience (E): A corpus of tweets for an account where some have retweets and some do not.
* Performance (P): Classification accuracy, the number of tweets predicted correctly out of all tweets considered as a percentage.

## Assumptions

Create a list of assumptions about the problem. These may be rules of thumb and domain specific information which may get you to a viable solution faster.

It can be useful to highlight questions that can be tested against real data. It can be useful to highlight areas of the problem specification that may need to be challenged.

For example:
  * The specific words used in the tweet matter to the model.
  * The specific user that retweets does not matter to the model.
  * The number of retweets may matter to the model.
  * Older tweets are less predictive than more recent tweets.

## Similar Problems

What other problems have you seen or can you think of that are like the problem you are trying to solve? This can give you an idea of possible limitations in your approach. Other problems can also point to algorithms and data transformations that could be adopted to spot check performance.