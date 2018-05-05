1.0	Objective


For ICP Deep Learning 5, the objective is to understand the following:


1.1	Write the code that will plot the graph, the accuracy, and the loss on tensorboard. Adjust the parameters learning rate, n_input, and n_hidden and note the differences in accuracy and loss. Lastly, modify the code to be a two stack LSTM and note the differences in accuracy and loss.


2.0	Features


2.1	Question 1: This program demonstrates how accuracy and loss of a model is affected when changing the learning rate, n_input and n_hidden parameters as well as using two stack LSTM instead of one stack LSTM. In addition, the original source code was modified to plot the graph, the accuracy, and the loss on tensorboard.


3.0	Configuration


Spyder was used for the programing which was installed on Windows 10. The operating system is 64-bit with Intel® Core™ i7-6600U CPU @ 2.60GHz processor. The installed RAM is 16.0 GB.


4.0	Input/Output


4.1	Question 1


Modify the source code to plot the graph, accuracy, and loss on tensorboard. The code should also be adjusted to use a two stack LSTM instead of one. The difference in accuracy and loss should be noted. In addition, note the changes in accuracy and loss when the parameters learning rate, n_input, and n_hidden are modified.


4.1.1	Approach


To write the graph to tensorboard the following pieces of code needs to be added to the session portion of the code:


writer = tf.summary.FileWriter('./graphs', session.graph)
writer.close()


To plot the accuracy and loss the following code needs to be added to the initializion steps:


tf.summary.scalar ("loss",cost)
tf.summary.scalar("accuracy", accuracy)
merged_summary_op = tf.summary.merge_all()


In the session portion of the code the following lines should be added for plotting the accuracy and loss:


summary_writer = tf.summary.FileWriter('./graphs', graph=tf.get_default_graph())
_, acc, loss, onehot_pred, summary = session.run([optimizer, accuracy, cost, pred, merged_summary_op], \ feed_dict={x: symbols_in_keys, y: symbols_out_onehot})
summary_writer.add_summary(summary, step)


To access the graphs on tensorboard, run the code first. Once the code has run, Tensorboard will need to be launched. To do this enter the following line into the command line and open LocalHost:6006.


tensorboard --logdir="./graphs" --port 6006


Adjusting the parameter learning rate does affect the accuracy and loss of the model. When the learning rate is increased the accuracy increases and the loss decreases. The accuracy significantly increases when increasing the n_learn and n_hidden parameter. The loss decreases as well when increasing the n_learn and n_hidden parameter.


To implement two stack LSTM the following code should be used:


rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])


The accuracy is higher, and the loss is lower when using two stack LSTM compared to a one stack LSTM model.  However, the timeframe to run a two stack LSTM was three times as long compared to a one stack LSTM.


4.1.2	Full Source Code


https://github.com/plfoley10/ICP-4-21-2018/blob/master/Source%20Code/rnn_words.py


5.0	Deployment


Python 3 was used for this program which can be installed from the following link: https://www.python.org/downloads/. Next, the source code can be downloaded from the following location: https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab%204/Source. Download the following libraries: TensorFlow and the MNIST data set available on the TensorFlow tutorial examples.


6.0	References


https://github.com
