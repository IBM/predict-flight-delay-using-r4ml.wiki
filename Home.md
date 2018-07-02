# Short Name

Predicting flight delay and building an ML pipeline using R4ML

# Short Description

Create a Jupyter notebook to demonstrate the ease and power of R4ML in implementing data scalable classifications.

## Offering Type

Cognitive & Data Analytics

## Introduction

This Code Pattern we will guide you through how to use R4ML, a scalable R package, running on IBM Watson Studio to perform various Machine Learning exercises.

## Author

* [Alok Singh](https://www.linkedin.com/in/alok-singh-b708705/) and [Rich Hagarty](https://developer.ibm.com/code/advocates/rich.hagarty/)

## Code

* https://github.com/IBM/predict-flight-delay-using-r4ml

## Overview

In this Code Pattern we will use R4ML, a scalable R package, running on IBM Watson Studio to perform various Machine Learning exercises. R4ML provides various out-of-the-box tools to experiment with. This specific Code Pattern will provide a SVM (Suport Vector Machine) example to demonstrate the ease and power of R4ML in implementing scalable classification. 

We will use Airline On-Time Statistics and Delay Causes provided by [RITA](http://www.rita.dot.gov/) to predict future airline delays.

This Code Pattern will walk the user through the following conceptual steps:

* Use Jupyter Notebooks to load, visualize, and analyze data.
* Run notebooks in IBM Watson Studio.
* Load packages and data and do initial transformation and various feature engineering.
* Use the built-in SVM algorithm from R4ML to predict whether an airline will be delayed or not.
* Observe the output accuracy and confusion matrix.
* Use Cross Validation to improve the accuracy of the classifications.

# Flow

![](https://raw.githubusercontent.com/IBM/predict-flight-delay-using-r4ml/master/doc/source/images/architecture.png)

1. Load the provided notebook into IBM Watson Studio.
2. The notebook interacts with an Apache Spark instance.
3. A sample big data dataset is loaded into a Jupyter Notebook.
4. R4ML, running atop Apache Spark, is used to perform machine data preprocessing and exploratory analysis.

## Included Components

* [IBM Watson Studio](https://dataplatform.ibm.com): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.
* [IBM Analytics for Apache Spark](https://console.ng.bluemix.net/catalog/services/apache-spark): An open-source cluster computing framework optimized for extremely fast and large scale data processing.
* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

## Featured technologies

* [Data Science](https://medium.com/ibm-data-science-experience/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [R4ML](https://github.com/SparkTC/r4ml): R4ML is a scalable, hybrid approach to ML/Stats using R, Apache SystemML, and Apache Spark.

## Blog

* https://aloknsingh.wordpress.com/2018/07/02/r4ml-airline-delay-prediction-using-svm/

## Links

* Watson Studio: https://datascience.ibm.com/docs/content/analyze-data/creating-notebooks.html.
* Data: http://stat-computing.org/dataexpo/2009/the-data.html