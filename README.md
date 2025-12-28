## \## **Heart Attack Analysis \& Prediction**



##### A complete end-to-end Machine Learning project focused on analyzing heart disease data and predicting the likelihood of a heart attack using multiple classification algorithms.



---



#### **## 📌 Project Overview**



##### Cardiovascular diseases are one of the leading causes of death worldwide.  

##### This project aims to analyze patient health data, extract meaningful insights using Exploratory Data Analysis (EDA), and build predictive machine learning models to classify the presence of heart disease.

##### 

##### The workflow follows a \*\*real-world data science pipeline\*\*:

##### \- Data understanding

##### \- Data cleaning

##### \- Feature engineering

##### \- Model building

##### \- Model evaluation

##### \- Model comparison



---

#### 

#### **## Dataset Description**



##### The dataset contains medical attributes such as:

##### 

##### \- Age  

##### \- Sex  

##### \- Chest pain type (cp)  

##### \- Resting blood pressure (trtbps)  

##### \- Maximum heart rate achieved (thalach)  

##### \- Exercise induced angina (exang)  

##### \- ST depression (oldpeak)  

##### \- Number of major vessels (ca)  

##### \- Thalassemia (thal)  

##### \- Target variable (presence of heart disease)

##### 

---



#### **##  Exploratory Data Analysis (EDA)**



##### The following analyses were performed:

##### 

* ##### &nbsp;Univariate Analysis

##### \- Distribution plots for numerical variables

##### \- Count plots and pie charts for categorical variables

##### 

* ##### &nbsp; Bivariate Analysis

##### \- Feature vs target comparisons

##### \- FacetGrid visualizations

##### \- Box plots, swarm plots, and pair plots

##### \- Correlation analysis using heatmaps

##### 

* ##### EDA helped identify:

##### \- Feature distributions

##### \- Class imbalance

##### \- Outliers

##### \- Strongly correlated features

##### 

##### ---

##### 

#### **## Data Preprocessing \& Feature Engineering**

##### 

##### \- Handled missing values

##### \- Detected and treated outliers using statistical methods

##### \- Applied transformations (winsorization, square-root scaling)

##### \- Performed One-Hot Encoding on categorical variables

##### \- Split data into training and testing sets

##### 

##### ---

##### 

#### **##  Machine Learning Models Used**

##### 

##### The following models were trained and evaluated:

##### 

##### | Model | Accuracy | AUC Score |

##### |-----|---------|-----------|

##### | Logistic Regression | ~87% | ~88% |

##### | Decision Tree | ~83% | ~85% |

##### | Support Vector Machine (SVM) | ~83% | ~89% |

##### | Random Forest | \*\*~90%\*\* | \*\*~93%\*\* |

##### 

##### ---

##### 

#### **## Hyperparameter Optimization**

##### 

##### \- GridSearchCV was applied to tune model hyperparameters

##### \- Optimized Logistic Regression and Random Forest models

##### \- Improved generalization and performance stability

##### 

##### ---

##### 

#### **## Model Evaluation**

##### 

##### Models were evaluated using:

##### \- Accuracy Score

##### \- ROC Curve

##### \- Area Under Curve (AUC)

##### 

##### ROC curves were plotted for:

##### \- Baseline models

##### \- GridSearchCV-optimized models

##### 

##### ---

#### 

#### **##  Final Conclusion**



##### After evaluating all models, the \*\*Random Forest Classifier\*\* delivered the best overall performance with the highest accuracy and AUC score.

##### 

##### This makes Random Forest the preferred model for heart attack prediction in this project.



---



#### **## 🛠️ Technologies \& Libraries Used**



##### \- Python  

##### \- NumPy  

##### \- Pandas  

##### \- Matplotlib  

##### \- Seaborn  

##### \- Scikit-learn  



---



#### **## 🚀 How to Run the Project**



##### 1\. Clone the repository

##### 2\. Install dependencies:

##### &nbsp;  ```bash

##### &nbsp;  pip install -r requirements.txt



