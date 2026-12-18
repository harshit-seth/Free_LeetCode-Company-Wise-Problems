# Company-Wise Coding Interview Question Bank

[![Dataset](https://img.shields.io/badge/Dataset-Company--Wise%20CSV-0A66C2?style=for-the-badge)](#repository-structure)
[![Focus](https://img.shields.io/badge/Focus-DSA%20%26%20System%20Prep-10B981?style=for-the-badge)](#study-methodology)
[![Format](https://img.shields.io/badge/Format-Structured%20Sheets-F59E0B?style=for-the-badge)](#csv-schema--columns)
[![Workflow](https://img.shields.io/badge/Workflow-Local--First%20Tracker-6366F1?style=for-the-badge)](#quick-start)

A structured, interview-focused archive of coding problems organized by target company and mapped to company-tag datasets. Every CSV inside the `companies/` directory represents a curated question set for a specific organization, designed to help engineers prioritize high-signal problems, track coverage, and run targeted interview sprints.

> **Scope & Note:** This repository is built for structured problem discovery, company-specific triage, and personal solution logging. Keep your personal code solutions, notes, and test harnesses organized alongside the datasets.

---

## Table of Contents

- [Why This Repository Exists](#why-this-repository-exists)
- [Repository Structure](#repository-structure)
- [CSV Schema & Columns](#csv-schema--columns)
- [Quick Start](#quick-start)
- [Study Methodology](#study-methodology)
- [Filtering & Automation Recipes](#filtering--automation-recipes)
- [Interview Sprint Playbooks](#interview-sprint-playbooks)
- [Progress Tracking Template](#progress-tracking-template)
- [Contributing & Maintenance](#contributing--maintenance)
- [License](#license)

---

## Why This Repository Exists

Randomly grinding hundreds of problems rarely scales under real interview timelines. Company-wise lists solve three bottlenecks:

1. **Signal over volume:** Different engineering orgs emphasize distinct patterns (e.g., graph traversal & intervals vs. dynamic programming & design trade-offs).
2. **Time-boxed triage:** Grouping problems by company lets you build a 7-day, 14-day, or 30-day sprint around an upcoming loop.
3. **Repeatable analytics:** CSV files can be queried with Python, SQLite, or spreadsheets to measure weak topics, acceptance-vs-difficulty trade-offs, and revisit queues.

---

## Repository Structure

```text
.
├── companies/
│   ├── <Company-Name>/
│   │   ├── *.csv                  # Company-specific question lists & time/frequency slices
│   │   └── ...
│   └── ...
├── README.md
└── LICENSE
