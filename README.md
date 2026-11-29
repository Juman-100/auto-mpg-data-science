# Auto MPG Analysis — Lab 14 and Lab 15

King Khalid University | 2323 CIS — Introduction to Data Science

## Team members

| Name | Student ID |
|---|---:|
| Raghad Ahmed Aftan | 448819235 |
| Rawan ABDULWAhab | 448819226 |
| Bothainah mohammad | 448816596 |
| Rasha Abdullah | 448816799 |
| Joman Mohammad | 448816760 |

## Objective

How does fuel efficiency (MPG) vary with vehicle weight and cylinder count in the Auto MPG dataset?

## Contents

```text
Auto-MPG-Analysis/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── Lab14.ipynb
│   └── Lab15.ipynb
├── data/
│   ├── auto-mpg.data
│   └── cleaned_data.csv
├── outputs/
│   ├── mpg_by_cylinders.csv
│   └── figures/
│       ├── mpg_distribution.png
│       ├── mpg_by_cylinders.png
│       └── weight_vs_mpg.png
└── presentation/
    └── Auto-MPG-Presentation-Juman-Mohammed.pptx
```

## Dataset

Source: UCI Machine Learning Repository — Auto MPG, Quinlan (1993).  
DOI: 10.24432/C5859H  
Dataset page: https://archive.ics.uci.edu/dataset/9/auto+mpg

The dataset contains 398 vehicle records from model years 1970–1982. The raw data file is included unchanged. The project discussion reports an access date of November 29, 2026; the team should confirm this date before submission.

## Method and findings

Six missing horsepower values were replaced with the median value of 93.5. No duplicate rows were present, and all 398 records were retained. Full model year and readable origin labels were added.

- Average MPG: 23.51.
- Median MPG: 23.0.
- Four-cylinder vehicles have the highest average MPG: 29.29.
- Eight-cylinder vehicles have the lowest average MPG: 14.96.
- Weight and MPG have a strong negative correlation: −0.832.
- Lab 15 reproduced the analysis and passed all 12 verification checks.

## Run the notebooks

1. Extract the complete ZIP while preserving its folders.
2. Install the dependencies with `python -m pip install -r requirements.txt`.
3. Run `notebooks/Lab14.ipynb` from top to bottom.
4. Run `notebooks/Lab15.ipynb` and confirm that all 12 checks pass.

## Limitations

The data represent older vehicles and may not describe modern cars. Cylinder groups differ in size. Six horsepower values use median estimates. The relationships in this analysis do not establish causation.

## Team contributions and submission reminder

The team must document each member’s actual contribution before final submission. Upload this project to the students’ own GitHub repository and add the resulting repository link to the submission form. Confirm the course CLO wording and presentation duration with the instructor.
