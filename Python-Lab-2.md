**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Finding the books from the dictionary in the range given by user. 
* Display contact by name, Display contact by number, Edit contact by name, Exit 
* Student Enrollment System
* Finding the most frequent item/value in the vector list.

**Features**
* Finding the books user can buy within specified range given by user
* User can get a contact by name, number or email
* Student enrollment system
* User's can find most frequent element from the array

**Configuration:**
* Pycharm <br />
* Python 3.6.1 <br />
* Numpy

### Screenshots
**1) Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user.**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q1.PNG)

**2) With any given number n,  In any mobile , there is contact list. Create a list of contacts and then prompt the user to do the following:** 
**a) Display contact by name** <br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q2-1.PNG)

**b) Display contact by number** <br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q2-2.PNG)

**c) Edit contact by name** <br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q2-3.PNG)

**d) Exit** 

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q2-4.PNG)

**3) Student Enrollment System**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code1.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code2.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code3.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code4PNG.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3output.PNG)

**4) Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list.**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q4.PNG)

### Explanation using code snippets

* **Q1)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q1.PNG)

In this program initially I have created a dictionary with keys as book name and values as their respective values. In the next two lines of the code I am asking user to input the range of prices. After that a for loop to loop over the keys in the dictionary and comparing their prices and printing the books within the price range specified by the user.

* **Q2)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q2code1.PNG)

In this code we are first creating a list of contacts as dictionaries with keys name, age and email. For the first case we are taking name as input from the user to print the respective contact of the user and we are taking the name searching for each contact the corresponding name and printing the contact if it matches. For the second case we are fetching the contact of the user by the number we are doing the same comparisons. For the third case we are taking contact from the user printing the contact and asking user to give a number to edit the corresponding contact number of the user. Finally, we have exit condition to come out of the loop.

* **Q3)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code12.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code22.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code32.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3code222.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q3output.PNG)

In this program I have declared 6 classes as shown in the above screenshots and every class is declared with an __init__ constructor and self keyword. Each class I have declared atleast two methods so that the objects can access the methods. In the above program we can see that I have used inheritance where student class inherits system class and so on. I have also used multiple inheritance in the grad class which inherits both system and student. I have also used "super" twice in two classes. I have also declared a private data member "__idnum" which can only be accessed by the student class. Also I have created instances of all classes as shown in the last screenshot.


* **Q4)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%202/Documentation/q4.PNG)

In this program we are first importing numpy package later we are creating an random int array with size 15 and numbers must be between 0-15. After that I am printing the generated array and counting the repeated elements using bincount and after that using argmax function on the bincount output. Then printing the most frequent element in the array.

### Deployment
* Written python code in Pycharm ide
* Imported few modules like Numpy
* Ran the programs from ide and produced output in the console

### Limitations

* Student Enrollment system can be extended with more features

### References
* https://www.stackoverflow.com
* http://www.numpy.org/







