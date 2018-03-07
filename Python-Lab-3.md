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

* Linear Discriminant Analysis

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/ldapred.PNG)

* Logistic Regression

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/logistic.PNG)

**2) Implement Support Vector Machine classification using linear and rbf kernels and report their accuracies**

* **Linear Kernel**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/svlinerapred.PNG)

* **RBF Kernel**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/svrbfpred.PNG)

**3) Apply Lemmatization, Tokenization, Bigram on given text file using NLTK**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/nltkoutexpla.png)

**4) Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.**

* **K=1**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/knn1.PNG)

* **K=50**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Python%20Lab%20Assignment%203/Documentation/knn50.PNG)

### Explanation of code with screenshots

* **1) Q1 - LDA**

```
# Importing required modules and datasets from sklearn

from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn.datasets import load_digits

# initializing digit function
digitdata = load_digits()
# retrieving data
data = digitdata.data
# retrieving labels
labels = digitdata.target
# splitting data into train_test_split
X_train, X_test, y_train, y_test = train_test_split(data, labels, test_size=0.2, random_state=42)
#Initializing lda
clf = LinearDiscriminantAnalysis()
#fitting the training data
clf.fit(X_train,y_train)
# predicting for test data
ypred = clf.predict(X_test)
# calculating the accuracy
print("Accuracy: ")
print(accuracy_score(ypred, y_test))
print("Predictions: ")
print(ypred)
```

* In this program I have applied LDA on digits dataset. Given a set of features classifier has to recognize the class of the features from (0-9). This is an multi-class classification problem with 10 classes. We cannot use logistic regression here as logistic regression is good for only binary classification and good for linearly separable data i.e if it has only two classes and it gives binary output i.e 0 or 1 based on the features. Logistic Regression uses sigmoid activation function at the output so the output is restricted between 0 and 1. Linear Discriminant Analysis is good for multi-class classification problems. Even if the data is non linear. But in the above case we can see that the logistic regression has greater accuracy when compared to LDA because sklearn converts the logistic regression into multi class logistic regression when it see multi class labels but the basic logistic regression is an binary classifier which is good for bunary classes.

* **2) Q2 - SVM**

* Linear Kernel

```

# importing required packages and modules
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn.datasets import load_iris

# loading iris dataset
iris = load_iris()
# loading the features
data = iris.data
# loading the target labels
labels = iris.target
# splitting the data into train_test
X_train,X_test,y_train,y_test = train_test_split(data, labels, test_size=0.2, random_state=42)
#Support vector classifier with 'linear' kernel
clf = SVC(kernel='linear')
# fitting the classifier on train data
clf.fit(X_train,y_train)
# predicting using test data
ypred = clf.predict(X_test)
# calculating accuracy
print("Accuracy: ")
print(accuracy_score(ypred, y_test))
print("Predictions: ")
print(ypred)

```

* RBF Kernel
```
# importing required packages and modules
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn.datasets import load_iris

# loading iris dataset
iris = load_iris()
# loading the features
data = iris.data
# loading the target labels
labels = iris.target
# splitting the data into train_test
X_train,X_test,y_train,y_test = train_test_split(data, labels, test_size=0.2, random_state=42)
#Support vector classifier with 'linear' kernel
clf = SVC(kernel='rbf')
# fitting the classifier on train data
clf.fit(X_train,y_train)
# predicting using test data
ypred = clf.predict(X_test)
# calculating accuracy
print("Accuracy: ")
print(accuracy_score(ypred, y_test))
print("Predictions: ")
print(ypred)

```


* In this problem I have used iris dataset for classification. Iris dataset is an three class classification problem and it is a linearly separable data. In the first part of this problem I have used "linear" kernel and got an accuracy of 100%. Also in the second part I have used "rbf" kernel which also resulted in an 100% accuracy. In this case the data is not highly non linear so the accuracy doesn't changed if the data is highly non-linear rbf kernel outperforms the linear kernel. So the rbf kernel produces a highly non-linear boundary. So it is good for data that is not linearly separable.

