# Road Collision Severity in Great Britain (2023)

## Project Objective

This project investigates whether road, time, lighting, weather, and junction conditions can help predict the severity of a reported road collision in Great Britain during 2023.

## Dataset

The dataset was obtained from the UK Department for Transport Road Safety Open Data. The original dataset contains 104,258 police-reported injury collisions and 44 variables.

After data preparation, we used 102,246 collision records and 16 input variables. The target variable was `collision_severity`, which has three classes:

- Slight
- Serious
- Fatal

## Methodology

We checked the data for duplicate records, missing values, coded missing values, and outliers. We extracted the month and hour from the date and time fields. Categorical variables were encoded so that they could be used by the classification models.

We compared three classification models:

- Decision Tree
- Random Forest
- Naive Bayes

The data was divided into 70% training data and 30% testing data. Because fatal collisions were rare, we used balanced accuracy, recall, precision, and confusion matrices to evaluate the models.

## Key Findings

Most collisions were classified as Slight, while Fatal collisions represented approximately 1.5% of the original data. Fatal collisions were associated with higher posted speed limits. Single-vehicle collisions also had a higher fatal proportion than collisions involving two or three vehicles.

Naive Bayes achieved the highest balanced accuracy among the three models at 0.403. It identified 74 of the 445 fatal collisions in the test set. However, the model still missed many severe collisions, so it should only be used as a supporting analysis tool.

## Files

- `notebooks_ISE Road Collision Project.ipynb` — Jupyter Notebook containing the analysis and models.
- `road_collisions_2023.csv` — Original 2023 collision dataset.
- `road_collisions_2023_prepared.csv` — Prepared dataset used for analysis.
- `Team3_Presentation-2(1).pptx` — Project presentation.

## Data Source

UK Department for Transport Road Safety Open Data:

https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

## Team Members

- Danah Alamri 
- Raniya Alzahrani 
- Najla Albalawi 
