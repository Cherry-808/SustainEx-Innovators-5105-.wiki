# **Automated ESG Data Extraction and Performance Analysis**

## Table of Contents
1. [Preprocessing project overview](#1. Preprocessing-project-overview)
2. [Business Understanding](#2. business-understanding)
3. [Data Collection and Preprocessing](#3. data-collection-and-preprocessing)
4. [Annotation Process](#4. Annotation-for-Model-Training)
5. [Data Cleaning and SQL Processing](#5. data-cleaning-and-sql-processing)
6. [Data Storage](#6. data-storage)
7. [Future Work](#7. future-work)

---

## 1. Preprocessing project overview

### Background
To build a robust foundation for ESG analysis, data was sourced from a variety of reputable ESG reporting frameworks and industry standards. Key data sources included the CDP (formerly Carbon Disclosure Project) data, Global Reporting Initiative (GRI) standards, and the core ESG indicators recommended by the Singapore Exchange (SGX). Additionally, annual ESG or sustainability reports published directly on company websites provided company-specific data necessary for a comprehensive analysis.

### Objectives
To prepare the data for natural language processing (NLP) tasks, several preprocessing steps were applied. Text was cleaned and tokenized into sentences, ensuring it was properly formatted for analysis. Key ESG metrics, such as "Gender Diversity" and "Energy Consumption," were manually annotated to create a labeled dataset, supporting the development and testing of ESG-specific models.

---

## 2. Business Understanding for Data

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

## 3. Data Collection and Preprocessing

### Data Sources and Collection

#### ESG Reports from Singaporean Energy Companies
To ensure data relevance and coverage, ESG reports were collected from Singaporean energy companies. These reports focus on environmental impact and social responsibility efforts:
1. **Sembcorp Industries**: Sustainability reports focusing on carbon emissions reduction, water management, and renewable energy initiatives.
2. **Keppel Corporation**: ESG reports detailing investments in renewable energy and workforce diversity.
3. **SP Group**: Reports on low-carbon electricity solutions and smart grid projects, emphasizing environmental sustainability.
4. **YTL PowerSeraya**: Reports covering fuel transformation and waste management practices in the energy sector.



#### Example of Data Sources 


| Company Name             | Industry                | Data Focus                                               | Data Period | Report Link                                                                                          |
|--------------------------|-------------------------|----------------------------------------------------------|-------------|------------------------------------------------------------------------------------------------------|
| **Sembcorp Industries**  | Utilities and Energy    | Carbon emissions reduction, water management, renewable energy initiatives | 2023        | [Sembcorp ESG Report](https://sembcorp.com/en/media/media-releases/) |
| **Keppel Corporation**   | Diversified Holdings    | Investments in renewable energy, workforce diversity, environmental impact | 2023        | [Keppel ESG Report](https://www.kepcorp.com/sustainability/)                                            |
| **SP Group**             | Utilities (Electricity and Gas) | Low-carbon solutions, smart grid projects                 | 2023        | [SP Group ESG Report](https://www.spgroup.com.sg/about-us/sustainability)                              |
| **YTL PowerSeraya**      | Energy Generation       | Fuel transformation, waste management                     | 2021-2023   | [YTL PowerSeraya ESG Report](https://ytlpowerseraya.com.sg/wp-content/uploads/YTL-PowerSeraya-Sustainability-Report-2023.pdf) |
| **Vestas**               | New Energy Industry (Wind) | Renewable energy production focusing on wind power       | 2023        | [Vestas ESG Report](https://www.vestas.com/content/dam/vestas-com/global/en/sustainability/vestas-sustainability-report-2023.pdf) |
| **Drax Group plc**       | Biomass and Renewable Energy | Renewable biomass energy, carbon capture initiatives     | 2022-2023   | [Drax ESG Report](https://www.drax.com/sustainability/esg-performance/)                               |
| **TotalEnergies Renewables** | New Energy Industry (Solar) | Solar energy projects, environmental sustainability     | 2020-2022   | [TotalEnergies ESG Report](https://totalenergies.com/system/files/documents/2022-10/totalenergies-sustainability-report-2022.pdf) |
| **Vena Energy**          | Renewable Energy (Wind, Solar) | Renewable energy production and emissions impact         | 2023        | [Vena Energy ESG Report](https://www.venaenergy.com/nwp/wp-content/uploads/VenaEnergy_Sustainability_Report_2023.pdf) |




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





## Data Understanding

### 3.1 Data Sources
The data for this project has been collected from various ESG reports provided by Singaporean and international companies. These reports are structured in alignment with recognized ESG frameworks, including the Global Reporting Initiative (GRI) standards, Singapore Exchange (SGX) ESG indicators, and the Sustainability Accounting Standards Board (SASB) guidelines. The data encompasses critical ESG metrics, categorized into Environmental, Social, and Governance (ESG) dimensions to facilitate comprehensive analysis.

### 3.2 Data Dictionary
The Data Dictionary below defines each field in the ESG dataset, detailing their descriptions, data types, and significance for the analysis. This structure enables consistent data interpretation and supports targeted ESG analysis.

| Field Name         | Description                                                                                      | Data Type | Importance in ESG Analysis                                           |
|--------------------|--------------------------------------------------------------------------------------------------|-----------|-----------------------------------------------------------------------|
| `Index_class`      | High-level ESG category, classifying topics into "Environmental," "Social," or "Governance."     | Text      | Organizes ESG metrics, enabling focused analysis within each sustainability domain. |
| `Topic`            | Describes specific ESG metrics, such as "Greenhouse Gas Emissions," "Employee Health and Safety," or "Board Independence." | Text      | Represents individual ESG indicators, essential for assessing and comparing companies' sustainability initiatives. |
| `Unit_of_Measure`  | The unit in which data for each topic is measured, such as metric tons, percentage, or gigajoules. | Numeric      | Standardizes measurement units, allowing for meaningful comparisons across different topics and categories. |
| `Reporting_Frequency` | Specifies the reporting frequency for each metric (e.g., quarterly, annually).               | Text      | Provides context for trend analysis by aligning data with reporting cycles. |
| `Data_Source`      | The origin of each data point, such as "Company Report," "Third-party Audit," or "Survey."       | Text      | Assesses data reliability and transparency, helping to evaluate the credibility of ESG metrics. |
| `Last_Updated`     | Date of the most recent update for each data entry.                                              | Date      | Ensures the analysis uses the most current data, supporting relevance and accuracy in time-sensitive reporting. |

**Sample Data Entries**:
1. **Environmental**  
   - `Topic`: Greenhouse Gas Emissions  
   - `Unit_of_Measure`: Metric tons of CO₂e  
   - `Reporting_Frequency`: Annually  
   - `Data_Source`: Company Sustainability Report  
   - `Last_Updated`: 2023-06-30  

2. **Social**  
   - `Topic`: Employee Health and Safety  
   - `Unit_of_Measure`: Percentage of incidents per 1,000 employees  
   - `Reporting_Frequency`: Quarterly  
   - `Data_Source`: Internal Health and Safety Audit  
   - `Last_Updated`: 2023-09-15  

3. **Governance**  
   - `Topic`: Board Independence  
   - `Unit_of_Measure`: Percentage of independent board members  
   - `Reporting_Frequency`: Annually  
   - `Data_Source`: Corporate Governance Report  
   - `Last_Updated`: 2023-04-20  



### 3.3 Data Quality Assessment

The Data Quality Assessment outlines the processes for evaluating and maintaining the integrity of the ESG dataset. The assessment identifies potential quality issues and specifies measures taken to address them, ensuring data reliability.

#### 1. Completeness of Data
   - **Assessment**: A thorough review was conducted to confirm that both `Index_class` and `Topic` columns are fully populated with no missing values.
   - **Action**: For future updates, any missing values will be addressed through imputation methods, using either industry-standard values or flagging entries for further validation where imputation is unsuitable.

#### 2. Consistency of Classification
   - **Assessment**: Data was verified for consistency, ensuring each `Topic` is properly classified under the correct `Index_class`. For instance, “Gender Diversity” appears consistently under "Social" and “Greenhouse Gas Emissions” under "Environmental."
   - **Action**: Automated validation scripts have been developed to flag any misclassifications, ensuring each topic remains aligned with its intended category.

#### 3. Standardization of Terminology
   - **Assessment**: Initial data review identified inconsistencies in terminology, such as the presence of both full terms and acronyms (e.g., "GHG" for Greenhouse Gas Emissions).
   - **Action**: Terminology was standardized by expanding acronyms where necessary and removing redundant symbols. This ensures uniformity in data interpretation and accuracy during analysis.

#### 4. Validation of Categorical Entries
   - **Assessment**: The `Index_class` field was inspected to confirm it only contains the predefined categories "Environmental," "Social," and "Governance."
   - **Action**: A categorical validation check is in place to prevent incorrect or unexpected values from being added to this field, preserving data integrity.

#### 5. Ongoing Data Quality Controls
   - **Completeness Checks**: Automated scripts monitor for any missing values in new data entries.
   - **Consistency Validation**: Regular validation scripts ensure all entries in `Index_class` and `Topic` align with established ESG standards.
   - **Scheduled Data Audits**: Manual data audits are conducted periodically to capture any potential issues beyond automated checks, maintaining a high standard of data quality.




---


### 4. Annotation for Model Training

#### Annotation Framework
To create a standardized and reliable approach to ESG data analysis, the annotation framework aligns with the **Singapore Exchange (SGX)** and **Global Reporting Initiative (GRI)** standards. This framework categorizes data into three core ESG domains:

1. **Environmental**: Captures data related to environmental impact and sustainability practices, such as:
   - **Carbon Emissions**: Includes direct and indirect greenhouse gas emissions, typically measured in metric tons of CO₂e.
   - **Renewable Energy Use**: Details company investments in renewable energy sources or reductions in non-renewable energy use.
   - **Water Conservation**: Measures water use efficiency, recycling, and conservation efforts.

2. **Social**: Focuses on social responsibility metrics, including workforce welfare and community engagement:
   - **Workforce Welfare**: Covers employee health and safety metrics, including injury rates and workplace safety initiatives.
   - **Gender Diversity**: Tracks workforce and board gender diversity, indicating the percentage of female employees or board members.
   - **Community Engagement**: Describes a company’s involvement in community support, volunteerism, or donations.

3. **Governance**: Addresses corporate governance, ethical standards, and organizational integrity:
   - **Board Composition**: Evaluates the independence and diversity of board members.
   - **Compliance and Ethics**: Includes adherence to regulations, codes of conduct, and anti-corruption measures.
   - **Anti-Corruption Training**: Measures employee training on anti-corruption policies and procedures.

Each category is further divided into specific sub-categories, enabling precise data labeling and consistent organization across multiple sources. This annotation framework ensures each ESG data point aligns with industry standards, facilitating accurate, comparable analyses across companies and sectors.

#### Annotation Tools and Techniques
To efficiently manage the volume of data and ensure consistent labeling, we employed **Label Studio** for annotation. This tool allows annotators to tag text data according to pre-defined ESG categories, streamlining the annotation process and reducing variability in data classification. 

##### Keyword Guidelines
To ensure consistency, we developed detailed keyword guidelines that map specific terms and phrases to the appropriate ESG sub-categories:
- **Environmental**: Keywords include "carbon emissions," "renewable energy," "water conservation," and "waste reduction."
- **Social**: Keywords such as "health and safety," "gender diversity," and "community outreach" direct the annotation process for social metrics.
- **Governance**: Terms like "board independence," "ethics compliance," and "anti-corruption training" are associated with governance indicators.

These keyword guidelines serve as a reference for annotators, ensuring that data is categorized correctly even when different terms are used across reports. Additionally, synonyms and alternative phrases (e.g., "GHG" as a synonym for "Greenhouse Gas Emissions") are included to capture variations in language usage.

#### Annotation Code Example
The following Python code demonstrates the automated annotation of ESG text data based on these keyword guidelines. The function `annotate_text()` uses predefined keywords to classify each sentence into the correct ESG category and sub-category, enhancing consistency and efficiency.

```python
import pandas as pd

# Sample data
data = pd.DataFrame({
    'text': [
        "Sembcorp reduced carbon emissions by 25% in 2023.",
        "Keppel invested in renewable energy sources.",
        "SP Group increased female representation on the board.",
        "YTL PowerSeraya expanded waste management programs.",
        "DBS Bank implemented anti-corruption training across all departments."
    ],
    'company': ['Sembcorp', 'Keppel', 'SP Group', 'YTL PowerSeraya', 'DBS Bank']
})

# Annotation function
def annotate_text(text):
    text = text.lower()
    if 'carbon emissions' in text:
        return 'Environment - Carbon Emissions'
    elif 'renewable energy' in text:
        return 'Environment - Renewable Energy'
    elif 'female representation' in text:
        return 'Governance - Board Diversity'
    elif 'waste management' in text:
        return 'Environment - Waste Management'
    elif 'anti-corruption training' in text:
        return 'Governance - Anti-Corruption'
    return 'Other'

# Applying annotations
data['annotation'] = data['text'].apply(annotate_text)
print(data)
```

**Output**:
```
                     text                          company                      annotation
0  Sembcorp reduced carbon emissions by 25% in 2023.  Sembcorp        Environment - Carbon Emissions
1  Keppel invested in renewable energy sources.       Keppel          Environment - Renewable Energy
2  SP Group increased female representation on the board. SP Group      Governance - Board Diversity
3  YTL PowerSeraya expanded waste management programs.  YTL PowerSeraya  Environment - Waste Management
4  DBS Bank implemented anti-corruption training across all departments. DBS Bank Governance - Anti-Corruption
```

This code provides an efficient method for assigning ESG categories based on text content, supporting the scalability of annotation for large datasets.

#### Quality Control Process
To ensure the accuracy and reliability of annotations, we implemented a multi-step quality control protocol that involves both automated checks and human reviews:

1. **Initial Annotation Review**: After the first round of annotations, all labeled data is cross-checked by a second annotator to ensure that each label is appropriately assigned. This step also helps to identify potential edge cases or ambiguous labels.

2. **Keyword and Synonym Consistency Check**: We use scripts to detect inconsistencies, verifying that keywords and synonyms align with the predefined guidelines. For example, all instances of "GHG" should be annotated as "Environment - Greenhouse Gas Emissions."

3. **Random Sampling Audits**: At regular intervals, a random sample of annotated data is reviewed by senior team members. This audit helps ensure that the quality of annotation remains high and that any recurring misclassifications are corrected in the guidelines.

4. **Automated Validation Scripts**: Automated scripts run validation checks on the `Index_class` and `Topic` labels to confirm they align with recognized ESG standards. For instance, terms in the `Environment` category should not appear under `Governance` or `Social` categories. These checks ensure category boundaries are maintained across the dataset.

5. **Continuous Improvement of Guidelines**: As new data is annotated, guidelines are updated to include any new terms or phrases commonly found in ESG reports. This allows the framework to adapt over time, capturing evolving language trends and industry-specific terminology.


---

## 5. Data Cleaning and SQL Processing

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

## 6. Data Storage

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

## 7. Future Work

### Additional Functionalities
1. **Multilingual NLP Models**: Expanding model capability to process reports in various languages.
2. **Sentiment Analysis**: Applying sentiment analysis to identify positive or potentially misleading language.
3. **Data Visualization**: Using platforms like Tableau to create dynamic dashboards displaying ESG insights.
4. **Predictive Modeling**: Developing models to project ESG trends and assess potential risk factors.

