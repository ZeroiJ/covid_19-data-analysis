# COVID-19 Time Series & Statistical Analysis

## 📌 Project Overview

This project analyzes the COVID-19 pandemic using time-series data. It explores global trends, calculates recovery and death rates, and highlights key statistics like the speed of spread and impact on different countries.

The analysis is broken down into simple Jupyter Notebooks, each focusing on a specific part of the pandemic with clear visualizations.

## 📂 Project Structure

```bash
covid-19/
├── data/                   # Raw CSV data files (Confirmed, Deaths, Recovered)
├── notebooks/              # Jupyter Notebooks for analysis
│   ├── covid_analysis.ipynb
│   ├── recovery_analysis.ipynb
│   └── simple_stats.ipynb
├── visualizations/         # Generated charts and graphs
│   ├── covid_analysis/
│   ├── recovery_analysis/
│   └── simple_stats/
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

## 📊 Analysis Modules

### 1. Global Trend Analysis (`covid_analysis.ipynb`)
Looks at the big picture of the pandemic over time.
- **Global Trend**: Visualizes total cases and deaths globally.
- **Death Rate Analysis**: Shows how the death rate changed over time.
- **Top 5 Countries Growth**: Compares how cases grew in the 5 most affected countries.

### 2. Recovery Rate Analysis (`recovery_analysis.ipynb`)
Examining recovery trends.
- **Recovery Trends**: Calculates recovery rates for top countries. *Note: Data for recoveries is less consistent in later periods.*

### 3. Key Statistics (`simple_stats.ipynb`)
A snapshot of major statistics.
- **Worst Hit Countries**: Top 10 rankings for cases and deaths.
- **Daily New Cases**: Shows the waves of infection and peak times.
- **Outbreak Milestones**: Timeline of how fast cases reached 100k, 1 Million, and 10 Million.

## 💡 Key Learnings

- **Exponential Growth**: The virus spread extremely fast, taking only 71 days to jump from 100k to 1 Million cases globally.
- **Waves of Infection**: Daily case data clearly shows multiple waves, often linked to new variants like Delta or Omicron.
- **Improved Outcomes**: While cases continued to rise, the death rate eventually stabilized and decreased, suggesting better treatments and vaccine impact over time.
- **Data Gaps**: Recovery data became inconsistent globally after early 2021, highlighting the challenges of real-time global health tracking.

## 🚀 Getting Started

### Prerequisites
You need Python 3.8+ installed.

### Installation

1. Clone the repository:
   ```bash
   git clone <repository_url>
   cd covid-19
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Usage

Start Jupyter Notebook:
```bash
jupyter notebook
```
Open the `notebooks/` folder and click on any file to see the analysis and graphs.

## 📈 Visualizations

All charts are saved in the `visualizations/` folder, organized by topic.

## 📝 Data Source

Data is from the [Johns Hopkins University (JHU) COVID-19 Dataset](https://github.com/CSSEGISandData/COVID-19).

---
*Created for educational and analytical purposes.*
