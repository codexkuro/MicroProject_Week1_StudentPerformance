# 🧩 Week 1 — Student Performance EDA

## 🎯 Goal  
Explore student grade data to understand the factors that influence exam results, both numerically (study hours, attendance, previous grades, tutoring sessions) and categorically (social status, parents' education level, etc.).

---

## 📊 Project Overview
This project focuses on **Exploratory Data Analysis (EDA)** of student performance datasets.  
The main objective is to find patterns, trends, and relationships between features that may affect student exam scores.

Steps taken:
1. **Data Cleaning**  
   - Removing duplicate data  
   - Handling missing values  
   - Standardizing data types  

2. **Exploratory Data Analysis (EDA)**  
   - Analyzing correlations between numerical and categorical features  
   - Visualizing relationships between features  
   - Drawing relevant insights for predicting student performance  

---

## 🧠 Key Insights

### 🔹 Numerical Features
- Exam Score has a **high correlation** with:
  - **Hours Studied**
  - **Attendance**
  - **Previous Score**
  - **Tutoring Session**
- This means that the more students study, attend class, and have tutoring sessions, the higher their potential exam scores will be.

---

### 🔹 Categorical Features
- Encoded categorical features show a **low correlation (±0.10)** between variables.
- This means that categorical features are **independent** and **not redundant**, which is good for the performance of the Machine Learning model later on.

---

### 🔹 Column Relationships
#### 📈 Exam Score vs Hours Studied
- Generally, the more hours spent studying, the higher the exam score.  
- However, studying too long does not always guarantee a high score — it could be due to **overstudy** or excessive study stress.

#### 📅 Exam Score vs Attendance
- There is a small positive correlation: **the higher the attendance, the higher the exam score.**
- However, high attendance does not guarantee good results. Some students with near-perfect attendance still get low scores, suggesting that **the quality of learning is more important than the quantity of attendance.**

#### 💤 Exam Score vs Sleep Hours
- Interesting: there are students who only sleep 4 hours but score almost perfectly.  
- This shows that **lack of sleep can be associated with high scores**, possibly because that time is used for studying.  
- But this can also be a double-edged sword — **lack of sleep can also cause performance to decline** if the time is instead used for other things such as playing games.

#### 🎓 Exam Score vs Parental Education Level
- It seems logical: students with highly educated parents often have better grades.  
- But this is **not absolute** — many students with parents who only have a high school education can still achieve high grades, showing that **personal effort remains the main factor.**

---

## 💾 Dataset
The dataset contains various information about students, such as:
- Hours Studied  
- Attendance  
- Sleep Hours  
- Parental Education  
- Tutoring Session  
- Exam Score  


---

## 🧩 Weekly Insight
> This week, I learned how seemingly simple data such as study hours or attendance can provide deep insights into **student learning quality**.  
> Sometimes it's not who studies the longest, but who **studies most effectively**.

---

## ⚙️ Tools
- Python (Pandas, Matplotlib, Seaborn)
- Google Colab
- GitHub

---

**Author:** @codexkuro
📆 Week 1 — Microproject: *Student Performance EDA*
