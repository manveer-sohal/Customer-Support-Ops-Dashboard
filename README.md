# Customer-Support-Ops-Dashboard

Dashboard To analyze customer tickets

# Data

As of now the data comes from two csv files generated using chatGPT; lookup_priorty_sla.csv and tickets_raw.csv

# Step 1: Analyze the data

First I need to look throught the data, anaylze it and understand what I am working with.

## df.info()

I first noticed that the dataset had all data types set to objects. This is not optimal for analysis. I keep note that I need to make some conversions.

## df.describe()

Next I noticed that there are 1000 entries and resolved_at is missing values. This to me does not seem like an error but rather the fact that the tickets are yet to be closed.

# Step 1: Cleaning

As per the previous step I conducted; the cleaning step should only be converting the data types. This missing values in resolved_at do not need to be dealt with as this is a valid.
