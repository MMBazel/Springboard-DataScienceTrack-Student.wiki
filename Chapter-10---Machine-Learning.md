# Overview
This unit covers core machine learning (ML) techniques. It explores supervised and unsupervised learning algorithms and best practices for applying machine learning. The curriculum in this unit represents a balance between technical rigor and practical applications with ML techniques that are most widely used today.  

 You’ll learn a number of machine learning techniques in this unit and apply them to mini-projects for practice. You’ll also apply some of them to your capstone project. Keep your data stories in mind while you build your predictive models. Working through this unit will also help you develop a better sense of the learning track you want to choose.  



### What You’ll Learn: Learning Objectives
* Learn the basic machine learning algorithms such as:
* **Supervised Learning:** linear and logistic regression, SVM, decision trees and random forests, Bayesian methods and text analysis
* ** Unsupervised Learning:** K-Means clustering
* Practice applying these algorithms using scikit-learn, and other Python packages, as needed, through mini-projects
* Explain the strengths and limitations of each machine learning algorithm 
* Identify the assumptions underlying each machine learning algorithm
* Determine how to evaluate the performance of each learning algorithm
* Demonstrate how to arrive at the right algorithm to use in different problem scenarios



### Words to Know: Key Terms & Concepts
* **Supervised Learning**:  Algorithms that create a model of the world by looking at labeled examples
* **Unsupervised Learning**:  Algorithms that create a model of the world using examples without labels
* **Bayesian Analysis:** Algorithms based on Bayes Theorem, which makes inferences about the world by combining domain knowledge or assumptions and observed evidence
* **Clustering:** A family unsupervised learning algorithms used to automatically find groups in datasets


***

# Chapter 10.1 Linear and Logistic Regression

Imagine you have some initial data that’s labeled “True/False” or “Spam/Not Spam” and you want to extract “features” from the data that, when passed through a function, generate the labels as accurately as possible. To find this function, you’d use a classification algorithm to automatically generate labels for those that don’t have one. In this unit, you’ll learn classification algorithms.

