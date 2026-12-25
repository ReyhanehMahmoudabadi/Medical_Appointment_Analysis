# 🏥 Medical Appointment Attendance & No-Show Analysis

## 📌 About the Project

This project focuses on **Exploratory Data Analysis (EDA)** of medical appointments in Brazil to investigate patient attendance patterns and identify factors associated with missed appointments.

The analysis explores patient demographics, medical conditions, appointment schedules, and SMS reminders to better understand the factors related to patient attendance.

## 📂 Dataset

The dataset contains **110,527 medical appointments** and **14 features**, providing information about patients, appointment dates, health conditions, and attendance status.

- **Dataset Name:** Medical Appointment No Shows
- **Original Author:** Vitor D. S. Silva (joniarroba)
- **Original Source:** Kaggle
- **File Format:** CSV

🔗 **Dataset Sources:**

- [GitHub Dataset](https://github.com/ksatola/Medical-Appointments-No-Shows/blob/master/noshowappointments-kagglev2-may-2016.csv)
- [Kaggle Dataset](https://www.kaggle.com/datasets/joniarroba/noshowappointments)

## 🎯 Project Objectives

- Understand the dataset structure and characteristics.
- Identify missing values, duplicates, and invalid data.
- Explore patient demographics and appointment characteristics.
- Analyze attendance patterns and no-show rates.
- Investigate relationships between different variables.
- Apply statistical tests to evaluate significant differences and associations.

## 🔍 Analysis Process

### 1️⃣ Data Understanding
- Dataset structure and dimensions
- Column names and data types
- Variable descriptions and classification

### 2️⃣ Data Quality
- Missing values detection
- Duplicate records detection
- Invalid value checks
- Outlier investigation
- Date consistency checks

### 3️⃣ Data Cleaning
- Reviewing invalid age records
- Handling data quality issues
- Investigating outliers

### 4️⃣ Data Preprocessing
- Datetime conversion
- Date feature extraction
- Weekday extraction
- Categorical variable encoding

### 5️⃣ GroupBy Analysis
- Gender
- Appointment Weekday
- SMS Received
- Hypertension
- Alcoholism
- Scholarship
- No-show Status

### 6️⃣ Statistical Analysis
- Mean, Median, and Mode
- Minimum and Maximum
- Variance and Standard Deviation
- Quartiles and Interquartile Range (IQR)
- Skewness and Kurtosis
- Histograms and Frequency Distributions

### 7️⃣ Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Individual feature distributions
- Numerical and categorical variable exploration

**Bivariate Analysis**
- Age vs No-show
- Age vs Hypertension
- Age vs Diabetes
- SMS Received vs No-show

**Multivariate Analysis**
- Aggregated analysis
- No-show rate by age group
- No-show rate by gender
- Pairplot visualization

### 8️⃣ Hypothesis Testing

Three statistical tests were performed:

- **Chi-square Test:** Examining the association between SMS reminders and patient no-show.
- **Independent Samples T-test:** Comparing the mean age of patients who attended and those who missed their appointments.
- **Mann–Whitney U Test:** Comparing age distributions between the two groups.

## 📊 Key Findings

- A statistically significant association was found between receiving SMS reminders and patient no-show status.
- A statistically significant difference was observed in the mean age of patients who attended and those who missed their appointments.
- The Mann–Whitney U test also indicated a significant difference in age distributions between the two groups.

*Note: Statistical significance does not necessarily imply a causal relationship.*

## 🛠️ Technologies & Libraries

- 🐍 **Python** – Programming language
- 🧮 **Pandas** – Data manipulation and analysis
- 🔢 **NumPy** – Numerical operations
- 📊 **Matplotlib** – Data visualization
- 🎨 **Seaborn** – Statistical data visualization
- 📈 **SciPy** – Statistical analysis and hypothesis testing

## 📁 Project Structure

```text
Medical_Appointment_Analysis/
│
├── medical_appointment_analysis.ipynb
├── medical_appointment.csv
├── requirements.txt
└── README.md
```

## 🚀 How to Run

**1. Clone the repository:**

```bash
git clone https://github.com/ReyhanehMahmoudabadi/Medical_Appointment_Analysis.git
```

**2. Navigate to the project directory:**

```bash
cd Medical_Appointment_Analysis
```

**3. Install the required libraries:**

```bash
pip install -r requirements.txt
```

**4. Open the Jupyter Notebook:**

```bash
jupyter notebook medical_appointment_analysis.ipynb
```

Make sure the dataset file is available in the project directory before running the notebook.

## 👩‍💻 Author

**Reyhaneh Mahmoudabadi**

- [GitHub](https://github.com/ReyhanehMahmoudabadi)
- [Kaggle](https://www.kaggle.com/ReyhanehMahmoudabadi)

---

**Made with ❤️ by [ReyhanehMahmoudabadi](https://github.com/ReyhanehMahmoudabadi)**