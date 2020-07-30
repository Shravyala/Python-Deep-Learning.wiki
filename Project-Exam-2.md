# Project Exam-2 Execution Report

# Introduction:

During the Deep learning lecture, we have learnt about key things mentioned below:

• What is deep learning

• Applications of deep learning and how it works

• Introduction to Keras Library and its basic operations.

• Neural Network

• Backpropagation

• Gradient Descent (Optimization Algorithm)

• Cost/Loss Functions

• Activation Function

• Linear Regression

• Cost/Loss Functions

• Learning Rate

• What is word embedding, types of ANNs and Recurrent Neural Network.

• Convolutional Neural Network, image classification with CNN

• Difference between FNN and RNN, what is RNN and LSTM.

• Basics of Autoencoders

• Role of Autoencoders in unsupervised learning

• Types of Autoencoders

This report illustrates how each task is performed such as way of approach, techniques applied, coding and executing the output. Every task detail is elaborated in the below sections.

# Team members:

1. Rajashekar Reddy Vemula (Class ID:47)

2. Shravyala Keesari (Class ID:22)

3. Sai Krishna Reddy Katta (Class ID:21)

4. Ashish Sharma (Class ID:44)


# Approaches/Methods:

We have used deep learning techniques to solve these problems.

# Work Division:

We have divided the task in such a way that one person one question and then we clubbed all ours tasks together into one single source file, a video explaining each code, a detailed report of execution.

# Task 3:
**Implement image classification with CNN model, using one of the below datasets:**

**https://www.kaggle.com/slothkong/10-monkey-species**

**https://www.kaggle.com/prasunroy/natural-images**

**a. Report your classification result with and without doing scaling**

**b. Save the model and then predict on one of the test data. Report the prediction and check if it has been predicted correctly or not**

**Source Code:**

Here we have considered monkey species data set. CNN model is applied and save. 4 test images are predicted, and prediction correctly shows the image belong to the specific group. Model performance is evaluated by reporting the loss and accuracy with scaling and without scaling. Below is the source code for this program. Scaling factor is removed from the same code for evaluating the model without scaling.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_1%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_2%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_3%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_4%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_5%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_6%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_7%20(with%20Scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Code%20part_8%20(with%20Scaling).PNG)

**Output images are shown below:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_1(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_2(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_3(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_4(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_5(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_6(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_7(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_8(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_9(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_10(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_11(with%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/With%20Scaling/Output_12(with%20scaling).PNG)

**Output of model without scaling is shown below:**

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/Without%20Scaling/Output_9(without%20scaling).PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q3/Without%20Scaling/Output_7(without%20scaling).PNG)


# Task 4:

**The purpose of this question is to learn about text generation.  Use New York Times Comments and Headlines to train a text generation language model which can be used to generate News Headlines**

**a. Pass a sample headline or word to the model and predict the generated headline**

**Code:**

In this task, we have used the dataset of New York Times Comments and Headlines to train a text generation language model which can be used to generate News Headlines.

1.	As the first step, we need to import the required libraries

2.	Load the dataset of news headlines

3.	In dataset preparation step, we will first perform text cleaning of the data which includes removal of punctuations and lower casing all the words.

4.	The next step is Tokenization. Tokenization is a process of extracting tokens (terms / words) from a corpus. Python’s library Keras has inbuilt model for tokenization which can be used to obtain the tokens and their index in the corpus. After this step, every text document in the dataset is converted into sequence of tokens.

5.	Now that we have generated a data-set which contains sequence of tokens, it is possible that different sequences have different lengths. Before starting training the model, we need to pad the sequences and make their lengths equal. We can use pad_sequence function of Keras for this purpose. To input this data into a learning model, we need to create predictors and label. We will create N-grams sequence as predictors and the next word of the N-gram as label.

6.	Now we can obtain the input vector X and the label vector Y which can be used for the training purposes. We will run this model for total 100 epochs. Train the model.

7.	Write the function to predict the next word based on the input words (or seed text). We will first tokenize the seed text, pad the sequences and pass into the trained model to get predicted word. The multiple predicted words can be appended together to get predicted sequence.

8.	Below code shows the step by step output.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_1.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_2.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_3.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_4.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_5.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_6.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_7.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/Project%20Exam-2/Ouput%20images/Q4/Image_8.PNG)

# Task 5:

**Apply Autoencoder on the Cifar_10dataset and then pass the result of Autoencoder to CNN or LSTM or three layers model to classify data.**

**a. Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)**

**b. Compare the result of both approach**

**Code:**



# Data Sets:

The data sets used for performing the above tasks are provided in the below links.

Task 1 Data Set: https://umkc.app.box.com/s/nfaji3a8c86yfy5f4f9pzidmurvj82dz

Task 2 Data Set: https://umkc.app.box.com/s/qhtpjz7hdb8vdzmwscp7alvs6ilt0zf2

Task 3 Data Set: https://www.kaggle.com/slothkong/10-monkey-species

Task 4 Data Set: https://umkc.app.box.com/s/v9d6l40pmqsu4x4h6edhvgxx8yn8h47d

Task 5 Data Set: Cifar-10 data set

# Parameters:

There were not any strict parameters for these tasks. We have followed the instructions as stated in the tasks and performed accordingly.

# Evaluations and Discussions:

After discussions with team members, tasks are shared among us for execution. After final execution of all the programs, we discussed about the approaches and methods followed in developing the code and getting the necessary output. Each task execution is briefed in the below video link.


# Conclusion:

As stated in the objectives, we have successfully implemented all the tasks using the required methods. We have deployed the techniques which are learnt in the deep learning classes. Verified the results for each task and shared the lessons learnt among the team members. 


