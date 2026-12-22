Project Title: StudentLens – Student Performance & Academic Behavior Analysis

1) Overview

StudentLens is a data science project focused on exploring and analyzing student performance and academic behavior using two public datasets: Mathematics (`student-mat.csv`) and Portuguese (`student-por.csv`).

The datasets contain information about students' demographic backgrounds, family relationships, study habits, social activities, school attendance, and academic grades.

The project aims to discover meaningful patterns and relationships within student data, understand the factors associated with academic performance, and explore differences between Mathematics and Portuguese students.

Throughout the project, Python, Pandas, Matplotlib, and Seaborn will be used for data exploration, data cleaning, statistical analysis, visualization, and eventually building an interactive dashboard.

2) Project Objectives

- Explore student demographic and academic information.
- Analyze students' study habits and academic behavior.
- Identify patterns associated with final academic grades.
- Compare Mathematics and Portuguese student datasets.
- Visualize categorical distributions and relationships between variables.
- Develop an interactive dashboard to present the findings.

3) Datasets:

This project uses two datasets:

`student-mat.csv`: Student performance in Mathematics, 395 rows
`student-por.csv`: Student performance in Portuguese, 649 rows

Both datasets include academic, social, family, and demographic attributes.

4) Project Structure

StudentLens/
├── datasets/
│   ├── student-mat.csv
│   └── student-por.csv
├── notebooks/
│   └── EDA.ipynb
├── README.md
└── .gitignore


5) Technologies & Libraries

- Python – Main programming language.
- Jupyter Notebook – Interactive development and analysis environment.
- Pandas – Data loading, manipulation, and exploration.
- Matplotlib – Data visualization.
- Seaborn – Statistical visualization and heatmaps.

6) Week 1 – Exploratory Data Analysis (EDA)

During the first week, the project focused on understanding the datasets and exploring student academic behavior.

Tasks Completed:

1. Data Loading and Initial Exploration
   - Loaded both datasets using Pandas.
   - Examined the first rows using `.head()`.
   - Inspected column names and data types using `.info()`.
   - Reviewed statistical summaries using `.describe()`.

2. Categorical Data Analysis
   - Selected interesting categorical variables, including:
     - `internet`
     - `higher`
     - `studytime`
     - `famsup`
   - Used `.value_counts()` to examine the distribution of student responses.

3. Missing Value Analysis
   - Checked for missing values using `.isnull().sum()`.
   - Confirmed that both datasets contain no missing values.

4. Grouping and Academic Performance Analysis
   - Used `.groupby()` to compare final grades (`G3`) across weekly study-time categories.
   - Calculated mean and median final grades for each study-time category.
   - Compared the results between Mathematics and Portuguese students.

5. Bar Chart Visualization
   - Created bar charts showing the distribution of students across weekly study-time categories.
   - Visualized the results separately for both datasets.

6. Cross-Tabulation and Heatmaps
   - Used `pandas.crosstab()` to examine the relationship between `studytime` and `higher`.
   - Created heatmaps using Seaborn to visualize the number of students in each category combination.
   - Generated separate heatmaps for Mathematics and Portuguese students.

7. Initial Findings
   - Most students in both datasets study between 2 and 5 hours per week.
   - Students in the 5–10 hours study-time category have the highest average final grades in both subjects.
   - Most students report having internet access and wanting to pursue higher education.
   - Neither dataset contains missing values.

Week 1: Completed

The initial exploratory data analysis, categorical analysis, group comparisons, bar charts, cross-tabulations, and heatmaps have been completed for both datasets.