# 🚚 RouteSense – Delivery Intelligence AI

**AI Super 20 | L0 – Foundation and Dataset Preparation**

## 📌 Project Overview

RouteSense is a delivery intelligence project focused on analyzing delivery time estimates and identifying factors that affect ETA (Estimated Time of Arrival) accuracy.

The project evaluates initial delivery estimates against actual delivery durations and explores patterns based on delivery area, delivery method, time period, and distance.

## 🎯 Problem Statement

Delivery time estimates are not always accurate. Delays can affect customer satisfaction and delivery operations.

RouteSense aims to understand ETA errors and identify opportunities to improve delivery time predictions.

## 🎯 Project Objectives

- Analyze delivery records.
- Understand how initial ETAs are estimated.
- Identify missing and duplicate records.
- Clean and prepare the dataset.
- Calculate ETA prediction errors.
- Visualize delivery patterns.
- Recommend improvements for future ETA prediction systems.

## 📂 Dataset Description

The project uses a **synthetic dataset containing 120 delivery records**.

Important columns include:

- Delivery ID
- Area
- Delivery Method
- Pickup Date and Time
- Distance
- First ETA
- Revised ETA
- Actual Delivery Duration
- Delivery Status

**Note:** The dataset is synthetic and created for educational and project demonstration purposes.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Anaconda
- GitHub

## 🔍 Project Workflow

1. Dataset Collection
2. Data Inspection
3. Missing Value Analysis
4. Data Cleaning
5. ETA Error Calculation
6. Exploratory Data Analysis
7. Data Visualization
8. Recommendations

## 📊 Key Findings

Analysis was performed on 90 completed deliveries.

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 4.62 minutes |
| Mean Error | +2.89 minutes |
| Predictions within 5 minutes | 62.22% |

### Important Observations

- Busy Market had a higher MAE than College Area.
- Scooter deliveries showed higher MAE than Bicycle deliveries.
- Morning deliveries had the highest MAE among time periods.
- Long-distance deliveries showed higher prediction errors than short-distance deliveries.

## 💡 Recommendations

- Improve ETA estimation for Busy Market deliveries.
- Consider delivery distance and method.
- Investigate additional travel-time allowances for morning deliveries.
- Maintain timestamps for original and revised ETAs.
- Collect more historical delivery data.
- Explore machine-learning-based ETA prediction in future stages.

## 📁 Project Structure

```text
RouteSense-Delivery-Intelligence-AI/
│
└── RouteSense_AI_Project/
    │
    ├── data/
    │   ├── deliveries_original.csv
    │   └── processed/
    │       └── deliveries_cleaned.csv
    │
    ├── notebooks/
    │   └── RouteSense_L0_Analysis.ipynb
    │
    └── output/
        └── missing_values_report.csv
```

## 🚀 Future Scope

- Develop a machine-learning model for delivery time prediction.
- Incorporate traffic and weather information.
- Improve real-time ETA updates.
- Evaluate model performance on real-world delivery data.

## 👩‍💻 Project Status

**L0 – Foundation and Dataset Preparation: Completed**

---

*Developed as part of the AI Super 20 Project.*
