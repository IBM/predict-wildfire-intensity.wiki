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

For this Code Pattern, we will use [data on Wildfires](https://firms.modaps.eosdis.nasa.gov/active_fire/#firms-txt) from [NASA](https://earthdata.nasa.gov/) to predict the intensity of Wildfires, using [Watson Studio](https://console.bluemix.net/catalog/services/watson-studio) [Machine Learning](https://console.bluemix.net/catalog/services/machine-learning).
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

## Blog Author

## Blog Content

# Links

* [title](link): description
