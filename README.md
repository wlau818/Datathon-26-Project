# Accessibility of Healthcare and Health Conditions
### DubsTech Datathon 2026; Team name: EqualCare
#### Team members: Sophia Gould, Chloe Jin, Winnie Lau, Aarna Desai

We will be providing Data Metrics and Machine Learning Models to analyze a [data health](https://github.com/slg8023/Datathon-26-Project/blob/56192165993928958899c5acae1a0ebe27dd7faa/Access_to_Care_Dataset.csv) set relating to accessibility. 

### **Introduction:**
The [National Health Interview Survey (NHIS) Adult Summary Health Statistics dataset](https://data.cdc.gov/National-Center-for-Health-Statistics/DQS-NHIS-Adult-Summary-Health-Statistics/gj3i-hsbz/about_data), provided by the U.S. Centers for Disease Control and Prevention (CDC), contains aggregated survey data on health conditions, access to care, and unmet health needs for adults aged 18 and over. This dataset is broken down by condition, demographic group, and year, and is a great resource to explore who gets help, who faces delays, and where invisible barriers exist in care-seeking. 

As a Datathon participant, our team is trying to analyze this data to uncover patterns, inequities, and insights about access to care. These findings can help reveal barriers, suggest interventions, and tell a story about the human experience of navigating health systems.

## Table of Contents
### **Data Preprocessing**

We started with preprocessing the data. To understand the dataset given, we loaded [Access_to_Care_Dataset.csv](https://github.com/slg8023/Datathon-26-Project/blob/96ea1a2542863e95d60db2fbf37da0675d5d155f/Access_to_Care_Dataset.csv) into the dataframe. When processing, we removed flagged observations that indicated unreliable estimates and maintain a well-contained structure. Details can be found in this Jupyter Notebook [Data_preprocessing.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/96ea1a2542863e95d60db2fbf37da0675d5d155f/Data_preprocessing.ipynb).

### **Data Analysis & Visualization**

* **Subgroup Analysis & Taxonomy Review**

  In this section, we are trying to answer the question: Which subgroups experienced the highest rates of delayed or unmet care? We identified the top 5 subgroups for the topics in healthcase access and equity, namely: delayed access to healthcare, did not get needed healthcare, taking medications not as prescribed, or did not access needed mental healthcare as needed due to financial constraints. The notebook used to conduct this analysis is [SubgroupsAnalysis.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/main/SubgroupsAnalysis.ipynb), and the table for the data is in this Excel File [Subgroup_Analysis.xlsx](https://github.com/slg8023/Datathon-26-Project/blob/96ea1a2542863e95d60db2fbf37da0675d5d155f/Subgroup%20Analysis.xlsx)
* **Data trends within care accessibility and health outcomes**

  In this next section, we are trying to answer the question: How do patterns differ by health topics? We found general trends of health topic development with years. See these two Jupyter notebook: [HealthOutcomeChange.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/HealthOutcomeChange.ipynb) & [DelayedCareChanges.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/DelayedCareChanges.ipynb).
* **Barrier differences by age, gender and income**

  In addition, we also looked at how barrier differences by age, gender and income as well as geographical locations. We saw disparities across income levels as well as gender and age groups. Check these out: [Subgroup_Accessibility_Barriers.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/Subgroup%20Accessibility%20Barriers.ipynb) & this tableau for a hotspot graph [Barrier_hotspots.twbx](https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/Barrier_hotspots.twbx).

* **Patterns in Health Topics**
  
  We further investigated if there were any predictive patterns based off the structure of the data: Asthma, Cancer, and Foundations and Disabilities. This is also preparation for our machine learning model. [Accessability_code_patterns_within_health_topics.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/f9ee80550d8d8148ded03cb21b7e01af740de38a/Accessability_code_patterns_within_health_topics.ipynb).

### Machine Learning Model

This is where we built our machine learning models to understand some of these questions:
- For a specific health topic and subgroup (e.g., angina in adults 65+), predict:
    - Estimated prevalence or percentage of delayed care for the next year
    - Projected unmet needs for that population
- For the dataset as a whole, predict trends in delayed or missed care over the next year
- Identify subgroups most at risk of falling through the cracks using clustering or anomaly detection techniques

We built two machine learning models for prediction in [Machine_learning_linear_regression.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/f9ee80550d8d8148ded03cb21b7e01af740de38a/Machine_learning_linear_regression.ipynb):
- **Linear Regression Model:** Estimating the association between heart disease prevalence and the prevalence of delayed access to care in the population. This LRM model predicted that 23.40% of the population would have limited healthcare accessibility within 2025.
- **Generalized Least Squared:** Estimating the association between heart disease prevalence and year and the prevalence of delayed access to care in the population. This model predicted that the percentage of the population who had limited access to healthcare would decrease from 23.84% in 2024 to 23.44% in 2025. []()

Through this process, we concluded that:
- The accessibility dataset did not have a direct correlation between heart disease and the 'Healthcare and access quality' taxonomy. This was due to the structer of the NHIS summary data set which did not include condition specific measures of healthcare access.

Another machine learning model was built for classification in [Machine_learning_KMeans.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/main/Machine_learning_KMeans.ipynb):
- **K-mean Clustering:** To identify the subgroups most at risk, we did a clustering analysis where each subgroup was assigned a cluster label, and a pairplot of the percentage estimates for each topic of healthcare access and disparity was are displayed for each subgroup. Thre clusters were used to separate the groups with high, medium, and low percentages of delayed or low access. We identified 9 subgroups under the cluster with the highest percentage prevalence across all topics. 

# Presentation & Websites!
Check out our slides: [Datathon '26 - EqualCare](https://docs.google.com/presentation/d/1N6bSnReBK-vEaXw_e6ZFZAXY50D2pUK3cPIwKNQ4cBk/edit?usp=sharing)
And our website: [EqualCare: Insights for Better Health](https://goulds4.wixsite.com/equalcare-with-a-sub)
