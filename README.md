# Community Clinic Essential Medicine & Malaria Stock Monitoring System

**Course:** PROG101 – Principles of Programming Logic and Design  
**Institution:** Limkokwing University of Creative Technology, Sierra Leone  
**Student Name:** Alfred Benedict Alie Kargbo  
**Student ID:** 90500675  
**Target UN SDG:** SDG 3 – Good Health and Well-being  

---

## 1. Project Overview
In Peripheral Health Units (PHUs) across Sierra Leone, nurses and Community Health Officers (CHOs) rely heavily on manual paper registers to track essential medical supplies such as **Malaria ACTs**, **Oral Rehydration Salts (ORS)**, **Amoxicillin**, and **Malaria Rapid Diagnostic Tests (RDTs)**. Delayed stock counts often lead to sudden stockouts before replenishment arrives from the **District Medical Store (DMS)**.

This repository presents a **purely logical design** (plain-English algorithms, structured pseudocode, flowcharts, and modular logic) for monitoring essential medicine inventory, preventing stockouts, and flagging timely reorder alerts.

---

## 2. Core Logical Components
* **Variables & Constants:** Fixed reorder thresholds (`MINIMUM_STOCK_THRESHOLD = 20`) and zero-stock indicators (`CRITICAL_ZERO = 0`) alongside medicine inventory variables.
* **Decision Structures (`IF / ELSE`):** Evaluates remaining stock to classify items as `OK`, `LOW STOCK - REORDER FROM DMS`, or `OUT OF STOCK - URGENT`, while preventing negative stock counts.
* **Repetition Structures (`FOR / WHILE` Loops):** Processes multiple essential medicines in a single clinic audit cycle.
* **Modular Design (Functions):** Separates stock calculation, threshold evaluation, and summary reporting into clear, reusable logical modules.

---

## 3. Repository Structure
* `01_Problem_Analysis_and_Scope.md` – Sierra Leone PHU context, system boundaries, inputs, outputs, and business rules.
* `02_Variables_and_Plain_English_Algorithm.md` – Data dictionary and step-by-step plain-English logic.
* `03_Structured_Pseudocode.md` – Modular pseudocode using sequence, selection, and iteration.
* `04_Flowcharts/` – Visual logic diagrams (Mermaid / Draw.io exports).
* `Final_Report/` – Formatted Word document (`Tahoma, Size 10, 1.15 spacing, Justified`).
