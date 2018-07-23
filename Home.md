# Short Name

Predict Wildfire Intensity

# Short Description

Use NASA data with Watson Studio and Machine Learning to predict the intensity of wildfires

# Offering Type

Cognitive 

# Introduction

Some of the most devastating natural disasters are wildfires, and NASA helps us to understand these by providing data from satellites that measure their intensity, using the brightness of the fires as a proxy. We'll use Watson Studio and Machine Learning to train a model with this data, allowing us to make wildfire intensity predictions using the location on a map.

# Author

By Scott D'Angelo

# Code

* lhttps://github.com/IBM/predict-wildfires

# Demo

* N/A

# Video

* TBD

# Overview

For this code pattern, we will use [data on Wildfires](https://firms.modaps.eosdis.nasa.gov/active_fire/#firms-txt) from [NASA](https://earthdata.nasa.gov/) to predict the intensity of Wildfires, using [Watson Studio](https://console.bluemix.net/catalog/services/watson-studio) [Machine Learning](https://console.bluemix.net/catalog/services/machine-learning).
NASA provides data for various things, from weather and climate to solar flares and wildfire. This data is paid for by U.S. taxpayers and is free to use. The missing component is machine learning, which can take data and train a model to predict one of the features of the data set. For this example, we'll grab wildfire data and build a model that can predict intensity of the fire base on latitude and longitude.

When the reader has completed this Code Pattern, they will understand how to:

* Use [Watson Studio](https://console.bluemix.net/catalog/services/watson-studio) [Machine Learning](https://console.bluemix.net/catalog/services/machine-learning) to train a model.
* Gather data from NASA for Wildfires.
* Create a predictor for intensity of wildfires based on latitude and longitude.


# Flow

![](https://github.com/IBM/predict-wildfires/blob/master/doc/source/images/architecture.png)

1. Use Watson Studio to add data assets and services.
2. Create the Machine Learning Model in Watson Machine Learning.
3. User interacts with Web UI to choose location of a fire.
4. Web UI interacts with ML model to predict brightness of fire.

## Included components

* [Watson Studio](https://console.bluemix.net/catalog/services/watson-studio)
* [Machine Learning](https://console.bluemix.net/catalog/services/machine-learning)

## Featured technologies

* [Artificial Intelligence](https://medium.com/ibm-data-science-experience): Artificial intelligence can be applied to disparate solution spaces to deliver disruptive technologies.

# Blog

## Blog Title

Learn how to Predict Wildfire Intensity with Watson Studio and Machine Learning

## Blog Author

Scott D'Angelo

## Blog Content

IBM has launched [Call for Code](https://developer.ibm.com/callforcode/) in an attempt to empower and inspire software developers to help "Create applications that improve disaster preparedness, build resilient communities, and safeguard the health and well-being of individuals and institutions." With the help of the worldwide community of software developers, The Linux Foundation, UN Human Rights, and American Red Cross, IBM hopes to mitigate the effects of natural disasters.
But how to get started? IBM has developed [code patterns](https://developer.ibm.com/code/patterns/) to provide roadmaps for solving complex programming challenges. Each one contains code, diagrams, and instructions to give a developer what they need to solve a problem. For those answering the Call for Code, we have [Predict Wildfire Intensity](Pattern link here). This Pattern uses data from NASA and IBM Machine Learning to build a predictive model.
The data provided by NASA is high-quality, scientific data that is freely available thanks to the commitment of the space program and the taxpayers who fund it. Using information from [FIRMS (Fire Information for Resource Management)](https://firms.modaps.eosdis.nasa.gov/map/#z:3;c:-37.5,12.1;l:24hrs) we demonstrate how to build a predictive model with Watson Studio and Machine Learning. The satellites that circle the earth are able to capture the intensity of wildfires (and volcanos as well!), and this information can be used for ML training. The Predict Wildfire pattern will walk the developer through the steps to build this, as well as an interactive map that provides the UI.
How will you answer the Call for Code? What can you do with Watson Studio and Machine Learning to help mitigate disasters? Get started with this code pattern.

![video-to-gif](https://github.com/IBM/predict-wildfire-intensity/blob/master/doc/source/video/PredictWildfireDemo.gif)

# Links

* [IBM Call for Code](https://developer.ibm.com/callforcode/)Answer the Call for Code by building global solutions for disaster preparedness.
* [NASA FIRMS (Fire Information for Resource Management)](https://firms.modaps.eosdis.nasa.gov/map/#z:3;c:-37.5,12.1;l:24hrs)Fires in the last 24 hours.
* [Can Scientists Predict a Wildfire's Spread?](https://www2.ucar.edu/atmosnews/perspective/2990/can-scientists-predict-wildfire-s-spread)
* [Predict a Wildfire's Behavior in Real Time](https://www.scientificamerican.com/article/finally-a-way-to-predict-a-wildfires-behavior-in-real-time/)
