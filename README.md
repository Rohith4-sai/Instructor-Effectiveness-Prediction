# Instructor Effectiveness Prediction for EdTech

### Business Problem
Classify instructor teaching quality into High, Medium, Low tiers to enable data-driven L&D coaching for an EdTech company.

### Solution
Built a Random Forest classifier using 120 instructors and 2000+ batch records.

### Key Results
- **91.7% Macro F1-score** on test set
- **88% Recall** for identifying underperforming instructors
- **0% Critical Errors** between High and Low tiers
- Top predictors: Student completion rate + dropout rate = **54%** feature importance

### Tech Stack
`Python` `Pandas` `Scikit-learn` `Matplotlib` `Seaborn`

### Key Insight
Learner outcomes matter more than instructor experience or feedback scores. Model recommended for human-in-the-loop L&D use only.

### Files
- `Yamba_Sai_Rohith_Accredian.ipynb` : Full analysis with EDA, modeling, and business recommendations
