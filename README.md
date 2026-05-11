# Teen Mental Health & Social Media Impact Dataset

## 📋 Overview

This dataset contains behavioral and psychological variables related to teen mental health and lifestyle, with a focus on understanding the impact of social media usage. It consists of **1,200 rows** across **13 columns**, capturing comprehensive information about teenagers aged 13–19.

**Source:** [Social Media Impact on Teen Mental Health (Kaggle)](https://www.kaggle.com/datasets/algozee/teenager-menthal-healy?resource=download)

---

## 📊 Dataset Schema

### Demographic Variables
- **age** - Teenager age range (13–19 years)
- **gender** - Gender identification (Male, Female)

### Digital Behavior Variables
- **daily_social_media_hours** - Total daily hours spent on social media platforms
- **platform_usage** - Primary social media platforms used (Instagram or TikTok)
- **screen_time_before_sleep** - Hours spent on phone/screens before bedtime

### Health & Lifestyle Variables
- **sleep_hours** - Number of hours slept daily
- **academic_performance** - Student GPA (range: 2.0–4.0)
- **physical_activity** - Level of physical exercise engagement
  - Scale: 0–2 (higher values indicate greater physical activity)

### Social Variables
- **social_interaction_level** - Level of real-life social interaction

### Psychological Variables
- **stress_level** - Measured on a scale of 1–10
- **anxiety_level** - Measured on a scale of 1–10
- **addiction_level** - Measured on a scale of 1–10

### Target Variable
- **depression_label** - Binary classification
  - `0` = No depression
  - `1` = Presence of depression

---

## 🎯 Key Insights & Use Cases

This dataset is ideal for exploring:

- **Mental Health Correlations** - How social media usage, sleep patterns, and stress levels correlate with depression
- **Teen Behavior Analysis** - Understanding the relationship between digital habits and psychological well-being
- **Predictive Modeling** - Developing machine learning models to predict depression risk based on lifestyle factors
- **Platform Comparison** - Analyzing differences in mental health impacts between Instagram and TikTok usage
- **Intervention Opportunities** - Identifying key behavioral factors that could be targeted for mental health interventions

---

## 📈 Dataset Statistics

| Metric | Value |
|--------|-------|
| **Total Rows** | 1,200 |
| **Total Columns** | 13 |
| **Age Range** | 13–19 years |
| **Primary Focus** | Depression Classification |

---

## 🔍 Data Characteristics

### Variable Types
- **Categorical:** gender, platform_usage, depression_label
- **Numerical:** age, daily_social_media_hours, sleep_hours, screen_time_before_sleep, academic_performance, physical_activity, social_interaction_level, stress_level, anxiety_level, addiction_level

### Scale Information
- **Psychological metrics (stress, anxiety, addiction):** 1–10 scale
- **Physical activity:** 0–2 scale
- **Academic performance:** 2.0–4.0 GPA scale

---

## 💡 Potential Research Questions

1. **Is there a significant correlation between daily social media hours and depression levels?**
2. **Do different social media platforms (Instagram vs. TikTok) have varying impacts on teen mental health?**
3. **How does screen time before sleep affect sleep quality and psychological well-being?**
4. **What is the relationship between physical activity and mental health outcomes?**
5. **Can we predict depression risk using behavioral and psychological indicators?**
6. **How do stress, anxiety, and addiction levels collectively influence depression?**

---

## 🚀 Getting Started

### Prerequisites
- Python 3.7+ or R
- Data analysis libraries (pandas, scikit-learn, matplotlib, seaborn)
- Jupyter Notebook (optional)

### Basic Data Loading (Python)
```python
import pandas as pd

# Load the dataset
df = pd.read_csv('teen_mental_health_social_media.csv')

# Display basic information
print(df.head())
print(df.info())
print(df.describe())

# Check class distribution
print(df['depression_label'].value_counts())
```

---

## ⚠️ Important Considerations

- **Class Balance:** Check for any imbalance in depression_label distribution for fair model evaluation
- **Missing Values:** Verify if any missing data exists and handle appropriately
- **Normalization:** Consider normalizing numerical variables with different scales for machine learning models
- **Multicollinearity:** Analyze correlations between variables (e.g., stress, anxiety, addiction may be highly correlated)
- **Age Distribution:** Verify age distribution to ensure representative sampling across teen age groups

---

## 📚 Suggested Analysis Approaches

### Exploratory Data Analysis (EDA)
- Distribution plots for each numerical variable
- Correlation heatmaps to identify relationships
- Cross-tabulations between categorical variables
- Depression prevalence by demographic and behavioral groups
  
---

## 🔗 Related Resources

- [Mental Health & Social Media Research](https://www.apa.org/science/about/psa/social-media)
- [Teen Mental Health Resources](https://www.mentalhealth.gov/age-related-mental-health)
- [Kaggle Datasets - Teen Mental Health](https://www.kaggle.com/)

---

*Last Updated: May 2026*
