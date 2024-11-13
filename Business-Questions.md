# Business Questions

As the primary technical challenges of ESG data extraction and analysis have been resolved, the current focus of the project is on integrating the front-end and back-end systems effectively, as well as developing a reliable ESG scoring system. This section outlines the specific challenges, proposed solutions, and progress updates related to both front-end and back-end integration and the ESG scoring system for the ESG automation project.

---

### Challenge 1: Limited Availability of Singaporean Renewable Energy Companies' ESG Data

- **Business Question**: How can we gather sufficient ESG data from renewable energy companies to ensure comprehensive and reliable analysis, given the limited number of such companies in Singapore?

- **Challenges**:
  - There are few renewable energy companies based in Singapore with publicly available ESG reports, limiting the dataset's scope and potentially affecting the relevance and robustness of the analysis.

- **Proposed Solution**:
  - Broaden the data scope to include ESG reports from renewable energy companies worldwide, focusing on global leaders in the sector.
  - Prioritize companies with comprehensive ESG reporting aligned with recognized standards (such as GRI or SASB) to maintain consistency and comparability.

- **Current Progress**:
  - Collected ESG reports from a diverse range of renewable energy companies globally, ensuring the inclusion of high-quality data for analysis.
  - Preliminary review of collected reports shows a broad representation of key ESG metrics across various companies and regions.

- **Expected Outcome**:
  - Develop a more robust and generalizable ESG analysis framework based on global renewable energy industry leaders, providing valuable insights and benchmarks that can be adapted for the Singaporean context if data becomes available in the future.

---

### Challenge 2: Ensuring Seamless Front-End and Back-End Integration

- **Challenges**:
  - Aligning data flow and response times between the front-end and back-end to ensure a smooth user experience.
  - Handling large volumes of data efficiently in real-time without slowing down the user interface.

- **Proposed Solutions**:
  - Manage communication between the front-end and back-end.
  - Establish a caching system for frequently accessed data to improve loading times.

- **Current Progress**:
  - Attempt to establish communication.
  - Cache implementation is underway for the most frequently requested data points to reduce server load.

---

### Challenge 3: Developing a Reliable ESG Scoring System

- **Business Question**: How can we create a consistent and reliable ESG scoring system that accurately reflects the sustainability performance of renewable energy companies?

- **Challenges**:
  - Inconsistent metric naming across companies, making it difficult to standardize scoring criteria.

- **Proposed Solution**:
  - Categorize metrics into labels to standardize across companies.
  - Under each label, map different metrics from various companies for easier comparison.
  - Use GPT to score each label by aggregating scores from individual metrics within each category.
  - Apply a scoring system that assigns weighted scores for each label to generate a comprehensive ESG score.

- **Current Progress**:
  - **Frontend**: Defined a scoring system with a 100-point maximum score based on weighted criteria.
  - **Backend**: Experimenting with different AI models, as GPT is currently returning “Sorry” responses.

- **Expected Outcome**:
  - Provide a reliable and comparable ESG scoring system for renewable energy companies, helping investors, regulators, and companies assess sustainability performance.

---

### Challenge 4: Front-End Display Issues in Final Analysis Report

- **Business Question**: How can we ensure that all components of the final ESG analysis report, including the dashboard and label rating charts, display correctly on the front end?

- **Challenges**:
  - While the ESG score bar chart is displaying as expected, the dashboard and bar charts for label ratings are not rendering correctly on the front end.
  - Potential compatibility issues with the visualization library or data binding errors might be preventing certain visual elements from loading as intended.

- **Proposed Solution**:
  - Investigate front-end visualization libraries and verify compatibility with the current framework.
  - Debug the data flow to ensure that all necessary data for the dashboard and label rating charts is being correctly passed to the front end.
  - Test different rendering methods and alternative libraries if necessary, to improve visualization compatibility.

- **Current Progress**:
  - Identified that data for the dashboard and label rating charts is reaching the front end but encountering display issues upon rendering.
  - Currently testing various visualization libraries and debugging data binding to resolve rendering issues.

- **Expected Outcome**:
  - Ensure that all visual components in the final ESG analysis report, including the ESG score chart, dashboard, and label rating bar charts, display correctly on the front end, providing users with a comprehensive and accessible analysis report.

---

This section will continue to be updated as progress is made on both the integration and scoring system challenges, with the goal of achieving a seamless user experience and efficient data handling in the ESG automation system.
