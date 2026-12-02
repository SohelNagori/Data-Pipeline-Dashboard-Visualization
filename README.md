# Data Pipeline & Dashboard Visualization

An end-to-end ETL pipeline built with **Azure Data Factory** and an interactive
**Power BI** dashboard that delivers near real-time business insights.

**Duration:** 1 month

## Overview
This project moves and transforms data across systems reliably using Azure Data
Factory, then visualizes the results in Power BI so stakeholders can make
data-driven decisions.

## Architecture
```
Source Systems → Azure Data Factory (Extract, Transform, Load) → Data Store → Power BI
```

## Tech Stack
- Azure Data Factory (pipelines, datasets, linked services, triggers)
- Power BI (data modeling, DAX, interactive visuals)


## Features
- Automated ETL pipeline with scheduled triggers
- Data cleansing and transformation before loading
- Error handling and monitoring <!-- edit if applicable -->
- Interactive Power BI dashboard with filters and drill-downs


## Repository Structure
```
├── adf-pipeline/   # ADF pipeline, datasets, linked services (JSON)
├── powerbi/        # Power BI report (.pbix)
├── data/           # Sample data
└── screenshots/    # Pipeline and dashboard images
```

## How to Run
**Azure Data Factory**
1. Create an Azure Data Factory instance.
2. Import the files from `adf-pipeline/` (or deploy the ARM template).
3. Update linked services with your own credentials and connection strings.
4. Publish and trigger the pipeline.

**Power BI**
1. Open `powerbi/dashboard.pbix` in Power BI Desktop.
2. Update the data source under *Transform data → Data source settings*.
3. Click *Refresh*.



