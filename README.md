# **PROJECT REPORT**

## Author: 
- Luna DesRoches

## **INTRODUCTION**
The project was undertaken to analyze a collection of Starbucks Orders and make inferences about customers order trends. 
\
\
Research Questions:
1. Which stores are the busiest/when are they the busiest
2. How much do people order from Starbucks on average?

Hypothesis: Rewards Members spend more on average compared to Non-Members


## **SELECTION OF DATA**
The source of the dataset is \
Kaggle: [Starbucks Customer Ordering Patterns](https://www.kaggle.com/datasets/likithagedipudi/starbucks-customer-ordering-patterns) \
Data Preview:
![Raw Data](Images/Raw%20Data.png)
Cleaned Data:
![Cleaned Data](Images/Cleaned%20Data.png) \
Cleaned by removing uneeded columns and converting the "order_time" data type to Date Time format. 

## **METHODS**
Analysis Tools:
* NumPy
* Pandas
* Matplotlib
* Scipy
* Seaborn

Inference Tools:
T-Tests

## **RESULTS**
### What stores are the busiest/when are they the busiest? 
The busiest store is Store-238
![Busiest Stores](Images/top_30_stores.png)

Stores are the busiest at 8 am
![Distribution by Hour](Images/order_distribution_by_hour.png)

### How much do people order from Starbucks on average?
Customers most commonly order ~$13 worth of products from Starbucks. 
![Average Total Amount](Images/total_price_distribution.png)

### The hypothesis was found to be true. 
Non-Members spend on average: $14.09 \
Rewards Members spend on average: $15.72

![](Images/rewards_member_spend.png)

## **DISCUSSION**
What might the answer imply and why does it matter?\
The answer implies that if you spend more money you are more likely to be a rewards member, so you can recieve all the benefits from the rewards. 

## **SUMMARY**
1. The busiest store is # 238
2. Stores are most busy at 8 am
3. Customers spend ~$13 at a time. 
4. Members spend ~$1.63 compared to Non-Members
