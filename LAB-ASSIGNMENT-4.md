## **NAME: HARISH CHANDRA JYOSHI**

## **CLASS ID: 06**

## **TEAM ID: 04**

## **UMKC EMAIL ID: hjddh@mail.umkc.edu**

## **NAME: ATLURI VENKATA AKHILA KRISHNA**

## **CLASS ID: 01**

## **TEAM ID: 04**

## **UMKC EMAIL ID: vagq2@mail.umkc.edu**

## **Video link: https://youtu.be/mGymAaEUWu4**

### **Task 1: Implementing Spark Mlib classification algorithms on a data set.**

DataSet used: https://archive.ics.uci.edu/ml/datasets/Absenteeism+at+work

The input data is split into 70% for training and 30% for testing. Classification is performed based on the columns 'Reason for absence', 'social Drinker', 'Social smoker', 'Body mass Index', 'Absenteeism at work'.

**1.Naive Bayes:**

It's classification task based on Baye's theorem.

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/naive.png)

**Output after Running the Naive Bayes algorithm.**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/output%20NAive.png)

**2. Decision Tree**

The Input data is split into 70%-30%

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/decision%20tree.png)

**output for Decision tree Algorithm**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/output%20decison%20tree.png)

**3. Random forest**

The Input data is split into 70%-30%

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/Random.png)

**Output for random Forest algorithm**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/output%20Random%20forest.png)

**Conclusion:**

According to the Results, Decision Tree has the highest accuracy of 51% compared to Random forest and Naive bayes.
The confusion matrix and precision and recall values are shown for all the algorithms.

### **Task 2: Spark Streaming**

In this task, streaming is performed on the Twitter data which is fetched using access and consumer keys.

**1.Tweets collection:**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/listening.png)

**Output for tweets collection:**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/tweets%20collected.png)

**2. Streaming and performing word count on twitter data:**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/wordcount.png)

**output for Wordcount of Twitter data:**

![](https://github.com/Harish-Chandra95/Big-Data-Programming/blob/master/Lab4/Documentation/output%20wordcount.png)

References:

1. https://archive.ics.uci.edu/ml/datasets/Absenteeism+at+work

2. https://spark.apache.org/docs/1.5.2/streaming-programming-guide.html

3. https://spark.apache.org/docs/2.1.0/mllib-naive-bayes.html

4. https://spark.apache.org/docs/2.2.0/mllib-decision-tree.html

5.https://github.com/dennyglee/databricks/blob/master/notebooks/Users/denny%40databricks.com/blog%20books/Scalable%20Decision%20Trees%20with%20MLlib.scala

6. https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/



