# ICP-4

NAME: SAI KALYAN VYTLA

CLASS ID: 24

## **Implementing Naïve Bayes method using a scikit-learn library.**

Here we have implemented a Naive Bayes Classification method using a scikit-learn library. We have used the iris data set to cross-validation to create training and testing parts.

**## source code**

* Here we have imported the data set which is iris data set and also all the libraries that are used in the program. Later we took the first five values of the data set and then split the data set into independent and dependent variables.

* And, then we have split the data set into a training set and testing set and later fitted the naive Bayes classification, we Also found and printed the accuracy of the training and testing sets.

* Later, we have plotted the Test prediction and test values on a graph.

![](https://github.com/saikalyan552/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/icp-4/Documents/pic-1.png)

![](https://github.com/saikalyan552/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/icp-4/Documents/pic-2.png)



**## Output:**

So here in output, we got the accuracy of both the training and testing parts.

The accuracy of the training set is 1 and of the testing, a set is 0.97

![](https://github.com/saikalyan552/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/icp-4/Documents/output-1.png)

![](https://github.com/saikalyan552/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/icp-4/Documents/output-2.png)




2. Implement a linear SVM method using scikit library. Use the same dataset above.

3.use the SVM with RBF kernel on the same dataset.

Here in this program, we have used Support Vector Machine Classification using linear and RBF Kernel.

**## Source Code:**

* Here we have fitted the SVM classification to the training and testing sets with a linear kernel. Also found the accuracy of both the sets. 

* And we have fitted the SVM classification to the training and testing sets with RBF Kernel on the same data set. Also found the accuracy of both the sets. 

![](https://github.com/saikalyan552/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/icp-4/Documents/pic-3.png)

OUTPUT:

![](https://github.com/saikalyan552/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/icp-4/Documents/output-3.png)

So when compared the accuracy of the training and testing parts of the sets using both Naive Bayes and SVM method, we got more accuracy for Naive Bayes theorem than Linear SVM. This is because the assumption of independence in Naive Bayes Classification is satisfied by the variable of the iris data set taken here. Thereby, as the degree of class overlapping is small Naive Bayes got higher accuracy in this case and also when we implement the RBF SVM method we got the same accuracy for the training parts whereas the accuracy for testing parts differ. We got more accuracy for linear SVM method than RBF SVM classification.


