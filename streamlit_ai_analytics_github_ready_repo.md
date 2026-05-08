# AI Analytics Platform — Streamlit Deployable Version

Bu sürüm GitHub’a direkt yüklenip Streamlit Cloud üzerinden deploy edilebilecek şekilde optimize edilmiştir.

---

# Proje Yapısı

```bash
ai-analytics-platform/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
├── .streamlit/
│   └── config.toml
│
├── data/
├── uploads/
├── exports/
│
├── components/
│   ├── charts.py
│   ├── kpi_cards.py
│   ├── sidebar.py
│   └── tables.py
│
├── services/
│   ├── ai_service.py
│   ├── analytics.py
│   ├── social_generator.py
│   └── export_service.py
│
├── utils/
│   ├── file_parser.py
│   ├── helpers.py
│   └── validators.py
│
└── assets/
    └── logo.png
```

---

# requirements.txt

```txt
streamlit
pandas
numpy
plotly
openai
scikit-learn
scipy
openpyxl
xlsxwriter
PyPDF2
python-dotenv
matplotlib
seaborn
altair
streamlit-option-menu
streamlit-extras
streamlit-aggrid
fpdf
```

---

# .gitignore

```gitignore
venv/
.env
__pycache__/
*.pyc
uploads/*
exports/*
```

---

# .streamlit/config.toml

```toml
[theme]
base="dark"
primaryColor="#4F46E5"
backgroundColor="#0F172A"
secondaryBackgroundColor="#1E293B"
textColor="#FFFFFF"
font="sans serif"
```

---

# app.py

```python
import streamlit as st
import pandas as pd
import plotly.express as px

from services.analytics import analyze_dataframe
from services.ai_service import generate_ai_insight
from services.social_generator import generate_social_posts
from utils.file_parser import parse_uploaded_file

st.set_page_config(
    page_title="AI Analytics Dashboard",
    layout="wide"
)

st.title("📊 AI Analytics Dashboard")

uploaded_files = st.file_uploader(
    "Upload CSV, XLSX or PDF",
    type=["csv", "xlsx", "pdf"],
    accept_multiple_files=True
)

if uploaded_files:
    for file in uploaded_files:
        df = parse_uploaded_file(file)

        if df is not None:
            st.subheader(f"Preview — {file.name}")
            st.dataframe(df.head())

            analysis = analyze_dataframe(df)

            col1, col2, col3 = st.columns(3)

            col1.metric("Rows", analysis['rows'])
            col2.metric("Columns", analysis['columns'])
            col3.metric("Missing Values", analysis['missing_values'])

            numeric_cols = df.select_dtypes(include=['number']).columns

            if len(numeric_cols) > 0:
                chart = px.line(
                    df,
                    y=numeric_cols[0],
                    title=f"Trend Analysis — {numeric_cols[0]}"
                )

                st.plotly_chart(chart, use_container_width=True)

            st.subheader("🤖 AI Insights")

            insights = generate_ai_insight(analysis)
            st.write(insights)

            st.subheader("📱 Social Media Posts")

            posts = generate_social_posts(insights)

            st.code(posts)
```

---

# services/analytics.py

```python
import numpy as np


def analyze_dataframe(df):
    analysis = {
        "rows": len(df),
        "columns": len(df.columns),
        "missing_values": int(df.isnull().sum().sum()),
        "summary": df.describe(include='all').to_dict()
    }

    return analysis
```

---

# services/ai_service.py

```python
from openai import OpenAI
import os

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))


def generate_ai_insight(data):
    prompt = f'''
    Analyze this business dataset summary:

    {data}

    Generate:
    - Trends
    - Risks
    - Recommendations
    - Business insights
    '''

    response = client.chat.completions.create(
        model="gpt-4.1-mini",
        messages=[
            {
                "role": "system",
                "content": "You are a senior business analyst"
            },
            {
                "role": "user",
                "content": prompt
            }
        ]
    )

    return response.choices[0].message.content
```

---

# services/social_generator.py

```python
from openai import OpenAI
import os

client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))


def generate_social_posts(insights):
    prompt = f'''
    Create:
    - LinkedIn post
    - Twitter/X post
    - Instagram caption

    Based on:
    {insights}
    '''

    response = client.chat.completions.create(
        model="gpt-4.1-mini",
        messages=[
            {
                "role": "system",
                "content": "You are a social media strategist"
            },
            {
                "role": "user",
                "content": prompt
            }
        ]
    )

    return response.choices[0].message.content
```

---

# utils/file_parser.py

```python
import pandas as pd
from PyPDF2 import PdfReader


def parse_uploaded_file(file):
    if file.name.endswith('.csv'):
        return pd.read_csv(file)

    elif file.name.endswith('.xlsx'):
        return pd.read_excel(file)

    elif file.name.endswith('.pdf'):
        reader = PdfReader(file)
        text = ''

        for page in reader.pages:
            text += page.extract_text()

        return pd.DataFrame({"PDF_Content": [text]})

    return None
```

---

# README.md

```md
# AI Analytics Dashboard

AI-powered analytics dashboard built with Streamlit.

## Features

- CSV/XLSX/PDF Upload
- AI Insights
- Dashboard Charts
- KPI Cards
- Social Media Generator
- Export Support

## Installation

```bash
pip install -r requirements.txt
```

## Run Local

```bash
streamlit run app.py
```

## Deploy Streamlit Cloud

1. Push repository to GitHub
2. Open Streamlit Cloud
3. Connect GitHub repo
4. Select app.py
5. Add OPENAI_API_KEY secret
6. Deploy
```

---

# GitHub Push Commands

```bash
git init

git add .

git commit -m "Initial commit"

git branch -M main

git remote add origin https://github.com/USERNAME/REPO.git

git push -u origin main
```

---

# Streamlit Deployment

## Streamlit Cloud

https://share.streamlit.io

### Secrets Example

```toml
OPENAI_API_KEY="YOUR_KEY"
```

---

# Production Recommendations

- Use PostgreSQL for persistent storage
- Add Redis caching
- Use Celery for background tasks
- Enable user authentication
- Add file size validation
- Add role-based access
- Use Docker for scalable deployment

---

# Advanced Features

## Future Improvements

- Forecast Prediction
- Auto Dashboard Generator
- AI Chat Assistant
- Real-time Monitoring
- Team Workspaces
- Custom Widgets
- AI SQL Generator

---

# Recommended GitHub Repo Name

```bash
ai-analytics-dashboard-streamlit
```

