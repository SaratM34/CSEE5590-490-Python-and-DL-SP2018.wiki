**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Python Program for Validating a Password
* Python function to print middle, longest word and to reverse a sentence
* Python program to find triplets that have sum zero
* Python program to find students attending both python and web class and students not common in both cases

**Features**
* Restricting users to use secure passwords
* Users can easily reversing sentence, finding longest and middle words with ease
* Users can easily find triplets that sums to zero
* Teachers or School can easliy find students common not common in different classes

**Configuration:**
* Pycharm <br />
* Python 3.6.1 <br />

### Screenshots

**1) For any web application login, the user password need to be validated against database rules. For My UMKC web application following are the criteria for valid password: <br />**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1code.PNG)

**a) The password length should be in range 6-16 characters** <br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1length.PNG)

**b) Should have atleast one number**<br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1number.PNG)

**c) Should have atleast  one special character in [$@!*]**<br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1symbol.PNG)

**d) Should have atleast  one lowercase and atleast  one uppercase character.**<br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1lower.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1upper.PNG)

**Result:**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1result.PNG)

**2) Write a Python function that accepts a sentence of words from user and display the following:<br />**

**a) Middle word**<br />
**b) Longest word in the sentence**<br />
**c) Reverse all the words in sentence**<br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q2input.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q2output.PNG)


**3) Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.** <br />

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q3.PNG)

**4) Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”.Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print it.**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q4.PNG)

### Explaination using code snippets
* **Q1)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q1code.PNG)

In this code first I am checking condition for length of the password if condition not satisfied we go to else block ask user to enter password again. then I am checking for symbols if not ask user to enter again; after that I am checking for atleast one lowercase and uppercase letter else asking user to re-enter password; later I am checking for atleast one number else asking user to re-enter the password; finally if all the conditions are satisfies saving the password.

* **Q2)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q2snipp1.PNG)

In this block I am printing the middle word of the sentence by indexing the list at the middle by taking half of the length of the list by len(list)//2.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q2snipp2.png)

In this block I am traversing through the list using for loop and for each item in the list I am calculating the length of each string and adding it to another list (list2) after traversing I am taking the index of max element from the list2 and printing out the word at that index in list1.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q2snipp3.png)

In this block of code I am taking each item in the list reversing it and printing to console.

* **Q3)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q3snipp.PNG)

Here I am running the for loop three times at each iteration I am taking a triplet from the list such that their indexes are not equal i.e same number is not taken in a triplet twice then summing the elements in the triplet checking whether is sum is zero and if true printing them.

* **Q4)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q4snippp1.png)

Here In this block of code I have a for loop to iter through the list of pystudents and taking a item from pystudents and comparing with students in web if yesthen they are common in both classses and printing them.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%201/Documentation/q4snippp2.png)

Here In this block I have two for loops and two if statements one for checking students not common in web and another to checking students not common in python thereby printing students not common in both the classes.

### Deployment

* Written python code in Pycharm ide
* Imported few modules like string
* Ran the programs from ide and produced output in the console


### Limitations:
* None

### References:
* https://www.stackoverflow.com
