# ElearningStudentSegmentation-Engagement-Based Student Segmentation System

## 📌 Project Overview
ElearningStudentSegmentation is a data-driven student segmentation project designed to analyze learner engagement and performance patterns on an online learning platform. Using unsupervised machine learning (K-Means clustering), students are grouped into meaningful segments to enable personalized learning paths, targeted interventions, and improved learner outcomes.

---

## 🎯 Objectives
- Identify distinct student learning behavior groups.
- Enable personalized content recommendations and academic support.
- Provide actionable insights for EdTech platforms.
- Demonstrate applied clustering and data preprocessing skills.

---

## 🗂️ Dataset Description
The dataset consists of behavioral and performance metrics collected from an online course platform.

### Key Features:
| Column | Description |
|--------|-------------|
| `TimeSpentOnCourse` | Total time spent on the course |
| `NumberOfVideosWatched` | Number of video lectures watched |
| `NumberOfQuizzesTaken` | Number of quizzes attempted |
| `QuizScores` | Average quiz score |
| `CompletionRate` | Percentage of course completed |
| `UserID` | Unique student identifier (dropped) |
| `CourseCompletion` | Target/outcome variable (dropped) |

---

## 🔧 Tools & Technologies
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**
- **Scikit-learn**
- **Google Colab / Jupyter Notebook**

---

## 🧠 Methodology

### 1️⃣ Data Preprocessing
- Loaded dataset and performed exploratory data analysis.
- Removed non-informative and target-based columns (`UserID`, `CourseCompletion`).
- Selected only relevant numerical features for clustering.
- Verified feature distributions using histograms.
- Applied **StandardScaler** for feature scaling.

---

### 2️⃣ Optimal Cluster Selection
- Implemented the **Elbow Method** using Within-Cluster Sum of Squares (WCSS).
- Tested cluster sizes from 1 to 10.
- Identified **4 optimal clusters** based on the elbow point.

---

### 3️⃣ Model Training & Segmentation
- Applied **K-Means Clustering** with `n_clusters = 4`.
- Assigned cluster labels to each student.
- Exported the segmented dataset as a CSV file.

---

### 4️⃣ Visualization
- Reduced dimensionality using **Principal Component Analysis (PCA)**.
- Visualized student clusters in 2D space.
- Plotted distribution of students across segments.

---

### 5️⃣ Business Interpretation & Personalization
Cluster medians were analyzed to generate business-friendly student profiles:

| Segment | Label | Description |
|--------|-------|-------------|
| 0 | Efficient Achievers | High performance with moderate engagement |
| 1 | Passive Learners | Low engagement and low performance |
| 2 | Steady Learners | Consistent engagement and average performance |
| 3 | High Achievers | High engagement and high performance |

---

## 📊 Sample Outputs
- Elbow plot showing optimal number of clusters.
- PCA scatter plot displaying student segments.
- Segment distribution bar chart.
- Segment profiles table based on median feature values.

---

## 🚀 Business Use Cases
- 🎯 Personalized learning paths
- 📉 Early dropout risk detection
- 📈 Engagement optimization strategies
- 🧑‍🏫 Instructor intervention planning
- 📊 Learning analytics dashboards




