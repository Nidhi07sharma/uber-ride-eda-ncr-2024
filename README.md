# Uber Ride Analytics Dataset 2024 – NCR Region
### Python EDA & Power BI Business Intelligence Dashboard

End-to-end analysis of Uber ride bookings in the NCR region for 2024, combining **Python-based Exploratory Data Analysis (EDA)** with an interactive **Power BI dashboard** to analyze ride performance, operational efficiency, payment reliability, customer engagement, and retention.

---

## Project Overview

This project presents an end-to-end analysis of Uber ride bookings in the NCR region during 2024.

The project was developed in two stages:

1. **Python EDA** – Data cleaning, exploratory analysis, statistical summaries, and business insight generation.
2. **Power BI Dashboard** – Transformation of the analytical findings into interactive dashboards for business reporting and decision-making.

The analysis focuses on:

- Booking and completion performance
- Cancellation and incompletion behavior
- Vehicle performance
- Payment method reliability
- Time-based demand patterns
- Trip efficiency and segmentation
- Customer engagement and retention
- Revenue and operational performance

---

# Business Questions

The analysis aims to answer:

- How is overall booking and completion performance?
- Which vehicle types contribute most to rides and revenue?
- What factors are associated with cancellations?
- Does payment method affect ride completion?
- How do ride distance and duration affect operational efficiency?
- Are customers returning after their first ride?
- How does customer retention change over time?
- Where are the major operational and revenue risks?

---

# Dataset Description

The dataset contains ride-level information for Uber bookings in NCR during 2024, including:

- Booking details (Date, Time, Status, IDs)
- Trip metrics (Ride Distance, Trip Duration, Wait Time)
- Vehicle information
- Booking value / revenue
- Cancellation and incompletion reasons
- Payment methods
- Ratings (Driver & Customer)
- Time-based attributes (Hour, Day, Month, Peak vs Non-Peak)

---

# Python EDA

The Jupyter Notebook covers the following analytical areas:

1. Data Cleaning & Missing Value Treatment
2. Ride Status Analysis
3. Driver vs Customer Cancellation Behavior
4. Vehicle Type Performance Analysis
5. Payment Method Impact on Completion Reliability
6. Time-Based Demand & Pricing Analysis
7. Trip Efficiency & Distance Segmentation
8. User Engagement & Retention Analysis

### Python Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Power BI Dashboard

The cleaned and analyzed data was further used to build an interactive Power BI dashboard.

The dashboard is divided into three business-focused pages.

## Dashboard 1 – Business Overview & Booking Performance

Focuses on overall business performance and ride outcomes.

### Key Metrics

- Total Bookings
- Completed Rides
- Completion Rate
- Cancellation Rate
- Total Revenue
- Average Booking Value

### Analysis

- Booking status distribution
- Revenue by vehicle type
- Bookings and revenue trends by month
- Completion and cancellation performance
- Payment method reliability
- Key Influencers affecting booking status

---

## Dashboard 2 – Ride Efficiency & Operations

Focuses on operational efficiency and trip characteristics.

### Key Metrics

- Average Wait Time
- Average Trip Duration
- Average Trip Distance
- Average Speed
- Revenue per Minute
- Revenue per Ride

### Analysis

- Revenue by vehicle type
- Ride distance by vehicle type
- Trip duration trends
- Monthly wait time and trip duration
- Trip segmentation: Short, Medium, Long
- Long-trip cancellation behavior
- Operational efficiency

---

## Dashboard 3 – Customer Engagement & Retention

Focuses on customer behavior and repeat usage.

### Key Metrics

- Total Customers
- Completed Customers
- Repeat Customer Rate
- Repeat Booking Rate
- Average Rides per Customer

### Analysis

- New vs Returning Customers by Month
- Customer ride frequency
- Monthly customer retention
- Repeat customer behavior
- First and last completed ride
- Completed rides per customer

---

# Key Business Insights

### 1. Low Customer Retention

The analysis shows extremely low repeat usage.

- Completed ride repeat customer rate: **~0.49%**
- Repeat booking rate: **~0.81%**
- Average rides per customer: **~1**

This indicates a strong one-time usage pattern and suggests that improving the first-ride experience could be important for customer retention.

---

### 2. Payment Reliability

UPI is the most frequently used payment method but shows significantly weaker completion performance than other payment methods.

Completion performance is substantially higher for other payment methods such as Cash, Card, and Wallet.

This suggests a potential payment-related operational issue contributing to incomplete or cancelled bookings.

---

### 3. Long-Distance Trips

Long-distance rides represent the majority of completed trips.

The analysis shows:

- Average trip distance: **~26 km**
- Average trip duration: **~30 minutes**
- Average speed: **~52 km/h**

Long-distance trips also account for a large share of cancellations, making reliability for these trips an important business opportunity.

---

### 4. Ride Efficiency

Completed rides generate approximately:

- **₹16.92 revenue per minute**
- **₹26 average trip distance**
- **~0.87 km/min trip efficiency**

The long average trip duration also means drivers complete approximately two rides per hour.

---

# Business Recommendations

Based on the analysis:

### Improve Payment Reliability
Investigate UPI-related cancellation and incompletion issues and identify whether failures occur during payment authorization, booking confirmation, or driver assignment.

### Improve First-Ride Experience
Since repeat usage is extremely low, focus on improving reliability and transparency during the customer's first completed ride.

### Reduce Long-Trip Cancellations
Investigate the operational causes behind cancellations on long-distance rides.

### Monitor Customer Retention
Track monthly cohorts and identify customer segments with stronger repeat behavior.

### Improve Operational Efficiency
Use trip duration, distance, wait time, and vehicle-level metrics to identify opportunities for improving driver utilization.

---

# Dashboard Preview

## Dashboard 1 – Business Overview

![Dashboard 1](Screenshots/dashboard_1.png)

## Dashboard 2 – Ride Efficiency & Operations

![Dashboard 2](Screenshots/dashboard_2.png)

## Dashboard 3 – Customer Engagement & Retention

![Dashboard 3](Screenshots/dashboard_3.png)

---

# Project Structure

```text
Uber-Ride-Analytics-2024/
│
├── Uber_Ride_EDA_NCR_2024.ipynb
│
├── PowerBI/
│   └── Uber_Ride_Analytics.pbix
│
├── Screenshots/
│   ├── dashboard_1.png
│   ├── dashboard_2.png
│   └── dashboard_3.png
│
└── README.md
