# Iris Clustering Analysis

## Overview
This assignment explores unsupervised machine learning techniques using the Iris dataset. The goal was to analyze the dataset and apply clustering algorithms to identify patterns in the data.

## Dataset
The Iris dataset contains 150 samples of iris flowers with four numerical features: sepal length, sepal width, petal length, and petal width. The dataset includes three species: Setosa, Versicolor, and Virginica.

## Methods
First, exploratory data analysis was performed using summary statistics and visualizations such as histograms, scatter plots, and pair plots.

Next, K-Means clustering was applied after scaling the data. Different values of K were tested, and K=3 produced clusters that closely matched the three species.

DBSCAN clustering was also implemented to group points based on density and identify potential noise points.

## Conclusion
Both algorithms revealed meaningful patterns in the Iris dataset. K-Means produced clusters that aligned closely with the true species labels, while DBSCAN demonstrated how density-based clustering can detect structure and outliers in the data.
