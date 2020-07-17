# Lesson-11 (CNN)

In this ICP, we have learnt about Convolutional Neural Network, image classification with CNN

# Software Requirements:

1.	Python version 3 or Google Colab

2.	Pycharm

3.	Keras and Tensorflow installed

4.	Anaconda

5.	Github

# Objectives of this ICP:

**1. Follow the instruction below and then report how the performance changed.(apply all at once)**

**• Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Max Pool layer with size 2×2.**

**•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Max Pool layer with size 2×2.**

**•	Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.**

**•	Max Pool layer with size 2×2.**

**•	Flatten layer.**

**•	Dropout layer at 20%.**

**•	Fully connected layer with 1024 units and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Fully connected layer with 512 units and a rectifier activation function.**

**•	Dropout layer at 20%.**

**•	Fully connected output layer with 10 units and a Softmax activation function**

**Did the performance change?**

**2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not**

**3. Visualize Loss and Accuracy using the history object**

**Bonus Question**

**Program the question 2 using the saved model (.h5 model)**

1.	Here the source code used is image_classification. It is available in the below link

        https://umkc.box.com/s/0jkz2eljon8v374xgy1f6b4ooni0bx3t

2.	The given code is executed in google colab to find the accuracy of the model.

3.	Below is the source code mentioned.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Code%20Part_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Code%20Part_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Code%20Part_3.PNG)

The model is saved as model1.h5.  Accuracy value is predicted as 71.03%

Loss and accuracy are plotted at the output.

Output Images:

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Output_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Output_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Output_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11_Output_4.PNG)
 
Now the above code is provided with the additional parameters as mentioned in the question.

Below are the steps followed:

1.	Importing the necessary libraries

2.	Reading the data

3.	Data Pre-processing

4.	Converting into float type and dividing it by 255to normalize the data.

5.	Converting the categorical data to numerical data.

6.	Initializing the deep learning sequential model.

7.	Adding below layers to the existing model

8.	Adding Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3

9.	Adding dropout layer 0.2

10.	Adding Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3

11.	Adding MaxPooling2D layer of pool size (2,2)

12.	Flatting the layer

13.	No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2

14.	No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2

15.	Adding a final layer of softmax to generate the predicted outputs.

16.	No of epochs were given is 2, as per the system configurations constrains.

17.	The loss function used is categorical_crossentropy and LR is 0.01, a metric used is accuracy

18.	Accuracy has increased from 71% to 79%.

19.	Below is the source code.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Code%20Part_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Code%20Part_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Code%20Part_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Code%20Part_4.PNG)
 
The above model is saved as model2.h5

Below are the output images.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Output_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Output_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Output_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Output_4.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Output_5.PNG)
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(1)_Output_6.PNG)
 
A sample of 4 images are predicted from the test data and predicted value is printed at the output. For this we can either consider model1 or model2. In both the models the output images predicted are almost same. I have considered model1 for prediction.

Below is the source code for prediction. Rest of the code remains the same from previous.
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(2)_Code%20Part_1.PNG) 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/ICP-11%20(2)_Code%20Part_2.PNG)

Below are the output images predicted.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/Prediction%20Image_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/Prediction%20Image_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/Prediction%20Image_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/Prediction%20Image_4.PNG)

Below are the links for complete output on both models.

Model 1: https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/complete%20output%20on%20model%201.rtf

Model 2: https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-11/Output%20Images/complete%20output%20on%20model%202.rtf
   

**Conclusion:** Using CNN technique, image classification is performed.

# Video Link: 

https://youtu.be/qLKH7Ty9Tvs










