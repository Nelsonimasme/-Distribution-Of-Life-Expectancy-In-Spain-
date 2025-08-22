# -Distribution-Of-Life-Expectancy-In-Spain-
This project titled **"Distribution of Life Expectancy in Spain"** aims to analyze and visualize the age at which people commonly die in **Spain**. Understanding the distribution of life expectancy helps to identify patterns, disparities, and key demographic insights related to **mortality** 


## **Project Overview**

---

This project titled **"Distribution of Life Expectancy in Spain"** aims to analyze and visualize the age at which people commonly die in **Spain**. Understanding the distribution of life expectancy helps to identify patterns, disparities, and key demographic insights related to **mortality** in the country. **By examining the frequency of deaths across different age ranges**, this project will provides a clearer picture of public health outcomes, societal aging trends, and potential areas for **healthcare improvement**.

This analysis can assist policymakers, healthcare professionals, and researchers in:

* **Evaluating the effectiveness of healthcare services**,
* **Detecting early mortality trends or anomalies**,
* **Comparing life expectancy across gender, region, or socio-economic groups**,
* **And informing strategies for increasing lifespan and quality of life**.

The study leverages historical mortality and population data to generate insights that reflect the current **state of life expectancy in Spain**, ultimately contributing to a better understanding of the population's longevity.

---



## **Problem Statement**
The **ultimate goal** is to provide actionable insights that can help **policymakers, health officials, and researchers** better understand population aging, longevity trends, and areas needing health intervention or resource allocation.



## **Project Objectives**
---
1. **Analyze the Frequency Distribution of Death Ages:**
   To understand how life expectancy is distributed by identifying the most common ages at which people die in Spain.

2. **Identify Trends and Patterns:**
   To detect patterns over time or across demographics (e.g., gender, region) that influence life expectancy.

3. **Support Public Health Planning:**
   To provide data-driven insights that can inform public health policy, healthcare services, and resource allocation.

5. **Visualize Findings for Accessibility:**
   To present results through clear visualizations such as histograms.

---


## **Project Methodology**

---

1. **Data Collection**
   Collected from **World Health Organization (WHO)** Database

2. **Data Inspecting**

3. **Data Analysis**
   * Grouping individuals by age at death
   * Calculating the frequency and percentage of deaths at each age
   * Comparing mortality by gender and region (if data permits)
   * Identifying statistical measures like mean, median, and mode life expectancy

4. **Visualization**
   * Creating histograms distributions of age at death
   * Using **Histogram** plots to show age spread and outliers

---



## **Data Source**
**World Health Organization (WHO): Website**




## **Data Format**
This Data was Collected as a CSV File, which consist of some columns which are :

* `S/No`
* `First_Name`
* `Last_name`
* `Died_At`




## **Data Pre-processing**
**Data Loading**: 
Reading the Raw Dataset which originally existed as a CSV file into a Pandas Dataframe

__Task:__ Follow the appropriate steps in reading a CSV file into a pandas Dataframe, 

and  Read the data stored  in the csv file named:  `spain_life_expectancy` From my computer.

The resulting Dataframe is named : `spain_life_expectancy_df`



```python

# reading the Data csv File into Pandas


import pandas as pd

import numpy as np

import matplotlib.pyplot as plt


# SOLUTION
spain_life_expectancy_df = pd.read_csv("C:/Users/HP/Downloads/spain_life_expectancy.csv")


spain_life_expectancy_df


```

<img width="309" height="329" alt="Capture" src="https://github.com/user-attachments/assets/0f706650-4d22-4a70-81cc-5d3049e0fcbf" />



- **3. Handling Duplicates**:

```python

# solution

# re-counting our data point again 


# This shows that there was NO duplicates on our dataset


len(spain_life_expectancy_df)


```

<img width="469" height="186" alt="Capture" src="https://github.com/user-attachments/assets/7d3be1d4-46df-48f9-8863-5a7e5d742990" />



# **Cleaned Data**

```python

# Counting the total number of the dataset

# SOLUTION

len(spain_life_expectancy_df)



```

<img width="601" height="173" alt="Capture" src="https://github.com/user-attachments/assets/4af06af1-6403-46d3-b15d-6c4bd30058ff" />



# **Data Visualization**

```python

# Using Histogram to Visualize the distribution of life expectancy in Spain 

# SOLUTION

spain_life_expectancy_df["Died_At"].plot(kind = "hist")

# ADDING TITLE
plt.title("LIFE EXPECTANCY IN SPAIN IN YEAR 2000")

# ADDING LABEL
plt.xlabel(" life_expectancy")
plt.ylabel("frequency")

# SHOW PLOT
plt.show()

```

<img width="460" height="313" alt="Capture" src="https://github.com/user-attachments/assets/669bdc1c-4bf3-44bb-ba68-1478eb67fd17" />



# **Key Findings**
---
The distribution of life expectancy in Spain in the year 2000 shows that **the majority of deaths occurred between the ages of 70 and 80**, indicating a relatively **high life expectancy among the population**. Deaths before age 60 were notably less frequent, suggesting lower rates of premature mortality. Very few individuals lived beyond 90 years of age, as reflected by the sharp decline in frequencies at the highest age intervals. Overall, the data highlights that most Spaniards at that time reached their **mid- to late-70s** before passing away, reflecting the country’s strong public health standards and quality of life.





# **Conclusions**
---
The analysis of **life expectancy distribution in Spain in the year 2000** reveals that the majority of individuals lived into **advanced age**, with most deaths occurring **between 70 and 80 years**. This indicates a high overall life expectancy and reflects favorable health and social conditions during this period. While some deaths occurred before the **age of 60**, these were comparatively less frequent. The relatively low number of deaths beyond **age 90** further emphasizes that the seventh and eighth decades of life were the most common lifespan endpoints. Overall, the data underscores that Spain maintained a mature population structure, with longevity being the norm rather than the exception.




# **Reconmendation**
---
Based on the observed distribution of life expectancy in Spain in the year 2000, i hereby recommended that:

* **Healthcare resources and policies** continue to prioritize preventive care and chronic disease management for older adults, especially those in their 60s, 70s, and 80s, who represent the largest proportion of deaths.
* **Public health interventions** should target early detection and management of age-related illnesses to further extend healthy life expectancy.
* **Social support programs** and age-friendly community initiatives be strengthened to ensure that the growing population of older adults maintains quality of life and independence.
* **Further research** should investigate the underlying causes of premature mortality before age 60, to identify opportunities to reduce avoidable deaths in younger age groups.
* **Education and awareness campaigns** encourage healthy lifestyles across all age brackets to help shift the distribution further toward longer lifespans.
---





