*Week 2
Day 1
Date: 7 july 2026*

1. Feature Engineering:

Feature engineering is all about transforming raw data into useful features that help make better predictions with machine learning models. It’s a crucial step that can improve your models and make your data easier to understand.

There are seven common techniques of Feature Engineering

*Create: Creating a new feature from existing features.*
*Tranform: Changing the format or distribution of an existing feature.*
Encode: Converting categorical/text data into numerical values.*
*Scale: Bringing numerical features to a similar scale.*
*Bin: Dividing continuous numerical values into meaningful groups or categories.*
*Extract: Extracting useful information from an existing feature.*
*Combine: Combining multiple features to create a new meaningful feature.*

*Day 2
Date: 8 july 2026*

PCA (Principal Component Analysis)

PCA is a dimensionality reduction technique used to reduce the number of features in a dataset while preserving as much important information as possible.

PCA is more useful when:

The dataset has hundreds or thousands of features.
Many features are highly correlated.
You want to reduce computational time.
You want to visualize high-dimensional data in 2D or 3D.
You want to reduce the risk of multicollinearity.

Real-World Applications:

Face Recognition:
A high-resolution image may have thousands of pixel values. PCA reduces these to a much smaller set of components while preserving important facial characteristics.

Healthcare:
Hospitals collect hundreds of medical measurements. PCA helps reduce these variables before disease prediction models are trained.

Finance:
Banks analyze dozens of financial indicators. PCA summarizes them into a few components for credit risk analysis.

Recommendation Systems:
Streaming platforms and e-commerce websites use PCA to compress user preferences and product characteristics, making recommendations faster.

*Day 3
Date: 9 july 2026*

Imbalanced Data:

Imbalanced data occurs when one class has significantly more observations than another class.

1. Random Over-Sampling :

Random Over-Sampling increases the minority class by randomly duplicating existing minority samples.
Simple and easy to use.
Duplicating the same samples can cause overfitting.

2. Random Under-Sampling :

Random Under-Sampling reduces the majority class by randomly removing samples.
Reduces dataset size.
Faster model training.
Important information may be lost.

3. SMOTE :

SMOTE (Synthetic Minority Over-sampling Technique) creates new synthetic minority samples instead of simply duplicating existing ones.
Creates new data.
Reduces the overfitting problem caused by simple duplication.
Can create noisy or unrealistic samples if the data contains outliers.

4. Tomek Links :

Tomek Links are pairs of samples from different classes that are very close to each other.
Clean overlapping classes.
Improve the separation between classes.

5. ADASYN :

ADASYN (Adaptive Synthetic Sampling) is an oversampling technique that creates more synthetic samples for minority instances that are difficult to classify.
ADASYN focuses more on the difficult regions of the dataset.
It may create too many synthetic samples in noisy regions.

6. SMOTE + Tomek Links :
This is a combination of two techniques:

SMOTE
  ↓
Create synthetic minority samples
  ↓
Tomek Links
  ↓
Remove overlapping/borderline samples

SMOTE balances the minority class.
Tomek Links cleans overlapping samples.

*Day 4
Date: 10 july 2026*

Pattern Detection:
It is the process of discovering meaningful and recurring relationships or trends in data. For example, you may find that students with higher attendance and more study hours generally have higher CGPAs, or that placement rates differ by department. Such patterns can be identified using correlation matrices, group-by analysis, scatter plots, and clustering.

Group comparisons: 
Compare average CGPA by department or semester. A department with consistently higher CGPA reveals a pattern.

Z-score method for anomalies:
A z-score, also called a standard score, indicates the position of a raw score relative to the mean of a dataset, expressed in terms of standard deviations.

Detecting a Pattern with a Pivot Table:
Pivot Tables allow you to summarize and analyze large datasets efficiently, making it easier to detect patterns, trends, and anomalies.
Find the average placement rate by department and semester.

Finding Patterns with Clustering: 
Clustering is an unsupervised machine learning technique used to group similar data points together without using labelled data. It helps discover hidden patterns or natural groupings in datasets by placing similar data points into the same cluster.

