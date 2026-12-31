<p align="center">
  <img src="assets/card.svg" width="880" alt="Terminal card with the Fedora logo in ASCII art. Parker Morrow, financial analyst in local government finance. M.A. Quantitative Economics, Cal State Fullerton. B.A. Economics, Cal State San Bernardino. Southern California. Focus: causal inference, health economics, forecasting. Languages: Python, R, SQL, Stata, Bash, JavaScript, LaTeX. Tools: Excel automation, Power BI, Git, Claude Code.">
</p>

Financial analyst in local government finance, preparing annual special district levies and building Python tools that automate and check the work. I hold an M.A. in Quantitative Economics, and my research applies causal inference to large survey datasets to evaluate health policy.

## Research

### [The Impact of Medicaid Expansion on Tobacco Use](https://smokepm.github.io/Masters-Thesis/)

Master's thesis, California State University, Fullerton, fall 2025

This thesis tests whether smoking fell in states that expanded Medicaid under the Affordable Care Act. It uses more than 6.7 million responses to the CDC's BRFSS survey from 2009 to 2023. Because states expanded in different years, effects are estimated with the Callaway and Sant'Anna staggered difference-in-differences method.

**Finding:** no statistically significant effect on smoking overall.

| Outcome | Estimated effect | 95% confidence interval |
|---|---|---|
| Smoking, excluding e-cigarette users | -0.26 percentage points | -0.87 to 0.34 |
| Smoking, including e-cigarette users | -0.46 percentage points | -1.12 to 0.20 |

[Thesis](https://smokepm.github.io/Masters-Thesis/) · [Code](https://github.com/smokepm/Code-For-Masters-Thesis)

## Software

### [spawn](https://github.com/smokepm/spawn)

An open-source tool for running several Claude Code agents at once, one per folder, in tmux or a browser. Written in Bash, Python and JavaScript for Linux and WSL.

- **Task queues:** each agent works through its own list of tasks in order.
- **Automated checks:** an agent cannot finish a turn until the folder's check script passes.
- **Independent review:** an optional manager reruns finished work in a separate copy and returns any problems.
- **Parallel branches:** several agents can work on one repository, each on its own branch.

[Code and documentation](https://github.com/smokepm/spawn) · [Changelog](https://github.com/smokepm/spawn/blob/main/CHANGELOG.md)

## Experience

| Role | Organization | Dates |
|---|---|---|
| Financial Analyst | Local government finance | Current |
| Graduate Assistant | Woods Center for Economic Analysis and Forecasting, Cal State Fullerton | From fall 2024 |
| Teaching Assistant and Tutor | Department of Economics, Cal State Fullerton | From August 2024 |
| Research Data Analyst | USC Keck School of Medicine | January 2023 to April 2024 |

**Presentations:** "Characterizing State-Level Policies of Delta-8 THC," USC Early Career Addiction Science Showcase, April 2024 (presentation winner). "The Impact of California Bill SB-793," Charles R. Drew University, July 2023 (poster).

## Education

- **M.A. in Quantitative Economics**, California State University, Fullerton. Concentration in data analytics and machine learning.
- **B.A. in Economics**, California State University, San Bernardino, 2024. Magna cum laude, departmental honors.

## Technical skills

| Area | Tools and methods |
|---|---|
| **Languages** | Python, R, SQL, Stata, SPSS, Bash, JavaScript, PowerShell, LaTeX |
| **Statistics** | Difference-in-differences, instrumental variables, panel data, time series (ARIMA), weighted survey data |
| **Data** | pandas, NumPy, SQLite, MySQL, data validation and reconciliation |
| **Machine learning** | scikit-learn, statsmodels, Hugging Face Transformers, text analysis, LLM fine-tuning |
| **R packages** | did, fixest, dplyr, readr, ggplot2, with rpy2 to call R from Python |
| **Excel automation** | openpyxl, XlsxWriter, xlwings, win32com |
| **PDF and Word** | PyMuPDF, pdfplumber, pypdf, python-docx |
| **Geospatial** | Shapely |
| **Charts** | Matplotlib, Seaborn, Plotly, ggplot2, Power BI |
| **Software** | Git, GitHub Actions, pytest, ShellCheck, Linux, tmux, command-line tools |
| **AI agents** | Claude Code, multi-agent workflows, automated checking of agent output |

## Contact

[Website](https://smokepm.github.io/) · [CV](https://smokepm.github.io/cv/) · [LinkedIn](https://www.linkedin.com/in/parker-morrow-1b0831189/)
