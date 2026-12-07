
# Behind the Kitchen Doors: Chicago Food Inspections

**Author:** Jaeden Hubbard  
**Course:** MATH 014 – Introduction to Data Science  
**University:** Howard University  
**Semester:** Fall 2026

## Project Overview

This project analyzes Chicago food inspection results from 2025 to identify patterns in inspection failures based on facility type, month, risk classification, and inspection type.

## Dataset

- Source: City of Chicago Data Portal
- Dataset: [Food Inspections](https://data.cityofchicago.org/d/4ijn-s7e5)
- Download Date: December 6, 2026
- Original Dataset: 319,374 rows and 17 columns
- Cleaned Dataset: 16,060 rows and 20 columns

## Research Questions

1. Which types of food establishments have the highest inspection failure rates?
2. How do inspection failure rates vary throughout the months of 2025?
3. How does an establishment's risk classification relate to its inspection failure rate?

## Key Findings

- The overall inspection failure rate was 21.11%.
- Schools had the highest failure rate (24.05%) among facility types with at least 100 inspections.
- August had the highest monthly failure rate (23.08%), while November had the lowest (18.60%).
- Low-risk inspections had the highest observed failure rate among the three risk classifications (23.50%).
- Complaint inspections had a failure rate of 35.11%.
- Inspection type showed larger differences in failure rates than risk classification.

## Project Files

- `Jaeden_Hubbard_Final_Project.ipynb` — Jupyter Notebook containing the complete analysis.
- `Jaeden_Hubbard_Final_Project-3.html` — Rendered notebook with visualizations.
- `jaeden_hubbard_final_project.csv` — Cleaned dataset.
- `Jaeden_Hubbard_Final_Project_Report.docx` — Written research report.
- `Jaeden_Hubbard_DS_Final_Project_Presentation.pptx` — Final project presentation.

## Tools Used

- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## Limitations

The analysis covers one year of inspection records, may include repeated inspections of the same establishment, and excludes uninspected establishments. The findings describe associations rather than causation.

## Future Research

Future research could compare multiple years, examine specific health violations, and track whether individual establishments improve after failed inspections.

## AI Use Statement

I used ChatGPT to help organize my project, debug Python code, and create graphs. I checked the outputs by running the code in Jupyter Notebook and reviewing the tables, calculations, graphs, and any other output.
