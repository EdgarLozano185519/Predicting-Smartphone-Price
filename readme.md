# CSCA 5622 Final Project

This is a project for the CSCA 5622 course at University of Colorado Boulder.
This project is an introductory exploration of machine learning models. I attempt to predict the price for the future release of the iPhone 18 Pro.

# Predicting Smartphone Launch Price

There is usually excitement when the newest mobile smartphones are released to market. Unfortunately, most individuals who want to go out and buy the latest and greatest aren't going to know how much to budget to buy these new gadgets.
This is where machine learning can step in to help!
In this project, I will attempt to use ML models to predict the launch price of next year's iPhone 18 Pro smartphone for the U.S. market, in U.S. dollars. This could potentially be used to predict launch prices for newer mobile devices other than iPhone as well, provided that a good estimation of specifications can be made (most importantly RAM, Launch Year, camera specs, screen size, device weight, and battery capacity).
Buyers will have a good estimation of how much to budget for next year's phone. *Better start saving!*

## The Data

The data was obtained from: https://www.kaggle.com/datasets/abdulmalik1518/mobiles-dataset-2025

Features:
- Company Name
- Model Name
- Mobile Weight: Weight in grams.
- RAM (GB)
- Front Camera: Resolution of the front camera (MP).
- Back Camera: Resolution of primary rear camera (MP).
- Processor: The chipset or processor used in the device.
- Battery Capacity: The battery's holding charge amount (mAh).
- Screen Size (inches)
- Launched Price: The device's price at initial release. (Pakistan, India, China, USA, Dubai), but only USA price will be used
- Launch year: The year the device was launched.

All columns start off as strings as each column's rows contain its unit with its value.

For example:
- Mobile Weight: 190g
- RAM: 12GB

Total number of rows: 931

## How to Run

I used [Anaconda](https://www.anaconda.com/download) on Windows to develop and run the Jupyter notebook in this repository.
Running this in other notebook environments should also work, provided the data and images directories stay in place with respect to the notebook.

