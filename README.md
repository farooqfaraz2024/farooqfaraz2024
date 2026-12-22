Hi, I'm Muhammad Farooq Faraz 👋

**Data & Analytics Leader | Data Architecture · Data Engineering · Data Science · BI | AI-First Analytics**

I turn data from many sources into decisions. For 20+ years I've designed analytics architectures, built data pipelines, put machine-learning models into production and led analytics teams whose insights reach the C-suite.

Currently leading Digital Performance Analytics at a UAE telecom operator. Open to data & analytics leadership roles in **Germany** 🇩🇪 (Opportunity Card holder, two months' notice).

---

## 🧭 What I do

- **Data architecture & engineering:** multi-source analytics platforms (GA4/Firebase, MMP, CRM, data lake, billing, marketing automation) loading ~10–15M records a day at 99.99% uptime through 100+ scheduled production pipelines.
- **Data science in production:** churn early warning with customer-lifetime-value bands, Bayesian revenue forecasting with the probability of hitting target, NLP on customer feedback, personalisation measured against control groups.
- **AI-first analytics:** natural-language querying, LLM pipelines (Gemini & Claude APIs) that write insights and summaries, an internal AI agent that answers business questions from data, anomaly detection with BigQuery ML.
- **Product & digital analytics:** tracking design (~500 events, ~400 pages of specs), A/B testing and holdouts, funnel and journey analytics, release quality (crash and error rates per release).
- **Commercial & finance analytics:** revenue and retention, unit economics (CAC, CPI, LTV, payback), forecast vs target, campaign P&L, revenue assurance and leakage.
- **Leadership:** leading teams since 2008. I hire, coach, own roadmaps and budgets, and make analytics proactive rather than reactive.

---

## 📂 Featured projects

Portfolio projects on public or synthetic data. They mirror the kind of work I do professionally, without any employer data.

| Project | What it shows | Stack | Live |
|---|---|---|---|
| [**recharge-forecast**](https://github.com/farooqfaraz2024/recharge-forecast) | Bayesian forecast of monthly prepaid recharge revenue as a range, with the probability of hitting target; validated on hidden data | Python, PyMC, Monte Carlo | [Report](https://farooqfaraz2024.github.io/recharge-forecast/) |
| [**recharge-channel-analytics**](https://github.com/farooqfaraz2024/recharge-channel-analytics) | Interactive dashboard: channel mix, payment shift, denominations, salary-cycle heatmaps and automatic anomaly detection | Python, Plotly, Streamlit | [Dashboard](https://farooqfaraz2024.github.io/recharge-channel-analytics/) |
| [**app-engagement-churn**](https://github.com/farooqfaraz2024/app-engagement-churn) | Mobile-app churn early warning on GA4 event data: Python and BigQuery ML versions, daily scoring and model monitoring | Python, BigQuery, BigQuery ML, scikit-learn | [Report](https://farooqfaraz2024.github.io/app-engagement-churn/) |
| [**tracking-plan-as-code**](https://github.com/farooqfaraz2024/tracking-plan-as-code) | GA4/Firebase tracking plan as code: validates app and web events, catches personal data and broken releases, blocks breaking changes in CI, generates the spec and developer code | Python, GA4, BigQuery, JavaScript, GitHub Actions | [Scorecard](https://farooqfaraz2024.github.io/tracking-plan-as-code/) · [Spec](https://farooqfaraz2024.github.io/tracking-plan-as-code/spec.html) |
| [**tagcheck**](https://github.com/farooqfaraz2024/tagcheck) | Automated GA4 and Firebase tag testing from HAR files (web) and Android logcat (app): shows every event and parameter that fires, and tests them against a YAML tracking plan as pass, fail or missing, catching wrong types, double tagging, debug mode and tags deleted by later releases; runs entirely in the browser with nothing uploaded | Python, JavaScript, GA4, Firebase, Flask, Jinja2, pytest | [Live demo](https://farooqfaraz2024.github.io/tagcheck/) · [Sample report](https://farooqfaraz2024.github.io/tagcheck/sample-report.html) |
| [**web-incident-detector**](https://github.com/farooqfaraz2024/web-incident-detector) | Finds the moments a website breaks for customers from Nginx/Apache access logs and names the likely cause: a GTM publish, a website release or a back-end failure; detected a broken GTM publish within 3 minutes in the demo, with lost revenue estimated; upload page, scheduled scans with Slack alerts, and a JavaScript error beacon that carries the GTM version | Python, pandas, Flask, JavaScript, Plotly.js, Nginx/Apache, GitHub Actions | [Incident report](https://farooqfaraz2024.github.io/web-incident-detector/) |
| [**jira-sprint-analytics**](https://github.com/farooqfaraz2024/jira-sprint-analytics) | Sprint delivery dashboard for a 47-person multi-team digital organisation: commitment vs delivery, team load, capacity spent on sales and change requests, flow time and quality, with automatic insights | Python, pandas, Plotly, Streamlit | [Live demo](https://faraz-sprint-analytics.streamlit.app/) | 
| [**ecommerce-analytics-cicd**](https://github.com/farooqfaraz2024/ecommerce-analytics-cicd) | E-commerce data marts (orders, customers, daily funnel) with CI/CD: every pull request validates events against a tracking plan, lints SQL and runs 28 dbt data tests before merge; merges to main automatically rebuild production and publish dbt docs with lineage | dbt, SQL, DuckDB, Python, GitHub Actions, SQLFluff | [Live docs](https://farooqfaraz2024.github.io/ecommerce-analytics-cicd/) |


## 📈 Selected impact

| Result | How |
|---|---|
| **−15–20%** weekly app-user churn | Churn model in production feeding retention journeys |
| **+40%** postpaid upsell revenue, **+15%** recharge revenue | Personalised offers measured against control groups |
| **+10%** conversion, **+4%** sales | A/B-tested rate-plan page |
| **~649%** more consents | Banner and in-app pop-up redesign |
| **5–6 days → 4 hours** | Automated recalculation of ~1.5M monthly bills, correcting ~AED 1M of errors a month |
| **−30%** BigQuery cost, **−20% / −50%** vendor cost | Query optimisation and RFP negotiation |
| **~50%** of numbers reach ExCo, **~20%** the CEO | Proactive insights instead of reports on request |


## 📰 Published Articles

<details>
<summary><b>📚 View all articles (4)</b></summary>
<br>
<table>
<tr><th>#</th><th>Article</th><th>Description</th><th>Published</th></tr>
<tr><td>4</td><td><a href="https://www.linkedin.com/pulse/your-dashboard-didnt-lie-tag-broke-introducing-tagcheck-faraz-xxque">Your Dashboard Didn't Lie. A Tag Broke. Introducing tagcheck</a></td><td>Introducing tagcheck, my open-source tool for automated GA4 and Firebase tag testing: why manual tag QA fails, what broken tags cost, and how to test captures against a tracking plan, right in the browser.</td><td>LinkedIn · Dec 2026</td></tr>
<tr><td>3</td><td><a href="https://lnkd.in/p/eX-qfrUx">BigQuery vs Databricks vs Snowflake: Which One Fits Your Team?</a></td><td>A 10-slide practitioner's guide comparing architecture, pricing models, strengths and ecosystems, with a decision guide for data and analytics teams.</td><td>LinkedIn · Dec 2026</td></tr>
<tr><td>2</td><td><a href="https://www.linkedin.com/pulse/python-libraries-2026-slide-data-behind-trends-muhammad-farooq-faraz-vy6we">Python Libraries 2026, Slide by Slide: The Data Behind the Trends</a></td><td>Part 2 of the series: every chart explained, covering data wrangling, machine learning, web APIs, PyPI downloads, five libraries to watch in 2027, and a starter stack for each role.</td><td>LinkedIn · Dec 2026</td></tr>
<tr><td>1</td><td><a href="https://www.linkedin.com/feed/update/urn:li:activity:7532200160735686657/">The Python Libraries Developers Actually Use (and the Five to Watch in 2027)</a></td><td>A data-driven look at the most-used Python libraries, from survey data on 30,000+ developers checked against live PyPI downloads. Includes a 70-second video summary.</td><td>LinkedIn · Nov 2026</td></tr>
</table>
</details>

---

## 🛠️ Tech stack

**Languages & querying**
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Google Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?style=flat&logo=google&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

**Data platforms & engineering**
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Teradata](https://img.shields.io/badge/Teradata-F37440?style=flat&logo=teradata&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**BI & visualisation**
![Looker](https://img.shields.io/badge/Looker_/_LookML-4285F4?style=flat&logo=looker&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-669DF6?style=flat&logo=looker&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Qlik Sense](https://img.shields.io/badge/Qlik_Sense-009848?style=flat&logo=qlik&logoColor=white)
![MicroStrategy](https://img.shields.io/badge/MicroStrategy-D9232E?style=flat&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**Data science & AI**
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![BigQuery ML](https://img.shields.io/badge/BigQuery_ML-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![PyMC](https://img.shields.io/badge/PyMC-Bayesian-0F4C81?style=flat)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)

**Digital & product analytics**
![GA4](https://img.shields.io/badge/GA4_/_Firebase-E37400?style=flat&logo=googleanalytics&logoColor=white)
![Amplitude](https://img.shields.io/badge/Amplitude-1E61F0?style=flat)
![GTM](https://img.shields.io/badge/Tag_Manager-246FDB?style=flat&logo=googletagmanager&logoColor=white)
![Contentsquare](https://img.shields.io/badge/Contentsquare-2F3A8F?style=flat)
![Quantum Metric](https://img.shields.io/badge/Quantum_Metric-1B1F3B?style=flat)
![Hotjar](https://img.shields.io/badge/Hotjar-FF3C00?style=flat&logo=hotjar&logoColor=white)
![Clarity](https://img.shields.io/badge/Microsoft_Clarity-0078D4?style=flat&logo=microsoft&logoColor=white)
![Adjust](https://img.shields.io/badge/Adjust_MMP-0B1E3F?style=flat)
![Crashlytics](https://img.shields.io/badge/Crashlytics-FFCA28?style=flat&logo=firebase&logoColor=black)

**Currently learning** 📚
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)

---

## 🎓 Education & certifications

- **Executive MBA**, Marketing & Finance, Lahore School of Economics
- **BS Computer Science**, University of the Punjab
- **Certified SAFe 5 Product Owner / Product Manager** · Google Analytics Certification · Google Cloud Looker & LookML · Harvard Management Essentials · Anthropic AI Fluency

---

## 🤝 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammadfarooqfaraz/)

💬 Ask me about: analytics architecture, AI in analytics, churn & forecasting, KPI governance, and turning BI teams into business partners.

🇬🇧 English (fluent) · 🇩🇪 German (A1, learning)
