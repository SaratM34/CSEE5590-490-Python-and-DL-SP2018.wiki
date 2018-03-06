**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Perform LDA on a dataset and compare it with Logistic Regression
* Perform SVM on chosen dataset using linear and rbf kernel and compare the accuracies if any
* Perform NLP tasks on a text file by tokenizing, lemmatization, ngrams
* Report summary on KNN Algorithm and what happens if we change K

**Features**
* Predict using LDA
* Predict data by using support vector machines with different kernels
* Apply NLP tasks on given text file
* KNN Algorithm features and Applications

**Configuration:**
* Pycharm <br />
* Python 3.6.1 <br />
* NLTK <br />

### Screenshots

**1) Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis.**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/lda.PNG)

**2) Implement Support Vector Machine classification using linear and rbf kernels and report their accuracies**

* **Linear Kernel**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/svmlinear.PNG)

* **RBF Kernel**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/svmrbf.PNG)

**3) Apply Lemmatization, Tokenization, Bigram on given text file using NLTK**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/nltkoutexpla.png)

**4) Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.**

* **K=1**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/knn1.PNG)

* **K=50**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/knn50.PNG)

### Explanation of code with screenshots

* **1) Q1 - LDA**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/ldacode.PNG)

* In this program I have applied LDA on digits dataset. Given a set of features classifier has to recognize the class of the features from (0-9). This is an multi-class classification problem with 10 classes. We cannot use logistic regression here as logistic regression is good for only binary classification i.e if it has only two classes and it gives binary output i.e 0 or 1 based on the features. Logistic Regression uses sigmoid activation function at the output so the output is restricted between 0 and 1. Linear Discriminant Analysis is good for multi-class classification problems.

* **2) Q2 - SVM**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/svmlinearcode.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/svmrbfcode.PNG)

* **3) Q3 - NLP**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/nltkp1.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/nltkp2.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/nltkoutexpla.png)

* **4) Q4 - KNN**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/knn1.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/knn50.PNG)


### Deployment

* Written python code in Pycharm ide
* Imported few modules like sklearn, NLTK
* Ran the programs from ide and produced output in the console


### Limitations:
* Restricted to few datasets

### References:
* https://www.stackoverflow.com

