<p align="center">
  <img src="assets/card.svg" width="880" alt="Terminal card with the Fedora logo in ASCII art. Parker Morrow. M.A. Quantitative Economics, Cal State Fullerton. B.A. Economics, Cal State San Bernardino. Southern California. Focus: causal inference, health economics, forecasting. Languages: Python, R, Stata, SQL, Bash, LaTeX. Runs Fedora Linux on WSL with zsh and tmux.">
</p>

Hi, I'm Parker. I'm an economist by training. My research uses large survey datasets to test whether health policies work, mostly around tobacco and Medicaid. Lately I've been building tools that run several AI coding agents at once and check what they produce.

## Projects

### [spawn](https://github.com/smokepm/spawn)

Run several Claude Code agents at once, one per folder, in tmux or a browser page. Written in Bash, Python and JavaScript, for Linux and for Windows through WSL.

- **Grid:** pick your folders and each one opens in its own pane. Labels show which agents are working, done, or waiting on you.
- **Task queue:** give a folder a list of tasks and its agent works through them in order, each in a fresh conversation.
- **Self-checks:** add a check script to a folder and the agent can't finish a turn until it passes.
- **Manager (optional):** a second Claude reruns the finished work in a contained copy, tries to break it, and sends real problems back.
- **Worktrees:** put several agents on one repo, each on its own branch.
- **Browser page:** `spawn --web` does the same with buttons, for anyone who'd rather not use a terminal.

<a href="https://github.com/smokepm/spawn"><img src="https://raw.githubusercontent.com/smokepm/spawn/main/docs/demo.svg" width="700" alt="Animated demo: spawn opens, three folders are picked, and each one opens as its own agent"></a>

[Code and install guide](https://github.com/smokepm/spawn) · [Changelog](https://github.com/smokepm/spawn/blob/main/CHANGELOG.md)

### [Does Medicaid expansion reduce smoking?](https://smokepm.github.io/Masters-Thesis/)

My master's thesis, finished in fall 2025.

- **Data:** more than 6.7 million responses to the CDC's BRFSS health survey, 2009 to 2023, covering all 50 states and DC.
- **Method:** states expanded Medicaid in different years, which can bias a standard two-way fixed effects model. I used the Callaway and Sant'Anna difference-in-differences estimator, with survey weights and standard errors clustered by state.
- **Result:** no statistically significant effect on smoking overall.

| Outcome | Estimated effect | 95% confidence interval |
|---|---|---|
| Smoking, leaving out e-cigarette users | -0.26 percentage points | -0.87 to 0.34 |
| Smoking, counting e-cigarette users | -0.46 percentage points | -1.12 to 0.20 |

Without e-cigarette users, Republican-leaning states showed a larger drop (-0.64 points, significant at 5%). I read that as suggestive, not conclusive.

[Read the thesis](https://smokepm.github.io/Masters-Thesis/) · [See the code](https://github.com/smokepm/Code-For-Masters-Thesis)

## Research experience

- **Woods Center for Economic Analysis and Forecasting, Cal State Fullerton.** Graduate assistant from fall 2024. Data, forecasting and writing for the Orange County Economic Outlook Report, plus text analysis of Federal Reserve press conferences.
- **USC Keck School of Medicine.** Research data analyst, January 2023 to April 2024. State policy on Delta-8 and Delta-9 THC, and data cleaning for the NIH-funded ADVANCE Study.
- **Cal State Fullerton, Department of Economics.** Teaching assistant and tutor from August 2024. Econometrics and statistics support for more than 100 students.

**Presentations**

- "Characterizing State-Level Policies of Delta-8 THC," USC Early Career Addiction Science Showcase, April 2024. **Won best presentation.**
- "The Impact of California Bill SB-793," a poster on youth tobacco marketing, Charles R. Drew University, July 2023.

## Education

- **M.A. in Quantitative Economics**, California State University, Fullerton. Concentration in data analytics and machine learning.
- **B.A. in Economics**, California State University, San Bernardino, 2024. Magna cum laude, departmental honors.

## What I work with

| Area | What I use |
|---|---|
| **Languages** | Python, R, Stata, SQL, Bash, LaTeX |
| **Python** | pandas, NumPy, statsmodels, scikit-learn, Hugging Face Transformers, Matplotlib, Seaborn |
| **R** | did, fixest, dplyr, ggplot2 |
| **Methods** | difference-in-differences, instrumental variables, panel data, time series (ARIMA), text analysis |
| **Setup** | Fedora on WSL, zsh, tmux, VS Code, Jupyter, Claude Code |

## Find me

[Website](https://smokepm.github.io/) · [Research](https://smokepm.github.io/research/) · [LinkedIn](https://www.linkedin.com/in/parker-morrow-1b0831189/)
