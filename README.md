# 🌍 City Tourism – Data Extraction & Integration

## 📌 Project Overview

This mini project focuses on extracting, cleaning, and integrating tourism data from multiple HTML tables using Python, BeautifulSoup, and pandas.

The project combines independently collected data into a unified, structured dataset containing tourism statistics, reference links, and image URLs for major cities.

---

## 🎯 Project Objectives

- Extract structured data from multiple HTML tables
- Collect tourism statistics for major cities
- Clean and standardize extracted data
- Convert numeric values into analysis-ready formats
- Handle missing or optional HTML elements
- Integrate related datasets into a unified table
- Export the final dataset for further analysis

---

## 🧠 Key Techniques

- Web scraping
- HTML parsing
- Data extraction
- Data cleaning and standardization
- Missing value handling
- Data transformation
- Data integration
- Left joins
- CSV export

---

## 🔍 Data Source

The data is collected directly from structured HTML tables containing city tourism statistics and related reference information.

No external APIs are used in this project.

---

## 📊 Data Description

The final dataset contains the following fields:

| Field | Description |
|---|---|
| City | Name of the city |
| Country | Country in which the city is located |
| Visitors (Millions) | Number of visitors in millions |
| Wikipedia_URL | Reference link for each city |
| Image_URL | Image URL associated with each city |

---

## 🛠 Tools & Technologies

- **Python** — Data extraction and processing
- **BeautifulSoup** — HTML parsing and data extraction
- **pandas** — Data cleaning, transformation, and integration
- **Jupyter Notebook** — Project development and documentation

---

## 🔄 Project Workflow

### 1. Data Extraction

- Parse HTML content using BeautifulSoup
- Identify relevant HTML tables
- Extract tourism statistics and reference information
- Organize extracted records into separate datasets

### 2. Data Cleaning & Preparation

- Clean extracted text fields
- Standardize data formats
- Convert visitor statistics into numeric values
- Handle missing or optional HTML elements

### 3. Data Integration

- Identify common fields across datasets
- Merge related datasets using left joins
- Combine tourism statistics with reference and image URLs

### 4. Data Export

- Organize the integrated data into a structured pandas DataFrame
- Export the final dataset to CSV for further analysis

---

## 📁 Project Structure

```text
city-tourism-data-extraction/
│
├── city_tourism_web_scraping.ipynb
└── README.md
```

### File Description

- **city_tourism_web_scraping.ipynb**  
  Jupyter Notebook containing HTML parsing, data extraction, cleaning, transformation, integration, and CSV export.

- **README.md**  
  Project documentation, objectives, and workflow overview.

---

## 📤 Output

The final integrated dataset is exported as:

`final_city_tourism_dataset.csv`

The dataset provides structured tourism statistics enriched with city reference links and image URLs.

---

## 📋 Project Summary

This project demonstrates a web scraping and data integration workflow, from extracting information from multiple HTML tables to preparing a unified, analysis-ready dataset.

The resulting dataset provides a foundation for further analysis of tourism statistics across major cities and countries.