* [Video: Bias and Regression](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=afe70053-b8b7-43d3-9c2f-f482f479baf7) - 
[Bias and Regression Powerpoint Slides](https://github.com/cs109/2015/blob/master/Lectures/07-BiasAndRegression.pdf)

Boston Housing Mini Project Help:
* [log transformation](https://people.duke.edu/~rnau/411log.htm)
* [more log transform](http://onlinestatbook.com/2/transformations/log.html)
* [What Is the F-test of Overall Significance in Regression Analysis?](http://blog.minitab.com/blog/adventures-in-statistics-2/what-is-the-f-test-of-overall-significance-in-regression-analysis)
* [Is it ok to remove the intercept in regression model?](https://stats.stackexchange.com/questions/7948/when-is-it-ok-to-remove-the-intercept-in-a-linear-regression-model)
* [How is y normally distributed?](https://stats.stackexchange.com/questions/327427/how-is-y-normally-distributed-in-linear-regression)
* [Statistical forecasting: notes on regression and time series analysis (Duke)](https://people.duke.edu/~rnau/411home.htm)
* [There is an sklearn metrics module](https://scikit-learn.org/stable/modules/classes.html#module-sklearn.metrics)
* [Why use a t-test in lear regression model?](https://stats.stackexchange.com/questions/344006/understanding-t-test-for-linear-regression)

***

# Chapter 10.2 SVM and Trees

The algorithms that we’ve studied so far are only the simplest ones in machine learning. The algorithms assume that the dataset they work on has a relatively straightforward structure. For example, both linear and logistic regression assume that data is mostly described by drawing a straight line. But, what if that’s not true?

* [Video: SVM and Evaluation](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=f21fcc8f-93a8-49f6-9ff8-0f339b0728bd) - There are many advanced algorithms that handle more complex datasets, and Support Vector Machines (SVM) are among the most popular. In this Harvard University lecture, you'll learn about SVMs and fundamentals of model evaluation. After skipping the first five minutes of the lecture, please pay close attention to kernel functions (37:00) and the kernel trick. Also, at the end of the lecture, starting at 1:05, you’ll learn about error measures, such as true and false positive rates, ROC curves, precision, and recall. These concepts are critical for both your work as a data scientist and your job interviews. According to hiring managers, many candidates underrate the importance of these ideas and stumble over them in interviews. Make sure you’re a cut above the rest by mastering these concepts! [PResentation here](https://github.com/cs109/2015/blob/master/Lectures/10-SVMAndEvaluation.pdf)



* [Video: Decision Trees](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=8892a8b7-25eb-4bc5-80b6-47b9cf681a05) - Tree-based algorithms (e.g. decision trees and random forests) are some of the most popular and effective classification and regression algorithms, especially for complex datasets. In this Harvard University lecture, you’ll learn about decision trees (5:00) and understand ensemble methods, specifically starting with bagging (1:00). By the end of the lecture, you’ll be able to summarize how decision trees work, which is an important question that comes up during job interviews. View the presentation slides [here](https://github.com/cs109/2015/blob/master/Lectures/11-DecisionTreesAndRandomForest.pdf)


* [Video: Using Random Forests in Python](https://www.youtube.com/watch?time_continue=7&v=6O4kASc-SDE) - This talk covers the internals of how random forests are implemented in scikit-learn, applications that are well-suited to the use of random forests, and Python code samples to demonstrate their use.

* [Video: Ensemble Methods](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=4831ebf0-7832-42c5-9339-5b5e08dd3e92) - How do you select which of the learning algorithms to use? It’s often said that people like having their cake and eating it, too. The machine learning equivalent of that proverb is ensemble methods, which is a learning algorithm that constructs a set of classifiers and to identify new data points using a combination of predictions. Ensembles tend to be more accurate and robust than single classifiers. This Harvard University lecture starts with random forests (8:00), which is essentially bagging for decision trees. The talk then covers a different approach to ensemble learning called boosting (25:00), specifically a technique called AdaBoost (30:00). 
[View slides here](https://github.com/cs109/2015/blob/master/Lectures/12-Ensemble%20Learning%20and%20Random%20Forests.pdf)


* [Article: Gradient Boosting from Scratch](https://medium.com/mlreview/gradient-boosting-from-scratch-1e317ae4587d) - Gradient Boosting is a relatively new ensemble algorithm that has done very well in many kaggle competitions. This article is a great, easy-to-follow summary of how this technique works.

***

# Chapter 10.3 Bayesian Methods and Text Data

Bayesian methods are a powerful suite of techniques that are gaining traction in the world of data science. Unlike most other classification methods, which are discriminative (i.e. they give you a classification boundary), Bayesian methods are generative (i.e.they give you a model to generate the data, allowing you to infer statistical properties of the data). In practice, Bayesian methods are often used in text analysis and spam/fraud detection.

* [Video: Bayes Theorem and Bayesian Methods](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=233f6c34-306f-481b-8ea5-be33076eb6a8) - In this lecture, you’ll learn about Bayes Theorem and algorithms like Naive Bayes in the context of text analysis. Overall, Bayesian methods are a powerful set of machine learning tools that have many applications. As you watch this lecture, please pay close attention to the introduction of Naive Bayes (30:00) and the independence assumptions that it makes. [View the presentation slides here.](https://github.com/cs109/2015/blob/master/Lectures/16-BayesianMethods.pdf) 

* [Video: Sentiment Classification Using Scikit-Learn](https://www.youtube.com/watch?time_continue=1&v=y3ZTKFZ-1QQ) - Ryan Rosario, a Springboard mentor and Facebook Data Scientist, demonstrates practical text analysis and machine learning.

***

# Chapter 10.4 Best Practices

Bayesian methods are a powerful suite of techniques that are gaining traction in the world of data science. Unlike most other classification methods, which are discriminative (i.e. they give you a classification boundary), Bayesian methods are generative (i.e. they give you a model to generate the data, allowing you toinfer statistical properties of the data). In practice, Bayesian methods are often used in text analysis and spam/fraud detection.

At this point, we’ve learned different techniques and methods, both for performing supervised learning as well as for evaluating machine learning models. How do we put them all together? What are some common tips and tricks for well-designed and effective models?

Some of the concepts in the following sections require a basic understanding of linear algebra. If you’d like a refresher on linear algebra, here's a quick summary. [Linear Algebra refresher](https://www.khanacademy.org/math/linear-algebra)

* [Video: Best Practices in Supervised Learning](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=b33eec92-d049-4353-a904-5054eb718aff) - This video explores the best practices in supervised learning, an important skill to have not only on the job but also in interviews. [https://github.com/cs109/2015/raw/master/Lectures/13-BestPractices_Recommendations.pdf](slide deck here)

* [Best Practices Part 2](https://matterhorn.dce.harvard.edu/engage/player/watch.html?id=afee45b9-dcf5-4f29-bc60-871aa78f1cf8) - [Presentation here](https://github.com/cs109/2015/blob/master/Lectures/14-Recommendations_MapReduce.pdf)




***
# Chapter 10.6 Storytelling Presentation

* [Book: Resonate](https://www.amazon.com/Resonate-Present-Stories-Transform-Audiences/dp/0470632011)
* [Book: Presentation Zen](https://www.amazon.com/Presentation-Zen-Simple-Design-Delivery/dp/0321811984/ref=pd_sim_14_3?_encoding=UTF8&pd_rd_i=0321811984&pd_rd_r=74d7bac3-02fc-11e9-b40e-45b207f2ee03&pd_rd_w=9d0It&pd_rd_wg=0vMRt&pf_rd_p=18bb0b78-4200-49b9-ac91-f141d61a1780&pf_rd_r=CJCNH8VQJK43YW1SFRE8&psc=1&refRID=CJCNH8VQJK43YW1SFRE8)