🏥 Healthcare Data Management System — SQL Project

📘 Overview

The Healthcare Data Management System is a relational SQL project that models the operational and analytical processes of a hospital or clinic.
It demonstrates database design, data manipulation, and analytics using MySQL, covering essential modules like Patients, Doctors, Appointments, Prescriptions, and Billing.

The project aims to simulate a real-world healthcare workflow, showcasing how SQL can be used to extract insights and support data-driven decision-making in the medical field.

🧱 Database Structure

Database Name: healthdb

Table	Description
patients	Contains patient demographic details such as ID, name, gender, and contact info
doctors	Stores doctor information, including specialization and unique IDs
appointments	Connects patients and doctors with appointment date, reason, and type
billing	Includes financial details like billed amount, payment date, and status (Paid, Pending, Cancelled)
prescriptions	Stores medication details linked to specific appointments

Relationships

Each patient → multiple appointments
Each doctor → multiple appointments
Each appointment → one bill and one prescription

⚙️ Tech Stack
Component	Details
Database Engine	MySQL 8.0
Tool Used	MySQL Workbench
Language	SQL
Data Volume	5 interrelated tables with hundreds of entries

🔍 Key Features & Highlights
🩺 1. Patient & Doctor Management

Retrieve all patient and doctor information
Track patient visit frequency
Identify inactive patients or those without appointments

SELECT p.patient_id, p.first_name, p.last_name
FROM patients p
LEFT JOIN appointments a ON p.patient_id = a.patient_id
WHERE a.appointment_id IS NULL;

📅 2. Appointment Analytics

Analyze appointment trends by reason or specialty
Find patients with recent visits (last 30 days)

SELECT reason, COUNT(*) AS visit_count
FROM appointments
GROUP BY reason
ORDER BY visit_count DESC;

💰 3. Billing and Payment Insights

Calculate total, paid, and pending amounts
Identify top-paying patients
Generate monthly revenue summaries

SELECT DATE_FORMAT(payment_date, '%Y-%m') AS month, status, SUM(amount) AS total
FROM billing
GROUP BY month, status;

💊 4. Prescription Tracking

Fetch all prescriptions for pending payments
Summarize medication frequency and dosage totals

SELECT pr.medication, COUNT(*) AS usage_count
FROM prescriptions pr
GROUP BY pr.medication
ORDER BY usage_count DESC;

👨‍⚕️ 5. Doctor Performance Metrics

Count doctor appointments
Rank doctors by total billed revenue

SELECT d.first_name, d.last_name, d.specialty, SUM(b.amount) AS total_billed
FROM doctors d
JOIN appointments a ON d.doctor_id = a.doctor_id
JOIN billing b ON a.appointment_id = b.appointment_id
GROUP BY d.doctor_id
ORDER BY total_billed DESC;

📈 Analytical Insights

💵 Identify revenue patterns across departments

🧍‍♀️ Analyze gender-based patient statistics

⏰ Detect appointment trends by date and month

🩸 Understand which treatments or tests are most frequent

🚀 How to Run the Project

Install MySQL (v8.0 or later) and MySQL Workbench
Open MySQL Workbench and create a new database named healthdb
Import the dataset using the file healthdb.sql
Run the query script My project on healthcare.sql to generate reports
Modify and extend queries for additional insights

🧠 Learning Outcomes

Applied relational database design and normalization
Mastered JOIN operations, aggregate functions, and subqueries
Learned to extract business intelligence using SQL
Understood data consistency and integrity constraints

📊 Future Scope

Integration with Python or Power BI for visual dashboards
Implementation of Stored Procedures & Triggers
Building an interactive web-based hospital dashboard
Adding real-time updates with event scheduling

👩‍💻 Author

Prachee A. Meshram
📧 www.linkedin.com/in/prachee-a-meshram-975766296
🔗 GitHub Profile-https://github.com/PracheeAshokMeshram
