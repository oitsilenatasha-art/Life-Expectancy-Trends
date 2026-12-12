# Project 2: Independent EDA & Visual Storytelling
## Global Progress in Life Expectancy (1960–2024)

### 1. Project Overview
This repository contains an independent exploratory data analysis (EDA) investigating the global trajectory of life expectancy over the past six decades. It includes a fully reproducible Jupyter Notebook, 10 analytical figures, and a final visual-story PDF report.

**Audience:** Policy analysts, public-health researchers, and development practitioners.

### 2. Data Source & Provenance
- **Source:** World Bank World Development Indicators (WDI).
- **Indicator:** Life expectancy at birth, total (years) — Code: `SP.DYN.LE00.IN`.
- **Licence:** CC BY 4.0 (World Bank Open Data).
- **Download:** The raw data is fetched automatically when the notebook runs (via the World Bank API), but a local copy is also stored in `data/raw/`.
- **Time Window:** 1960 – 2024.
- **Unit of Analysis:** Country-year.

### 3. The 7 Research Questions
1. How has global life expectancy changed from 1960 to 2024? (Figure 2)
2. Which World Bank regions have the highest and lowest mean life expectancy in 2024? (Figure 3)
3. How have regional trajectories evolved, and has the gap between regions widened or narrowed? (Figure 4)
4. Which 10 countries had the largest absolute gain in life expectancy between 1960 and 2024? (Figure 5)
5. Which countries still had life expectancy below 55 years in 2024? (Figure 6)
6. How did life expectancy evolve for six selected countries on different continents? (Figure 7)
7. Is there a relationship between a country's life expectancy in 1990 and its 2024 value? (Figure 8)

### 4. How to Reproduce
1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd project-2-eda-visual-story
