# Lesson-9 (Neural Networks)

In this ICP, we have learnt about the following things:

1.	Neural Network

2.	Backpropagation

3.	Gradient Descent (Optimization Algorithm)

4.	Cost/Loss Functions

5.	Activation Function

6.	Linear Regression 

7.	Cost/Loss Functions

8.	Learning Rate

# Software Requirements:

1.	Python version 3

2.	Pycharm

3.	Keras and Tensorflow installed

4.	Anaconda

5.	Github

# Objectives of this ICP:

**1. Using the history object in the source code, plot the loss and accuracy for both training data and validation data.**

**2. Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data**

(a)	For the above case, we have the source code in the below mentioned link.

        https://umkc.box.com/s/10nrlk6216fncengv7qxbbw5o9vgc3hs
 
(b)	In the above source code, Image Classification is performed on the handwritten digits data set.

(c)	Importing the necessary libraries

(d)	Reading the data 

(e)	Splitting the MINST dataset into both training and test data.

(f)	Printing the output of training image

(g)	Converting image of shape 28*28 to 784 dimensional and it is fed into the network as a single feature. This is done both for the training and test data.

(h)	Converting the data to float.

(i)	Scaling the data to make sure that each is in the range between 0 and 1.

(j)	Converting the train and test labels to categorical variables.

(k)	Initializing the deep learning sequential model.

(l)	Initial layer is activation: Relu and No of neurons are 512

(m)	2nd activation layer - Relu , No of neurons are 512

(n)	final layer is softmax layer and No of neurons are 10.

(o)	Loss function used is categorical_crossentropy, metric used is accuracy, batch size is 256 and no of epochs is 20

(p)	Plotting the graphs of accuracy and loss for both training and validation data.

(q)	Plotting the one of the images from the test data and then performing the inferencing to check the prediction of the plotted image. It is been predicted as number “4”

**Below is the Source Code for above program.**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Code%20Part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Code%20Part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Code%20Part%203.PNG)

**Below are the output images:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output_4.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output_5.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output_6.PNG)

**Below is the link for the complete output.**

https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(1)%20%26%20(2)_Output.txt

**3. We had used 2 hidden layers and relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens**

(a) In the same code we are changing the hidden layers and activation to tanh or sigmoid 

**creating network**

model = Sequential()

model.add(Dense(512, activation='relu', input_shape=(dimData,)))

model.add(Dense(512, activation='relu'))

**Adding more dense layers**

model.add(Dense(252, activation='tanh'))

model.add(Dense(400, activation='sigmoid'))

model.add(Dense(10, activation='softmax'))

(b) The accuracy and loss values are changed. Graphs are also plotted for them.

**Below is the source code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Code%20Part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Code%20Part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Code%20Part%203.PNG)
  
**The output images are shown below:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Output%204.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Output%203.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Output%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Output%201.PNG)

Below is the link for complete output.

https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(3)_Output.txt

**4. Run the same code without scaling the images, how the accuracy changes?**

Once we removed the scaling, we can see the variable difference in the accuracy and loss as well. It is always advisable to scale the data.

**Below is the source code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Code%20Part%201.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Code%20Part%202.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Code%20Part%203.PNG)
 
**Below are the output images:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Output%201.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Output%205.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Output%204.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Output%203.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Output%202.png)

Below is the link for complete output

https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/ICP-9%20(4)_Output.txt
 
In the above case hidden layers are added, if these hidden layers are removed, the accuracy is changed.

**Below is the source code:**

**creating network**

model = Sequential()

model.add(Dense(512, activation='relu', input_shape=(dimData,)))

model.add(Dense(512, activation='relu'))

model.add(Dense(10, activation='softmax'))

**The output is as shown below:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/Scaling%20without%20additional%20dense%20layer_Output%204.png) 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/Scaling%20without%20additional%20dense%20layer_Output%203.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/Scaling%20without%20additional%20dense%20layer_Output%202.png)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/Scaling%20without%20additional%20dense%20layer_Output%201.png)

Below is the link for complete output.

https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-9/Output%20Images/Scaling%20without%20additional%20dense%20layer_Output.txt
 

# Video Link: 

https://youtu.be/Y9sczggG6gw








