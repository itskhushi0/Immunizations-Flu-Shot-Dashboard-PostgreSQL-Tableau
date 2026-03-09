# Flu Shot Dashboard - 2022

## Overview
This project creates a **comprehensive flu shots dashboard** for the year 2022. The dashboard provides insights into the distribution of flu shots among patients based on **age, race, county**, and overall statistics. It also tracks:

- The **running total** of flu shots administered throughout the year  
- The **total number of flu shots given**  
- A **list of patients** and their flu shot status  

The dashboard helps healthcare administrators make **data-driven decisions** and understand vaccination patterns across populations.

---

## Key Insights

- **Elderly populations** had the highest compliance across age categories  
- **Young adults (18–34) and adults (35–49)**, especially **White and Other ethnicities**, showed low compliance  
- Flu shots **peak around April** and decline over the rest of the year  
- Counties like **Hampshire** and **Duke** may need targeted campaigns to increase compliance  

**Recommendations:**

- Colleges and businesses should advocate flu shots for younger populations  
- Doctors and public health campaigns should encourage vaccinations earlier in the year  

---

## Data Sources
The data is generated using fake data from Sythnea. We use two primary tables:

- **Patients Table:** Contains patient demographics (birthdate, race, county, etc.)  
- **Immunizations Table:** Includes information about immunization events, specifically flu shots

---

## Methodology

### Step 1: Identify Active Patients
We filter for **active patients** who:

- Had encounters between **Jan 1, 2020 – Dec 31, 2022**  
- Are **alive**  
- Are **at least 6 months old** by Dec 31, 2022  

A **Common Table Expression (CTE)** named `active_patients` is used to filter these patients.

### Step 2: Flu Shot Data for 2022
Another CTE, `flu_shot_2022`, identifies patients who received a flu shot in 2022:

- Flu shot code: `'5302'`  
- Date range: **Jan 1, 2022 – Dec 31, 2022**  
- Aggregates data to find each patient’s **earliest flu shot date**

### Step 3: Building the Dashboard
We construct a query that:

- Retrieves patient demographics (birthdate, race, county, first and last name, unique IDs)  
- Joins with `flu_shot_2022` to indicate **flu shot status** (`Yes`/`No`)  
- Provides the **earliest flu shot date** if applicable  
- Filters out **inactive patients**  

---

## Dashboard Components

1. **Percentage of Patients Receiving Flu Shots**  
   - Stratified by **Age**, **Race**, **County (map)**, and **Overall**  

2. **Running Total of Flu Shots**  
   - Visual representation of cumulative shots over 2022  

3. **Total Number of Flu Shots Administered**  
   - Displays the total count of flu shots  

4. **Patient Flu Shot Status Table**  
   - Lists patients and whether they received a flu shot  

---

## Dashboard Screenshot

![Flu Shot Dashboard](Dashboard.png)

---

## Other Requirements

- Only **active patients** included  
- Patients must be **≥ 6 months old**  
- Data analysis highlights areas for **improved flu shot outreach**

---

## Tools & Technologies

- **SQL** (PostgreSQL) for data cleaning and aggregation  
- **Tableau** for interactive dashboard visualization  

---

## Conclusion
This dashboard provides a **comprehensive view** of flu shot administration in 2022, offering insights across demographics, geography, and time. It enables **data-driven public health strategies** and targeted campaigns to improve vaccination compliance.
