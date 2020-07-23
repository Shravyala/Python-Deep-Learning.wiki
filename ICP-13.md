# Lesson-13 (Auto Encoders)

In this ICP, we have learnt about 

1. Basics of Autoencoders

2. Role of Autoencoders in unsupervised learning

3. Types of Autoencoders 

4. Use case: Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image 

5. Use case: Stacked autoencoder

# Software Requirements:

1.	Python version 3 or Google Colab

2.	Pycharm

3.	Keras and Tensorflow installed

4.	Anaconda

5.	Github


# Objectives of this ICP:

**1. Add one more hidden layer to autoencoder**

**2. Do the prediction on the test data and then visualize one of the reconstructed versions of that test data. Also, visualize the same test data before reconstruction using Matplotlib**

**4. plot loss and accuracy using the history object**

1.	Below is the link for source code.

        https://umkc.box.com/s/l8ur55nwzrcs8ligh6fqm5yfmg0ea7ov

2.	Import the necessary libraries

3.	Accessing and Reading the dataset.

4.	Data pre-processing
 
5.	Adding the hidden layer on both sides

6.	Fitting the model

7.	Visualizing the images

8.	Plotting the graphs for loss and accuracy.

**Below is the source code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_code%20part_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_code%20part_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_code%20part_3.PNG)
 
**Output images are shown below:**
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_Ouput_1.PNG) 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_Ouput_2.PNG)
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_Ouput_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(1)%2C%20(2)%2C%20(4)_add%20hidden%20layer%2C%20prediction%2C%20visualisation%2C%20plotting_Ouput_4.PNG)
 
**3. Repeat the question 2 on the denoisening autoencoder**

For this the denoising autoencoder source code is considered. The noise factor of 0.5 is added to it. Visualization is performed on original, reconstructed, and noisy images.

**Below is the source code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Code%20part_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Code%20part_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Code%20part_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Code%20part_4.PNG)
 
**Output images are shown below:**
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Output_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Output_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Output_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/ICP-13%20(3)_Output_4.PNG)
 
**Bonus question**

**1.Visualize the compressed version of the input data in the middle layer**

To the autoencoder source code, visualization is performed on one input data of compressed version in the middle layer.

**Below is the source code:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/Bonus%20question_code%20part_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/Bonus%20question_code%20part_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/Bonus%20question_code%20part_3.PNG)
 
**The output images are shown below:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/Bonus%20question_output_1.PNG)

Compressed Image

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-13/Output%20Images/Bonus%20question_output_2.PNG)

# Conclusion: 

With autoencoders image reconstruction is done.


# Video Link: 

https://youtu.be/DCII3KnZx6M







