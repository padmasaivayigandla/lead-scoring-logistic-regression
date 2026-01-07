Lead Scores Analysis using Logistic Regression
==============================================
Project Overview:
X Education is an online education company that generates a large number of leads daily, but only about 30% of them convert into paying customers. The objective of this project is to identify high-potential (hot) leads using data-driven techniques so that the sales team can focus their efforts more effectively.

In this project, a logistic regression model is built to assign a lead score between 0 and 100 to each lead, where higher scores indicate a higher probability of conversion.

Business Objective:
- Improve lead-to-sale conversion rate from ~30% toward **80%**
- Prioritize high-quality leads for sales follow-ups
- Reduce time and effort spent on low-potential leads

Dataset
=======
- ~9,000 historical lead records
- Target variable: `Converted` (1 = Converted, 0 = Not Converted)
- Features include:
  - Lead Source
  - Total Time Spent on Website
  - Total Visits
  - Last Activity
  - Demographic and behavioral attributes

> Note: Certain categorical values such as "Select" were treated as missing values during preprocessing.
> Note: The dataset is part of an academic case study and is not publicly shareable.

Tools & Technologies
====================
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

Approach
========
1. Data cleaning and handling missing values  
2. Exploratory Data Analysis (EDA)  
3. Feature encoding and scaling  
4. Logistic Regression model building  
5. Model evaluation using:
   - Confusion Matrix
   - Accuracy, Precision, Recall
6. Lead score generation (0–100 scale)
7. Business recommendations

Key Visuals:
- Confusion Matrix – Evaluates model prediction performance  
- Lead Score Distribution – Helps identify score thresholds for hot leads  

Files in this Repository:
- 'Lead_Scores_Analysis.ipynb' – Complete analysis and model
- 'screenshots/' – Key model and business visuals
- 'reports/' – Summary report (PDF)
- 'presentation/' – Business presentation (PDF)

Key Outcomes:
- Clear separation between high and low conversion leads
- Actionable lead scoring framework
- Strong balance between business goals and model performance

Author
Padma Sai Vayigandla
Data Science Learner
