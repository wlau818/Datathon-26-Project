# Datathon-26-Project
We will be providing Data Metrics and Machine Learning Models to analyze a data health set relating to accessibility. 
# Team name: EqualCare
**Introduction:**
The National Health Interview Survey (NHIS) Adult Summary Health Statistics dataset, provided by the U.S. Centers for Disease Control and Prevention (CDC), contains aggregated survey data on health conditions, access to care, and unmet health needs for adults aged 18 and over. This dataset is broken down by condition, demographic group, and year, offering a rich resource to explore who gets help, who faces delays, and where invisible barriers exist in care-seeking. 

As a Datathon participant, our team are trying to analyze this data to uncover patterns, inequities, and insights about access to care. These findings can help reveal barriers, suggest interventions, and tell a story about the human experience of navigating health systems.

# Table of Contents
**Data Preprocessing**

In the very begining, we started with preprocessing the data. To initially understand the dataset given, we loaded [Access_to_Care_Dataset.csv](https://github.com/slg8023/Datathon-26-Project/blob/96ea1a2542863e95d60db2fbf37da0675d5d155f/Access_to_Care_Dataset.csv) into the dataframe. When processing, we noticed flagged observations that indicated unreliable estimates. We therefore processed it to maintain a well-contained structure. Details can be found in this Jupyter Notebook [Data_preprocessing.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/96ea1a2542863e95d60db2fbf37da0675d5d155f/Data_preprocessing.ipynb).

**Data Analysis & visualization**
Then we did data analysis and visualization.
* **Subgroup Analysis & Taxonomy Review**

  In this section, we are trying to answer this question : Which subgroups experienced the highest rates of delayed or unmet care? We sparked top 5 subgroups for delayed media care did not get needed healthcare services or take medications as needed due to financial constraints. Youu can access this Excel File [Subgroup_Analysis.xlsx](https://github.com/slg8023/Datathon-26-Project/blob/96ea1a2542863e95d60db2fbf37da0675d5d155f/Subgroup%20Analysis.xlsx)
* **Data trends within care accessibility and health outcomes**

  In this next section, we are trying to answer the question - How do patterns differ by health topics? We found general trends of health topic development with years. See these two Jupyter notebook: [HealthOutcomeChange.ipynb] (https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/HealthOutcomeChange.ipynb) & [DelayedCareChanges.ipynb](https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/DelayedCareChanges.ipynb)
* **Barrier differences by age, gender and income**

  In addition, we also looked at how barrier differences by age, gender and income as well as geographical locations. We saw disparities across income levels as well as gender and age groups. Check these out: [Subgroup_Accessibility_Barriers.ipynb](https://github.com/slg8023/Datathon-26 Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/Subgroup%20Accessibility%20Barriers.ipynb) & this tableau for hotspot graph [Barrier_hotspots.twbx](https://github.com/slg8023/Datathon-26-Project/blob/9c03e41d6034f2911a5226dc29966c66afac7947/Barrier_hotspots.twbx)

* **
