# Apollo Hospitals: Appointment No-Show and Patient Engagement Analysis

An end-to-end Exploratory Data Analysis (EDA) in Python on 75,000 hospital appointments (2022-2024) to understand why patients miss appointments and what Apollo can do about it.

## Business Problem
A significant share of booked appointments at Apollo Hospitals end in no-shows. This reduces doctor utilisation and revenue and affects patient health outcomes. The goal of this project is to find which patients, slots, and services carry the highest no-show risk and to recommend practical actions.

## Dataset
| File | Rows | Columns | Description |
|---|---|---|---|
| apollo_appointments_fact.csv | 75,000 | 52 | One row per appointment |
| apollo_doctors_dim.csv | 320 | 15 | One row per doctor (joined on doctor_id) |

## Tools Used
Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook

## Analysis Sections
1. Business Overview: volume trend, outcome split, booking channel mix
2. No-Show Analysis: specialty, city, lead time, time of day, weekday vs weekend, appointment type, channel
3. Reminder and Engagement Effectiveness: reminder type, prior no-show history, members, repeat patients
4. Patient and Demographic Segmentation: age, gender, chronic condition, visit reason, age distribution by specialty
5. Financial Performance: revenue lost to no-shows, revenue by specialty and type, city revenue, payment mode, insurance
6. Doctor Utilisation and Service Quality: utilisation, wait time, duration vs satisfaction, experience vs fee

## Key Findings
- The overall no-show rate is **15.9%**.
- Reminders matter most: no-show is **30.2%** with no reminder and **11.4%** with SMS + WhatsApp + Call, a reduction of about **62%**.
- Home Visits (26.2%) and Video Consults (21.1%) have far higher no-show than In-Clinic visits (12.2%).
- No-show rises with booking lead time, from 14.3% (1-3 days) to 22.0% (22-30 days).
- Patients with 3 or more past no-shows miss **32.7%** of appointments, compared with 15.2% for patients with none.
- No-shows caused an estimated loss of about **Rs 1.97 crore** (~21% of potential revenue).
- Insurance reduces a patient's out-of-pocket cost by about **45%**.

## Recommendations
1. Send multi-channel reminders to every patient, starting with Home Visit and Video Consult.
2. Confirm bookings made more than three weeks in advance.
3. Build a high-risk patient list based on past no-shows and contact them earlier.
4. Give first-time patients a welcome call or extra reminder.
5. Use overbooking or a waitlist for weekend and evening slots.

## Methodology Notes
- No-show rate = No-Show / (Completed + No-Show + Cancelled), excluding Scheduled appointments.
- Revenue and quality metrics are calculated on Completed appointments only.
- The value "None" in some columns means "not applicable" and is not treated as missing.

## How to Run
1. Download the notebook and the two CSV files into the same folder.
2. Open `Apollo_No_Show_Analysis.ipynb` in Jupyter Notebook.
3. Run all cells (Kernel > Restart and Run All).
