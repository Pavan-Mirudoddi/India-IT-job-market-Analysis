# India IT Job Market Analysis

Author: Mirudoddi Pavan  
Domain: Data Analytics | Web Scraping | Exploratory Data Analysis (EDA)

---

## Project Overview

This project analyzes the Indian IT job market by collecting real-time job postings from the Indeed portal using web scraping techniques. The main objective is to understand hiring trends, role demand, salary patterns, city-wise opportunities, and seniority-based compensation.

The project uses Python for scraping, cleaning, analysis, and visualization to generate insights that help job seekers, students, and recruiters make informed career and hiring decisions.

Dataset and problem description are based on the project report :contentReference[oaicite:0]{index=0}

---

## Business Problem

The Indian IT job market generates thousands of job postings daily, but:

- Data is unstructured and scattered
- Hiring trends are difficult to track manually
- Salary comparisons across cities and roles are unclear
- Job seekers lack demand insights

This project solves these challenges using web scraping and data analysis.

---

## Objectives

- Scrape IT job postings from Indeed
- Clean and structure raw data
- Analyze demand across roles and cities
- Study salary distributions
- Perform hypothesis testing
- Provide data-driven recommendations

---

## Dataset Details

### Source
Indeed job portal

### Features Collected
- Job Title
- Company Name
- Location (City/State)
- Job Type
- Role Category
- Salary

### Target Variable
Salary (INR)

---

## Tools and Technologies Used

### Programming
- Python

### Web Scraping
- Selenium

### Data Processing
- Pandas
- NumPy

### Visualization
- Matplotlib

### Statistical Analysis
- SciPy

### Data Cleaning
- Regular Expressions (Regex)

---

## Project Workflow

### Step 1: Web Scraping
- Automated extraction using Selenium
- Handled dynamic web pages
- Stored results in CSV files

### Step 2: Data Cleaning
- Removed duplicates
- Handled missing values
- Standardized job titles and locations
- Converted salary to numeric format
- Created additional features such as city tier and seniority level

### Step 3: Exploratory Data Analysis
- Role demand analysis
- City-wise hiring trends
- Salary comparisons
- Role vs city distribution
- Salary distribution plots

### Step 4: Hypothesis Testing
- City tier vs salary
- Seniority vs salary
- Pearson correlation analysis

---

## Key Insights

### Role Demand
- MERN Stack Developer roles show highest demand
- Python, Java, and Data Engineer roles have strong demand
- Data-related roles are steadily increasing

### Top Hiring Cities
- Bengaluru leads hiring
- Hyderabad follows
- Pune, Chennai, and Gurugram show consistent demand

### Salary Trends
- Data Engineer roles offer highest average salary
- Developer roles offer mid-to-high salaries
- Data Analyst roles are suitable for entry-level candidates

### Seniority Impact
Higher experience leads to higher compensation.

### City Tier Impact
Tier-1 cities provide better salary opportunities.

---

## Hypothesis Testing Results

| Hypothesis | Result |
|-----------|---------|
| City Tier affects Salary | Significant |
| Seniority affects Salary | Significant |

Conclusion: Location and experience strongly influence pay.

---

## Visualizations Created

- Bar charts
- Scatter plots
- Box plots
- Stacked charts
- Salary distribution graphs

---

## Challenges Faced

- Dynamic website structure during scraping
- Handling inconsistent salary formats
- Missing and incomplete data
- Removing duplicates
- Standardizing location names

---

## Business Recommendations

### For Job Seekers
- Target Tier-1 cities
- Focus on backend, full-stack, and data engineering skills
- Build experience to reach senior roles

### For Freshers
- Start with entry-level roles like Data Analyst or Developer
- Upskill to transition to higher-paying roles

### For Recruiters
- Monitor role and city trends
- Offer competitive salaries to attract senior talent

---

## Project Structure

