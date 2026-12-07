## 🔒 Data Confidentiality & Privacy

This project was developed using confidential organisational
procurement data as part of a technical assessment.

Due to data confidentiality and privacy restrictions, the
original datasets, supplier information, financial figures,
and Power BI files containing sensitive information cannot
be shared publicly.

This repository is intended solely to demonstrate the
technical methodology, data transformation processes,
data modelling techniques, DAX calculations, and
Business Intelligence skills applied during the project.

Any code examples provided are illustrative and do not
expose confidential organisational information.

# 📊 Procurement Analytics & Supplier Intelligence | Power BI

## 📌 Project Overview

This project demonstrates an end-to-end Business Intelligence solution developed using **Microsoft Power BI, Power Query, DAX, and Excel**.

The objective was to transform raw procurement datasets into structured, interactive dashboards that support supplier analysis, procurement compliance monitoring, and performance reporting.

The project focuses on data preparation, data modelling, analytical calculations, dashboard development, and data validation.

**Project Type:** Business Intelligence & Data Analytics Assessment

**Tools:** Power BI | Power Query | DAX | Excel

**Key Focus:** Data Transformation | Data Modelling | Data Visualisation | Analytical Reporting

---

## 🛠️ Technologies & Skills Used

| Technology | Application |
|------------|-------------|
| Power BI | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and analytical calculations |
| Excel | Source data management |
| Data Modelling | Fact and dimension table relationships |
| Data Validation | Data quality checks and reconciliation |
| Business Intelligence | KPI reporting and analytical insights |

---

## 🏗️ Project Architecture

The solution follows a structured Business Intelligence workflow.

```text
          Excel Data Sources
                  |
                  ▼
        Data Import into Power BI
                  |
                  ▼
          Power Query Editor
                  |
          Data Cleaning
          Data Transformation
          Data Type Validation
          Duplicate Handling
                  |
                  ▼
             Data Model
                  |
          Dimension Tables
          Fact Tables
          Relationships
                  |
                  ▼
           DAX Calculations
                  |
          Calculated Measures
          Conditional Aggregations
          Filter Context
                  |
                  ▼
          Power BI Dashboards
                  |
          KPI Cards
          Interactive Charts
          Tables & Matrices
          Dynamic Slicers
                  |
                  ▼
          Data Validation
          & Reconciliation
```

---

## 📂 Dataset Structure

The project involved integrating three procurement-related datasets.

### 1. Supplier Master Data

Contains supplier-level information used for classification, segmentation, and supplier analysis.

### 2. Procurement Spend Data

Contains procurement transaction information and supplier classifications.

### 3. Volume-Based Discount (VBD) Data

Contains supplier programme information, forecast indicators, and tier-related attributes.

The datasets were cleaned and prepared using Power Query before being incorporated into the analytical model.

---

## 🔄 Data Cleaning & Transformation

Power Query was used to prepare the datasets for analysis.

### Key Transformations

- Removed unnecessary columns.
- Standardised data types.
- Handled missing and inconsistent values.
- Identified duplicate records.
- Removed embedded summary rows.
- Standardised supplier identifiers.
- Created additional columns where required.
- Validated source data before modelling.

### Data Quality Checks

Data profiling techniques were applied to identify:

- Null values
- Duplicate identifiers
- Data type inconsistencies
- Unmatched supplier records
- Incorrect aggregations

These checks helped improve the accuracy and reliability of the reporting model.

---

## 🔗 Data Modelling

A dimensional modelling approach was implemented to organise the procurement data.

### Data Model Structure

```text
             DimSupplier
                  |
                  |
          One-to-Many (1:*)
                  |
                  |
               FactSpend


               FactVBD
          Independent Analysis
```

### Dimension Table

**DimSupplier**

Stores supplier-level attributes and identifiers.

### Fact Tables

**FactSpend**

Stores procurement activity and classification information.

**FactVBD**

Stores supplier programme and forecasting information.

### Relationship Management

Supplier identifiers were analysed to establish appropriate relationships between datasets.

The modelling process involved:

1. Identifying potential relationship keys.
2. Comparing supplier identifiers across datasets.
3. Validating matching records.
4. Checking relationship cardinality.
5. Testing filter propagation.
6. Identifying unmatched supplier records.

Where relationships could not be reliably established, datasets were analysed independently to preserve data accuracy.

---

## 🧮 DAX Calculations

DAX was used to develop reusable analytical measures.

The following examples demonstrate the calculation techniques applied during the project.

*Note: These are illustrative examples using generic column names.*

### 1. Distinct Supplier Count

```dax
Supplier Count =
DISTINCTCOUNT(
    DimSupplier[SupplierKey]
)
```

### 2. Active Supplier Count

```dax
Active Supplier Count =
CALCULATE(
    DISTINCTCOUNT(DimSupplier[SupplierKey]),
    DimSupplier[Status] = "Active"
)
```

### 3. Classification-Based Record Count

```dax
Non-Preferred Record Count =
CALCULATE(
    COUNTROWS(FactSpend),
    FactSpend[Classification] = "Non-Preferred"
)
```

### 4. Classification Percentage

