# Project 2: Independent EDA & Visual Storytelling
## Global Progress in Life Expectancy (1960–2024)

### 1. Project Overview
This repository contains an independent exploratory data analysis (EDA) investigating the global trajectory of life expectancy over the past six decades. It includes a fully reproducible Jupyter Notebook, 10 analytical figures, and a final visual-story PDF report.

**Audience:** Policy analysts, public-health researchers, and development practitioners.

### 2. Data Source & Provenance
- **Source:** World Bank World Development Indicators (WDI).
- **Indicator:** Life expectancy at birth, total (years) — Code: `SP.DYN.LE00.IN`.
- **Licence:** CC BY 4.0 (World Bank Open Data).
- **Time Window:** 1960 – 2024.
- **Unit of Analysis:** Country-year.

### 3. Data Download Instructions
The notebook is designed to download the data automatically on the first run (see **Cell 1**). However, if you need to download the files manually or if the auto-download fails, follow these steps:

1. **Direct Download Link (API):**
   - The data is fetched directly from the World Bank API: [https://api.worldbank.org/v2/en/indicator/SP.DYN.LE00.IN?downloadformat=csv](https://api.worldbank.org/v2/en/indicator/SP.DYN.LE00.IN?downloadformat=csv)
   - *Note: This downloads a `.zip` file containing the main data CSV and the metadata CSV.*

2. **Manual Placement:**
   - If you download the `.zip` manually, extract the files.
   - Create a folder named `data/raw/` in the root of this project.
   - Place the main data file inside and rename it to `API_SP.DYN.LE00.IN_DS2_en_csv_v2.csv`.
   - Place the metadata file inside and rename it to `API_SP.DYN.LE00.IN_DS2_en_csv_v2_Metadata_Country.csv`.

3. **Alternative (Our World in Data):**
   - The notebook was built to be robust. If the World Bank API is down, you can use the OWID dataset as a backup.
   - **URL:** [https://ourworldindata.org/grapher/life-expectancy.csv](https://ourworldindata.org/grapher/life-expectancy.csv)
   - If you use this, you will need to modify **Cell 1** in the notebook to load from this URL and adjust the column names (`Entity`, `Code`, `Year`, `Life expectancy`) accordingly.

An untouched raw copy of the data is preserved in `data/raw/` in this repository to ensure full reproducibility.

### 4. The 7 Research Questions
1. How has global life expectancy changed from 1960 to 2024? (Figure 2)
2. Which World Bank regions have the highest and lowest mean life expectancy in 2024? (Figure 3)
3. How have regional trajectories evolved, and has the gap between regions widened or narrowed? (Figure 4)
4. Which 10 countries had the largest absolute gain in life expectancy between 1960 and 2024? (Figure 5)
5. Which countries still had life expectancy below 55 years in 2024? (Figure 6)
6. How did life expectancy evolve for six selected countries on different continents? (Figure 7)
7. Is there a relationship between a country's life expectancy in 1990 and its 2024 value? (Figure 8)

### 5. How to Reproduce
1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/project-2-eda-visual-story.git
   cd project-2-eda-visual-story
