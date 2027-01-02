# Multi-Disease Prediction System

## Project Overview
This project aims to develop a Multi-Disease Prediction System using Patient Records, Medical Images and Deep Learning.

## Week 01 – Dataset Selection and Verification
Three independent disease datasets were selected:

### 1. Cardiovascular Disease
- Dataset: [Cardiovascular Disease Dataset](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)
- File: `cardio_train.csv`
### 2. Diabetes
- Dataset: [Diabetes Prediction Dataset](https://www.kaggle.com/datasets/iammustafatz/diabetes-prediction-dataset)
- File: `diabetes_prediction_dataset.csv`
### 3. Pneumonia
- Dataset: [Chest X-Ray Pneumonia Dataset](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- Data: Chest X-ray images

## Week 01 Work Completed
- Selected three independent disease datasets.
- Examined dataset structure, columns and target labels.
- Defined separate feature dictionaries and eligibility rules.
- Checked missing values and duplicate records.
- Counted and verified Pneumonia images.

## Week 02 Data Preprocessing
- Loaded and inspected the Cardiovascular Disease and Diabetes datasets.
- Inspected clinical units, categorical values and missing data.
- Created separate preprocessing pipelines for each disease.
- Fitted imputers and encoders using training data only.
- Transformed test data separately.
- Verified transformed feature names and dimensions.

## Week 03 Medical Image Preparation
- Created image manifests with filename-derived patient IDs.
- Performed patient-level Train, Validation and Test splitting.
- Converted images to grayscale and resized them to 224×224.
- Configured and visualized image augmentation.
- Saved processed images and separate CSV manifests.
- Verified image counts and zero patient/group overlap across splits.

## Repository Structures
- `Week_01_Dataset_Selection_and_Verification.ipynb`
- `Week_02_Data_PreProcessing.ipynb`
- `Week_03_Medical_Img_Preparation.ipynb`
- `README.md` – Project information
- `.gitignore` – Excludes datasets and temporary files


**Note:** Dataset files are not included in this repository. Please refer to the Kaggle links above.
