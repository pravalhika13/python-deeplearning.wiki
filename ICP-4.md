ICP-4:

NAME: PRAVALHIKA KAMPALLY
CLASS ID: 15

TASK 1:

Step by step procedure how code is built:

1.First we implemented Naive Bayes theorem(based on probability) with the help of dataset provided. 
2.Certain packages which are required to serve the theorem has been installed from packages.
3.Particular dataset is downloaded and read to serve the task.
4.Data is split into training and testing data using train_test_split method where test size=0.4 includes that percentage of data is taken for analysis.
Cross Validation:

We can use any of the types for cross validation(say binomial, gaussian,multinomial based on the requirement) and for test part multinomial funtion is applied on training data.
Later predict function is used to predict values and model test is done for testing data and accuracy score is found out.
CODE:

![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp4/documentation/code%201.PNG)
OUTPUT:

Accuracy score is found to be 88.33%
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp4/documentation/output%201.PNG)
TASK 2:

All the required packages are imported and downloaded dataset is read and given to the variable named iris.
Using train_test_split method given data is divided into training and testing data.
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp4/documentation/code2.1.PNG?raw=true)

Using linear SVM model hence kernel is given as linear and evaluating the model based on training and testing part.
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp4/documentation/code%202.2.PNG)

OUTPUT 2:

Accuracy score using linear svm for training and testing data respectively.
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp4/documentation/output2.PNG)

TASK 3:

After data is loaded and split into training and testing part model is done on training part.
On that implemented svm model on training data we predict and find out accuracy score for testing data.
OUTPUT:

In comparision rbf kernel svm is always MORE ACCURATE than linear svm.
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp4/documentation/output3.PNG?raw=true)
