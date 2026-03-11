[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/FdVrU54p)
[Project Title — Hospital Admission Records Analysis]

> **Lab 1 starter repo** — Replace the heading above with your project title. Team member names are not part of the lab — they go in Section 2 of your completed README in the integration task.

---
## Team Members

1- Malak Alradi
2- Rawan Quraish

---

## Data Sources

Data (e.g., data/raw/admissions.csv) is not tracked in this repository.
See the setup instructions below for how to obtain and place the data files before running any analysis.

---

## Project Overview

This project analyzes hospital admission records to identify trends in patient visits, diagnoses, and resource usage. It is designed for healthcare analysts and administrators who want insights to support data-driven decision-making.

---

## Setup Instructions


```bash
# Clone the repo
git clone https://github.com/LevelUp-Applied-AI/m1-l1-git-workflows-M-Alradi.git
cd m1-l1-git-workflows-M-Alradi

# Create and activate venv
python -m venv .venv

Activate — choose the command for your OS:
  Mac / Linux:      source .venv/bin/activate
  Windows Git Bash: source .venv/Scripts/activate
  Windows CMD:      .venv\Scripts\activate.bat
  Windows PowerShell: .venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Verify setup
bash setup.sh
```

---

##  Project Structure 

m1-l1-git-workflows-M-Alradi/
├── README.md             — Project overview and setup instructions
├── CHANGELOG.md          — Record of notable changes 
├── AGENTS.md             — AI contribution policy 
├── requirements.txt      — Python dependencies
├── setup.sh              — Automated environment setup script
├── test_environment.py   — Environment validation
├── .gitignore            — Files excluded from version control
├── src/                  — Production source code (importable modules)
├── data/                 — Data directory (contents not committed to Git)
└── tests/                — Automated tests


## Contributing

- Branch naming: `setup/`, `feature/`, `fix/`
- Open a PR to `main` for all changes
- Commit messages: imperative mood, ≤ 50 characters

---

*Starter file for Lab 1 — lab-1-git-workflows | aispire-14005*