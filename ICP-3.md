# Lesson-3

In this lesson, we have learnt about the following concepts and making use of them in programming the below tasks.

1. Classes

2. Object Oriented Concepts

3. Instances

4. Init

5. self

6. Private, Protected, Public

7. Inheritance

8. Scientific Python

9. Numpy Package

10. Web scraping

# Software Requirements:

1. Python version 3
2. Pycharm
3. Anaconda
4. Github

# Objectives of this ICP:

**(1) Create a class Employee and then do the following**

**•	Create a data member to count the number of Employees**

**•	Create a constructor to initialize name, family, salary, department**

**•	Create a function to average salary**

**•	Create a Fulltime Employee class and it should inherit the properties of Employee class**

**•	Create the instances of Fulltime Employee class and Employee class and call their member functions.**

For the above case, python code is written in such a way that:

(a)	A Class is defined with the name “Employee”

(b)	Data members are created to count the no of employees and total salary of them

           numofEmp = 0

       total_salary = 0

(c)	A constructor is created to initialise the information of the employees such as name, family, salary, department.

(d)	Function “avg_sal” is created to calculate the average salary of the employees.

(e)	Function is defined to display the information of the employees with “def display(self):”

(f)	Now a class “FulltimeEmployee” is created and inherited the data of the main class Employee.

(g)	2 Instances are created in each of the class

(h)	Employee information and calculated average salary are displayed with print function

(i)	Hence the resultant output is displayed below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-3/Output%20Images/Employee_Output.PNG)
 
**(2) Web scraping**

**Write a simple program that parse a Wiki page **

**mentioned below and follow the instructions:**

**https://en.wikipedia.org/wiki/Deep_learning**

**•	Print out the title of the page**

**•	Find all the links in the page (‘a’ tag)**

**•	Iterate over each tag(above) then return the link using attribute "href" using get**

**•	Save all the links in the file**

(a)	Web Scraping is a computer software technique for extracting information from websites

(b)	It take’s URL’s to scrap the data 

(c)	It transforms the unstructured data (HTML format) on the web into structured data.

(d)	“BeautifulSoup” library is used for extracting data from html and xml files

(e)	In this program, the “BeatifulSoup” library is imported first to extract the data from the given website https://en.wikipedia.org/wiki/Deep_learning

(f)	“html.parser” is used to parse the content from the website.

(g)	The title of the web page is printed

(h)	All the links in the page are found using the ‘a’ tag which gives all the hyperlinks

(i)	‘href’ attribute indicates the link destination and is printed at the output.

(j)	All the links are saved in the file “destination.txt”

(k)	Hence the resultant output is shown below.

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-3/Output%20Images/Web%20Scraping_Output.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-3/Output%20Images/Web%20Scraping_Output_file.PNG)

![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-3/Output%20Images/Web%20Scraping_Output_stored%20file.PNG)
 
**(3) Numpy**

**Using NumPy create random vector of size 20 having only Integers in the range 1-20.**

**Then reshape the array to 4 by 5**

**Then replace the max in each row by 0 (axis=1)**

**(you can NOT implement it via for loop. You need to use np.where, reshape)**

(a)	First ensure that “numpy” package is installed of latest version.

(b)	“NumPy” is very useful for N-dimensional array objects.

(c)	Numpy is imported first and later the array is defined with 20 float values which ranges from 1 to 20.

(d)	Array is printed

(e)	Next the array size is reshaped to 4:5 which means it rearranges the values from the above list to 4 rows and 5 columns.

(f)	The highest or max value in each row is replaced with “0” using the below command

y = np.where(x == np.amax(x, axis=1, keepdims=True), 0, x)

(g)	Hence the resultant output is shown below.
 
![](https://github.com/Shravyala/Python-Deep-Learning/blob/master/ICP-3/Output%20Images/Numpy_Output.PNG)


# Video Link: 

https://youtu.be/htiaa1VpDJY



