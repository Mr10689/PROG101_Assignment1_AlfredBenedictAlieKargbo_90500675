# Step 1: Problem Analysis, Computational Thinking & Rationale

## 1. Problem Description & Why It Exists
In Peripheral Health Units (PHUs) across Sierra Leone—including Maternal and Child Health Posts (MCHPs), Community Health Posts (CHPs), and Community Health Centres (CHCs)—nurses and Community Health Officers (CHOs) manage essential medical supplies such as **Malaria ACTs**, **Oral Rehydration Salts (ORS)**, **Amoxicillin**, and **Malaria Rapid Diagnostic Tests (RDTs)**. Most clinics rely on manual paper registers and stock cards to record daily usage. Delayed stock counts and slow communication with the **District Medical Store (DMS)** often result in sudden stockouts or late restock requests.

## 2. Affected Groups & Community Impact
* **Patients:** Especially children under five and pregnant women who depend on timely malaria and dehydration treatment at local clinics.
* **Healthcare Workers:** PHU nurses and CHOs who spend extra time manually recounting stock and preparing emergency requisition forms.
* **Community Impact:** Consistent stock monitoring prevents avoidable treatment delays, reduces unnecessary referrals to distant district hospitals, and improves community trust in local clinics.

## 3. Proposed Logical Solution
A structured, step-by-step logical stock monitoring system that records each medicine's opening stock, adds supplies received from the DMS, subtracts doses dispensed to patients safely (preventing negative stock errors), compares the remaining stock against a minimum reorder threshold, and generates clear alerts (`OK`, `LOW STOCK - REORDER FROM DMS`, or `OUT OF STOCK - URGENT`).

## 4. Computational Thinking Process
* **Decomposition:** Breaking stock monitoring into four manageable sub-tasks: capturing medicine stock inputs, calculating updated stock balances, checking stock against reorder thresholds, and generating a summary reorder report.
* **Pattern Recognition:** Identifying recurring usage trends, such as higher Malaria ACT and RDT consumption during the rainy season and items that repeatedly drop below threshold before scheduled DMS deliveries.
* **Abstraction:** Focusing strictly on essential inventory data (medicine name, opening stock, quantity received, quantity dispensed, and reorder threshold) while excluding unrelated clinical diagnosis or financial billing details.
* **Algorithm Design:** Arranging these logical rules into a clear sequence of inputs, decisions, loops, and modular functions before implementation.

## 5. UN SDG, Open Source & Digital Public Goods (DPGs) Alignment
* **UN SDG 3 (Good Health and Well-being):** Directly supports universal access to safe, effective, and essential medicines at the community level by reducing clinic stockouts.
* **Open Source Software Justification:** Publishing the system's logical design openly removes licensing costs for Sierra Leone's health sector and allows local students, developers, and health NGOs to inspect, adapt, and improve the design freely.
* **Digital Public Goods (DPGs) Justification:** By being openly documented, reusable across districts, and designed for public health benefit without vendor lock-in, the solution aligns with Digital Public Good principles that promote digital inclusion and long-term sustainability.
