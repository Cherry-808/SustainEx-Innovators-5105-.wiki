# Business Questions

As the primary technical challenges of ESG data extraction and analysis have been resolved, the current focus of the project is on integrating the front-end and back-end systems effectively, as well as developing a reliable ESG scoring system. This section outlines the specific challenges, proposed solutions, and progress updates related to both front-end and back-end integration and the ESG scoring system for the ESG automation project.

---

### Challenge 1: Ensuring Seamless Front-End and Back-End Integration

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

### Challenge 2: Developing a Reliable ESG Scoring System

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

This section will continue to be updated as progress is made on both the integration and scoring system challenges, with the goal of achieving a seamless user experience and efficient data handling in the ESG automation system.
