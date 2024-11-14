# Data Collection and Preprocessing

## Data Collection
To build a robust foundation for ESG analysis, data was sourced from a variety of reputable ESG reporting frameworks and industry standards. Key data sources included the CDP (formerly Carbon Disclosure Project) data, Global Reporting Initiative (GRI) standards, and the core ESG indicators recommended by the Singapore Exchange (SGX). Additionally, annual ESG or sustainability reports published directly on company websites provided company-specific data necessary for a comprehensive analysis.

## Preprocessing Steps
To prepare the data for natural language processing (NLP) tasks, several preprocessing steps were applied. Text was cleaned and tokenized into sentences, ensuring it was properly formatted for analysis. Key ESG metrics, such as "Gender Diversity" and "Energy Consumption," were manually annotated to create a labeled dataset, supporting the development and testing of ESG-specific models.

## Illustrative Workflow
The workflow for processing ESG data began by extracting text from ESG reports using PyPDF2, followed by text cleaning and segmentation using nltk. Specific ESG-related data was then tagged to build a training dataset for model development, laying the groundwork for accurate and reliable ESG metric extraction.
















Here's a refined and professional GitHub Wiki structure for an Automated ESG Data Extraction and Performance Analysis project, featuring detailed methodology and examples of Singapore-based energy companies.

---

