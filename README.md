# Multi-Dimensional Analysis of Job Market Requirements Across Industries

## Project Overview

This project analyzes job postings across multiple industries to identify patterns in skill requirements, work modes, experience expectations, educational qualifications, and employment types.

The study combines data preprocessing, exploratory data analysis, statistical hypothesis testing, and machine learning to understand how job requirements differ across industries and identify groups of jobs with similar skill profiles.

## Objectives

- Analyze job posting distributions across different industries.
- Identify the most frequently required skills and their industry-wise patterns.
- Examine experience, education, certification, and work-mode requirements.
- Statistically test relationships between selected job characteristics.
- Predict whether a job posting explicitly mentions prior experience requirements.
- Identify clusters of job postings based on their skill requirements.
- Explore the demand for skills beyond a job's primary domain and identify groups of jobs with similar skill profiles.

## Dataset

Job posting datasets were collected from multiple job platforms and sources, including Ashby, Greenhouse, RemoteOK, Lever, and other job platforms.

The datasets were standardized and combined into a common structure for analysis.

Important attributes include job title, company, location, job description, posting date, industry, employment type, work mode, experience requirements, educational qualifications, certifications, and extracted skills.

## Methodology

### 1. Data Collection and Preprocessing
- Collection and integration of job posting datasets.
- Standardization of column names and formats.
- HTML cleaning and text processing of job descriptions.
- Duplicate removal and description-length filtering.
- English-language filtering.
- Industry classification using predefined keyword and taxonomy rules.
- Feature extraction from job descriptions.

### 2. Stratified Sampling

The initial filtered dataset contained 3,833 job postings. To make the principal statistical analysis manageable while maintaining representation across selected industries, a curated sample of 181 job postings was selected.

The 181-posting sample was used for EDA, hypothesis testing and classification. The larger dataset of 3,833 postings was retained separately for skill-based clustering.

### 3. Feature Engineering

The following features were extracted or derived:

- Entry-level classification
- Prior experience requirements
- Minimum experience in years
- Degree requirements
- Certification requirements
- Employment type
- Work mode
- Required skills

### 4. Exploratory Data Analysis (EDA)

EDA was conducted using descriptive statistics and visualizations to examine:
- Job postings across industries.
- Experience requirements across industries.
- Most frequently required skills.
- Skill distribution across industries using heatmaps.

### 5. Hypothesis Testing

Four hypotheses were investigated:

| Hypothesis | Variables | Statistical Test |
|---|---|---|
| H1 | Entry-level classification vs prior experience | Chi-square test |
| H2 | Entry-level vs non-entry-level skill requirements | Mann–Whitney U test |
| H3 | Work mode vs experience requirements | Kruskal–Wallis test |
| H4 | Degree requirements across industries | Chi-square test |

A significance level of 0.05 was used for statistical testing.

### 6. Machine Learning Experiments

**Experiment A: Predicting Explicit Prior Experience Requirements**

- Predict whether job postings explicitly mention prior experience requirements.
- Compare classification models against a majority-class baseline.
- Use repeated stratified cross-validation and hold-out evaluation.
- Evaluate using accuracy, balanced accuracy, precision, recall, F1-score, macro-F1, and ROC-AUC.

**Experiment B: Clustering Job Skill Profiles**

- Represent job postings using binary skill-indicator vectors.
- Calculate Jaccard distances between skill profiles.
- Apply Agglomerative Hierarchical Clustering and K-Means.
- Evaluate clustering using Silhouette Score, Adjusted Rand Index (ARI), and Normalized Mutual Information (NMI).
- Interpret clusters based on skill prevalence, industry composition, and job characteristics.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Structure

```text
EDS_JOB_PROJECT/
│
├── EDS_JOB_PROJECT.ipynb
├── Dataset Files/
     ├── sampled_dataset
├── Supporting Python Files/
├── out/
│   └── Generated intermediate datasets
└── figs/
    └── Generated visualizations
```

## How to Run

1. Clone or download this repository.
2. Open `EDS_JOB_PROJECT.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the required CSV datasets and supporting Python files.
4. Update the dataset and output directory paths according to your environment.
5. Execute the notebook cells in sequential order.
6. Review the EDA visualizations, hypothesis-testing results, and machine learning experiments.

## Expected Outcomes

- Understanding of job market trends across industries.
- Identification of frequently demanded skills and industry-specific skill patterns.
- Insights into experience, education, and work-mode requirements.
- Statistical evidence regarding relationships between job characteristics.
- Evaluation of classification models for predicting explicit experience requirements.
- Discovery and interpretation of job groups with similar skill profiles.

## Conclusion

This project provides a multi-dimensional analysis of job market requirements by combining statistical analysis and machine learning. It aims to uncover patterns in industry-specific hiring expectations and skill demands, providing insights into the changing requirements of the job market.
