非常感谢您的认可！以下是进一步详细和检查后的项目Wiki内容，确保每个部分准确无误。

---

# 项目后端 Wiki 文档

## 目录
1. [项目简介](#项目简介)
2. [Data Collection and Preprocessing](#data-collection-and-preprocessing)
   - [Tools and Libraries Used](#tools-and-libraries-used)
3. [Algorithm and Model Development](#algorithm-and-model-development)
4. [文件结构](#文件结构)
5. [配置说明](#配置说明)

---

### 项目简介
本项目后端的主要功能是从PDF文件中提取文本和图像信息，并进行分析、分类及量化总结。具体步骤包括数据收集、关键词检索、文本摘要生成、可视化、OCR图像处理和JSON格式化。这些功能适用于在研究或业务场景中，快速、准确地处理大量文本类文档。

---

### Data Collection and Preprocessing

#### Tools and Libraries Used

在数据收集与预处理过程中，以下工具和库为关键组成部分：

- **pdfplumber**: 一个功能强大的Python库，用于从PDF文件中精确提取文本内容。pdfplumber保留了PDF原有的布局和格式，适合跳过表格内容并逐页读取文本。
  - **用途**: 用于遍历PDF文件的每一页，提取所需文本内容。
  - **示例代码**：
    ```python
    import pdfplumber

    def extract_text_from_pdf(pdf_path):
        with pdfplumber.open(pdf_path) as pdf:
            text = ""
            for page in pdf.pages:
                text += page.extract_text()
        return text
    ```

- **PyPDF2**: 该库用于读取PDF文件并操作页面，支持解析和获取文本。PyPDF2在多文件处理和文本提取过程中提供了基本的PDF操作功能。
  - **用途**: 用于增强PDF文件的基本操作，如读取和解析页面文本。
  - **示例代码**：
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

- **Transformers (Hugging Face)**: Transformers库提供了T5模型和其他自然语言处理模型。T5模型特别适合于生成文本摘要，是此项目的核心部分。
  - **用途**: 用于加载T5模型，对提取的文本生成简洁的摘要。
  - **示例代码**：
    ```python
    from transformers import pipeline

    summarizer = pipeline("summarization", model="t5-base")
    def summarize_text(text):
        summary = summarizer(text, max_length=50, min_length=25, do_sample=False)
        return summary[0]['summary_text']
    ```

- **SentencePiece**: 用于支持T5模型的分词，确保文本能够被高效处理。
  - **用途**: 支持文本分词，为T5模型的输入数据提供结构化的分词处理。

- **Accelerate**: 一个加速库，用于T5模型的推理阶段，显著提高大规模文本数据处理速度。
  - **用途**: 支持模型的推理加速，提高数据处理的效率。

- **pandas**: 一个高效的数据操作和分析库，用于将提取文本存储为DataFrame格式，便于后续分析。
  - **用途**: 将提取的文本数据结构化存储为DataFrame，便于数据操作和分析。
  - **示例代码**：
    ```python
    import pandas as pd

    def store_text_in_dataframe(text_list):
        df = pd.DataFrame(text_list, columns=["Text"])
        return df
    ```

- **numpy 和 scipy**: 提供数值运算和统计分析功能，在文本数据分析和转换中提供支持。
  - **用途**: 用于数值处理和数据统计分析，辅助数据转换和处理。

- **matplotlib 和 seaborn**: 主要用于数据可视化，生成关键词的分布图表，以便分析文本中的模式。
  - **用途**: 生成关键词频率和分布图表，帮助分析关键词在文本中的出现频率和分布情况。
  - **示例代码**：
    ```python
    import matplotlib.pyplot as plt
    import seaborn as sns

    def visualize_keyword_frequency(keyword_counts):
        sns.barplot(x=list(keyword_counts.keys()), y=list(keyword_counts.values()))
        plt.xlabel("Keywords")
        plt.ylabel("Frequency")
        plt.show()
    ```

- **Google Colab Integration**: 使用Google Colab挂载Google Drive，实现文件在云端的存取。
  - **用途**: 通过云端文件访问和存储，提高项目文件的管理效率。

- **dotenv**: 从 `.env` 文件加载API密钥和URL等环境变量，确保API调用安全。
  - **用途**: 加载和管理API配置信息，保障API访问的安全性。

- **openai**: 使用OpenAI API进行OCR（光学字符识别），将PDF页面图像转换为可处理的JSON格式。
  - **用途**: 使用OCR将图像转换为结构化JSON文本，以便进一步分析。

---

### Algorithm and Model Development

在算法和模型开发阶段，本项目结合了多种自然语言处理与文本分类模型，以实现文档内容的自动化提取、分类与量化总结。以下为主要步骤：

1. **PDF 文本提取与清理**
   - 使用`pdfplumber`和`PyPDF2`对PDF页面内容逐页提取，并对提取的文本进行清理，去除多余字符和空格，以适应后续的自然语言处理。
   - **示例代码**：
     ```python
     def clean_text(text):
         return text.replace('\n', ' ').strip()
     ```

2. **关键词提取**
   - 使用`search_for_keywords()`函数提取文本中预定义的关键词（如“data”、“model”、“climate”等），便于进行定向分析和信息检索。
   - **示例代码**：
     ```python
     def search_for_keywords(text, keywords):
         results = {keyword: text.count(keyword) for keyword in keywords}
         return results
     ```

3. **文本摘要生成**
   - 通过Hugging Face的T5模型生成文档摘要，为文档分析提供简洁、准确的内容概览。`summarize_text()` 函数负责将提取文本输入T5模型，生成相应的摘要。
   - **示例代码**：
     ```python
     def generate_summary(text):
         return summarizer(text, max_length=100, min_length=30, do_sample=False)[0]['summary_text']
     ```

4. **OCR 图像处理与 JSON 转换**
   - 使用 `encode_image()` 将图像转换为base64格式，再调用OpenAI API执行OCR，将识别结果转换为JSON格式。
   - **示例代码**：
     ```python
     import base64

     def encode_image(image_path):
         with open(image_path, "rb") as image_file:
             return base64.b64encode(image_file.read()).decode('utf-8')
     ```

5. **ESG-BERT 模型分类**
   - 使用预训练的ESG-BERT模型将文本内容自动分类到对应的ESG主题，帮助分析不同文本在ESG方面的表现。
   - **示例代码**：
     ```python
     from transformers import AutoTokenizer, AutoModelForSequenceClassification

     tokenizer = AutoTokenizer.from_pretrained("nbroad/ESG-BERT")
     model = AutoModelForSequenceClassification.from_pretrained("nbroad/ESG-BERT")
     ```

6. **文本摘要与ROUGE分数计算**
   - 使用BART模型生成各分类文本的摘要，并计算ROUGE分数衡量摘要质量。ROUGE分数用于评估自动生成摘要与人工摘要的相似度。
   - **示例代码**：
     ```python
     from transformers import pipeline
     summarizer = pipeline("summarization", model="facebook/bart-large-cnn")
     ```

7. **量化总结与存储**
   - 生成的量化总结以CSV格式存储，为不同的ESG主题生成了统计结果，以便后续分析和使用。

---

### 文件结构

项目文件结构如下，便于理解每个文件的用途和存储路径：

```
project_directory/
├── pdf_text_analysis.ipynb                  # PDF文本分析脚本
├── ocr_json_extraction.py                   # OCR 图像处理与JSON提取
├── esg_classification_and_summary.py        # ESG-BERT 模型分类与摘要
├── config.ini                               # 配置文件，包含路径和调试模式
├── output/                                  # 输出目录
│   └── PDF_Name/                            # 每个PDF的单独输出文件夹
│       ├── extracted_images/                # 提取的图像文件夹
│       └── rendered_pages/                  # 渲