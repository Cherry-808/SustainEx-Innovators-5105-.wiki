# Project Backend Wiki Documentation

## Table of Contents
1. [Backend Overview](#project-overview)
2. [Data Collection and Preprocessing](#data-collection-and-preprocessing)
   - [Tools and Libraries Used](#tools-and-libraries-used)
3. [Algorithm and Model Development](#algorithm-and-model-development)
4. [File Structure](#file-structure)
5. [Configuration Details](#configuration-details)

---

### Backend Overview

This project’s backend focuses on extracting, analyzing, classifying, and summarizing text and images from PDF documents. The core workflow involves data extraction, keyword retrieval, text summarization, data visualization, OCR image processing, and JSON formatting. These functionalities are essential for handling large volumes of text-based documents in both research and business contexts, providing accurate and streamlined document analysis.

---

### Data Collection and Preprocessing

#### Tools and Libraries Used

The following tools and libraries were crucial in data collection and preprocessing steps:

- **pdfplumber**: A robust Python library designed for extracting text from PDF files. Pdfplumber is capable of preserving the document layout, skipping tables, and reading content page-by-page.
  - **Use**: Iterates through each page of the PDF to extract text content.
  - **Example Code**:
    ```python
    import pdfplumber

    def extract_text_from_pdf(pdf_path):
        with pdfplumber.open(pdf_path) as pdf:
            text = ""
            for page in pdf.pages:
                text += page.extract_text()
        return text
    ```

- **PyPDF2**: A library for reading and manipulating PDF files, particularly useful for parsing pages and extracting text content. PyPDF2 plays a key role in handling multi-file processing.
  - **Use**: Enhances PDF processing operations like reading and parsing pages.
  - **Example Code**:
    ```python
    import PyPDF2

    def read_pdf(pdf_path):
        text = ""
        with open(pdf_path, 'rb') as pdf_file:
            pdf_reader = PyPDF2.PdfFileReader(pdf_file)
            for page_num in range(pdf_reader.numPages):
                page_obj = pdf_reader.getPage(page_num)
                text += page_obj.extractText()
        return text
    ```

- **Transformers (Hugging Face)**: This library provides T5 and other NLP models. T5 is particularly suited for generating text summaries, a central function in this project.
  - **Use**: Loads the T5 model to generate concise summaries of extracted text.
  - **Example Code**:
    ```python
    from transformers import pipeline

    summarizer = pipeline("summarization", model="t5-base")
    def summarize_text(text):
        summary = summarizer(text, max_length=50, min_length=25, do_sample=False)
        return summary[0]['summary_text']
    ```

- **SentencePiece**: A library for text tokenization, which supports structured tokenization for the T5 model, ensuring text is processed efficiently.

- **Accelerate**: This library speeds up inference, enabling efficient processing of large volumes of text.
  - **Use**: Supports fast model inference, optimizing processing speed.

- **pandas**: A high-performance data manipulation and analysis library used to store extracted text in a DataFrame format, facilitating further analysis.
  - **Use**: Organizes extracted text into a DataFrame, allowing for efficient manipulation and storage.
  - **Example Code**:
    ```python
    import pandas as pd

    def store_text_in_dataframe(text_list):
        df = pd.DataFrame(text_list, columns=["Text"])
        return df
    ```

- **numpy and scipy**: These libraries support numerical and statistical functions, aiding in data transformation and processing.
  - **Use**: Provides support for numerical data processing and transformation in text analysis.

- **matplotlib and seaborn**: Visualization libraries for creating distribution and frequency charts, helping to reveal patterns in the text data.
  - **Use**: Generates frequency and distribution charts of keywords, helping analyze their occurrence in text.
  - **Example Code**:
    ```python
    import matplotlib.pyplot as plt
    import seaborn as sns

    def visualize_keyword_frequency(keyword_counts):
        sns.barplot(x=list(keyword_counts.keys()), y=list(keyword_counts.values()))
        plt.xlabel("Keywords")
        plt.ylabel("Frequency")
        plt.show()
    ```

- **Google Colab Integration**: Google Drive is mounted through Colab to enable cloud-based file access and management.
  - **Use**: Enhances file storage and access efficiency for cloud-based processing.

- **dotenv**: Loads environment variables like API keys and URLs from `.env` files to ensure secure API access.
  - **Use**: Manages API configuration and access securely.

- **openai**: Uses the OpenAI API for OCR (Optical Character Recognition) to convert PDF images to JSON format, facilitating structured data extraction.
  - **Use**: Transforms image-based text to JSON format, enabling further structured analysis.

---

### Algorithm and Model Development

In the algorithm and model development stage, this project combines various NLP and text classification models to automate content extraction, classification, and summary creation. Here’s an overview of each key step:

1. **PDF Text Extraction and Cleaning**
   - `pdfplumber` and `PyPDF2` extract content from each page, then the extracted text is cleaned by removing extra characters and spaces to prepare it for NLP tasks.
   - **Example Code**:
     ```python
     def clean_text(text):
         return text.replace('\n', ' ').strip()
     ```

2. **Keyword Extraction**
   - `search_for_keywords()` function searches for predefined keywords (e.g., “data,” “model,” “climate”) in the text, enabling targeted analysis.
   - **Example Code**:
     ```python
     def search_for_keywords(text, keywords):
         results = {keyword: text.count(keyword) for keyword in keywords}
         return results
     ```

3. **Text Summarization**
   - Text summaries are generated using the T5 model, providing a concise, accurate overview of the content. The `summarize_text()` function applies T5 to the extracted text.
   - **Example Code**:
     ```python
     def generate_summary(text):
         return summarizer(text, max_length=100, min_length=30, do_sample=False)[0]['summary_text']
     ```

4. **OCR Image Processing and JSON Conversion**
   - `encode_image()` encodes images as base64, then the OpenAI API performs OCR and outputs the text as JSON for further analysis.
   - **Example Code**:
     ```python
     import base64

     def encode_image(image_path):
         with open(image_path, "rb") as image_file:
             return base64.b64encode(image_file.read()).decode('utf-8')
     ```

5. **ESG-BERT Model Classification**
   - The ESG-BERT model categorizes extracted text into ESG-related themes, supporting detailed, topic-specific analysis.
   - **Example Code**:
     ```python
     from transformers import AutoTokenizer, AutoModelForSequenceClassification

     tokenizer = AutoTokenizer.from_pretrained("nbroad/ESG-BERT")
     model = AutoModelForSequenceClassification.from_pretrained("nbroad/ESG-BERT")
     ```

6. **Text Summarization and ROUGE Score Calculation**
   - Summaries for each theme are generated using the BART model, and ROUGE scores are calculated to evaluate summary quality against a reference summary.
   - **Example Code**:
     ```python
     from transformers import pipeline
     summarizer = pipeline("summarization", model="facebook/bart-large-cnn")
     ```

7. **Quantitative Summary Storage**
   - The final quantified summaries are stored in CSV format, which includes categorization results and summaries for each ESG theme, ready for further analysis.

---

### File Structure

The following project file structure shows the purpose and organization of each file and directory:

```
project_directory/
├── pdf_text_analysis.ipynb                  # PDF text analysis script
├── ocr_json_extraction.py                   # OCR image processing and JSON extraction
├── esg_classification_and_summary.py        # ESG-BERT classification and summarization
├── config.ini                               # Configuration file with paths and debug mode
├── output/                                  # Output directory
│   └── PDF_Name/                            # Individual output folder for each PDF
│       ├── extracted_images/                # Folder for extracted images
│       └── rendered_pages/                  # Folder for rendered page images
└── summaries/                               # Folder for quantitative summary files
```

---

### Configuration Details

**config.ini**: This file sets up basic paths and debugging options for the project.

```ini
[Paths]
input_path = input/pdfs/
output_path = output/
json_output_path = summaries/

[Settings]
debug_mode = True
```

**.env file**: Stores API keys and basic URLs securely for OCR and other API operations.

```
API_KEY=your_api_key_here
BASE_URL=https://api.openai.com/v1/...
```

---
To finalize the **Modeling** section, I’ll provide a thorough comparison of different NLP models considered for this ESG data extraction project, culminating in the rationale for selecting BERT as the optimal choice. This section will outline the strengths and limitations of alternative models, ultimately demonstrating why BERT stands out as the most suitable model for the project’s requirements.

---

This documentation provides a comprehensive overview of the tools, libraries, and processes within the project’s backend. It should help team members and end-users navigate and work effectively with the project.