**Data Collection and Preprocessing**

This section provides an overview of the data sources, data collection process, and preprocessing methods used in the project. Accurate and consistent data is essential for developing a reliable ESG data extraction and analysis system. This document outlines each step in preparing the data for analysis.

---

### 1. Data Sources

- **ESG Reports**: Collected from official websites of renewable energy companies, including annual sustainability reports and specific ESG disclosures.
  - **Example Sources**: Company websites, sustainability reporting databases, regulatory filings.
- **Industry Benchmarks**: ESG metrics and standards provided by recognized organizations such as the Singapore Exchange (SGX) and Global Reporting Initiative (GRI).
  - **Purpose**: Used for benchmarking and validation of ESG data extracted from reports.
- **Additional External Datasets**: Supplementary datasets (if applicable) on renewable energy sector statistics, financial performance, and environmental impact data.
  - **Purpose**: Provide context for analyzing ESG performance and for additional feature extraction.

### 2. Data Collection Process

- **Data Download**: Downloaded PDF and text documents of ESG reports directly from company websites or regulatory databases.

### 3. Data Preprocessing

- **Text Cleaning**:
  - Removed non-text elements such as images, tables, and footnotes from PDF reports.
  - Standardized text encoding and removed any special characters or symbols that may interfere with NLP processing.
  
### 4. Tools and Libraries Used


### 5. Challenges and Solutions

- **Challenge**: Variability in report formats and terminology across companies.
  - **Solution**: Created a flexible preprocessing pipeline that adapts to different document structures and utilizes industry-specific keywords.
- **Challenge**: Handling missing or incomplete data for certain ESG metrics.
  - **Solution**: Implemented a data validation step to identify and flag missing data points, supplemented by industry averages when necessary.

---

By following these data collection and preprocessing steps, we ensure that the data used for ESG analysis is clean, consistent, and ready for reliable extraction and analysis. This foundation supports accurate modeling and benchmarking across renewable energy companies.
