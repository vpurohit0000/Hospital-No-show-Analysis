# 🏥 Hospital Appointment No-Show Analysis

## 📑 Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset Information](#dataset-information)
- [Project Workflow](#project-workflow)
- [Data Analysis](#data-analysis-process)
- [Machine Learning Models](#machine-learning-models)
- [Model Performance Comparison](#model-performance-comparison)
- [Power BI Dashboard](#power-bi-dashboard)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Author](#author)

## 📊 Dashboard Preview

### Appointment Overview
![Dashboard Page 1](screenshots/dashboard_page1.png)

### Patient Behavior Analysis
![Dashboard Page 2](screenshots/dashboard_page2.png)

## 📌 Project Overview

Missed hospital appointments create inefficiencies in healthcare systems, increase waiting times, and waste medical resources.
This project analyzes **hospital appointment data** to identify the factors influencing patient **no-shows** and builds **machine learning models** to predict missed appointments.

The project also includes an **interactive Power BI dashboard** to visualize patterns and generate actionable insights.

---

## 🎯 Objectives

* Analyze patterns in hospital appointment attendance
* Identify key factors influencing missed appointments
* Build machine learning models to predict no-shows
* Create an interactive dashboard for healthcare decision-making

---

## 🗂 Dataset Information

The dataset contains information about hospital appointments, including:

* Patient demographics (Age, Gender)
* Health conditions (Hypertension, Diabetes, Alcoholism)
* Appointment details (Scheduled Day, Appointment Day)
* Waiting time between scheduling and appointment
* SMS reminders
* Whether the patient attended or missed the appointment

Total records: **110,000+ appointments**

---

## 🔄 Project Workflow

1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Machine Learning Model Training
5. Model Evaluation and Comparison
6. Dashboard Creation in Power BI
7. Business Insights and Recommendations

## 🔎 Data Analysis Process

### 1️⃣ Data Cleaning

* Removed unnecessary columns
* Handled categorical variables
* Converted date columns to datetime format
* Created new features such as **WaitingDays** and **WeekDays**

### 2️⃣ Exploratory Data Analysis (EDA)

Key analyses performed:

* Gender vs No-Show Rate
* Waiting Time vs No-Show Rate
* Appointment Day vs Attendance
* Health Conditions vs No-Show
* Impact of SMS reminders

---

## 🤖 Machine Learning Models

Three classification models were trained to predict whether a patient will miss an appointment.

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | ~57%     |
| Decision Tree       | ~74%     |
| Random Forest       | ~78%     |

Random Forest achieved the **best overall performance**.

---

## 📊 Model Performance Comparison

| Model | Accuracy | Recall (No-show) | Precision (No-show) |
|------|------|------|------|
| Logistic Regression | 0.57 | 0.84 | 0.30 |
| Decision Tree | 0.74 | 0.33 | 0.34 |
| Random Forest | 0.78 | 0.22 | 0.41 |

## 📊 Power BI Dashboard

The project includes an interactive **Power BI dashboard** with two pages:

### 1️⃣ Appointment Analysis

Shows overall appointment statistics including:

* Total appointments
* Missed appointments
* No-show rate
* Impact of waiting time
* Impact of SMS reminders

### 2️⃣ Patient Behavior Analysis

Explores behavioral and health factors including:

* Appointment day analysis
* Hypertension vs attendance
* Diabetes vs attendance
* Alcoholism vs attendance

---

## 📈 Key Insights

* Approximately **20% of appointments are missed**.
* **Long waiting times significantly increase the probability of no-shows.**
* **SMS reminders have limited impact** on attendance.
* **Health conditions and demographics show minimal influence** compared to scheduling delays.

---

## 💡 Recommendations

* Reduce long waiting times by optimizing appointment scheduling.
* Send reminders **closer to appointment dates** rather than far in advance.
* Identify **high-risk patients** and apply targeted reminder strategies.

---

## 🛠 Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-Learn**
* **Matplotlib / Seaborn**
* **Power BI**

---

## 📁 Project Structure

```
Hospital-NoShow-Analysis
│
├── README.md
├── hospital_analysis.ipynb
├── noshowappointments - noshowappointments.csv
├── hospital_cleaned_dataset.csv
├── dashboard.pbix
└── screenshots
    ├── dashboard_page1.png
    └── dashboard_page2.png
```

---

## 🚀 Future Improvements

* Hyperparameter tuning of machine learning models
* Deployment of prediction model as a web application
* Real-time appointment prediction system for hospitals

---

## 👨‍💻 Author

**Vivek Purohit**

Computer Engineering Student
Interested in Data Analytics, Machine Learning, and Business Intelligence.

---

⭐ If you found this project useful, feel free to **star the repository**!