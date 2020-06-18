# Lesson-4

In this ICP, we have learnt about the following concepts and making use of them in programming the below tasks.

* What is Machine Learning and its use’s?

* Types of algorithms used

* Supervised Learning, Unsupervised Learning, Semi-supervised Learning

* Techniques used 

* Types of classification of Algorithms

* K-nearest Neighbors

* Naïve Bayes Classifier

* Support Vector Machines (SVM)

* Kernel SVM

* Evaluating the model

* Architecture of Machine Learning Operations

# Software Requirements:

* Python version 3

* Pycharm

* Anaconda

* Github

# Objectives of this ICP:

**1.Find the correlation between ‘survived’ (target column) and ‘sex’ column for the Titanic use case in class.**
  **Do you think we should keep this feature?**

(a)	For the above case, the data set considered is train.csv, test.csv

          https://umkc.box.com/s/cra3wkg3y7c4yolhrler01tq5d42mc1j

(b)	Import the “pandas” software library. It is used for manipulation and analysis. It offers data structures and operations for manipulating numerical tables and time series.

(c)	Creating the test and training part

(d)	Correlating the above with survived and sex column using the below command.

           combine = [train_df, test_df]

(e) The resultant output is shown below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-4/Output%20Images/Correlation_Code.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-4/Output%20Images/Correlation_Output.PNG)

 
We need to keep that feature because, the female sex column value is highly correlated with Survived (target) column.


**2.**
**Implement Naïve Bayes method using scikit-learn library**

**Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd**

**Use train_test_split to create training and testing part**

**Evaluate the model on testing part using score and**

**classification_report(y_true, y_pred)**

(a)	For the above case, the data set considered is glass.csv
         
        https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd 

(b)	Import the “pandas” software library. It is used for manipulation and analysis. It offers data structures and operations for manipulating numerical tables and time series.

(c)	Import the GaussianNB using scikit-learn library

(d)	Import the classification report from the same library

(e)	Import train_test_split from the same library 

(f)	Next step is to load the data set glass.csv

(g)	For creating the training set and Test set cross validation is used. Here the test part size is defined as 0.2

(h)	GaussianNB Model is evaluated and fitted on to the testing part using score which gives the accuracy value and classification_report(y_true, y_pred) are also printed at the output.

(i)	Hence the resultant output is displayed in the below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-4/Output%20Images/Naive%20Bayes_Code.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-4/Output%20Images/Naive%20Bayes_Output.PNG)
  

**3.**

**Implement linear SVM method using scikit library**

**Use the same dataset above**

**Use train_test_split to create training and testing part**

**Evaluate the model on testing part using score and**

**classification_report(y_true, y_pred)**

**Which algorithm you got better accuracy? Can you justify why?**


(a)	For the above case, the data set considered is glass.csv

         https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd 

(b) Import the “pandas” software library. It is used for manipulation and analysis. It offers    data structures and operations for manipulating numerical tables and time series.

(c) Import the Linear SVM using scikit-learn library

(d) Import the classification report from the same library

(e) Import train_test_split from the same library 

(f) Next step is to load the data set glass.csv

(g) For creating the training set and Test set cross validation is used. Here the test part size is defined as 0.2

(h) SVM Model is evaluated and fitted on to the testing part using score which gives the accuracy value and classification_report(y_true, y_pred) are also printed at the output.

(i) Hence the resultant output is displayed in the below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-4/Output%20Images/Linear%20SVM_Code.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-4/Output%20Images/Linear%20SVM_Output.PNG)
 

* Compared to Naïve Bayes and Linear SVM, SVM has higher accuracy values on the testing part. It is better than NB as NB considers there is no correlation between input data.
* SVM, works using constructive linear regression logic's. So it’s fast and easily scale while giving a tough competitive score to any other models.
* NB, works using probabilistic distributions concepts. Analysis is kept at high mark and it make serious outstanding results done on smaller data sets.


# Video Link: 

https://youtu.be/6lSZwaIR9Ys