```dax
Non-Preferred Record Share =
DIVIDE(
    [Non-Preferred Record Count],
    COUNTROWS(FactSpend),
    0
)
```

### 5. Forecast Variance

```dax
Forecast Indicator Variance =
SUM(FactVBD[ForecastIndicator])
-
SUM(FactVBD[BaselineIndicator])
```

### 6. Supplier Tier Movement

```dax
Suppliers With Tier Movement =
CALCULATE(
    DISTINCTCOUNT(FactVBD[SupplierKey]),
    FILTER(
        FactVBD,
        FactVBD[ForecastTier]
            <> FactVBD[CurrentTier]
    )
)
```

### DAX Concepts Applied

- CALCULATE()
- DISTINCTCOUNT()
- FILTER()
- DIVIDE()
- SUM()
- Conditional filtering
- Filter context
- Measure dependencies
- Dynamic aggregations

---

## 📊 Dashboard Development

Three analytical reports were developed, comprising six Power BI pages.

### Report 1: Active Supplier Analysis

**Page 1: Active Supplier Overview**

Technical features:

- KPI cards
- Supplier segmentation
- Category-based analysis
- Interactive slicers
- Dynamic filtering

**Page 2: Supplier Detail**

Technical features:

- Detailed supplier tables
- Multi-column filtering
- Supplier-level analysis
- Interactive report navigation

---

### Report 2: PSL Compliance

**Page 3: PSL Compliance Overview**

Technical features:

- Classification-based DAX measures
- Percentage calculations
- KPI visualisations
- Category comparisons
- Interactive filtering

**Page 4: Non-Preferred Opportunities**

Technical features:

- Exception analysis
- Conditional filtering
- Detailed matrices
- Supplier classification analysis
- Interactive drill-down

---

### Report 3: VBD Performance & Forecast

**Page 5: VBD Performance & Forecast**

Technical features:

- Forecast indicator analysis
- Variance calculations
- Comparative visualisations
- KPI reporting
- Dynamic filters

**Page 6: VBD Tier Opportunities**

Technical features:

- Supplier tier comparison
- Conditional DAX calculations
- Tier movement identification
- Supplier segmentation
- Interactive tables

---

## ✅ Data Validation & Quality Assurance

Data validation was a key component of the development process.

### 1. Source Data Reconciliation

Compared calculated measures against cleaned source data to identify inconsistencies.

### 2. Duplicate Aggregation Detection

Identified embedded summary rows that caused incorrect aggregations.

Resolved the issue through Power Query transformations.

### 3. Relationship Validation

Tested supplier identifiers to ensure relationships produced reliable results.

### 4. Filter Context Troubleshooting

Investigated discrepancies between KPI cards and detailed tables.

Reviewed visual-level filters and DAX filter context to ensure consistent reporting.

### 5. Forecast Validation

Distinguished source-provided forecast indicators from calculations developed within Power BI.

---

## 🚀 Technical Challenges & Solutions

| Challenge | Technical Solution |
|-----------|-------------------|
| Inconsistent supplier identifiers | Supplier-key matching and validation |
| Duplicate aggregations | Power Query data cleaning |
| Incomplete dataset relationships | Independent fact table analysis |
| KPI inconsistencies | DAX filter-context troubleshooting |
| Data type mismatches | Power Query type standardisation |
| Complex analytical requirements | Reusable DAX measures |
| Multiple reporting requirements | Structured multi-page dashboard design |

---

## 📈 Development Workflow

The project followed these stages:

**Step 1: Requirement Analysis**

Reviewed the business requirements and identified reporting objectives.

**Step 2: Data Exploration**

Examined the structure, quality, and relationships of the source datasets.

**Step 3: Data Transformation**

Cleaned and prepared the datasets using Power Query.

**Step 4: Data Modelling**

Created fact and dimension tables and validated relationships.

**Step 5: DAX Development**

Developed reusable measures for analytical reporting.

**Step 6: Dashboard Design**

Created interactive Power BI reports with appropriate visualisations.

**Step 7: Data Validation**

Reconciled calculations and investigated inconsistencies.

**Step 8: Final Reporting**

Organised the analytical outputs into structured dashboards.

---

## 🎯 Key Technical Skills Demonstrated

- Data Cleaning & Transformation
- ETL Processes
- Dimensional Data Modelling
- Data Relationship Management
- DAX Measure Development
- Data Quality Assurance
- Data Reconciliation
- Interactive Dashboard Development
- Analytical Problem-Solving
- Business Intelligence Reporting

---

## 📁 Repository Structure

```text
procurement-analytics-powerbi/
│
└── README.md
```

Additional anonymised screenshots, sample datasets, and Power BI files may be added where appropriate permissions are available.

---

## 📝 Project Scope

This project was developed as a technical assessment to demonstrate Business Intelligence and analytical capabilities.

The repository focuses on technical implementation, methodology, data modelling, and dashboard development.

Confidential datasets, supplier-level records, and financial information are excluded.

---

## 👩‍💻 Author

**Mayuri Negi**

Data Analytics | Business Intelligence | Power BI | Data Modelling | Automation
