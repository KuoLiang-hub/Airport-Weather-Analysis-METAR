# ✈️ METAR Weather Analysis at Airports

This project is a **Jupyter Lab-based weather data analysis** focusing on **METAR and ASOS station observations** from airports across the United States. The data is sourced from the **Iowa State University Mesonet**.
The goal is to explore and understand weather patterns, identify convective weather activity, and apply **machine learning clustering** to detect potential storm-like conditions.

---

## 📊 Project Overview

This analysis demonstrates a complete end-to-end data science workflow on meteorological aviation data (METAR):

1. **Data Gathering** – Download and organize ASOS/METAR data from Iowa State University servers.
2. **Data Cleaning & Processing** – Parse, format, and standardize weather observation data for analysis.
3. **Data Analysis & Visualization** – Explore weather trends with visual insights using Python tools.
4. **Machine Learning Clustering** – Use unsupervised learning to cluster possible **convective weather** events based on meteorological parameters.

---

## 🧱 1. Data Gathering

* Data Source: [Iowa Environmental Mesonet (IEM)](https://mesonet.agron.iastate.edu/request/download.phtml)
* Data Type: ASOS/METAR hourly observations (e.g., temperature, dew point, pressure, wind speed, visibility, sky condition, precipitation).
* The notebook automates the process of retrieving, saving, and loading data for analysis.
### 🙏 Acknowledgements

Portions of this data gathering were adapted from:
- [akrherz/iem](https://github.com/akrherz/iem/blob/main/scripts/asos/iem_scraper_example2.py) by **Author Name**  
  Licensed under the [MIT License](https://github.com/akrherz/iem/blob/main/LICENSE).

Specific code sections in the data gathering notebook were based on their method for retrieving ASOS/METAR data via the Iowa State University Mesonet API.  
All modifications and extensions are original to this project.

---

## 🧹 2. Data Cleaning and Processing

* Handle missing and erroneous values.
* Convert observation times to timezone-aware `datetime` objects.
* Standardize measurement units (°C, knots, hPa, etc.).
* Create derived variables such as:

  * Temperature–dewpoint spread
  * Wind chill / Heat index
  * Precipitation accumulation
* Filter data to focus on relevant airport stations and time periods.

---

## 📈 3. Data Analysis and Visualization

* Explore temporal and spatial trends in airport weather conditions.
* Visualize:

  * Temperature and humidity patterns
  * Wind speed and direction distributions
  * Cloud cover and visibility variations
  * Frequency of weather phenomena (e.g., TS, RA, SN, FG)
* Utilize tools such as **Matplotlib**, **Seaborn**, and **Plotly** for rich interactive visualizations.

---

## 🤖 4. Machine Learning Clustering

* Apply unsupervised learning (e.g., **K-Means**, **DBSCAN**, or **Gaussian Mixture Models**) to cluster meteorological conditions.
* Identify distinct clusters representing **convective vs. non-convective** environments.
* Features may include:

  * CAPE (Convective Available Potential Energy) proxies
  * Temperature/dewpoint spread
  * Pressure trends
  * Wind variability
* Visualize cluster separation and interpret results in the context of potential **storm detection**.

---

## ⚙️ Technologies Used

| Category         | Tools / Libraries               |
| ---------------- | ------------------------------- |
| Environment      | JupyterLab, Python 3.x          |
| Data             | Iowa State University ASOS Data |
| Processing       | Pandas, NumPy                   |
| Visualization    | Matplotlib, Seaborn, Plotly     |
| Machine Learning | Scikit-learn                    |
| Others           | Requests, Datetime, OS          |

---

## 📂 Repository Structure

```
metar-weather-analysis/
│
├── data/                  # Raw and processed data
├── images/                # Data visualizations
├── Airport_Weather_Analysis_METAR.ipynb
├── README.md
└── requirements.txt
```

---

## 📅 Future Improvements

* Incorporate real-time METAR updates via API.
* Build interactive dashboards (e.g., with Plotly Dash or Streamlit).
* Validate clustering results with known convective weather reports.
* Extend analysis to include regional comparisons or seasonal variations.

---

## 🧑‍💻 Author

**Kuo Liang**
Data Scientist & Aviation Weather Enthusiast 🌦️
📍 New Jersey, USA
