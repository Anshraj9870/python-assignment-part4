# 📊 Student Performance Analysis & Prediction

This project focuses on analysing student performance data and building a machine learning model to predict whether a student will pass or fail.

The dataset used is small and simple, which helps in understanding each step clearly instead of focusing only on accuracy.

---
## Dataset
The dataset contains marks of students in different subjects along with attendance and study hours.
**Columns:**
- name
- math
- science
- english
- history
- pe
- attendance_pct
- study_hours_per_day
- passed (Target: 1 = Pass, 0 = Fail)
---
## Project Tasks

### Task 1: Data Exploration
- Loaded dataset using pandas
- Viewed data using `.head()`
- Checked shape and data types
- Generated summary statistics
- Counted pass and fail students
- Compared average subject scores (pass vs fail)
- Found top-performing student

---

###  Task 2: Data Visualization (Matplotlib)
Created the following plots:
1. Bar chart (average score per subject)
2. Histogram (math score distribution)
3. Scatter plot (study hours vs average score)
4. Box plot (attendance comparison)
5. Line plot (math vs science scores)

---

### Task 3: Data Visualization (Seaborn)
- Bar plots comparing math & science scores (pass vs fail)
- Scatter plot with regression lines (attendance vs performance)

---

### Task 4: Machine Learning
- Selected features and target variable
- Split data into training and testing sets
- Scaled features using StandardScaler
- Trained Logistic Regression model
- Evaluated model accuracy
- Compared actual vs predicted results
- Analysed feature importance

---

###  Bonus
- Predicted result for a new student
- Displayed prediction probability

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Files in Repository

- `students.csv` → Dataset
- `part4_visualization_ml.ipynb` → Main notebook
- `plot1_bar.png` to `plot5_line.png` → Matplotlib plots
- `plot6_seaborn_bar.png`, `plot7_seaborn_scatter.png` → Seaborn plots
- `plot8_feature.png` → Feature importance plot

---

##  Key Learnings

- How to explore and understand data
- How to create different types of visualizations
- Difference between Matplotlib and Seaborn
- Basic machine learning workflow
- Importance of feature scaling

---

## Note

Since the dataset is very small (only 15 students), the model accuracy may vary.  
The goal of this project is to understand the complete workflow, not to achieve perfect predictions.

---

## How to Run

1. Download or clone the repository  
2. Open the notebook in Jupyter Notebook or VS Code  
3. Make sure all required libraries are installed  
4. Run all cells step by step  

---

## Author
**Ansh Raj**  
Student Project – Data Analysis & Machine Learning
