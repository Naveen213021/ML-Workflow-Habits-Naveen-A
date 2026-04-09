# ML Workflow Assignment

## Task 1

**Label Column:**
repeat_purchase_flag

**Justification:**
This column indicates whether the customer made a repeat purchase within 30 days, which is the outcome we want the model to predict.

**Data Leakage Column:**
discount_used_on_repeat_order

**Justification:**
This column contains information about the repeat purchase order itself, which would not be known at the time of prediction and would leak future information into the model.


## Task 2

**Step 1: Exploratory Data Analysis (EDA)**  
Before training a model, it is important to explore the dataset to understand distributions, detect missing values, and identify relationships between variables.

**Step 2: Data Preprocessing / Feature Engineering**  
The data should be cleaned and prepared by handling missing values, scaling features if needed, and selecting relevant variables so the model can learn meaningful patterns.
