# BGC_Akash-Roy_SPSS_Project
<div align="center">

# 🏎️ FORMULA 1 RACE PERFORMANCE PREDICTION & STRATEGY ANALYSIS

### **CHAID • C5.0 • NEURAL NETWORK — IBM SPSS MODELER**

> Analysing Formula 1 race performance and predicting race outcome categories using driver, team, qualifying, pit-stop, lap-time, speed and weather-related factors through predictive analytics and machine learning techniques.

<br/>



<br/>


[📌 Overview](#overview) •
[🎯 Problem Statement](#problem-statement) •
[🗺️ Pipeline Architecture](#pipeline-architecture) •
[📁 Dataset Architecture](#dataset-architecture) •
[💻 SPSS Streams](#spss-streams) •
[🛠️ Workflow Summary](#workflow-summary) •
[📊 Top Predictors & Performance](#top-predictors-performance) •
[📂 Structure](#repository-structure) •
[👤 Author](#about-the-author)

</div>

---

## 📊 Executive Snapshot

| Metric | Value | Description |
|---|---:|---|
| Total Dataset Records | 30,000 | Combined Formula 1 simulated dataset |
| Known Records | 20,434 | Records used for model development |
| Unknown Records | 9,566 | Records separated using Data_Known |
| Classification Models | 3 | CHAID, C5.0 and Neural Network |
| Training / Testing Split | 70% / 30% | Partition node configuration |
| Target Variable | Finish_Category | Predicted race outcome category |
| Data Preparation | IBM SPSS Modeler | Data selection, type setting and feature engineering |



<a id="overview"></a>
## 📌 Overview

Formula 1 is a highly competitive motorsport where race performance depends on several factors, including qualifying position, starting grid, tyre selection, pit-stop strategy, lap-time consistency, top speed, weather conditions and safety-car periods.

This project uses IBM SPSS Modeler to analyse these factors and develop predictive classification models for understanding Formula 1 race outcomes.

The project follows a complete data-mining workflow, starting with dataset preparation and field selection, followed by feature engineering, model development, comparison and final output export.



<a id="problem-statement"></a>
## 🎯 Problem Statement

### Summary

Formula 1 race performance depends on several factors, including grid and qualifying positions, tyre selection, pit-stop strategy, lap-time consistency, top speed, weather conditions, and safety-car activity. Analysing these factors together can help identify important performance patterns and understand their relationship with race outcomes.

This project uses IBM SPSS Modeler to analyse a simulated Formula 1 dataset and predict race-finish categories. Data preparation, feature engineering, and classification techniques such as CHAID and C5.0 are used. The Analysis node compares actual and predicted results to evaluate model performance.

The project demonstrates how predictive analytics can support the study of F1 race performance and strategy.

📄 **Read the Full Problem Statement:**  
[View F1 Problem Statement (PDF)](F1_Problem_Statement.pdf)
## 🎯 Project Aim and Objectives

The primary aim is to develop a predictive analytics workflow in IBM SPSS Modeler for Formula 1 race performance and strategy analysis.

Objectives:

- Analyse driver, team and race-related information.
- Identify important factors affecting race outcomes.
- Create derived fields using feature engineering.
- Develop classification models using CHAID, C5.0 and Neural Network.
- Compare model performance using the Analysis node.
- Export selected project results to Excel.

 designed for academic practice and predictive modelling, not an official historical Formula 1 results database.

 ---


<a id="pipeline-architecture"></a>
## 🗺️ End-to-End Pipeline Architecture

```mermaid
flowchart LR
    subgraph Ingestion ["1. Data Ingestion & Prep"]
        direction TB
        A1[("🏎️ F1 Dataset 1\n(19,000 Rows)")] --> B["🔗 Append Node\nCombine Datasets\n(30,000 Rows)"]
        A2[("🏎️ F1 Dataset 2\n(11,000 Rows)")] --> B
        B --> C{"🔍 Select Node\nData_Known = 'Yes'"}
        C --> D["⚙️ Type Node\nSet Field Types & Target"]
        D --> E["📈 Statistics Node\nData Exploration"]
    end

    subgraph Engineering ["2. Feature Engineering (Derive Nodes)"]
        direction TB
        F1["Grid_Group"] --> F2["Qualifying_Group"]
        F2 --> F3["Pit_Strategy"]
        F3 --> F4["Lap_Pace_Group"]
        F4 --> F5["Speed_Category"]
        F5 --> F6["Weather_Condition"]
    end

    subgraph Modeling ["3. Modeling & Evaluation"]
        direction TB
        G["✂️ Partition Node\n70% Train | 30% Test"] --> H1["🌳 CHAID Model\nDecision Tree"]
        G --> H2["🌲 C5.0 Model\nDecision Tree"]
        G --> H3["🧠 Neural Net\nMLP Classifier"]

        H1 --> I1(["💎 CHAID Nugget"])
        H2 --> I2(["💎 C5.0 Nugget"])
        H3 --> I3(["💎 Neural Net Nugget"])

        I1 --> I2
        I2 --> I3
    end

    subgraph Output ["4. Evaluation & Export"]
        direction TB
        J["📊 Analysis Node\nAccuracy & Comparison"] --> K["🧹 Filter Node\nSelect Output Columns"]
        K --> L[("📁 Excel Export\nFinal Project Output")]
    end

    E --> F1
    F6 --> G
    I3 --> J

    style A1 fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
    style A2 fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
    style C fill:#1E3E62,stroke:#4FC3F7,color:#FFFFFF
    style I1 fill:#F5B041,stroke:#9C640C,color:#000000
    style I2 fill:#F5B041,stroke:#9C640C,color:#000000
    style I3 fill:#F5B041,stroke:#9C640C,color:#000000
    style J fill:#1B5E20,stroke:#66BB6A,color:#FFFFFF
    style L fill:#0B192C,stroke:#1E88E5,color:#FFFFFF
```


---
<a id="dataset-architecture"></a>
## 📂 Dataset Architecture
- **Source Files:** `F1_Data_19000_Mixed.csv` (`19,000` rows) & `F1_Data_11000_Mixed.csv` (`11,000` rows), merged via `Append` into `30,000` total records
- **Simulation Note:** Custom-built synthetic dataset designed specifically to replicate multi-variable Formula 1 race strategy, telemetry, and finishing dynamics without exposing proprietary team telemetry records.

| Domain | Variables | Preprocessing & SPSS Role |
| :--- | :--- | :--- |
| **Record Audit & Leakage Control** | `Race_ID`, `Data_Known`, `Laps_Completed`, `Points`, `Finish_Position`, `Finish_Status` | Excluded (`None`) in `Type` Node post-filter (`Data_Known = Yes`) to prevent data leakage |
| **Race Context & Constructor** | `Season`, `Round`, `Grand_Prix`, `Circuit`, `Country`, `Driver`, `Team`, `Engine` | Classification `Input` (`Nominal` / `Continuous`) |
| **Qualifying & Grid Setup** | `Grid_Position`, `Qualifying_Position`, `Starting_Tyre`, `Grid_Group`, `Qualifying_Group` | `Grid_Group` (`Front Grid` / `Midfield` / `Back Grid`) & `Qualifying_Group` (`Top Qualifier` / `Other Qualifier`) derived; all set as `Input` |
| **Telemetry, Pace & Strategy** | `Pit_Stop_Count`, `Avg_Pit_Stop_Duration_Sec`, `Fastest_Lap_Time_Sec`, `Avg_Lap_Time_Sec`, `Lap_Time_Consistency_Sec`, `Top_Speed_KPH`, `Overtakes`, `Pit_Strategy`, `Lap_Pace_Group`, `Speed_Category` | `Pit_Strategy`, `Lap_Pace_Group`, & `Speed_Category` engineered via `Derive` Nodes; all set as `Input` |
| **Track & Weather Conditions** | `Track_Temp_C`, `Air_Temp_C`, `Rain_Flag`, `Safety_Car_Laps`, `Weather_Condition` | `Weather_Condition` (`Rainy` vs. `Dry`) derived from `Rain_Flag`; all set as `Input` |
| **Validation & Outcome Target** | `Partition` (`70%` Train / `30%` Test), `Finish_Category` (`Finished_No_Points`: `9,182`, `Points`: `6,246`, `Podium`: `2,765`, `Did_Not_Finish`: `2,241`; `9,566` `Data_Known = No` excluded) | `Partition` (`Partition`) & `Finish_Category` assigned as Classification **`Target`** (`Nominal`) |


---

<a id="spss-streams"></a>
## 🖥️ IBM SPSS Modeler Streams

### 1️⃣ Part 1: Ingestion, EDA & Feature Engineering Pipeline
<div align="center">
  <img src="asset/png%201.png" alt="F1 Ingestion, EDA, and Feature Engineering Stream" width="95%"/>
</div>

- **ETL & Exploration Chain:** `Var. File` (`F1_Data_19000_Mixed_9566_Unknown.csv` & `F1_Data_11000_Mixed_9566_Unknown.csv`) $\rightarrow$ `Append` (`30,000` records) $\rightarrow$ `Select` (`Data_Known = 'Yes'`, retaining `20,434` records) $\rightarrow$ `Type` & `Statistics` / Distribution Audits (`Finish_Category`, `Driver`, `Team`, `Circuit`).
- **Sequential Feature Engineering:** Passes verified records through 6 chained `Derive` nodes (`Grid_Group` $\rightarrow$ `Qualifying_Group` $\rightarrow$ `Pit_Strategy` $\rightarrow$ `Lap_Pace_Group` $\rightarrow$ `Speed_Category` $\rightarrow$ `Weather_Condition`), with intermediate `Table` nodes validating each engineered feature.

---

### 2️⃣ Part 2: Multi-Model Classification & Export Stream
<div align="center">
  <img src="asset/png%202.png" alt="F1 Partition, Multi-Model Benchmarking, and Excel Export Stream" width="95%"/>
</div>

- **Tri-Model Benchmarking:** A second `Type` node locks in the 6 newly derived inputs before a `Partition` node (`70%` Training / `30%` Testing) feeds **CHAID**, **C5.0**, and **Neural Net** nodes. Their generated golden model nuggets are chained in sequence (`CHAID` $\rightarrow$ `C5.0` $\rightarrow$ `Neural Net`) into an **Analysis** node to benchmark accuracy and coincidence matrices across `$R-Finish_Category`, `$C-Finish_Category`, and `$N-Finish_Category`.
- **Clean Dataset Export:** A parallel branch routes the partitioned, feature-engineered dataset directly from `Partition` $\rightarrow$ `Filter` (selecting final output columns) $\rightarrow$ `Excel` (`F1_excel_output.xlsx`).

---

<a id="workflow-summary"></a>
## 🛠️ Step-by-Step Workflow Summary

<details>
<summary><b>⚙️ Click to view exact SPSS Modeler Node Configurations</b></summary>
<br/>

1. **Source Import & Merge (`Var. File` & `Append` Nodes):** Connected `F1_Data_19000_Mixed_9566_Unknown.csv` (`19,000` records) and `F1_Data_11000_Mixed_9566_Unknown.csv` (`11,000` records) with *Read field names from file* enabled, and merged them via `Append` into `30,000` total records.
2. **Verification Filter (`Select` Node):** Applied *Include* condition `Data_Known = 'Yes'` to remove `9,566` unverified records, leaving `20,434` clean records.
3. **Initial Role Assignment & EDA (`Type` & `Statistics` Nodes):** Set `Finish_Category` as `Target`; excluded `Race_ID`, `Data_Known`, `Laps_Completed`, `Points`, `Finish_Position`, and `Finish_Status` (`None`) to prevent data leakage; kept `22` predictors as `Input`; and ran `Statistics` plus Distribution audits on `Finish_Category`, `Driver`, `Team`, and `Circuit`.
4. **Feature Engineering (`Derive` Nodes):** Created `6` categorical features sequentially from verified inputs:
   - `Grid_Group`: `Grid_Position <= 5` $\rightarrow$ `"Front Grid"`, `<= 10` $\rightarrow$ `"Midfield"`, else `"Back Grid"`.
   - `Qualifying_Group`: `Qualifying_Position <= 5` $\rightarrow$ `"Top Qualifier"`, else `"Other Qualifier"`.
   - `Pit_Strategy`: `Pit_Stop_Count = 1` $\rightarrow$ `"One Stop"`, `= 2` $\rightarrow$ `"Two Stops"`, else `"Multiple Stops"`.
   - `Lap_Pace_Group`: `Avg_Lap_Time_Sec < 90` $\rightarrow$ `"Fast Pace"`, `<= 110` $\rightarrow$ `"Moderate Pace"`, else `"Slow Pace"`.
   - `Speed_Category`: `Top_Speed_KPH < 300` $\rightarrow$ `"Low Speed"`, `<= 320` $\rightarrow$ `"Medium Speed"`, else `"High Speed"`.
   - `Weather_Condition`: `Rain_Flag = 'Yes'` $\rightarrow$ `"Rainy"`, else `"Dry"`.
5. **Data Partitioning (`Type` & `Partition` Nodes):** Locked in all `28` `Input` fields (including the `6` derived features) via a second `Type` node and split the dataset into `70%` Training and `30%` Testing partitions.
6. **Model Execution, Evaluation & Export (`CHAID`, `C5.0`, `Neural Net`, `Analysis`, `Filter` & `Excel` Nodes):** Trained **CHAID**, **C5.0**, and **Neural Net** classifiers, chained their generated nuggets sequentially into **Analysis** (with *Coincidence matrices* enabled) to compare predictive accuracy, and exported the filtered dataset to `F1_excel_output.xlsx`.

</details>

---

<a id="top-predictors-performance"></a>
##  🏎️ Top Predictors & Importance

### 🏆 C5.0 Feature Importance Ranking
```text
Driver                    ██████████████████████████████████  ~23.8%  (Primary Race Outcome Driver)
Grand_Prix                ███████████████████████████░░░░░░░  ~19.1%  (Circuit-Specific Performance Impact)
Season                    ███████████░░░░░░░░░░░░░░░░░░░░░░░   ~7.8%  (Era & Regulation Competitiveness)
Avg_Pit_Stop_Duration_Sec █████████░░░░░░░░░░░░░░░░░░░░░░░░░   ~6.1%  (Pit Crew Execution Efficiency)
Grid_Position             ████████░░░░░░░░░░░░░░░░░░░░░░░░░░   ~5.3%  (Starting Track Position Advantage)
Track_Temp_C              ███████░░░░░░░░░░░░░░░░░░░░░░░░░░░   ~5.0%  (Surface Grip & Thermal Degradation)
```


## 🔍 Core Findings

- **Top Outcome Drivers:** `Driver` (~23.8%) and `Grand_Prix` (~19.1%) are the primary predictors of `Finish_Category` in the C5.0 model, followed by `Season` (~7.8%), `Avg_Pit_Stop_Duration_Sec` (~6.1%), `Grid_Position` (~5.3%), and `Track_Temp_C` (~5.0%).
- **C5.0 Outperforms Competing Classifiers:** The **C5.0 Decision Tree** (`$C-Finish_Category`) achieves **77.85%** training accuracy (`11,139 / 14,308`) and **77.54%** testing accuracy (`4,750 / 6,126`), substantially outperforming **Neural Net** (`44.99%` test accuracy) and **CHAID** (`44.17%` test accuracy).
- **High Consensus Reliability:** When **CHAID**, **C5.0**, and **Neural Net** agree on a test prediction (`50.93%` of test cases, or `3,120 / 6,126` records), overall accuracy reaches **76.31%** (`2,381` correct).
- **Data Filtering & Export Readiness:** Filtering `30,000` merged records down to `20,434` verified (`Data_Known = 'Yes'`) cases, deriving `6` engineered features, and exporting the processed dataset to `F1_excel_output.xlsx` establishes a clean, reproducible classification pipeline.

---

---

## 🚀 Future Work

- **Hyperparameter & Model Tuning:** Tune **CHAID** and **Neural Net** configurations—such as tree depth, minimum child node sizes, and hidden layer architecture or learning rates—to narrow the accuracy gap against **C5.0** (`77.54%` test accuracy).
- **Additional Engineered & Interaction Features:** Expand beyond the current `6` derived features (`Grid_Group`, `Qualifying_Group`, `Pit_Strategy`, `Lap_Pace_Group`, `Speed_Category`, and `Weather_Condition`) by testing compound race variables such as pit-stop efficiency per stint, qualifying-to-grid delta, and temperature-weather interactions.
- **Class-Level Error & Coincidence Analysis:** Inspect per-category precision, recall, and coincidence matrices across `Finished_No_Points`, `Points`, `Podium`, and `Did_Not_Finish` to identify which finishing outcomes are most frequently misclassified.
- **External & Real-World Data Validation:** Validate the SPSS Modeler pipeline on real historical Formula 1 race telemetry and unverified (`Data_Known = No`) records to test generalization outside the synthetic dataset.
- **Downstream Reporting & Visualization:** Build interactive dashboards or automated summary reports on top of `F1_excel_output.xlsx` to track model predictions and race strategy patterns across seasons and circuits.

---

<a id="repository-structure"></a>
## 📁 Repository Structure

```text
F1-Data-Analysis/
│
├── asset/
│   ├── pic.txt
│   ├── png_1.png
│   └── png_2.png
│
├── dataset/
│   ├── raw/
│   │   ├── F1_Data_11000_Mixed_9566_...
│   │   └── F1_Data_19000_Mixed_9566_...
│   │
│   └── processed/
│       └── tp.txt
│
├── documentation/
│   ├── F1_Problem_Statement.pdf
│   └── F1_Step_by_Step_Documentation.pdf
│
├── output/
│   └── F1_excel_output.xlsx
│
├── README.md

```

---

<div align="center">

<a id="about-the-author"></a>
## 👤 About the Author

**Name:** Akash Roy<br/>
**Program:** BBA (General)<br/>
**Institution:** Bhawanipur Global Campus

</div>
