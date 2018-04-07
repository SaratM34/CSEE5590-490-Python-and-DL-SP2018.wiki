**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Perform Logistic Regression using Tensorflow
* Show the graph using tensorboard
* Change the hyperparameters and compare the results

**Approaches/Methods**
* Implementing Logistic Regression using Tensorflow
* Visualize the graph using tensorboard
* Ability to change hyperparameters

**Workflow**
* Loaded the dataset
* Preprocessing dataset
* Initializing paramters
* Defining loss and optimization function
* Initiating session graph and performing training

**Configuration:**
* Pycharm <br />
* Jupyter Notebook <br />
* Python 3.6.1 <br />
* TensorFlow <br />

**Datasets**
* Cat images dataset contains cat images and non cat images. Our goal to predict whether given image is cat or not-cat.

**Parameters**
* Randomly initialized parameters of required shape using tf.random_normal() and initialized biases to zero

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

**Hyperparameter Tuning(Learning rate)**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/lr60.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/lr65.PNG)

**Tensorboard**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/tensorboard.PNG)

### Evaluation and Discussion
**Importing Packages**

Importing necessary required by the model. Tensorflow to build the model and train it. lr_utils is an function i.e used to load the dataset. The dataset has cat images and other non cat images with cats labelled "1" and non-cats labelled as "0". Numpy to reshape the data to required format. Matplotlib for plotting.

```python
# Importing necessary packages
import tensorflow as tf
import numpy as np
from lr_utils import load_dataset
import matplotlib.pyplot as plt

%matplotlib inline

```

**Preprocessing data**

Data Preprocessing is very important and here we are preprocessing the data by dividing the data by the largest pixel value i.e 255 and also here we are storing the number of examples we have and also the number of features and reshaping tht data into correct format.

```python
# Loading the training data
train_set_x_orig, train_set_y_orig, test_set_x_orig, test_set_y_orig, classes = load_dataset()
train_set_x_orig.shape
# Assigning number of training examples, number of features to corresponding variables
m_train = train_set_x_orig.shape[0]
m_test = test_set_x_orig.shape[0]
num_px = train_set_x_orig.shape[1]
# Reshaping the training set to be able to fit the model
train_x_flat = train_set_x_orig.reshape(train_set_x_orig.shape[0],-1).T
test_x_flat = test_set_x_orig.reshape(test_set_x_orig.shape[0],-1).T# Preprocessing the data
train_x = train_x_flat/255.
test_x = test_x_flat/255.
```

**Initializing placeholders to feed data during running the session**

In this part I am initializing the placeholder for input and target and also initializing weights and biases of required shape for the model

```python
# Declaring X, y placeholder variables so that they can be fit during running the session
X = tf.placeholder(tf.float32, shape=[12288,None])
y = tf.placeholder(tf.float32, shape=[1,None])

# Setting seed so that everytime we run it generates same random numbers
tf.set_random_seed(1)
# Initializing weights and biases
W = tf.Variable(tf.random_normal([1,12288],stddev=0.35))
b = 0
```

**Defining Loss Function and Optimizer**

In this part I am defining the logistic loss function which is predefined by tensorflow where logits are the outputs predicted by model in each iteration and labels are the true labels and also I am using gradient descent optimizer with a learning rate of 0.0001 and minimizing the loss.

```python
# Defining Activation function
Z = tf.sigmoid(tf.add(tf.matmul(W,X),b))

# Defining Logistic Loss function
loss = tf.reduce_mean(tf.nn.sigmoid_cross_entropy_with_logits(logits=Z, labels=y))

# Defining the gradient descent optimizer
opt = tf.train.GradientDescentOptimizer(learning_rate=0.0001).minimize(loss)
```

**Training the model for 500 iteration**

Here I initialized the session and a for loop to train the model for 500 iterations and printing the cost for every 100 iterations finally i am saving the trained parameters or weights so later i can use them to predict my own images that are not part of the training data.

```python
init = tf.global_variables_initializer()
# Opening the session
with tf.Session() as sess:
    sess.run(init)
    # Initializing writer to save the graph
    writer = tf.summary.FileWriter('./graphs/logistic_reg', sess.graph)
    
    # Training the model for 500 iterations
    for i in range(500):
        _,cost = sess.run([opt,loss], feed_dict={X:train_x,y:train_set_y_orig})
        # Printing cost for every 10 epochs
        if i%100==0:
            print("Cost in Epoch-"+ str(i)+": "+str(cost))
    
    # Closing writer
    writer.close()
    # Saving the trained parameters
    parameters = sess.run(W,b)
    
# Printing accuracy
y_pred = predict(train_x,parameters)
print("train accuracy: {} %".format(100 - np.mean(np.abs(y_pred - train_set_y_orig)) * 100))
```

**Predict function to predict given image**

This is the predict where i feed my own image and stored parameters to predict the image and return to calling function.

```python
# Function to predict
def predict(X, parameters):
    
    parameters = tf.convert_to_tensor(parameters)
    
    x = tf.placeholder(tf.float64, [12288, 1])
    
    z = tf.sigmoid(tf.matmul(parameters,x))
    
    sess = tf.Session()
    prediction = sess.run(z, feed_dict = {x: X})
        
    return prediction
```

**Predicting whether cat or not cat**

```python
# Importing packages to get input image to be predicted and preprocess it to shape the algorithm expects
import scipy
from PIL import Image
from scipy import ndimage

# Input image to predict
my_image = "dog.jpg"

fname = my_image
image = np.array(ndimage.imread(fname, flatten=False))
my_image = scipy.misc.imresize(image, size=(64,64)).reshape((1, 64*64*3)).T
my_image = my_image/255.
parameters = tf.cast(parameters, tf.float64)
# Calling predict function
my_image_prediction = predict(my_image, parameters)

plt.imshow(image)
if np.squeeze(my_image_prediction) > 0.80:
    print("The algorithm predicts cat "+"with probability "+ str(np.squeeze(my_image_prediction)))
else:
    print("The algorithm predicts not cat "+"with probability "+ str(np.squeeze(my_image_prediction)))

```

**Hyperparameter Tuning**

For the hyperparameter tuning I have used tuned the learning rate (How fast we take steps in gradient descent) by trying upto three different learning. First I have considered learning rate of 0.0001 I got an accuracy of 56%. Later I have changed the learning rate to 0.001 then I got an accuracy of 60% and after that I have increased learning rate to 0.006 I received an accuracy of 65%. Increasing the learning rate to some other may increase the accuracy to some extent but increasing learning rate too high will result in divergence of gradient descent and accuracy will decrease.

**Tensorboard**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%201/Documentation/tensorboard.PNG)

### Conclusion
Built Model using tensorflow and deployed and debugged using jupyter notebook. I have achieved average accuracy as I used only logistic regression here, the accuracy of the model and complexity of the model can be increased if we use neural networks.

### References
* https://stackoverflow.com
* https://tensorflow.org