* **3) Q3 - NLP**

```
# Importing nltk package
import nltk
# importing word_tokenize, word_punct_tokenize and sent_tokenize from nltk
from nltk.tokenize import word_tokenize,wordpunct_tokenize,sent_tokenize
# importing wordnetlammatizer
from nltk.stem import WordNetLemmatizer
# importing ngrams
from nltk import ngrams
# importing counter to count similar elements
from collections import Counter

# initialising lemmatizer
lemmatizer = WordNetLemmatizer()
# opening test file as f
with open('001.txt') as f:
    # striping trailing and leading white spaces
    lines = [line.rstrip('\n') for line in f]
    print("Sent Tokenizer: ")
    for line in lines:
        # tokenizing sentences
        print(sent_tokenize(line))
    print("Word Tokenizer: ")
    for line in lines:
        # tokenizing words
        li = [word_tokenize(t) for t in sent_tokenize(line)]
        print(li)
    print("Lemmatization: ")
    for i in range(len(li)):
        for j in range(len(li[i])):
            # performing lemmatization on words
            print(lemmatizer.lemmatize(li[i][j]), end=" ")
    print("\nBi-grams")
    bigr = []
    for line in lines:
        words = word_tokenize(line)
        # storing bigrams
        grams = ngrams(words, 2)
        for w in grams:
            bigr.append(w)
        print(bigr)
    print("Word Frequency bigram: ")
    # counting similar bigrams
    print(Counter(elem for elem in bigr))
    freqw = [['in','the'],['tree','.'],['Christmas', 'tree'],['can', 'receive']]
    setli = []
    # printing the sentences thta have the most frequently occurred bigrams
    print("Concatenated sentence with most frequent bigrams: ")
    for line in lines:
        wrep = sent_tokenize(line)
    for i in range(len(wrep)):
        for lis in freqw:
            if lis[0] in wrep[i] and lis[1] in wrep[i]:
                setli.append(wrep[i])
    print(*list(set(setli)))
```

* In this problem I have used a sample text file and applied NLP tasks on the text file using NLTK package. In the first part I have tokenized the sentence using sentence_tokenize function and in the second part I have used word_tokenize words in a given sentence. In the third part i have used ngrams to split the file into bigrams and after that I have count the frequency of the bigrams and concatenated sentences that has the given bigrams.

* **4) Q4 - KNN**

```

# importing necessary packages and modules
from sklearn import neighbors, datasets
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score

# loading iris dataset
iris = datasets.load_iris()

# loading features
data = iris.data
# loading target labels
labels = iris.target

#splitting data into train and test
train_X,test_X,train_y,test_y = train_test_split(data,labels,test_size=0.2,random_state=42)

# loading KNN estimator
clf = neighbors.KNeighborsClassifier(n_neighbors=1)
# fitting training data
clf.fit(train_X, train_y)
# predicting on test data
ypred = clf.predict(test_X)
# calculating accuracy
print("Accuracy: ")
print(accuracy_score(ypred,test_y))
print("Predictions: ")
print(ypred)

```

* In this problem I have used KNN Algorithm. KNN Algorithm is good for any type of classification problem because of it predictive power and easy output interpretation. How KNN works is that it has a parameter K. If k is 3 it draws circle around the point such that exactly three points are in the circle and then it takes the majority vote and assigns to the class that has the majority. When k is 1 the point itself is the one that fits in the circle so accuracy will be always 100% if the k is very high like 50 then it almost surrounds every possible datapoints and tend to less accuracy. So best value of K can be found out by using validation set.


### Deployment

* Written python code in Pycharm ide
* Imported few modules like sklearn, NLTK
* Ran the programs from ide and produced output in the console


### Limitations:
* Restricted to few datasets

### References:
* https://www.stackoverflow.com

