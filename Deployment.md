## Table of Contents
1. [API Documentation](#api-documentation)
2. [ChatGPT and Claude API Usage](#chatgpt-and-claude-api-usage)
3. [Docker Setup](#docker-setup)
4. [Summary](#summary)

---

#### **API Documentation**

1. **Overview of Key Endpoints**

   The application has several main endpoints that handle file uploads, processing, ESG analysis, and report delivery:

   - **`/upload_pdf`**: Accepts PDF uploads for processing.
   - **`/start_process`**: Kicks off the full processing workflow, which includes extracting text from PDFs, generating summaries with ChatGPT and Claude, and calculating ESG scores.
   - **`/analyze_esg`**: Performs detailed ESG analysis, scoring each ESG category and creating charts.
   - **`/report/<report_type>`**: Provides tailored ESG reports for different audiences (authorities, executives, investors).

2. **Endpoint Details**

   - **POST** `/upload_pdf`
     - **Purpose**: Uploads a PDF to process.
     - **Request Format**:
       ```json
       {
         "file": "<PDF File>"
       }
       ```
     - **Sample Response**:
       ```json
       {
         "message": "File uploaded successfully",
         "file_path": "path/to/uploaded/file",
         "filename": "example.pdf"
       }
       ```

   - **POST** `/start_process`
     - **Purpose**: Starts the full analysis on uploaded PDFs, including summarization and scoring.
     - **Sample Response**:
       ```json
       {
         "message": "Processing completed successfully",
         "status": "success",
         "summary": {
           "total_files_processed": 1,
           "successful_extractions": 1,
           "total_records_processed": 25,
           "report_path": "/path/to/report.json",
           "csv_path": "/path/to/esg_scores.csv"
         }
       }
       ```

   - **GET** `/report/<report_type>`
     - **Purpose**: Delivers reports based on user roles.
     - **Path Parameter**:
       - `report_type`: Use `"authority"`, `"corporate_executives"`, or `"investor"`.
     - **Response**:
       An HTML report specific to the audience.

---

#### **ChatGPT and Claude API Usage**

The app uses both ChatGPT (OpenAI) and Claude (Anthropic) APIs for summarizing and analyzing ESG-related data.

1. **ChatGPT API for Summarization**

   ChatGPT is used to generate quick summaries for ESG topics extracted from PDFs. Here’s how it’s implemented:

   ```python
   import openai

   openai.api_key = 'your_openai_api_key'

   def get_chatgpt_summary(text):
       response = openai.ChatCompletion.create(
           model="gpt-3.5-turbo",
           messages=[
               {"role": "system", "content": "You are a helpful ESG expert."},
               {"role": "user", "content": f"Please summarize this ESG-related text: {text}"}
           ],
           temperature=0.3,
           max_tokens=500
       )
       return response.choices[0].message['content'].strip()
   ```

   - **Explanation**: This function sends the text to ChatGPT for summarization and gets back a concise ESG summary.

2. **Claude API for Additional Summarization**

   Similarly, Claude API is used for summarizing text from a different model perspective:

   ```python
   from anthropic import Anthropic

   anthropic = Anthropic(api_key="your_claude_api_key")

   def get_claude_summary(text):
       response = anthropic.completions.create(
           model="claude-1",
           prompt=f"Summarize this ESG data concisely: {text}",
           max_tokens_to_sample=300
       )
       return response['completion'].strip()
   ```

   - **Explanation**: This function sends the text to Claude for an additional perspective, useful for cross-checking summaries or comparing insights.

3. **Using Both APIs Together**

   Here’s how both APIs are used in the `/start_process` endpoint to enrich the summaries:

   ```python
   @app.route('/start_process', methods=['POST'])
   def start_process():
       extracted_text = "Sample extracted text from PDF..."

       # Generate summaries from ChatGPT and Claude
       chatgpt_summary = get_chatgpt_summary(extracted_text)
       claude_summary = get_claude_summary(extracted_text)

       # Combine the summaries
       combined_summary = {
           "chatgpt_summary": chatgpt_summary,
           "claude_summary": claude_summary
       }

       return jsonify(combined_summary)
   ```

---

#### **Docker Setup**

Here’s how to deploy the app with Docker:

1. **Create a Dockerfile**

   The `Dockerfile` sets up the application environment, installs dependencies, and exposes the necessary port:

   ```dockerfile
   FROM python:3.8-slim

   WORKDIR /app
   COPY . .

   RUN pip install -r requirements.txt

   EXPOSE 5000

   CMD ["python", "app.py"]
   ```

2. **Set Up Environment Variables**

   Use environment variables to store sensitive data like API keys. You can include these in the `Dockerfile` or add them to a `.env` file (recommended).

   ```dockerfile
   ENV OPENAI_API_KEY="your_openai_key"
   ENV ANTHROPIC_API_KEY="your_claude_key"
   ```

3. **Build and Run the Docker Image**

   - **Build the Image**:
     ```bash
     docker build -t esg-analysis-app .
     ```
   - **Run the Container**:
     ```bash
     docker run -p 5000:5000 esg-analysis-app
     ```

---

### Summary

This **Deployment** section covers the key APIs, how we use ChatGPT and Claude for summarization, and Docker instructions to get everything up and running smoothly. Follow the steps to deploy and access the application with ease.