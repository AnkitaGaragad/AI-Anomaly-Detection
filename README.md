AI/ML Engineer Assignment – Time Series Anomaly Detection

Project Overview
----------------
This project implements an end-to-end anomaly detection system for
time-series IoT sensor data. The goal is to identify abnormal sensor
behavior that may indicate equipment failure or maintenance needs,
without relying on labeled anomaly data.

The solution uses a real-world NASA bearing dataset and applies two
different anomaly detection approaches:
1. Isolation Forest (classical unsupervised model)
2. LSTM Autoencoder (deep learning time-series model)

Dataset
-------
Dataset Used: NASA IMS Bearing Dataset (feature-engineered version)

The dataset contains vibration-based sensor measurements collected
from industrial bearings operating under normal conditions.
Since anomaly labels are not available, the problem is treated as
an unsupervised anomaly detection task.

Files Included
--------------
- anomaly_detection.ipynb
  Jupyter Notebook containing data loading, EDA, feature engineering,
  model implementation, evaluation, and visualizations.

- bearing_data.csv
  Sensor dataset used for anomaly detection.

- AI_ML_Anomaly_Detection_Summary.pdf
  Summary report explaining the approach, models, evaluation,
  findings, limitations, and future improvements.

How to Run the Project
---------------------
1. Open the file anomaly_detection.ipynb in Google Colab.
2. Ensure bearing_data.csv is present in the same directory.
3. Run all cells sequentially from top to bottom.
4. View the generated plots and anomaly detection results.

Approach Summary
----------------
- Performed Exploratory Data Analysis (EDA) to understand sensor behavior.
- Engineered rolling statistical features (mean, standard deviation).
- Applied feature scaling using standardization.
- Implemented Isolation Forest for baseline anomaly detection.
- Implemented LSTM Autoencoder to capture temporal dependencies.
- Evaluated results using visual inspection, domain reasoning, and
  model consistency due to absence of labeled anomalies.

Tools & Technologies
--------------------
- Python
- Pandas, NumPy
- Scikit-learn
- TensorFlow
- Matplotlib
- Google Colab

Notes
-----
This project demonstrates a practical, industry-relevant approach
to anomaly detection for predictive maintenance use cases and is
designed to be easily extendable for real-time or multi-sensor data.

Author
------
Name: Ankita Garagad
