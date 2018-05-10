1.0	Objective


For ICP Deep Learning 7, the objective is to understand the following:


1.1	Write the code that will play the game CartPole. The code should not consider DQN. Compare the scores obtained using this code versus the code using DQN.


1.2	Write the code that will play the game MountainCar-v0. The code should not consider DQN. Compare the score obtained using this code versus the code using DQN.


2.0	Features


2.1	Question 1: This program demonstrates how score obtained for CartPole not using DQN is low.


2.2	Question 1: This program demonstrates how score obtained for MountainCar-v0 not using DQN is low.


3.0	Configuration


Spyder was used for the programing which was installed on Windows 10. The operating system is 64-bit with Intel® Core™ i7-6600U CPU @ 2.60GHz processor. The installed RAM is 16.0 GB.


4.0	Input/Output


4.1	Question 1


Modify the original source code to remove DQN. Run the modify code and discuss the difference between the scores.


4.1.1	Approach


The original source code implements DQN. DQN allows a computer to learn from the previous iteration. If the source code is run as is the score is high. However, to demonstrate what happens when the game is played without the computer learning from the previous round the following pieces of code are commented out:


        if len(agent.memory) > batch_size:
            agent.replay(batch_size)


4.1.2	Full Source Code


https://github.com/plfoley10/ICP-4-21-2018/blob/master/Source%20Code/rnn_words.py


4.2	Question 2


Write a program that plays the game MountainCar-v0. Modify the code to remove DQN and discuss the difference between the scores.


4.2.1	Approach


The goal of MountainCar-v0 is to drive the car up the mountain. By using DQN the program can learn from the previous iteration. By allowing the computer to learn the computer eventually is able to get the car to the top of the mountain. However, if DQN is removed the computer will not be able to beat the game after 1,000 attempts. To modify the code to remove DQN the following code was commented out:


dqn_agent.replay()


4.1.2	Full Source Code


https://github.com/plfoley10/ICP-5-5-2018/tree/master/Source


5.0	Deployment


Python 3 was used for this program which can be installed from the following link: https://www.python.org/downloads/. Next, the source code can be downloaded from the following location: https://github.com/plfoley10/UMKC-CSEE-5590---Labs/tree/master/Lab%204/Source. Download the following libraries: TensorFlow and the MNIST data set available on the TensorFlow tutorial examples.


6.0	References


https://github.com
