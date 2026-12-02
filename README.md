# Factors Affecting Students' Academic Performance in Bangladesh

**Author:** MUKANTWARI Aliane

This is a descriptive data analysis of a **Student Performance Dataset from Bangladesh** covering **1,000 secondary and higher-secondary students**. It looks at how demographic, family, school and study-habit factors relate to academic results: previous GPA, SSC (Secondary School Certificate) and HSC (Higher Secondary Certificate).

##  Objectives

- Describe the students' demographic and educational background
- Explore access to learning resources (internet, private tuition)
- Examine how background factors relate to academic results using crosstab analysis
- Identify the key determinants of academic performance and suggest recommendations

##  Dataset

| Category | Variables |
|---|---|
| Demographic | Gender, Age, District |
| Educational background | School Type, Study Hours per Week, Parent Education |
| Learning resources | Internet Access, Private Tuition |
| Academic records | Previous GPA Level, SSC Result Level, HSC Result Level |

- **Sample size:** 1,000 students
- **Ages:** 15–18
- **Districts (8):** Barisal, Chattogram, Dhaka, Khulna, Mymensingh, Rajshahi, Rangpur, Sylhet
- **Result levels:** Average, Good, Excellent

## 🛠️ Methodology

1. **Descriptive statistics.** Frequency and percentage distributions for each variable, shown in tables and charts.
2. **Crosstab analysis.** Two-way tables comparing background factors with result levels:
   - Gender × HSC result
   - District × HSC result / Previous GPA
   - School Type × Previous GPA / SSC / HSC
   - Study Hours × HSC / SSC / Previous GPA
   - Parent Education × Previous GPA / SSC / HSC

## 📊 Sample Profile

| Variable | Distribution |
|---|---|
| Gender | Female 51.0% · Male 49.0% |
| Age | 15 yrs 26.7% · 16 yrs 26.3% · 17 yrs 25.9% · 18 yrs 21.1% |
| School Type | Private 52.4% · Public 47.6% |
| Study Hours / Week | ≤5 hrs 3.8% · 6–20 hrs 58.5% · >20 hrs 37.7% |
| Parent Education | Primary 23.5% · Secondary 24.7% · Higher Secondary 25.1% · Graduate 26.7% |
| Internet Access | Yes 47.8% · No 52.2% |
| Private Tuition | Yes 50.3% · No 49.7% |

### Academic Results

| Result | Average | Good | Excellent |
|---|---|---|---|
| Previous GPA | 49.1% | 27.5% | 23.4% |
| SSC | 32.5% | 32.8% | 34.7% |
| HSC | 49.4% | 23.8% | 26.8% |

The share of students at the *Average* level is much higher in HSC than in SSC, so performance drops at the higher academic level.

##  Key Findings

- **Study hours** showed the clearest link with performance in the report. Students who study 5 hours or less per week are the smallest group in every result category.
- **Parent education** has a small positive effect. Students with graduate parents appear slightly more often in the *Excellent* category.
- **School type** has a small effect. Private school students do slightly better in some categories, and public school students do slightly better in others (for example, SSC *Excellent*).
- **Gender** has very little effect. Female and male students perform almost the same.
- **District** has very little effect. Every district has students at every result level.

> **Overall:** Study behaviour and family support matter more for academic success than demographic background.

##  Recommendations

1. Encourage **regular study routines** through study-skills training and academic counselling.
2. Increase **parental involvement** in monitoring and motivating students.
3. Expand access to **internet and digital learning resources**.
4. Provide **remedial classes and mentoring** for low-performing students.
5. Ensure **equal educational opportunities** across all districts and school types.

##  Repository Structure

> Edit this section to match the files you upload.
├── README.md
├── report/
│   └── Factors_Affecting_Students_Academic_Performance.pdf
├── data/
│   └── student_performance_bangladesh.csv
└── charts/
    └── *.png

## Limitations

- The analysis is **descriptive**: it uses frequencies and crosstabs with no statistical significance tests (e.g., Chi-square), so relationships are associations, not causes.
- Some variables in the dataset (attendance rate, family income) were not analysed.
- Results are grouped into broad categories (Average / Good / Excellent).

---

## 👤 Author

**MUKANTWARI Aliane**

Feel free to open an issue or reach out with questions or suggestions.
