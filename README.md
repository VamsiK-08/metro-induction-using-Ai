# 🚆 KMRL Train Induction System — Phase 1 Prototype

A self-contained Phase 1 prototype for the KMRL Train Induction System.

This project simulates intelligent train induction decision-making using rule-based scoring, operational constraints, and explainable ranking logic.

---

# 📌 Features

## ✅ Synthetic Fleet Simulation
- Generates synthetic operational data for a **25-train fleet**
- Mimics realistic metro maintenance and operational conditions

## ✅ Rule-Based Scoring Engine
Implements operational decision logic including:

- Fitness certificate validation
- Maintenance and job card evaluation
- Mileage balancing
- Branding contract urgency scoring
- Cleaning status validation
- Depot track position prioritization (A vs B)
- Safety/legal hard constraint rejection

## ✅ Intelligent Ranking
- Produces ranked train induction recommendations
- Generates **Top 10 induction candidates**
- Provides explainable reasoning for every decision

## ✅ Dashboard Visualization
Interactive Flask dashboard for supervisors and operations teams.

Displays:
- Recommended trains
- Rejected trains with reasons
- Fleet statistics
- Score breakdowns

---

# 🛠️ Tech Stack

- Python
- Flask
- Pandas
- HTML/CSS

---

# 📂 Project Structure

```bash
.
├── main.py                 # CLI entry point
├── synthetic_data.py       # Synthetic fleet dataset generator
├── scoring_engine.py       # Rule-based scoring and constraints
├── webapp.py               # Flask dashboard application
├── requirements.txt
│
├── data/                   # Generated CSV outputs
├── templates/              # HTML dashboard templates
└── static/                 # CSS assets
