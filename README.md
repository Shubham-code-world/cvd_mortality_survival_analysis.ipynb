# cvd_mortality_survival_analysis.ipynb

Cardiovascular diseases (CVDs) are among the leading causes of death worldwide and
include conditions such as coronary artery disease, heart attacks, heart failure, and stroke.
These conditions can develop due to several risk factors, including high blood pressure,
high cholesterol, diabetes, smoking, obesity, and unhealthy lifestyle habits. A heart attack
occurs when blood supply to a part of the heart muscle is blocked, while prolonged
cardiovascular damage can lead to serious complications and even death.
Cardiovascular disease (CVD) accounted for an estimated 28.1% of all deaths in India
in 2016, up from 15.2% in 1990 (Prabhakaran et al., 2018), and identifying high-risk
people early can support prevention. This study built and compared survival models
that estimate a person’s future risk of dying from cardiovascular disease using routinely
available health information. We used National Health and Nutrition Examination
Survey (NHANES) data from 2005–2018 linked to mortality records. The cohort
contained 19,547 adults aged 40–79 years with no known prior heart disease, of whom
319 died of cardiovascular causes during a median follow-up of 7.5 years. Predictors
covered demographic, body-measure, clinical and lifestyle variables; waist circumference
was removed because it was strongly correlated with body mass index (r = 0.89). We
compared a Cox proportional hazards model, a LASSO-penalised Cox model, parametric
accelerated failure time (AFT) models, a Random Survival Forest and Extra Survival
Trees. The data were split 80/20 with stratification on the outcome, and the models
were compared with stratified five-fold cross-validation on the training set, using the
concordance index (C-index) and the calibration of predicted 10-year risk. The models
performed very similarly. The Cox model reached a cross-validated C-index of 0.80 (SD
0.03) and a test-set C-index of 0.795 (95% bootstrap CI 0.742–0.844); LASSO Cox (0.795),
AFT (0.797–0.800), Extra Survival Trees (0.784) and Random Survival Forest (0.763) did
not improve on it. We therefore kept the Cox model for its simplicity and because it gives
risk percentages directly. Age, current smoking, a history of high blood pressure, male
sex and diabetes were the strongest predictors, and a higher income-to-poverty ratio was
protective. Calibration of the predicted 10-year risk was good on the test set: predicted
and observed risks agreed across fifths of predicted risk (mean predicted 2.2% versus
observed 1.9%), and the calibration slope was 0.94 (95% CI 0.72–1.16). The final model
returns 5- and 10-year risk percentages from user-entered attributes. Survival models
can give interpretable, individual risk estimates, but external validation on Indian data
is needed before any clinical use.
Keywords: cardiovascular disease, survival analysis, Cox proportional hazards, LASSO,
random survival forest, risk prediction, NHANES.
