# Data Collection and Preprocessing

## Data Collection
To build a robust foundation for ESG analysis, data was sourced from a variety of reputable ESG reporting frameworks and industry standards. Key data sources included the CDP (formerly Carbon Disclosure Project) data, Global Reporting Initiative (GRI) standards, and the core ESG indicators recommended by the Singapore Exchange (SGX). Additionally, annual ESG or sustainability reports published directly on company websites provided company-specific data necessary for a comprehensive analysis.

## Preprocessing Steps
To prepare the data for natural language processing (NLP) tasks, several preprocessing steps were applied. Text was cleaned and tokenized into sentences, ensuring it was properly formatted for analysis. Key ESG metrics, such as "Gender Diversity" and "Energy Consumption," were manually annotated to create a labeled dataset, supporting the development and testing of ESG-specific models.

## Illustrative Workflow
The workflow for processing ESG data began by extracting text from ESG reports using PyPDF2, followed by text cleaning and segmentation using nltk. Specific ESG-related data was then tagged to build a training dataset for model development, laying the groundwork for accurate and reliable ESG metric extraction.
