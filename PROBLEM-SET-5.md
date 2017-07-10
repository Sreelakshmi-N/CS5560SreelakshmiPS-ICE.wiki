# **CS5560 Knowledge Discovery and Management**

### Name:Sreelakshmi Nandanamudi

### Classid:17

**Latent Dirichlet Allocation (LDA)**

* LDA is a generative  statistical  model that allows sets  of observations to be explained  by unobserved  groups  that explain  why some parts of the data are similar. 

### Information Retrieval

* Word - A word is an item from a vocabulary indexed by {1,...,V}. Which is represented as unit-basis vectors. The vth word is represented by a V-vector w such that only the vth element is 1, while the others are 0 

* Document - A document is a sequence of N words denoted by w = {w1, w2, ... , wN}, where wi is the ith word in the sequence. 

* Corpus - A corpus is a collection of M documents, denoted by D = {w1, w2, ..., wM}

_**Latent Dirichlet Allocation (LDA)**_

**Pros:** 

* The Dirichlet distribution is in the exponential family and conjugate to the multinomial distribution--- variational inference is tractable. 

* are document-specific, so the variational parameters of could be regarded as the representation of a document ---feature set is reduced. 

* are sampled repeatedly within a document ---one document can be associated with multiple topics. 

**Cons:**

* Because of the independence assumption implicit in the Dirichlet distribution, LDA is unable to capture the correlation between different topics.

### Clustering:

A "clustering" is essentially a set of such clusters, usually containing all objects in the data set. Additionally, it may specify the relationship of the clusters to each other, for example, a hierarchy of clusters embedded in each other. 

Clusterings can be roughly distinguished as:
Hard clustering: each object belongs to a cluster or not
Soft clustering (also: fuzzy clustering): each object belongs to each cluster to a certain degree (for example, a likelihood of belonging to the cluster)

### KMeansClustering

k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster.

**Limitations:**

* The k-means algorithm is sensitive to outliers since an object with an extremely large value may substantially distort the distribution of the data.
* Applicable only when meanis defined, then what about categorical data?
* Need to specify k, the numberof clusters, in advance

* A few variants of the k-meanswhich differ in
    * Selection of the initial kmeans
    * Dissimilarity calculations
    * Strategies to calculate cluster means

### Classification: 

Organizes data in given classes based on attribute values. (supervised classification) Ex: classify students based on final result.

**Naive Bayes** is a classification technique based on Bayes' Theorem with an assumption of independence among predictors. In simple terms, a Naive Bayes classifier assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature.

A **Decision tree** is a decision support tool that uses a tree-like graph or model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm.

**Random forests** or random decision forests are an ensemble learning method for classification, regression and other tasks, that operate by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees. Random decision forests correct for decision trees' habit of overfitting to their training set.