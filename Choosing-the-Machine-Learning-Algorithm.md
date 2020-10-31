* Have you got Labelled data sets

  * **Labelled** => Do you need to predict Numeric or Categorical values? 

    * **Numeric** => What do you need Speed or Accuracy?
    
      * **Speed**
        * Decision Tree
        * Linear Regression

      * **Accuracy**        
       * Neural Networks
       * Gradient Boosting Tree
       * Random Forest

    * **Categorical** => What do you need Speed or Accuracy?

      * **Speed** => Is it Explainable?
        
        * **Explainable**
          * Decision Tree
          * Logistic Regression

        * **Non Explainable** => Is Data too Large?

           * Large
             * Naive Bayes

           * No Large
             * Linear SVM
             * Naive Bayes

  * **Non Labelled data sets** => Is it Hierarchical Data?

    * **Hierarchical**
      * Hierarchical

    * **Non Hierarchical** => Do you need to specify K?
      
        * **K no requrired**
          * DBSCAN

        * **K required** => Are there Categorical Variables?

          * **Categorical**
            * k-modes??

          * **Non Categorical** => Prefer probability
         
            * **Probability**
              * k-means

            * **Non Probability**
              * GMM