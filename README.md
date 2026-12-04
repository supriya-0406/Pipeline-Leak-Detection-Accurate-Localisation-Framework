# Pipeline Leak Detection & Accurate Localisation Framework

**Research Project | Hydraulic Modelling | SCADA Data Analytics | Anomaly Detection**

## Project Overview

This project proposes an intelligent framework for **False Alarm Reduction and Accurate Leak Localisation Using Hydraulic Model and SCADA Data**.

The primary objective is to improve the existing pipeline leak detection process by analysing real-time and historical pipeline measurements, identifying abnormal operating conditions, reducing unwanted alarms, and estimating the potential leakage location.

The framework integrates SCADA measurements, hydraulic model calculations, statistical analysis, anomaly detection and hydraulic-model-based leak localisation.

## Objectives

- Analyse pipeline operational data collected through SCADA.
- Perform data preprocessing and sensor validation.
- Analyse hydraulic parameters such as Flow Balance (FB), Packing Rate (PR) and Volume Balance (VB).
- Identify abnormal pipeline operating conditions.
- Reduce false and repeated alarms.
- Distinguish transient disturbances from potential leak events.
- Identify the affected Volume Balance Section (VBS).
- Estimate the potential leak location using hydraulic model simulations.
- Validate the proposed framework using historical pipeline data.

## System Architecture

The proposed framework consists of eight major modules.

