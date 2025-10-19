# Brewery Data Ingestion

A data ingestion pipeline that fetches brewery data from the Open Brewery DB API and processes it through a medallion architecture using Azure Databricks, Azure Data Lake Storage (ADLS), and Azure Data Factory. The notebook includes step-by-step logging and error handling for monitoring and troubleshooting purposes.

## Architecture

The pipeline follows the medallion architecture pattern with three distinct layers:

### Bronze Layer (Raw Data)
- Ingests raw brewery data from the Open Brewery DB API
- Stores data as JSON file in ADLS bronze container
- Fetches up to 10,000 random brewery records

### Silver Layer (Cleaned Data)
- Processes and cleans raw data from bronze layer
- Handles null values with appropriate defaults
- Removes duplicate records based on brewery ID
- Trims whitespace from string fields
- Cleans postal codes by removing trailing hyphens
- Stores data as partitioned Parquet files by country

### Gold Layer (Aggregated Data)
- Creates aggregated view
- Groups breweries by type, country, state/province and city
- Stores final results as Parquet files

## Technology Stack

- **Azure Databricks**: Data processing and transformation platform
- **Azure Data Lake Storage (ADLS)**: Data storage bronze, silver and gold layers
- **Azure Data Factory (ADF)**: Pipeline orchestration and scheduling
- **PySpark**: Data processing framework
- **Open Brewery DB API**: External data source

## Pipeline Components

### Data Ingestion
- Connects to Open Brewery DB API using REST calls
- Implements rate limiting and error handling
- Processes data in configurable batch sizes

### Data Processing
- Schema standardization and validation
- Data quality checks and cleansing
- Deduplication and transformation logic

### Storage Management
- Utilizes SAS token authentication for secure ADLS access
- Implements proper file versioning with overwrite capabilities
- Partitioned storage for optimal query performance

## Configuration

The pipeline requires the following parameters and secrets:

- `STORAGE_ACCOUNT_NAME`: Azure Storage Account name (ADF parameter passed via pipeline)
- `SAS-TOKEN-SA`: SAS token for ADLS access (stored in Azure Key Vault)

## Execution

The pipeline is triggered via Azure Data Factory and runs in a Databricks workspace.