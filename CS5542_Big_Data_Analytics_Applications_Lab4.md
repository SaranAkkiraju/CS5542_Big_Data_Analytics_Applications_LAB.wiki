**Submitted by : Saran Akkiraju**

**Class ID     : 1**

**Team         : 4**

# Objective    : Image Segmentation

## how does it work?

We can divide or partition the image into various parts called segments. It’s not a great idea to process the entire image at the same time as there will be regions in the image which do not contain any information. By dividing the image into segments, we can make use of the important segments for processing the image. That, in a nutshell, is how image segmentation works.

An image is a collection or set of different pixels. We group together the pixels that have similar attributes using image segmentation

## Image Segmentation based on Clustering
Clustering is the task of dividing the population (data points) into a number of groups, such that data points in the same groups are more similar to other data points in that same group than those in other groups. These groups are known as clusters.

One of the most commonly used clustering algorithms is k-means. Here, the k represents the number of clusters (not to be confused with k-nearest neighbor). Let’s understand how k-means works:

1. First, randomly select k initial clusters
1. Randomly assign each data point to any one of the k clusters
1. Calculate the centers of these clusters
1. Calculate the distance of all the points from the center of each cluster
1. Depending on this distance, the points are reassigned to the nearest cluster
1. Calculate the center of the newly formed clusters
1. Finally, repeat steps (4), (5) and (6) until either the center of the clusters does not change or we reach the set number of iterations
The key advantage of using k-means algorithm is that it is simple and easy to understand. We are assigning the points to the clusters which are closest to them.

## How it Works?

For clustering the image using k-means, we first need to convert it into a 2-dimensional array whose shape will be (length*width, channels).
![Pic1](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab4/Documentation/Pic1.PNG)

Image has been converted to a 2-dimensional array. Next, fit the k-means algorithm on this reshaped array and obtain the clusters. The cluster_centers_ function of k-means will return the cluster centers and labels_ function will give us the label for each pixel
![Pic2](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab4/Documentation/pic2.PNG)


Bringing back the clusters to their original shape, i.e. 3-dimensional image, and plotting the results.
![Pic3](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab4/Documentation/pic3.PNG)


## Improvements in results

### Before Segmentation
![Old](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab3/Documentation/Op5.PNG)

### After Segmentation
![Op](https://github.com/SaranAkkiraju/CS5542_Big_Data_Analytics_Applications_LAB/blob/master/Lab4/Documentation/Output.PNG)

