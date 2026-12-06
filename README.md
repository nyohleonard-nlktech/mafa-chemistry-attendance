<div align="center">

<img src="https://raw.githubusercontent.com/nyohleonard-nlktech/mafa-chemistry-attendance/main/assets/readme-banner.svg" alt="MAFA Chemistry Analytics — Education data · Streamlit · Pandas · Plotly" width="100%" />

[![Live app](https://img.shields.io/badge/Live%20App-Open-0E7490?style=flat-square&logo=googlechrome&logoColor=white)](https://mafa-chemistry-attendance.streamlit.app/) [![Source](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github)](https://github.com/nyohleonard-nlktech/mafa-chemistry-attendance)

</div>

# MAFA Chemistry Attendance Analytics

A Streamlit dashboard that parses an institution/student text dataset into a pandas DataFrame and presents attendance-oriented summary metrics and Plotly visualizations.

## Features
- Converts institution headings and hyphen-prefixed student entries into structured records.
- Calculates total student records and distinct institutions.
- Summarizes institution-level counts.
- Displays interactive visualizations.

## Stack
Python, Streamlit, pandas, Plotly.

## Setup
```bash
git clone https://github.com/nyohleonard-nlktech/mafa-chemistry-attendance.git
cd mafa-chemistry-attendance
python -m venv .venv
```

Activate:
```bash
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install and run:
```bash
pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit (normally http://localhost:8501).

## Data format
The current parser treats non-bulleted lines as institution names and hyphen-prefixed lines as student names. Preserve this format when replacing the source data, or update load_and_normalize_data() and add tests.

## Structure
```text
app.py
requirements.txt
README.md
```

Attendance data can identify learners. Use only authorized data and anonymize records in public demos. No license file is present; all rights reserved unless an explicit license is added.
