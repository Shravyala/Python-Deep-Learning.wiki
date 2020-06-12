# Lesson-2


In this ICP, we have learnt about the other statements and commands used in python and making use of them while programming.

1.For and while loop statements.

2.Interactive loop and sentinel loop

3.Nested loop

4.Reading from a file in loop

5.Tuples

6.Sets

7.Dictionaries

# Software Requirements:

1. Python version 3
2. Pycharm
3. Anaconda
4. Github

# Objectives of this ICP:

**(a) Write a program, which reads weights (lbs.) of N students into a list and convert these weights to kilograms in a separate list using:**
**1) Loops and**
**2) List comprehensions**
**N: No of students (Read input from user)**

For the above case, python code is written in such a way that:

(a)	Input function is used to take the input from the user to enter the count of the students.

(b)	For loop is used in order to take the input weight (in lbs) based on the count given in the above step.

(c)	Those values are appended to the variable Lbs = [] using “append()” function and printed 

(d)	To perform the operation of converting the lbs to kgs, num value is multiplied by 0.454 and appended to “Kgs = []” and printed to display.

(e)	So, it displays weight in Lbs and weight in Kgs at the output.

(f)	Similarly, list comprehension can also be used to perform this case. For this below command is used.
Kilograms = [num * 0.454 for num in Lbs]

(g)	The final output is shown below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-2/Output%20Images/Lb%20to%20kg%20conversion_output.PNG)
  
**(b) Write a program that returns every other char of a given string starting with first using a function named “string_alternative”**

(a)	“string_alternative” is defined in the main function

(b)	To read the alternative character from the string return function is used. “return[: :2]” will give the alternative character starting from the first one.

(c)	Input from the user is stored in “word”

(d)	“string_alternative” is called to execute the operation and display the output as shown below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-2/Output%20Images/String_alternative%20output.PNG)

 
**(c) Write a python program to find the wordcount in a file for each line and then print the output. Finally store the output back to the file.**

(a)	An input text file “word” is created with the lines 

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-2/Output%20Images/Word%20Count_input%20file.PNG)

(b)	The above text file is opened with the help of “open” command.

(c)	Words are split and for loop is executed to run the word count.

(d)	A list is created with the word and words count as shown in the output display.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-2/Output%20Images/Word%20Count_output%201.PNG)
 
(e) The same is stored back to the another text file with the name “wordcount”.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-2/Output%20Images/Word%20Count_output%202.PNG)
 

# Video Link: 

https://youtu.be/JNNzr3AI0Bo