# **Automated ESG Data Extraction and Performance Analysis**

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Understanding](#business-understanding)
3. [Data Collection and Preprocessing](#data-collection-and-preprocessing)
4. [Annotation Process](#annotation-process)
5. [Data Cleaning and SQL Processing](#data-cleaning-and-sql-processing)
6. [Data Storage](#data-storage)
7. [Future Work](#future-work)

---

## Project Overview

### Background
The increasing emphasis on Environmental, Social, and Governance (ESG) metrics has led to greater demands from investors and regulatory bodies for standardized ESG information. Despite this, ESG data extraction remains labor-intensive due to the non-standardized formats of reports. This project aims to build a scalable, automated system to extract and standardize ESG data from unstructured reports, providing stakeholders with accessible and comparable data insights.

### Objectives
Develop an NLP-based system to automatically extract, clean, and analyze ESG data from corporate reports, delivering standardized data formats for cross-company and cross-industry comparisons.

---

## Business Understanding

### Problem Statement
The lack of standardization in ESG reports results in inefficient and costly manual extraction processes. This project seeks to create an automated ESG extraction pipeline to improve both the speed and accuracy of data collection.

### Stakeholders
- **Corporate Management**: Seeking transparent ESG insights to guide strategy.
- **Investors**: Requiring reliable, comparable ESG metrics to assess investment risk.
- **Regulators**: Needing standardized data to ensure compliance with policies.

### Success Metrics
The project will be considered successful if it achieves:
- **>85% accuracy** in ESG data extraction.
- **Consistent, structured formatting** across reports.
- **Increased processing efficiency** and reduced manual effort.

---

## Data Collection and Preprocessing

### Data Sources and Collection

#### ESG Reports from Singaporean Energy Companies
To ensure data relevance and coverage, ESG reports were collected from Singaporean energy companies. These reports focus on environmental impact and social responsibility efforts:
1. **Sembcorp Industries**: Sustainability reports focusing on carbon emissions reduction, water management, and renewable energy initiatives.
2. **Keppel Corporation**: ESG reports detailing investments in renewable energy and workforce diversity.
3. **SP Group**: Reports on low-carbon electricity solutions and smart grid projects, emphasizing environmental sustainability.
4. **YTL PowerSeraya**: Reports covering fuel transformation and waste management practices in the energy sector.

#### ESG Standards and Frameworks
- **SGX Core ESG Indicators**: Ensuring alignment with core indicators required by the Singapore Exchange (SGX).
- **Global Reporting Initiative (GRI)**: Providing a global standard for ESG topics.
- **SASB Standards**: Offering industry-specific standards for comprehensive ESG reporting.

#### Data Collection Example
Using `pdfplumber` for efficient extraction of textual data from PDF reports, and storing the raw text in a database for preprocessing:

```python
import pdfplumber

# Extract text from ESG report PDFs
def extract_text_from_pdf(file_path):
    text = ""
    with pdfplumber.open(file_path) as pdf:
        for page in pdf.pages:
            text += page.extract_text()
    return text

# Example usage
text_sembcorp = extract_text_from_pdf("Sembcorp_Sustainability_Report.pdf")
text_keppel = extract_text_from_pdf("Keppel_ESG_Report.pdf")
```

---

## Annotation Process

### Annotation for Model Training

#### Annotation Framework
Annotations are structured around the SGX and GRI standards, categorizing data into Environment, Social, and Governance (ESG) categories with sub-categories such as Carbon Emissions, Workforce Welfare, and Board Diversity.

#### Annotation Tools and Techniques
Using **Label Studio** for annotation enables efficient tagging of text data according to defined ESG categories. This consistency is reinforced by keyword guidelines, such as “carbon emissions” for environmental data or “board composition” for governance.

#### Annotation Code Example
This example demonstrates labeling report text into relevant ESG categories:

```python
import pandas as pd

# Sample data
data = pd.DataFrame({
    'text': [
        "Sembcorp reduced carbon emissions by 25% in 2023.",
        "Keppel invested in renewable energy sources.",
        "SP Group increased female representation on the board."
    ],
    'company': ['Sembcorp', 'Keppel', 'SP Group']
})

# Annotation function
def annotate_text(text):
    if 'carbon emissions' in text.lower():
        return 'Environment - Carbon Emissions'
    elif 'renewable energy' in text.lower():
        return 'Environment - Renewable Energy'
    elif 'female representation' in text.lower():
        return 'Governance - Board Diversity'
    return 'Other'

# Applying annotations
data['annotation'] = data['text'].apply(annotate_text)
print(data)
```

**Output**:
```
                     text               company              annotation
0  Sembcorp reduced carbon emissions by 25% in 2023. Sembcorp Environment - Carbon Emissions
1  Keppel invested in renewable energy sources.     Keppel   Environment - Renewable Energy
2  SP Group increased female representation on the board. SP Group Governance - Board Diversity
```

#### Quality Control
Annotations undergo a secondary review to ensure label consistency and data integrity.

---

## Data Cleaning and SQL Processing

### Data Cleaning Process

#### Text Preprocessing Steps
- **Normalization**: Converting text to lowercase and removing special characters.
- **Stop Words Removal**: Using the `NLTK` library to eliminate common non-essential words.
- **Tokenization**: Splitting text into tokens for cleaner data processing.

### SQL-Based Processing

Using SQL to store and clean preprocessed data enhances management efficiency. Below is an example of schema setup and basic SQL data aggregation.

#### SQL Schema Design
```sql
CREATE TABLE esg_reports (
    id SERIAL PRIMARY KEY,
    company_name VARCHAR(255),
    category VARCHAR(50),
    sub_category VARCHAR(50),
    content TEXT,
    report_year INT
);
```

#### SQL Data Insertion Example
```sql
INSERT INTO esg_reports (company_name, category, sub_category, content, report_year)
VALUES 
('Sembcorp', 'Environment', 'Carbon Emissions', 'Sembcorp reduced carbon emissions by 25% in 2023.', 2023),
('Keppel', 'Environment', 'Renewable Energy', 'Keppel invested in renewable energy sources.', 2023),
('SP Group', 'Governance', 'Board Diversity', 'SP Group increased female representation on the board.', 2023);
```

#### Data Aggregation Example
To count mentions of carbon emissions by each company:

```sql
SELECT company_name, COUNT(*) AS emission_mentions
FROM esg_reports
WHERE sub_category = 'Carbon Emissions'
GROUP BY company_name;
```

**Expected Output**:
```
company_name      | emission_mentions
------------------|-------------------
Sembcorp          | 5
YTL PowerSeraya   | 3
```

---

## Data Storage

### Database and Storage Design
The cleaned and annotated data is stored in a SQL database, facilitating structured querying and future analysis. Storage structure:

- **Table**: `esg_reports`
  - **Columns**:
    - `company_name`: Company name
    - `category`: ESG category (Environment, Social, Governance)
    - `sub_category`: Specific ESG sub-category (e.g., Carbon Emissions, Employee Welfare)
    - `content`: Cleaned report text
    - `report_year`: Reporting year

### Data Backup and Version Control
Automated daily backups and version control ensure data reliability. Using `pg_dump` for PostgreSQL database backups:

```bash
# PostgreSQL backup command
pg_dump -U username -d esg_database > esg_backup_$(date +%F).sql
```

---

## Future Work

### Additional Functionalities
1. **Multilingual NLP Models**: Expanding model capability to process reports in various languages.
2. **Sentiment Analysis**: Applying sentiment analysis to identify positive or potentially misleading language.
3. **Data Visualization**: Using platforms like Tableau to create dynamic dashboards displaying ESG insights.
4. **Predictive Modeling**: Developing models to project ESG trends and assess potential risk factors.

