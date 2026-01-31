# Human_Action_Detection
**Description:** This repository contains a machine learning pipeline to classify 12 distinct physical activities (e.g., jogging, jumping, sitting) using tri-axial accelerometer and gyroscope data from the MHEALTH dataset.

### Technical Highlights:


**Dataset:** Utilized high-frequency sensor data from the MHEALTH mobile health dataset.


**Class Balancing:** Addressed extreme class imbalance by downsampling the "None" activity class to 40,000 samples to ensure unbiased model training.


**Preprocessing:** Implemented RobustScaler to handle sensor outliers and utilized LabelEncoder for target variable preparation.


**Exploratory Data Analysis:** Developed sensor-specific visualizations for subject-based analysis, plotting signals for left ankle and right arm sensors.


**Models:** Benchmarked Random Forest, SVM, and KNN, utilizing GridSearchCV for hyperparameter optimization to achieve high classification precision
