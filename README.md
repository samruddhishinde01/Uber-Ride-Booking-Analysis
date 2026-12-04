# Uber Ride Booking Analysis

## Project Overview

Uber Ride Booking Analysis is a data analytics project based on ride booking data.

The project analyzes booking performance, customer and driver cancellations, revenue, ride distance, ratings, payment methods, and high-demand locations.

Excel, SQL, Python, and Power BI were used to clean, analyze, and visualize the data.

---

## Objective

The main objective of this project is to:

- Analyze overall ride booking performance
- Understand booking status and ride trends
- Analyze customer and driver cancellations
- Identify common cancellation reasons
- Analyze revenue by vehicle type
- Identify popular pickup and drop locations
- Analyze payment methods and ratings
- Create an interactive Power BI dashboard
- Generate useful business insights

---

## Tools & Technologies

- **Excel** – Data cleaning and basic analysis
- **SQL (MySQL)** – Data querying and analysis
- **Python (Pandas)** – Data analysis
- **Power BI** – Interactive dashboard and data visualization

---

## Dataset

The dataset contains **150,000 ride booking records and 21 columns**.

Important columns include:

- Booking ID
- Booking Status
- Customer ID
- Vehicle Type
- Pickup Location
- Drop Location
- Avg VTAT
- Avg CTAT
- Customer and Driver Cancellation Details
- Incomplete Ride Details
- Booking Value
- Ride Distance
- Driver Ratings
- Customer Rating
- Payment Method

---

## Data Cleaning

The dataset was cleaned before analysis.

The following tasks were performed:

- Formatted Date and Time columns
- Checked for duplicate records
- Handled NULL values
- Replaced NULL values in cancellation and incomplete ride fields where appropriate
- Kept NULL values for fields where missing values were meaningful
- Corrected data types
- Prepared the dataset for analysis

---

## Excel Analysis

Excel was used for data cleaning and basic analysis.

The following tasks were performed:

- Cleaned and formatted the dataset
- Checked duplicate records
- Handled NULL values
- Used Pivot Tables for basic analysis
- Analyzed booking status
- Analyzed vehicle types
- Analyzed cancellations
- Analyzed ratings
- Analyzed payment methods
- Analyzed pickup and drop locations

---

## SQL Analysis

MySQL was used to perform queries and extract useful information from the dataset.

The analysis includes:

- Total bookings
- Booking status-wise count
- Popular vehicle types
- Total and average booking value
- Average ride distance
- Customer and driver cancellations
- Cancellation reasons
- Incomplete rides
- Top pickup and drop locations
- Revenue by vehicle type
- Average booking value by vehicle type
- Driver and customer ratings
- Payment method analysis

---

## Python Analysis

Python with Pandas was used for data analysis.

The analysis includes:

- Booking status analysis
- Vehicle type analysis
- Total and average booking value
- Ride distance analysis
- Cancellation analysis
- Cancellation reason analysis
- Rating analysis
- Location analysis
- Payment method analysis
- Revenue analysis by vehicle type

---

## Power BI Dashboard

An interactive Power BI dashboard was created to visualize the key findings.

The dashboard contains two pages:

### 1. Booking Overview

- Total Bookings
- Total Booking Value
- Average Booking Value
- Average Ride Distance
- Booking Status Distribution
- Vehicle Type-wise Bookings
- Revenue by Vehicle Type
- Top 10 Pickup Locations

### 2. Cancellation & Customer Insights

- Customer Cancellations
- Driver Cancellations
- Incomplete Rides
- Customer Cancellation Reasons
- Driver Cancellation Reasons
- Payment Method Analysis
- Top 10 Drop Locations
- Driver Ratings
- Customer Ratings

Interactive slicers are also provided for filtering the dashboard.

## Dashboard Preview
![Uber Booking Overview](screenshots/dashboard_page_1.png)

![Uber cancellation & customer insights](screenshots/dashboard_page_2.png)

## Key Insights

The project helps identify:

- Overall booking performance
- Popular vehicle types
- Revenue contribution by vehicle type
- Major customer and driver cancellation reasons
- High-demand pickup and drop locations
- Frequently used payment methods
- Driver and customer rating patterns

---

## Future Scope

The project can be further improved by:

- Adding detailed time-based booking trends
- Predicting ride demand
- Predicting cancellation probability
- Adding customer segmentation
- Automating dashboard updates
- Using Machine Learning for demand and cancellation prediction

---

## Conclusion

This project demonstrates how Excel, SQL, Python, and Power BI can be used together to transform raw ride booking data into meaningful business insights.

The analysis can help businesses understand booking trends, customer behavior, cancellations, revenue, and operational performance.


