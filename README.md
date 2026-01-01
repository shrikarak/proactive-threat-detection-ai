# Proactive IT Threat Detection using AI

Copyright (c) 2026 Shrikara Kaudambady. All rights reserved.

## 1. Introduction

Traditional cybersecurity often relies on signature-based methods, which are reactive and can only detect known threats. A modern, proactive approach involves using AI to understand the "normal" behavior of a system and automatically flag any deviations. This allows for the detection of novel, or "zero-day," threats before they are widely known.

This project provides a Jupyter Notebook that implements an **unsupervised anomaly detection** system for IT security. The notebook uses a machine learning model to analyze a stream of user authentication logs and identify suspicious activities that could indicate a security threat, such as a brute-force attack or a compromised account.

## 2. The Solution Explained: Unsupervised Anomaly Detection

Instead of being told what a "threat" looks like, our model learns what "normal" looks like and flags everything else. This is a powerful paradigm for proactive security monitoring.

### 2.1 The Dataset

The notebook begins by simulating a dataset of user authentication logs. This data includes:
*   **Normal Behavior:** A large number of login events that are considered typical (e.g., occurring during standard business hours, from common geographical locations, with few failed attempts).
*   **Injected Anomalies:** A small number of deliberately crafted suspicious events that the model should identify, such as:
    *   A login at an unusual time (e.g., 3 AM).
    *   A high number of failed login attempts before a success.
    *   A login from a country a user has never accessed from before.

### 2.2 Feature Engineering

Raw logs are not directly usable by most machine learning models. We convert each log entry into a set of numerical features that capture its key characteristics, such as:
*   Hour of the day.
*   Day of the week.
*   Country of origin (converted to a numerical format via one-hot encoding).
*   Number of recent failed attempts.

### 2.3 The AI Model: Isolation Forest

This solution uses the **Isolation Forest** algorithm from `scikit-learn`. It is a highly effective algorithm for anomaly detection.

**How it Works:** The algorithm is based on the principle that **anomalies are "few and different"** and are therefore easier to "isolate" than normal data points. The model builds a forest of random decision trees. In each tree, data points are recursively partitioned. Anomalous points, being different, will typically be isolated from the other data points with fewer partitions. The model calculates an anomaly score for each data point based on the average path length required to isolate it across all trees in the forest.

Points with a low average path length are flagged as anomalies (`-1`), while points with a high average path length are considered normal (`1`).

## 3. How to Use the Notebook

### 3.1. Prerequisites

This project uses standard Python data science libraries. You will need:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### 3.2. Running the Notebook

1.  Clone this repository:
    ```bash
    git clone https://github.com/shrikarak/proactive-threat-detection-ai.git
    cd proactive-threat-detection-ai
    ```
2.  Start the Jupyter server:
    ```bash
    jupyter notebook
    ```
3.  Open `threat_detector.ipynb` and run the cells sequentially. The notebook will train the model, identify anomalies, and display the logs that were flagged as suspicious.

## 4. Deployment and Customization

This notebook provides a robust template for a real-world threat detection system.

1.  **Use Real Log Data:** The data simulation cell can be replaced with a connection to a real log source, such as a SIEM (Security Information and Event Management) system, a database, or log files from an authentication server (e.g., Active Directory, RADIUS, web server logs).

2.  **Apply to Other Use Cases:** The same Isolation Forest approach is extremely versatile. It can be adapted to detect anomalies in other types of IT data, such as:
    *   **Network Traffic:** To find unusual data transfers or port scanning activities.
    *   **Application Performance:** To detect abnormal latency or error rates.
    *   **Cloud Infrastructure:** To identify unusual API call patterns or resource scaling events.

3.  **Try Other Algorithms:** While Isolation Forest is a strong choice, you can easily swap it out for other unsupervised anomaly detection algorithms in `scikit-learn`, such as `Local Outlier Factor` or `One-Class SVM`, to compare their performance on your specific dataset.
