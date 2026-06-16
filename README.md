# Forest Cover Prediction Using Machine Learning

## Project Overview

Forest cover prediction is an important task in environmental monitoring and ecosystem management. This project aims to develop intelligent machine learning models capable of accurately classifying forest cover types using cartographic and environmental attributes.

Multiple machine learning algorithms and ensemble learning techniques were implemented and compared to identify the most suitable model for multiclass forest cover classification.

---

## Problem Statement

Develop a predictive system capable of accurately classifying forest cover types using topographical and environmental features.

---

## Dataset Information

The project uses the **Forest Cover Type dataset**, which contains cartographic variables and environmental attributes associated with different forest cover categories.

### Dataset Characteristics

| Attribute          | Description               |
| ------------------ | ------------------------- |
| Number of Samples  | 15,120                    |
| Number of Features | 55                        |
| Number of Classes  | 7                         |
| Problem Type       | Multiclass Classification |
| Feature Type       | Numerical                 |
| Missing Values     | None                      |

---

## Project Workflow

1. Import Required Libraries
2. Dataset Loading
3. Dataset Overview and Initial Exploration
4. Missing Value Analysis
5. Target Variable Analysis
6. Exploratory Data Analysis
7. Feature and Target Separation
8. Data Preprocessing
9. Feature Selection
10. Machine Learning Model Development Using Selected Features
11. Model Comparison and Final Model Selection Using All Features
12. Hyperparameter Tuning of Extra Trees
13. Feature Importance Analysis
14. Confusion Matrix and Classification Report
15. Model Saving and Loading
16. Final Insights
17. Recommendations
18. Challenges Faced
19. Future Scope
20. Final Conclusion

---

## Machine Learning Models Used

* Logistic Regression
* Decision Tree
* Random Forest
* Gradient Boosting
* AdaBoost
* Extra Trees
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)
* XGBoost

---

## Model Performance Comparison (Selected Features)

| Model                        | Accuracy |
| ---------------------------- | -------: |
| Tuned Extra Trees            |   86.94% |
| Extra Trees                  |   86.64% |
| Random Forest                |   85.22% |
| XGBoost                      |   84.23% |
| K-Nearest Neighbors (KNN)    |   78.77% |
| Decision Tree                |   77.88% |
| Gradient Boosting            |   77.28% |
| Support Vector Machine (SVM) |   73.08% |
| Logistic Regression          |   67.49% |

---

## Final Model

### Tuned Extra Trees Classifier

The Extra Trees classifier achieved the highest testing accuracy of approximately **86.94%** after hyperparameter tuning and was selected as the final model because of its superior predictive performance and strong generalization capability.

---

## Feature Selection

SelectKBest with ANOVA F-test was used to reduce dimensionality from **55 features to 20 important features**.

### Important Features

* Elevation
* Horizontal Distance to Roadways
* Horizontal Distance to Fire Points
* Horizontal Distance to Hydrology
* Hillshade 9 AM
* Slope
* Wilderness Area 4

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Joblib
* Jupyter Notebook

---

## Model Files

The trained model and preprocessing artifacts are generated within the notebook and therefore are not included in this repository due to file size limitations.

Generated files:

```text
forest_cover_model.pkl
scaler.pkl
feature_selector.pkl
```

These files can be recreated by executing the notebook.

---

## Applications

* Forest resource management
* Environmental monitoring
* Land cover classification
* Ecological research
* Biodiversity conservation
* Geographic Information Systems (GIS)
* Sustainable forestry planning

---

## Future Scope

* Integration with GIS and remote sensing systems
* Deployment as a web application
* Utilization of larger datasets
* Exploration of deep learning techniques
* Automated hyperparameter optimization
* Real-time forest monitoring systems
* Cloud deployment and scalable prediction services

---

## Conclusion

This project demonstrates the effectiveness of machine learning techniques for multiclass forest cover prediction. Comparative analysis showed that ensemble learning methods consistently outperformed individual classifiers.

Hyperparameter tuning further improved the performance of the Extra Trees classifier, resulting in a testing accuracy of approximately **86.94%**.

Therefore, the Tuned Extra Trees classifier was selected as the final model and provides a strong foundation for intelligent environmental monitoring systems and sustainable forest management applications.

---

## Author

**Katta Srichakra**

MCA Student | Machine Learning Enthusiast
