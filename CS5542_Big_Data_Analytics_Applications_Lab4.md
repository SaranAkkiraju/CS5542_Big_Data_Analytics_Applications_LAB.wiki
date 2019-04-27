# Image Segmentation based on Clustering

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