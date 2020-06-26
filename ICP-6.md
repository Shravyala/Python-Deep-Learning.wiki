# Lesson-6

In this ICP, we have learnt about clustering, K-means clustering, web tools, evaluation of k-means, requirement of dimension reduction, Principal Component Analysis (PCA), Feature Scaling, Silhouette Score, Elbow method. 

# Software Requirements:

1. Python version 3
2. Pycharm
3. Anaconda
4. Github

# Objectives of this ICP:

**1.	Apply K means clustering in this data set provided below:**

**https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy**

**Remove any null values by the mean.**

**Use the elbow method to find a good number of clusters with the KMeans algorithm**

**2.	Calculate the silhouette score for the above clustering**

**3.	Try feature scaling to see if it will improve the Silhouette score**

**4.	Apply PCA on the same dataset.**

**Data Description can be found in https://umkc.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw**

**Bonus points**

**1.	Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?**

**You can try different variation like PCA+KMEANS, SCALING+PCA+KMEANS**

**2.	Visualize the clustering of first bonus question**


(a)	For the above case, the data set considered is CC.csv

(b)	Link for the above data set is given below.

         https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy 

(c)	Import the software libraries required for this code that are pandas, PCA, Kmeans, matplot, scikit, StandardScaler, Sea Born.

(d)	Read the data from the data set CC.csv

(e)	For better information print the tenure counts

 ![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Tenure_counts.PNG)

(f)	Now find the null counts in the data set.
 
(g)	After printing the null counts we will get to know that Minimum_Payments and Credit_limit have the null values.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Output_4.PNG)

(h)	Replace them with the mean of the respective feature. And printing the values at the output.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Output_5.PNG)
 
(i)	Divide the data set into train and test.

(j)	Now with the elbow method, we will find the optimal or good number of clusters

(k)	From the plot, we can see that the values remain unchanged for the cluster value=3. So now the cluster value is taken as 3.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Output_1.png) 

(l)	Now calculate the Silhouette_score for 3 clusters by doing KMeans for 3 clusters.

(m)	Feature Scaling is done to improve the Silhouette Score.

 ![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Output_6.PNG)

(n)	Apply the Standardization and PCA for the results obtained for the above data set.

(o)	To check whether the score improves or not, we have applied PCA+KMEANS, SCALING+PCA+KMEANS on the result.
 
(p)	The score remains the same and has not improvement in it.

(q)	The above variations are visualized with the help of plot.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Output_2.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-6/Output%20Images/Output_3.png)

 
# Video Link: 

https://youtu.be/PcOlCyDM-jg
