# Patient Records Analysis

## Project Overview
This project presents a descriptive analysis of patient hospital data, focusing on identifying patterns related to **specific health conditions** and **demographic attributes**. The goal is to summarize key insights that can support medical understanding and decision-making.

The analysis includes:
1. Number of male patients aged 30–40 who were hospitalized due to diabetes.
2. Range of hospital stay duration for each disease.
3. Most common blood types for each disease.
4. Hypertension patient count comparison between 'Urgent' and 'Emergency' cases.

The findings are supported with **data tables** and **visualizations** using Python libraries such as `pandas`, `matplotlib`, and `seaborn`.

---

## Dataset
The dataset contains the following features:

- `Name`
- `Age`
- `Gender`
- `Blood Type`
- `Medical Condition`
- `Date of Admission`
- `Admission Type`
- `Discharge Date`
- `Medication`
- `Test Results`
- `Doctor`
- `Hospital`
- `Insurance Provider`

Example records:

| Name        | Age | Gender | Blood Type | Medical Condition | Date of Admission | Admission Type | Discharge Date | Medication |
|------------ |---- |--------|----------- |----------------- |---------------- |--------------- |---------------|-----------|
| Bobby Jackson | 30  | Male   | B-         | Cancer           | 2024-01-31      | Urgent         | 2024-02-02    | Paracetamol |
| LesLie Terry  | 62  | Male   | A+         | Obesity          | 2019-08-20      | Emergency      | 2019-08-26    | Ibuprofen |

---

## Exploratory Data Analysis (EDA)

### Age Distribution
![Distribution of Age](images/output1.png)

- The histogram shows the distribution of patient ages.
- The KDE curve helps visualize density.
- Most patients are concentrated in adult age groups.

### Gender Distribution
![Gender Distribution](images/Male Diabetes Patients by Age Group.png)

- Male patients: 50.04%
- Female patients: 49.96%
- The dataset represents both genders fairly.

### Blood Type Distribution
![Blood Type Distribution](images/output1.png)

- All blood types are almost equally represented.
- This avoids bias related to blood type.

### Medical Condition Distribution
![Top Medical Conditions](images/output1.png)

- The dataset includes six main conditions: Arthritis, Diabetes, Hypertension, Obesity, Cancer, and Asthma.
- Each condition represents roughly 16.5% of patients.

### Hospital Stay Duration
![Hospital Stay Duration by Medical Condition](images/Hospital Stay Duration by Medical Condition.png)

- Hospital stays for all conditions range from **1 to 30 days**.
- Suggests either a hospital policy limit or data recording cap.

### Admission Type Distribution
- Elective: 33.6%, Urgent: 33.5%, Emergency: 32.9%
- Balanced mix of planned and urgent cases.

### Medication Distribution
![Top Medications Prescribed](images/Top Medications Prescribed.png)

- Top medications include Lipitor, Ibuprofen, Aspirin, Paracetamol, and Penicillin.
- Each prescribed to about 20% of patients.

### Test Results Distribution
- Test results are evenly split: Abnormal 33.6%, Normal 33.4%, Inconclusive 33.1%.

---

## Focused Analysis

### 1. Male Patients Aged 30–40 Hospitalized Due to Diabetes
![Male Diabetes Patients by Age Group](images/Male Diabetes Patients by Age Group.png)

- Number of male patients aged 30–40 with diabetes: **752**
- Most male diabetes patients are in the **60+ age group**, highlighting increased risk with age.

### 2. Hospital Stay Duration per Disease
![Hospital Stay Duration by Medical Condition](images/Hospital Stay Duration by Medical Condition.png)

- Duration ranges from **1 to 30 days** across all conditions.
- Maximum stay may be capped or policy-driven.

### 3. Most Common Blood Types per Disease
- Hypertension → AB+ (1,215 patients)
- Diabetes → A+ (1,213 patients)
- Arthritis → B+ (1,201 patients)
- Cancer → AB− (1,198 patients)
- Asthma → AB+ (1,189 patients)
- Obesity → B− (1,188 patients)

- Slight differences, no strong blood type association with specific diseases.

### 4. Hypertension Admissions: Urgent vs Emergency
- Urgent: 3,023 patients  
- Emergency: 3,001 patients  
- Almost equal distribution, reflecting diverse patient presentations.

---

## Conclusion
- **Balanced distributions** in gender, blood types, admission types, and test results indicate a representative dataset.
- Male diabetes patients are more common in older age groups.
- Hospital stay duration is consistent across diseases, suggesting standardized policy.
- Blood type differences are minor, no strong disease association.
- Hypertension admissions are evenly split between Urgent and Emergency.

**Future Work:**
- Explore causal relationships between patient demographics and medical outcomes.
- Analyze treatment effectiveness and outcomes over time.
- Incorporate temporal trends for predictive modeling.

---

## Technologies Used
- Python 3.x
- Pandas
- Matplotlib
- Seaborn
- NumPy

