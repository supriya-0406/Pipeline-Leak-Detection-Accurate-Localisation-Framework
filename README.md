# Pipeline-Leak-Detection-Accurate-Localisation-Framework
his project proposes an intelligent framework for False Alarm Reduction and Accurate Leak Localisation Using Hydraulic Model and SCADA Data.
System Architecture

The proposed framework consists of eight major modules.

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
