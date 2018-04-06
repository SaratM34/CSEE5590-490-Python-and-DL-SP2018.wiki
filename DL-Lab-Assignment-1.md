**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Perform Logistic Regression using Tensorflow
* Show the graph using tensorboard
* Change the hyperparameters and compare the results

**Features**
* Predict using Logistic Regression
* Visualize the graph
* Ability to change hyperparameters

**Configuration:**
* Pycharm <br />
* Jupyter Notebook <br />
* Python 3.6.1 <br />
* TensorFlow <br />

### Screenshots

**Importing Packages**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/importpackages.PNG)

**Preprocessing data**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/preprocessingdata.PNG)

**Initializing placeholders to feed data during running the session**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/placehoders.PNG)

**Defining Loss Function and Optimizer**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/loss.PNG)

**Training the model for 500 iteration**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/train.PNG)

**Predict function to predict given image**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/predict.PNG)

**Predicting whether cat or not cat**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/catpredict.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/dogpredict.PNG)

**Tensorboard**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/tensorboard.PNG)

### Explanation with code snippets

**Importing Packages**

Importing necessary required by the model. Tensorflow to build the model and train it. lr_utils is an function i.e used to load the dataset. The dataset has cat images and other non cat images with cats labelled "1" and non-cats labelled as "0". Numpy to reshape the data to required format. Matplotlib for plotting.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/importpackages.PNG)

**Preprocessing data**

Data Preprocessing is very important and here we are preprocessing the data by dividing the data by the largest pixel value i.e 255 and also here we are storing the number of examples we have and also the number of features and reshaping tht data into correct format.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/preprocessingdata.PNG)

**Initializing placeholders to feed data during running the session**

In this part I am initializing the placeholder for input and target and also initializing weights and biases of required shape for the model

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/placehoders.PNG)

**Defining Loss Function and Optimizer**

In this part I am defining the logistic loss function which is predefined by tensorflow where logits are the outputs predicted by model in each iteration and labels are the true labels and also I am using gradient descent optimizer with a learning rate of 0.0001 and minimizing the loss.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/loss.PNG)

**Training the model for 500 iteration**

Here I initialized the session and a for loop to train the model for 500 iterations and printing the cost for every 100 iterations finally i am saving the trained parameters or weights so later i can use them to predict my own images that are not part of the training data.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/train.PNG)

**Predict function to predict given image**

This is the predict where i feed my own image and stored parameters to predict the image and return to calling function.

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/predict.PNG)

**Predicting whether cat or not cat**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/catpredict.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/dogpredict.PNG)

**Tensorboard**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/tensorboard.PNG)

