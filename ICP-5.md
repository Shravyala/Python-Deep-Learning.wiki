# Lesson-5

In this ICP, we have learnt about Regression and types of models in regression being used. In specific to linear and multiple regression.

# Software Requirements:

* Python version 3
* Pycharm
* Anaconda
* Github

# Objectives of this ICP:

**1. Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).**

**for this task you need to plot GarageArea field and SalePrice in scatter plot, then check which numbers are anomalies.**

(a)	For the above case, the data set considered is train1.csv

        https://umkc.box.com/s/0v0tsif4b8gm9fecx4xhwvfs2xqbgfzw 
(b)	Import the “pandas” software library. It is used for manipulation and analysis. It offers data structures and operations for manipulating numerical tables and time series.

(c)	Import the numPy package 

(d)	Import the matplot.lib for plotting the graphs

(e)	Next step is to setup the output screen for plotting the graph.

(f)	Read the data from the data set train1.csv

(g)	Scatter plot graph is plotted with GarageArea field and Sales price using “plt.scatter” command.

(h)	To check the anomalies in the numbers plotted in the above graph the interquartile range is calculated.

(i)	The interquartile range IQR tells us the range where the bulk of the values lie

(j)	The interquartile range (IQR), also called as midspread or middle 50%, or technically it is the difference between the third quartile (Q3) and the first quartile (Q1). It covers the center of the distribution and contains 50% of the observations. IQR = Q3 – Q1.

(k)	The data set has a higher value of interquartile range (IQR) has more variability.

(l)	The data set having a lower value of interquartile range (IQR) is preferable

(m)	 So once the IQR is known the outlier data is deleted and graph is plotted with the new data.

(n)	In this the outlier data is defined in such a way that the data points before 334 and after 576 are deleted are plotted.

(o)	Below shows the output how it is being illustrated.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-5/Output%20Images/gaf_output_1.png)
 
The above plot shows the data before deleting the outliners.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-5/Output%20Images/gaf_output_2.PNG)
 
Interquartile range is calculated to get the range where more data lies on.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-5/Output%20Images/gaf_output_3.png)
 
The above plot shows the data after deleting the outliners from GarageArea field. The graph is plotted as shown above.

**2.**
**Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.**

**Evaluate the model using RMSE and R2 score.**

**https://umkc.box.com/s/ohp4ys6b1gv1qa8wxh7infnzw13vjeso**

**You need to delete the null values in the data set**

**You need to find the top 3 most correlated features to the target label(quality)**

(a)	For the above case, the data set considered is winequality-red.csv

         https://umkc.box.com/s/ohp4ys6b1gv1qa8wxh7infnzw13vjeso

(b)	Import the “pandas” software library. It is used for manipulation and analysis. It offers data structures and operations for manipulating numerical tables and time series.

(c)	Import the numPy package 

(d)	Import the matplot.lib for plotting the graphs

(e)	Read the data from the data set winequality-red.csv

(f)	Next step is to work on the numeric features, to find the top 3 correlated features.

(g)	The correlation is done using the below command

            “corr = numeric_features.corr()”

(h)	Top 3 correlated features are shown based on the highest values.

(i)	Next step is to sort the columns with null values in the data set 

(j)	Null values are deleted from the columns containing it.

(k)	The Columns are displayed with null value as 0 by the help of print function

(l)	It prints the total null values in the data set as 0.

(m)	Build a Linear model as shown below

       # Build a linear model
       y = np.log(train.quality)
       X = data.drop(['quality'], axis=1)

(n)	Split the data into testing part and training part using train_test_split command.

(o)	Creating the Linear Regression Model for the above data set.

(p)	Performing the evaluation on the model and calculating the R2 and RMSE scores for the data set.

(q)	The above data can be visualized in the scatter plot also.

(r)	Below shows the output images as illustrated.

 ![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-5/Output%20Images/winequality_output_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-5/Output%20Images/winequality_output_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-5/Output%20Images/winequality_output_3.png)
 
 
# Video Link: 

https://youtu.be/P9MMHgZ2VAw







