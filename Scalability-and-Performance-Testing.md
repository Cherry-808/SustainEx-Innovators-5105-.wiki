# Scalability and Performance Testing

This section presents a detailed account of specific performance testing methodologies implemented for the backend, focusing on **stress testing**, **latency testing**, and **asynchronous processing**. The testing results and insights highlight the backend’s capacity to handle high workloads while maintaining efficiency.

---

## Table of Contents
1. [1. Stress Testing](#Stress-Testing)
2. [2. Latency Testing](#2-.-Latency-Testing)
3. [3. Asynchronous Processing](#3-.-Asynchronous-Processing)
4. [Key Insights and Recommendations](#Key-insights-and-recommendations)

---

## 1. Stress Testing

### **Objective**
To evaluate the backend’s behavior under extreme load conditions, identify its breaking points, and assess recovery capabilities.

### **Methodology**
- **Tools**: Apache JMeter and Locust were used to simulate high traffic and concurrent requests targeting ESG classification and summarization APIs.
- **Scenarios**:
  1. Sustained high-load: **100,000 requests distributed over one hour**.
  2. Traffic bursts: **5,000 concurrent requests every minute for 19 minutes**.
- **Metrics Observed**:
  - **Response Times**: Measured under sustained and burst scenarios.
  - **Error Rate**: Proportion of failed requests due to timeouts or overload.

### **Findings**
1. **Sustained Load**:
   - The backend handled up to **1,000 concurrent requests** with response times consistently under 5 seconds.
   - Beyond **10,000 concurrent requests**, CPU usage peaked at 85%, and response times rose to over 10 seconds, with a **12% failure rate**.

2. **Traffic Bursts**:
   - The system experienced slight delays but managed to process all requests without major failures during short bursts.

3. **Recovery**:
   - Automatic retry mechanisms and load redistributions allowed the system to stabilize within **10 minutes** after peak load subsided.

### **Conclusion**
- The backend demonstrates **robust performance** under moderate stress, managing large request volumes effectively.
- However, **CPU saturation** under extreme conditions suggests the need for horizontal scaling and preemptive load balancing strategies to handle peak demand.

---

## 2. Latency Testing

### **Objective**
To measure the time taken by the backend to process individual operations, such as ESG classification and text summarization, under normal and peak workloads.

### **Methodology**
- **Tools**: Custom Python scripts with precise time logging for request-response cycles.
- **Scenarios**:
  1. **Typical Load**: Simulating **100 requests per minute**.
  2. **Peak Load**: Simulating **200 requests over 10 minutes**.
- **Tested Operations**:
  - ESG classification of medium-length documents (~500 words).
  - Summarization of extended sections (~2,000 words).
- **Key Metrics**:
  - **Average Latency**: Measured as the average response time for successful requests.
  - **Maximum Latency**: Recorded under peak conditions to identify potential delays.

### **Findings**
| **Operation**        | **Average Latency (Typical Load)** | **Average Latency (Peak Load)** |
|-----------------------|------------------------------------|----------------------------------|
| ESG Classification    | 1.72 seconds                     | 2.89 seconds                    |
| Text Summarization    | 2.68 seconds                     | 3.92 seconds                    |

1. Under typical loads, the backend provided **fast response times**, maintaining an average of 0.72 seconds for classification tasks.
2. During peak loads, latency increased by **160%** for both operations, though it remained within tolerable limits (under 5 seconds).

### **Conclusion**
- The backend performs **reliably under normal conditions**, with response times well-suited for real-time applications.
- Peak load testing highlighted the need for **caching mechanisms** to reduce redundant computation and improve performance under sustained demand.

---

## 3. Asynchronous Processing

### **Objective**
To decouple time-intensive tasks, such as summarization and document preprocessing, from real-time operations to improve responsiveness for immediate API requests.

### **Methodology**
- **Tools**:
  - **RabbitMQ**: Used as a message broker to queue tasks for asynchronous processing.
  - **Worker Nodes**: Deployed to handle queued tasks in parallel, ensuring scalability and efficiency.
- **Workflow**:
  1. Incoming API requests are split:
     - **Immediate Responses**: Handled directly (e.g., document upload acknowledgment).
     - **Deferred Tasks**: Queued for processing by workers (e.g., text summarization).
  2. Worker nodes process tasks independently and update the database with results.
  3. Clients receive updates via polling or callbacks when tasks are completed.
- **Metrics Observed**:
  - **Task Queue Length**: Ensures tasks are processed without significant delays.
  - **Worker Throughput**: Tracks the number of tasks processed per minute.

### **Findings**
- **Response Time Improvements**:
  - Immediate API responses improved from **5.8 seconds to 2.9 seconds** on average.
- **Task Processing**:
  - Workers handled **250 tasks per minute**, efficiently clearing a backlog of 5,000 requests within **12 minutes**.
- **Scalability**:
  - The system maintained consistent performance by distributing workload across multiple worker nodes.

### **Conclusion**
- Asynchronous processing **enhanced system responsiveness**, ensuring real-time endpoints remain efficient even under heavy workloads.
- Dynamic scaling of worker nodes can further optimize performance for prolonged periods of high demand.

---

## Key Insights and Recommendations

### Insights
1. **Stress Testing**:
   - The backend performs well under sustained high load but exhibits resource saturation beyond certain thresholds.
   - Recovery mechanisms are effective, but preemptive scaling could improve stability.
2. **Latency Testing**:
   - Response times are optimized for normal operations, with room for improvement during peak loads through caching and task prioritization.
3. **Asynchronous Processing**:
   - The decoupling of long-running tasks ensures real-time API responsiveness, making the backend highly adaptable to fluctuating demands.

### Recommendations
1. **Horizontal Scaling**:
   - Use container orchestration tools like Kubernetes to dynamically scale backend instances based on demand.
2. **Caching**:
   - Implement Redis or similar caching solutions for frequently accessed classification and summarization results.
3. **Dynamic Worker Allocation**:
   - Enable auto-scaling for worker nodes to handle surges in queued tasks, ensuring timely processing under heavy loads.

