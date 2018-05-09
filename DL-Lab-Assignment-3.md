**Name:** Sri Sai Sarat Chandra Varma Mudunuri<br />
**ClassID:** 29<br />
**Email:** smyx4@mail.umkc.edu<br />

**Objective:**
* Perform Text Classification with CNN using Tensorflow
* Perform Text Classification with RNN using Tensorflow
* Perform Text Classification with LSTM using Tensorflow
* Show the graph using tensorboard

**Approaches/Methods**
* Implementing CNN using Tensorflow
* Implementing RNN using Tensorflow
* Implementing LSTM using Tensorflow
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
* Dataset Used is consumer complaints dataset which has total of 11 classes. I have used this dataset to train CNN, RNN and an LSTM.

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

### Text Classification using CNN
**Importing packages**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/packages.PNG)

**Loading data**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/loadata.PNG)

**Training**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/train.PNG)

**Accuracy with CNN**

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/hyp3.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%202/Documentation/acc87.PNG)

### Text Classification using RNN

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%203/Documentation/rnnblock.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%203/Documentation/rnnacc.PNG)

### Text Classification using LSTM

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%203/Documentation/lstm%20block.PNG)

![](https://github.com/SaratM34/CSEE5590-490-Python-and-DL-SP2018/blob/master/Deep%20Learning%20Lab%203/Documentation/lstmacc.PNG)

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

**Loading Data and Parameters**

```python

# Data loading params
tf.flags.DEFINE_float("dev_split", .2, "dev")
tf.flags.DEFINE_string("traindata", "./data/traindata", "Data source for the training data.")
tf.flags.DEFINE_string("testdata", "./data/testdata", "Data source for the testing data.")

# Model Hyperparameters
tf.flags.DEFINE_integer("embedding_dim", 128, "dimensions")
tf.flags.DEFINE_string("filter_sizes", "3,4,5", "filters size")
tf.flags.DEFINE_integer("num_filters", 128, "number of filters")
tf.flags.DEFINE_float("keep_prob", 0.5, "keep_proba")
tf.flags.DEFINE_float("l2", 0.0, "L2")

# Training parameters
tf.flags.DEFINE_integer("batch_size", 32, "Batch")
tf.flags.DEFINE_integer("num_epochs", 40, "iterations")
tf.flags.DEFINE_integer("eval", 100, "100 iters")
tf.flags.DEFINE_integer("check", 100, "sve")
tf.flags.DEFINE_integer("num_check", 5, "check")

```


**Training**

```python

def model_train(x_batch, y_batch):

            feed_dict = {
              cnn.input_x: x_batch,
              cnn.input_y: y_batch,
              cnn.dropout_keep_prob: FLAGS.keep_prob
            }
            _, step, summ, l, acc = sess.run(
                [train_op, global_step, train_summary_op, cnn.loss, cnn.accuracy],
                feed_dict)
            time_str = datetime.datetime.now().isoformat()
            print("{}: step {}, loss {:g}, acc {:g}".format(time_str, step, loss, accuracy))
            train_summary_writer.add_summary(summ, step)
```

### Text Classification with RNN

```python

from __future__ import print_function

import numpy as np
import tensorflow as tf
from tensorflow.contrib import rnn
import random
import collections
import time

start_time = time.time()

```

```python
def RNN(x, weights, biases):
    # reshape to [1, n_input]
    x = tf.reshape(x, [-1, n_input])

    # Generate a n_input-element sequence of inputs
    # (eg. [had] [a] [general] -> [20] [6] [33])
    x = tf.split(x, n_input, 1)


    rnn_cell = rnn.MultiRNNCell([rnn.BasicRNNCell(n_hidden),rnn.BasicRNNCell(n_hidden)])

    outputs, states = rnn.static_rnn(rnn_cell, x, dtype=tf.float32)
    return tf.matmul(outputs[-1], weights['out']) + biases['out']


pred = RNN(x, weights, biases)

```

### Text Classification with LSTM

```python
def LSTM(x, weights, biases):

    x = tf.reshape(x, [-1, n_input])

    x = tf.split(x, n_input, 1)


    rnn_cell = rnn.MultiLSTMCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])

    outputs, states = rnn.static_rnn(rnn_cell, x, dtype=tf.float32)
    return tf.matmul(outputs[-1], weights['out']) + biases['out']

pred = LSTM(x, weights, biases)

```

### Comparision across CNN, RNN, LSTM

As RNN's and LSTM's are naturally good for training data sequence data. We can clearly see from the accuracy results that the RNN and LSTM performed well when compared to the CNN. I ran RNN and LSTM for only 300 iterations even with less number of iterations the accuracy was better than CNN model. When comparing across the RNN and LSTM we see that LSTM performed well as LSTM are good for capturing long range dependencies and the advantage of having memory cell for the LSTM's clearly states that it will perform better than all other models. The model accuracy can still be increased if we use the more advanced sequence models like bidirectional LSTM or RNN and even the attention mechanism.

### Conclusion
Built Model using tensorflow and deployed and debugged using jupyter notebook. I have achieved average accuracy as I used only CNN here, but the accuracy of the model and complexity of the model is increased when I used RNN's, LSTM's.

### References
* https://stackoverflow.com
* https://tensorflow.org