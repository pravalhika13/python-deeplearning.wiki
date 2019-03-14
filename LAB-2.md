# LAB ASSIGNMENT 2
# Team Members
## Pravalhika Kampally - 15
## Bhargavi Saipoojitha Chennupati - 6
## Joshmitha Tammareddy - 36

## Task 1
### Objective:
To Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) and also apply three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives better result. 

### Code Screenshots
First we load the dataset using pandas and then perform exploratory data analysis on the dataset. We have identified the null values in the train set and then fill the missing or null values with mean column values in the train set and then we remove the features that are not correlated to the target class.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(38).png?raw=true)

We evaluate the model based on the test data and then we perform Naive Baye's,svm,knn on the test data.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(39).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(40).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(41).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(42).png?raw=true)

### Output Screenshots

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(43).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(44).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(45).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(46).png?raw=true)

### Task2
### Objective
Applying K-means on the data set and visualize the clusters using seaborn and Reporting which K is the best using the elbow method also Evaluation with silhouette score for unsupervised approaches.

### Code Screenshots

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(47).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(48).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(49).png?raw=true)

### output screenshots

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(50).png?raw=true)

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/Screenshot%20(51).png?raw=true)

CODE 3:
Importing all the required packages and reading the data from the specific file provided.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/code3.1.PNG?raw=true)

Applying word tokenization to extract each word from the text related to specific file.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/code3.2.PNG?raw=true)

Lemmatization:  It links words with similar meaning to one word.
WordNetLemmatizer is the function applied or given to the lemmatizer variable. Given for loop so that it iterates and checks on each word and appends it to the list.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/code3.3.PNG?raw=true)

Applying trigramOutput is defined and we are fetching using "ngrams" method and iterating it and appending to the list

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/code3.4.PNG?raw=true)

Using sentence tokenization to get sentences.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/code3.5.PNG?raw=true)

OUTPUT:

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/output3.PNG?raw=true)

CODE 4:

Import all the packages required and data is read into the variable dataset.

dataset.describe() is the function used know the columns defined for the given dataset.


![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/code4.PNG?raw=true)


OUTPUT:

Output before EDA

![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/output4.1.PNG?raw=true)

output after EDA


![](https://github.com/pravalhika13/python-deeplearning/blob/master/lab2/documentation/output4.2.PNG?raw=true)