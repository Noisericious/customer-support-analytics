Overview

This project demonstrates an end-to-end Business Intelligence workflow using Python, SQLite, SQL, and Power BI. The objective was to simulate a realistic customer support environment and analyze operational performance through data generation, database management, SQL querying, exploratory data analysis, and interactive dashboard development.

The dataset was generated programmatically using Python and enriched with business rules to reflect realistic customer support scenarios.

Project Objectives
Generate a realistic customer support dataset
Design a relational database
Perform SQL-based business analysis
Explore the data using Python
Build an interactive Power BI dashboard
Extract business insights from operational data
Dataset

The project contains three related tables:

Customers
Column
customer_id
country
customer_type
signup_date
Tickets
Column
ticket_id
customer_id
agent_id
created_date
category
priority
status
resolution_time_hours
satisfaction_score
Agents
Column
agent_id
agent_name
team
Business Rules

To make the dataset more realistic, several business rules were implemented during data generation:

Premium customers tend to provide higher satisfaction scores.
High-priority tickets generally require longer resolution times.
Technical and Bug Report tickets are more time-consuming than Billing or Account issues.
Only resolved tickets receive customer satisfaction ratings.
Resolution time negatively influences customer satisfaction.
Technologies
Python
Pandas
NumPy
SQLite
SQL
Jupyter Notebook
Power BI Desktop
Project Workflow

Python Data Generation

↓

CSV Export

↓

SQLite Database

↓

SQL Analysis

↓

Exploratory Data Analysis (EDA)

↓

Power BI Dashboard

SQL Analysis

Example business questions answered during the project:

Which ticket category generates the highest workload?
Which support agents handle the most tickets?
What is the average resolution time by priority?
How does customer satisfaction vary across customer types?
Which ticket categories require the longest resolution time?
Power BI Dashboard
Executive Overview
KPI Cards
Monthly Ticket Trend
Tickets by Category
Resolution Time by Category
Customer Satisfaction by Customer Type
Priority Distribution
Top Support Agents
Operational Analysis
Team Performance
Ticket Status Distribution
Category × Priority Matrix
Agent Performance Table
Resolution Time Analysis
Business Insights
Key Findings
Technical tickets generated the largest workload.
Bug Report tickets required the longest average resolution time.
Premium customers achieved the highest satisfaction scores.
Most tickets were classified as Low priority.
Longer resolution times were associated with lower customer satisfaction.
Repository Structure
customer-support-analytics/
│
├── data/
├── notebooks/
├── sql/
├── powerbi/
├── images/
├── README.md
└── requirements.txt
Future Improvements

Possible future enhancements include:

SLA compliance tracking
First response time analysis
Ticket channel analysis (Email, Chat, Phone)
Regional customer analysis
Time intelligence (Month-over-Month and Year-over-Year comparisons)
Predictive models for ticket resolution time
Author

Daniel Hajdók

This project was created as part of my Data Analytics and Business Intelligence portfolio to demonstrate practical skills in Python, SQL, SQLite, and Power BI.
