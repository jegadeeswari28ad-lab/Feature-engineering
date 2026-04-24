# 🚦 Indian Roads Accident Analysis & Prediction

## 📌 Project Overview

This project focuses on analyzing and predicting road accident patterns using a real-world **Indian roads dataset**. The goal is to preprocess the data, perform exploratory analysis, and build machine learning models to understand factors affecting accidents.

---

## 🎯 Objectives

* Clean and preprocess raw dataset
* Handle missing values and inconsistent data
* Perform feature engineering
* Build predictive models
* Evaluate model performance

---

## 📂 Dataset

The dataset contains information such as:

* Accident ID
* Date and Time
* Weather conditions
* Road type
* Traffic density
* Vehicle type
* Driver condition
* Accident severity
* Risk score

---

## ⚙️ Data Preprocessing

The following steps were performed:

* Removed unnecessary columns (`accident_id`)
* Handled missing values in `festival` column
* Converted `date` into:

  * Year
  * Month
  * Day
* Encoded categorical variables using:

  * Label Encoding / One-Hot Encoding
* Scaled numerical features using **StandardScaler**

---

## 📊 Exploratory Data Analysis (EDA)

* Distribution of accidents by weather and road type
* Impact of traffic density on accidents
* Relationship between driver condition and accident severity
* Visualization using:

  * Matplotlib
  * Seaborn

---

## 🤖 Machine Learning Models

The following models were implemented:

* Logistic Regression
* Decision Tree
* Random Forest

---

## 📈 Model Evaluation

Models were evaluated using:

* Accuracy Score
* Confusion Matrix
* ROC Curve & AUC Score

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Navigate to the project folder:

   ```bash
   cd your-repo-name
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the notebook/script:

   ```bash
   python main.py
   ```

---

## 📌 Results

* Identified key factors influencing accidents
* Built models to predict accident severity and risk
* Achieved good accuracy with Random Forest

---

## 🔮 Future Improvements

* Use deep learning models
* Integrate real-time traffic data
* Deploy as a web application

---

## 👩‍💻 Author

Jegadeeswari

---

## ⭐ Acknowledgement

This project is developed as part of a mini project for academic purposes.
