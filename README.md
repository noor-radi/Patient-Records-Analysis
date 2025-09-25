# Patient Records Analysis

## Project Overview
This project presents a descriptive analysis of patient hospital data, focusing on identifying patterns related to **specific health conditions** and **demographic attributes**. The goal is to summarize key insights that can support medical understanding and decision-making.

The analysis includes:
1. Number of male patients aged 30–40 who were hospitalized due to diabetes.  
2. Range of hospital stay duration for each disease.  
3. Most common blood types for each disease.  
4. Hypertension patient count comparison between “Urgent” and “Emergency” cases.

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

**Example records:**

| Name           | Age | Gender | Blood Type | Medical Condition | Date of Admission | Admission Type | Discharge Date | Medication  |
|----------------|-----|--------|------------|-------------------|-------------------|----------------|----------------|-------------|
| Bobby Jackson  | 30  | Male   | B−         | Cancer            | 2024-01-31        | Urgent         | 2024-02-02     | Paracetamol |
| Leslie Terry   | 62  | Male   | A+         | Obesity           | 2019-08-20        | Emergency      | 2019-08-26     | Ibuprofen   |

---

## Exploratory Data Analysis (EDA)

### Age Distribution
![Distribution of Age](images/output1.png)

- Histogram + KDE of patient ages.  
- Most patients are concentrated in adult age groups.

### Medical Condition Distribution (by Stay Duration spread)
![Hospital Stay Duration by Medical Condition](images/Hospital%20Stay%20Duration%20by%20Medical%20Condition.png)

- Six main conditions: **Arthritis, Diabetes, Hypertension, Obesity, Cancer, Asthma**.  
- Boxplots show the spread of stay duration by condition.

### Hospital Stay Duration (overall)
![Distribution of Hospital Stay Duration](images/Distribution%20of%20Hospital%20Stay%20Duration%20.png)

- Hospital stays range from **1 to 30 days**.  
- The sharp bounds suggest a recording cap or policy limit.

### Medication Distribution
![Top Medications Prescribed](images/Top%20Medications%20Prescribed.png)

- Top medications: **Lipitor, Ibuprofen, Aspirin, Paracetamol, Penicillin**.  
- Each appears in ~20% of prescriptions.

---

## Focused Analysis

### 1) Male Patients Aged 30–40 Hospitalized Due to Diabetes
![Male Diabetes Patients by Age Group](images/Male%20Diabetes%20Patients%20by%20Age%20Group.png)

- **Count (30–40, male, diabetes): 752**  
- Most male diabetes patients are **60+**, highlighting increased risk with age.

### 2) Hospital Stay Duration per Disease
![Hospital Stay Duration by Medical Condition](images/Hospital%20Stay%20Duration%20by%20Medical%20Condition.png)

- Duration ranges from **1 to 30 days** for all conditions.  
- Similar medians across diseases → likely standardized discharge policies.

### 3) Most Common Blood Types per Disease
- **Hypertension** → AB+ (1,215)  
- **Diabetes** → A+ (1,213)  
- **Arthritis** → B+ (1,201)  
- **Cancer** → AB− (1,198)  
- **Asthma** → AB+ (1,189)  
- **Obesity** → B− (1,188)  

Slight differences only; **no strong association** between blood type and disease in this dataset.

### 4) Hypertension Admissions: Urgent vs. Emergency
- **Urgent:** 3,023 patients  
- **Emergency:** 3,001 patients  
- Nearly equal distribution → diverse clinical presentation.

---

## Conclusion
- **Balanced distributions** in gender, blood types, admission types, and test results indicate a representative dataset.  
- Male diabetes cases cluster in older ages.  
- Stay duration shows consistent bounds across diseases (likely policy-driven).  
- Blood type differences are small and **not** clinically decisive here.  
- Hypertension admissions are evenly split between Urgent and Emergency.

**Future Work**
- Model outcomes vs. demographics/treatments.  
- Evaluate treatment effectiveness over time.  
- Add temporal trends for forecasting (predictive analytics).

---

## Technologies Used
- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---
