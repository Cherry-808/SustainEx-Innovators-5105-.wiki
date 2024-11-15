# Lessons Learned

## Solving Technical Problems with Adaptability
- **Approach:** To address the "port occupied" error, we modified the code to explicitly specify the port, resolving the conflict. For the rendering issues, we converted visualization results to base64 format, ensuring compatibility and successful display in the front-end interface.  
- **Key Takeaway:** Flexibility in coding and design is essential to overcoming unforeseen technical issues. Additionally, simplifying the front-end by retaining only the most relevant visualizations (interactive dashboard, ESG bar chart, and label scoring chart) enhanced both performance and user experience.

## Overcoming Data Standardization Challenges
- **Approach:** By categorizing ESG indicators into unified labels, we enabled cross-company comparisons despite naming inconsistencies. Using the Clauve methodology, we scored each label and implemented a weighted system to generate comprehensive ESG scores on a 100-point scale.  
- **Key Takeaway:** Standardization through categorization is an effective solution for inconsistent data inputs. This method not only resolved our immediate problem but also created a flexible framework adaptable to future use cases.

## Insights from Balancing Complexity and Usability
- **Approach:** Initially, the system included multiple redundant visualizations that complicated the user interface. After reviewing their necessity, we streamlined the design by removing less critical charts, focusing on clarity and simplicity.  
- **Key Takeaway:** A streamlined interface enhances user engagement and comprehension, demonstrating that sometimes "less is more" in visual design.

## The Value of Iterative Problem-Solving
- **Approach:** Frequent team discussions and iterative testing allowed us to identify root causes of issues and collaboratively develop robust solutions.  
- **Key Takeaway:** Collaborative problem-solving fosters innovation and resilience, ensuring that the system remains adaptable and responsive to emerging challenges.

---

# Challenges

## Front-End Technical Issues
1. **File Upload Error**  
   During the file upload process, a "port occupied" error frequently occurred, disrupting the system's functionality and user workflow.

2. **Visualization Rendering Problems**  
   While navigating to the final ESG analysis report, the ESG scoring bar chart displayed correctly. However, the interactive dashboard and label scoring charts failed to render on the front-end. This issue was likely caused by compatibility problems with the visualization library or errors in data binding.

---

## Establishing a Reliable ESG Scoring System
1. **Inconsistent Indicators Across Companies**  
   Different companies used varying names and standards for ESG indicators, making it challenging to create a unified scoring system that could be applied consistently across all entities.  
   
2. **Complexity of Designing a Scalable Scoring Framework**  
   The scoring framework required balancing standardization, customization, and reliability to ensure meaningful comparisons while addressing the nuances of each company’s sustainability performance.

---

# Mind Map
## In order to make the steps of the subgroups clearer, each subgroup created its own mind map.ദ്ദി⌯>ᴗo)✧
![](https://picture.gptkong.com/20241115/1733c1fddc8eee476a9db409864c556735.jpg)
<div style="max-height: 800px; overflow-y: scroll;">
    <img src="https://picture.gptkong.com/20241115/1736a047f05f0946349da84020adeb737e.png" alt="长图" />
</div>







---

---

### Future Work

#### 1. Incorporate Real-Time Data for Dynamic Benchmarking
To enhance the timeliness and accuracy of ESG assessments, future development can incorporate real-time data sources, such as satellite imagery for environmental indicators or employee sentiment analysis from social media. This dynamic data can adjust benchmarks in real time, reflecting current changes more effectively.

#### 2. Address and Integrate Missing Data More Effectively
Future efforts can focus on developing advanced data imputation techniques to handle missing data comprehensively, making the analysis more complete. Machine learning-driven imputation or statistical interpolation methods can be explored to predict missing values based on similar companies or industry averages.

#### 3. Implement Advanced Greenwashing Detection Techniques
With growing concerns around greenwashing, future enhancements could introduce advanced detection methods, such as deep semantic analysis and cross-referencing with third-party data, to identify inconsistencies or misleading ESG claims. This will strengthen the credibility and reliability of extracted ESG data.

#### 4. Establish Continuous Improvement through Stakeholder Feedback
Regularly collecting feedback from industry stakeholders (e.g., investors, corporate executives, and regulators) will support continuous optimization of metrics, benchmarks, and scoring models. A feedback loop will ensure the system remains relevant, effective, and aligned with evolving ESG standards and industry expectations.
