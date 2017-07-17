# **CS5560 Knowledge Discovery and Management**

### **Name: Sreelakshmi Nandanamudi**

### **Classid:17**

###  Bernoulli Naive Bayes model

The binomial model is useful if your feature vectors are binary (i.e. zeros and ones). One application would be text classification with ‘bag of words’ model where the 1s & 0s are “word occurs in the document” and “word does not occur in the document” respectively.

### Multinomial Naive Bayes model: 

It is used for discrete counts. For example, let’s say,  we have a text classification problem. Here we can consider bernoulli trials which is one step further and instead of “word occurring in the document”, we have “count how often word occurs in the document”, you can think of it as “number of times outcome number x_i is observed over the n trials”.

**Naïve Bayesian Classifier: Evaluation**

**Advantages :**

 •Easy to implement 

 •Good results obtained in most of the cases

**Disadvantages:**

•Assumption: class conditional independence , therefore loss of accuracy

•Practically, dependencies exist among variables 

•E.g.,  hospitals: patients: Profile: age, family history etc. Symptoms: fever, cough etc., Disease: lung cancer, diabetes etc. 

•Dependencies among these cannot be modeled by Naïve Bayesian Classifier


### **Laplace Smoothing:**

Let c refer to a class (such as Positive or Negative), and let w refer to a token or word.


count(w,c)=count(w,c)= counts w in class ccounts w in class c

count(c)=counts of words in class ccount(c)=counts of words in class c

P(w|c)= (count(w,c)+1)÷(count(c)+|V|+1)(count(w,c)+1)÷(count(c)+|V|+1),

|V||V| refers to the vocabulary (the words in the training set).

In particular, any unknown word will have probability 1÷count(c)+|V|+1

### **Precision and Recall**

In information retrieval, precision is a measure of result relevancy, while recall is a measure of how many truly relevant results are returned. A high area under the curve represents both high recall and high precision, where high precision relates to a low false positive rate, and high recall relates to a low false negative rate. High scores for both show that the classifier is returning accurate results (high precision), as well as returning a majority of all positive results (high recall).

A system with high recall but low precision returns many results, but most of its predicted labels are incorrect when compared to the training labels. A system with high precision but low recall is just the opposite, returning very few results, but most of its predicted labels are correct when compared to the training labels. An ideal system with high precision and high recall will return many results, with all results labeled correctly.
Precision (P) is defined as the number of true positives (Tp) over the number of true positives plus the number of false positives (Fp).

P = {Tp}/{Tp+Fp}

Recall (R) is defined as the number of true positives (Tp) over the number of true positives plus the number of false negatives (Fn).

R = {Tp}/{Tp + Fn}

The accuracy of a classifier that makes c correct decisions and i incorrect decisions is defined as: c/(c+i). 
