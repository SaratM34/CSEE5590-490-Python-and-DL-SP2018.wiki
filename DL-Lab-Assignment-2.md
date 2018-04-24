**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Perform Text Classification with CNN using Tensorflow
* Show the graph using tensorboard
* Change the hyperparameters and compare the results

**Approaches/Methods**
* Implementing CNN using Tensorflow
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
* Dataset Used is consumer complaints dataset which has total of 11 classes.

**Parameters**<br>
"num_epochs": 10 <br>
"batch_size": 32 <br>
"num_filters": 32<br>
"filter_sizes": "3,4,5"<br>
"embedding_dim": 50<br>
"l2_reg_lambda": 0.0<br>
"evaluate_every": 200<br>
"dropout_keep_prob": 0.5<br>

### Screenshots

**Importing packages**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/packages.PNG)

**Loading data**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/loadata.PNG)

**Training**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/train.PNG)

**Changing hyperparameters**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/hyp3.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/acc87.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/hyp1.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/acc82.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/acc85.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/hyp2.PNG)

**Tensorboard**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/tensorboard.PNG)

### Evaluation and Discussion

**Importing packages**

Importing necessary required by the model. Tensorflow to build the model and train it. data_process is a function used to load the dataset. text_cnn is an function i.e used to load the network architecture and train. The dataset has text data with consumer complaints with 11 labels. Numpy to reshape the data to required format.

```python
import tensorflow as tf
import numpy as np
import os
import time
import datetime
import data_process
from text_cnn import TextCNN
from tensorflow.contrib import learn
```

**Training**

**Changing Hyperparameters**

I have changed the hyperparameters, epoch num and batch size and compared the accuracy and loss. When I increased the batch_size and decreased the epoch num the loss increased and the accuracy is decreased. When I decreased the batch_size and increased the epoch num an decreased the batch size the accuracy increased and the loss decreased. From this I conclude that the using a lesser batch size and higher epoch can increase the accuracy.

**1)**

Batch_size: 32<br>
Num_Epochs: 40<br>
Accuracy: 87<br>

**2)**

Batch_size: 128<br>
Num_Epochs: 10<br>
Accuracy: 82<br>

**3)**

Batch_size: 64<br>
Num_Epochs: 20<br>
Accuracy: 85<br>


### Conclusion
Built Model using tensorflow and deployed and debugged using jupyter notebook. I have achieved average accuracy as I used only CNN here, the accuracy of the model and complexity of the model can be increased if we use RNN's, LSTM's.

### References
* https://stackoverflow.com
* https://tensorflow.org