```mermaid
flowchart TD
    A["1. Data Acquisition<br/>SCADA and APPS Data"] 
    B["2. Data Preprocessing<br/>Cleaning and Validation"]
    C["3. Hydraulic Analysis<br/>FB, PR, VB and Pressure"]
    D["4. Anomaly Detection<br/>Statistical and Threshold Analysis"]
    E["5. False Alarm Reduction<br/>Filtering and Classification"]
    F["6. Validation<br/>Historical Event Comparison"]
    G["7. Leak Localisation<br/>Hydraulic Simulation and Chainage"]
    H["8. Final Output<br/>Leak Status and Location"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

## Modules Description

### 1. Data Acquisition

Collect pipeline operational data from SCADA and the existing APPS system.

**Required attributes:**

| Parameter | Description |
|---|---|
| Timestamp | Date and time of measurement |
| Qin | Inlet flow |
| Qout | Outlet flow |
| Pressure | Pipeline pressure |
| Temperature | Fluid temperature |
| Density | Fluid density |
| Alarm Status | Existing alarm information |
| VBS ID | Volume Balance Section |
| Pump Status | Pump operating condition |
| Valve Status | Valve operating condition |

**Additional pipeline information:**
- Pipeline diameter
- Pipeline length
- Pipe roughness
- Elevation profile
- Instrument locations
- Valve locations

### 2. Data Preprocessing

Prepare the acquired data for reliable analysis.

Activities:
- Missing value handling
- Duplicate record removal
- Sensor data validation
- Flow meter validation
- Timestamp synchronisation
- Communication failure identification
- Abnormal measurement identification

### 3. Hydraulic Analysis

Perform hydraulic calculations based on the existing APPS model.

**Flow Balance:**

`FB = Qin - Qout`

**Volume Balance:**

`VB = FB - PR`

Where:

- FB = Flow Balance
- Qin = Measured inlet flow
- Qout = Measured outlet flow
- PR = Model-calculated Packing Rate
- VB = Volume Balance

Analyse:
- Flow balance variations
- Packing rate variations
- Volume balance deviations
- Pressure and temperature profiles
- Steady-state conditions
- Transient-state conditions

### 4. Anomaly Detection

Identify unusual pipeline behaviour through statistical and data-driven analysis.

Proposed techniques:
- Statistical analysis
- Threshold-based detection
- Standard deviation analysis
- Moving average
- Isolation Forest

**Expected result:** Identification of suspicious pipeline events for further investigation.

### 5. False Alarm Reduction

Identify and classify unwanted alarms to distinguish potential leakage events from normal operational disturbances.

Factors to investigate:
- Pressure fluctuations
- Pump starting and stopping
- Valve operations
- Sensor measurement errors
- Flow meter inaccuracies
- Communication failures
- Transient hydraulic conditions
- Repeated alarms

**Proposed alarm classification:**

| Category | Description |
|---|---|
| Normal | Expected pipeline operation |
| Transient | Temporary hydraulic disturbance |
| Sensor Abnormality | Faulty or unreliable measurement |
| Possible Leak | Abnormality consistent with leakage |
| Uncertain | Insufficient evidence for classification |

### 6. Validation

Validate the detected events using historical operational data and confirmed leak records.

Evaluation parameters:
- False Alarm Rate
- Precision
- Recall
- Detection Delay
- Classification Performance

### 7. Leak Localisation

Estimate the potential leakage location within the affected pipeline section.

Proposed process:

1. Identify the affected VBS.
2. Retrieve pipeline configuration and instrument locations.
3. Analyse actual pressure and flow measurements.
4. Simulate candidate leak locations using the hydraulic model.
5. Compare simulated and actual hydraulic measurements.
6. Identify the most plausible leak chainage.
7. Estimate location uncertainty.

**Expected result:** Estimated leak location, affected pipeline section and supporting hydraulic evidence.

### 8. Final Output and Reporting

The final framework aims to provide:

- Alarm classification
- Suspected leak status
- Affected VBS
- Estimated leak chainage
- Actual versus simulated measurements
- Location uncertainty
- Historical alarm information

## Technology Stack

| Technology | Application |
|---|---|
| Python | Framework development |
| Pandas | Data preprocessing |
| NumPy | Numerical calculations |
| SciPy | Numerical optimisation |
| Scikit-learn | Anomaly detection |
| XGBoost | Alarm classification |
| SQL Server | Data storage and retrieval |
| Power BI | Dashboard and visualisation |
| GIS | Geographical leak visualisation |
| FastAPI | Backend integration |

## Project Structure

```text
Pipeline_Leak_Detection/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── historical_alarms/
│
├── data_acquisition/
│
├── preprocessing/
│   ├── data_cleaning.py
│   ├── sensor_validation.py
│   └── timestamp_sync.py
│
├── hydraulic_analysis/
│   ├── flow_balance.py
│   ├── packing_rate.py
│   └── volume_balance.py
│
├── anomaly_detection/
│   ├── statistical_analysis.py
│   └── anomaly_model.py
│
├── false_alarm_reduction/
│   └── alarm_classification.py
│
├── validation/
│   └── model_validation.py
│
├── leak_localisation/
│   ├── hydraulic_simulation.py
│   └── location_estimation.py
│
├── dashboard/
│   └── app.py
│
├── requirements.txt
├── config.py
├── main.py
└── README.md
```

## Research Methodology

1. Study the existing APPS leak detection mechanism.
2. Understand SCADA attributes and hydraulic model outputs.
3. Collect historical pipeline operational data.
4. Perform data cleaning and validation.
5. Analyse hydraulic parameters.
6. Develop anomaly detection methods.
7. Implement false alarm reduction techniques.
8. Develop hydraulic-model-based leak localisation.
9. Validate the proposed framework.
10. Develop a reporting dashboard.

## Expected Outcomes

- Improved anomaly identification.
- Reduction in unwanted and repeated alarms.
- Better identification of transient disturbances.
- Improved identification of potential leakage events.
- Estimation of leak locations within affected pipeline sections.
- Evidence-based pipeline monitoring and reporting.

## Current Project Status

**Status:** Framework Design and Research

**Current Focus:** Understanding the existing APPS hydraulic model, identifying SCADA attributes and designing the proposed analytical framework.

**Next Phase:** Data Acquisition and Exploratory Data Analysis.

## Important Note

This repository describes a proposed research framework. Actual detection performance and localisation accuracy will be evaluated using authorised pipeline data and confirmed historical leak events.

The framework is initially intended for read-only research and analysis, without direct control of pipeline operations.



    A["1. Data Acquisition<br/>SCADA and APPS Data"]
    B["2. Data Preprocessing<br/>Cleaning and Validation"]
    C["3. Anomaly Detection<br/>Statistical and Threshold Analysis"]
    D["4. False Alarm Reduction<br/>Filtering and Classification"]
    E["5. Validation<br/>Historical Event Comparison"]
    F["6. Leak Localisation<br/>Hydraulic Simulation and Chainage"]
    G["7. Final Output<br/>Leak Status and Location"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> E
    E --> F
    F --> G
