# Uber Ride Analytics Dataset 2024 – NCR Region

Exploratory Data Analysis (EDA) of Uber ride bookings in the NCR region for 2024, analyzing demand patterns, vehicle performance, payment reliability, cancellations, time-based trends, and user retention insights.

---

## Project Overview
This project presents an end-to-end **Exploratory Data Analysis (EDA)** of Uber ride bookings in the NCR region for the year 2024.  
The analysis focuses on understanding ride demand patterns, cancellations, vehicle performance, payment behavior, time-based trends, and customer retention.

The insights derived from this analysis support **data-driven decision making** and serve as a foundation for **future predictive modeling**, particularly fare prediction based on vehicle type and time of day.

---

## Objectives
The key objectives of this analysis are:

- Analyze overall booking volume, ride outcomes, and service reliability  
- Understand cancellation and incompletion behavior across drivers and customers  
- Evaluate vehicle-wise demand, pricing consistency, and revenue contribution  
- Study the impact of payment methods on ride completion reliability  
- Examine time-based demand patterns (Peak vs Non-Peak, Time of Day)  
- Assess customer engagement and retention behavior  
- Prepare features and insights for future price prediction models  

---

## Dataset Description
The dataset contains ride-level information for Uber bookings in NCR during 2024, including:

- Booking details (Date, Time, Status, IDs)
- Trip metrics (Ride Distance, Trip Duration, Wait Time)
- Vehicle information
- Cancellation and incompletion reasons
- Payment methods
- Ratings (Driver & Customer)
- Time-based attributes (Hour, Day, Month, Peak vs Non-Peak)

---

##  Key Analysis Sections
The notebook covers the following analytical areas:

1. Data Cleaning & Missing Value Treatment  
2. Ride Status Analysis (Completed, Cancelled, Incomplete)  
3. Driver vs Customer Cancellation Behavior  
4. Vehicle Type Performance Analysis  
5. Payment Method Impact on Completion Reliability  
6. Time-Based Demand & Pricing Analysis  
7. Trip Efficiency & Distance Segmentation  
8. User Engagement & Retention Analysis  

---

## Key Business Insights
- Non-peak hours account for higher booking volume than peak hours  
- UPI payment method shows significantly higher cancellation and incompletion rates  
- Vehicle pricing and price-per-km are highly standardized across categories  
- Long-distance trips generate higher revenue but also face higher cancellation risk  
- Customer retention is extremely low, indicating reliance on one-time users  
- Cancellation issues are more strongly linked to payment method than vehicle type  

---

## Tools & Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## Future Scope
- Build a **price prediction model** based on vehicle type, distance, and time of day  
- Develop **completion probability models** to reduce cancellations  
- Perform **customer segmentation** to improve retention  
- Integrate geographic analysis using pickup and drop locations 
