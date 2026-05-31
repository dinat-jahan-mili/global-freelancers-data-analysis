# Global Freelancers Data Analysis

This project explores and analyzes a dataset of 1,000 freelancers worldwide. The goal was to clean the raw dataset, handle inconsistencies, impute missing values, and extract meaningful insights about freelancers’ demographics, skills, hourly rates, and client satisfaction.

---

## Dataset

- **Source:** Kaggle (Global Freelancers Raw Dataset)  
- **Size:** 1,000 rows × 12 columns  
- **Columns include:** Freelancer ID, Name, Gender, Age, Country, Language, Primary Skill, Years of Experience, Hourly Rate (USD), Rating, Active Status, and Client Satisfaction  

---

## Data Preprocessing & Cleaning

The raw dataset contained multiple **missing values** and **inconsistent formatting**:

- **Gender:** Standardized (e.g., `f`, `female`, `FEMALE` → `F`; `m`, `Male` → `M`)  
- **Hourly Rate:** Removed currency symbols and converted to numeric  
- **Is Active:** Mapped values (`1`, `yes`, `True`, `N`, `0`) → `Yes` / `No` / `Unknown`  
- **Client Satisfaction:** Removed `%` signs and converted to float  
- Converted categorical columns (`gender`, `primary_skill`, `is_active`)  
- Checked for duplicates → None found  

**Missing Value Imputation:**

- `age`, `years_of_experience`, `rating` → filled with **median**  
- `hourly_rate (USD)` → filled using **skill-based median**  
- `client_satisfaction_percentage` → filled with **median**  
- `is_active` → filled with `'unknown'`  

Statistical test (**KS Test**) confirmed that imputation preserved data distribution.

---

## Data Exploration

- **Summary statistics** showed:  
  - Average age ≈ 40 years  
  - Average years of experience ≈ 11 years  
  - Average hourly rate ≈ 52 USD  
  - Average client satisfaction ≈ 79%  

- **Correlation heatmap** showed strong relationships between:  
  - Age ↔ Years of Experience  
  - Hourly Rate ↔ Client Satisfaction (weak correlation overall)  

---

## Visualizations & Insights

- **Boxplots:** Age and Hourly Rate before vs. after imputation → very similar distributions  
- **Lineplot:** Positive relationship between **age** and **experience** across genders  
- **Pairplot:** Highlighted overall numeric variable relationships  
- **Barplots:**  
  - Average hourly rate by **skill** → top-paying skills identified  
  - Hourly rate by **gender** → small variations observed  
  - Freelancer distribution by **country** → top 10 countries visualized  
  - **South Korea case study** → skill distribution among freelancers  

---

## Key Findings

- **Median imputation** preserved data integrity with minimal distribution distortion  
- Freelancers’ **age is positively associated with years of experience** (natural career growth)  
- Some **skills command significantly higher rates** than others  
- Freelancer population is concentrated in a few top countries  
- Gender differences in hourly rates were present but not highly significant


## Tools Used
- Python (pandas, numpy, seaborn, matplotlib)
- Kaggle Notebook
- GitHub

## Next Steps
- Build a predictive model to estimate hourly rate from skills and experience
- Create an interactive dashboard (Streamlit or Power BI) for real-time insights

## Author
Dinat Jahan Mili Tasnim  
[LinkedIn](https://www.linkedin.com/in/dinat-jahan-mili-tasnim/) | [GitHub](https://github.com/dinat-jahan-mili)
