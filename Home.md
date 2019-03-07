ICP:5
NAME: Pravalhika Kampally
CLASS ID:15
TASK 1:
Required to find the Correlation between Survived and Sex column in the given data set.
train.csv is the data to be read into the variable defined train_df and for the sex column female is given 1 and male is given 0 which is of type int. Correlation is found with the function corr between two columns survived and sex.
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp5/documentation/code%201.PNG)

Correlation is found t be around 54%
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp5/documentation/out1.PNG)

Clustering is nothing but the given data is divided into clusters:
College.csv is the data to be read and data is divided into 3 clusters.
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp5/documentation/code%202.PNG)

In the output each element is categorized into either one of the three clusters
![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp5/documentation/out2.PNG)

Using data.drop the first column of the college.csv file which is of type string is dropped.
Silhouette score:

The silhouette value is a measure of how similar an object is to its own cluster (cohesion) compared to other clusters (separation). The silhouette ranges from −1 to +1, where a high value indicates that the object is well matched to its own cluster and poorly matched to neighboring clusters.

silhouette_score is the function used to find the silhouette score.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp5/documentation/wikipic.PNG?raw=true)


Output:

Between the clusters 2 to 7 which is the range defined silhouette score is found as below as seen in the output.

![](https://github.com/pravalhika13/python-deeplearning/blob/master/icp5/documentation/out3.PNG?raw=true)