# Health360: Comprehensive Healthcare Risk & Disease Analysis

## 1. Project Overview
Health360 is an end-to-end healthcare data analytics and web integration project built using **Tableau Public** and **Python Flask**. It analyses clinical and lifestyle indicators across **5,000 patient records** to uncover key relationships between Body Mass Index (BMI), age, gender, cholesterol levels, and overall health risk scores.

## 2. Dataset & Data Preparation
* **Dataset:** Smart Healthcare Dataset (`5,000` patient records)
* **Key Attributes Analysed:** Age, Gender, BMI, Cholesterol, Blood Pressure, Glucose, Smoking, Alcohol, Exercise Level, Heart Disease, Diabetes, Stroke, and Health Risk Score.
* **Data Preparation:** Verified schema integrity, confirmed zero missing values across core clinical metrics, and formatted numeric measures and categorical dimensions in Tableau.

## 3. Calculated Fields
Three custom calculated fields were created in Tableau to segment patients into clinically actionable groups:
1. **BMI Category:**
   ```tableau
   IF [Bmi] < 18.5 THEN "Underweight"
   ELSEIF [Bmi] < 25 THEN "Normal"
   ELSEIF [Bmi] < 30 THEN "Overweight"
   ELSE "Obese"
   END
   ```
2. **Cholesterol Status:**
   ```tableau
   IF [Cholesterol] < 200 THEN "Normal (<200)"
   ELSEIF [Cholesterol] < 240 THEN "Borderline High (200-239)"
   ELSE "High (240+)"
   END
   ```
3. **Age Group:**
   ```tableau
   IF [Age] < 30 THEN "Young Adult (<30)"
   ELSEIF [Age] < 50 THEN "Middle-Aged (30-49)"
   ELSEIF [Age] < 65 THEN "Senior (50-64)"
   ELSE "Elderly (65+)"
   END
   ```

## 4. Data Visualizations
Five distinct visualizations were designed using a unified, accessible colour palette:
1. **Risk by Gender (Bar Chart):** Compares average Health Risk Scores across Female and Male cohorts, demonstrating consistent baseline risk (`100.0`) across genders.
2. **Cholesterol By Age (Line Chart):** Tracks average cholesterol across ages `15` to `80`, revealing persistently elevated levels (`210–240 mg/dL`) across all age brackets.
3. **BMI vs Cholesterol (Scatter Plot):** Plots individual patient BMI (`14–44`) against cholesterol (`150–300 mg/dL`), showing high cholesterol occurrences across every BMI range.
4. **Patients By Gender (Pie Chart):** Displays the cohort demographic split (`2,506` Female and `2,494` Male patients).
5. **Risk Breakdown By BMI and Cholesterol (Treemap):** Uses nested rectangles and colour intensity to cross-tabulate patient counts across all `BMI Category` and `Cholesterol Status` segments.

## 5. Responsive Dashboard & Analytical Story
* **Health360 Dashboard:** Combines all five charts in a responsive 2-row grid (`Automatic` sizing) with interactive cross-filtering (`Use as Filter`) and a global **`BMI Category`** dropdown filter applied across all worksheets.
* **Health360 Story (6 Scenes):** Guides stakeholders sequentially through cohort demographics, gender risk parity, age-cholesterol trends, BMI-cholesterol dispersion, calculated risk segments, and the interactive dashboard.

## 6. Web Integration (Python Flask)
* **Backend (`app.py`):** Lightweight Python Flask server rendering the web interface at `/`.
* **Frontend (`templates/index.html`):** Responsive HTML/CSS interface embedding both the live **Health360 Dashboard** and **Health360 Story** via the Tableau JavaScript Embed API (`viz_v1.js`).
* **Project Links:**
  * Tableau Public Workbook: https://public.tableau.com/app/profile/huzaifa.ahmad5388/viz/Health360_Healthcare_Analysis_17964824684660/Health360Story
  * GitHub Repository: https://github.com/siddiquihuzaifa0513-coder/health360-tableau-project
