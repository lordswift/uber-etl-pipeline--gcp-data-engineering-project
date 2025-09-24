# 🚗 Uber Data Analytics Pipeline | GCP Data Engineering Project

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Google Cloud Platform](https://img.shields.io/badge/GCP-Google%20Cloud-orange.svg)](https://cloud.google.com)
[![Mage AI](https://img.shields.io/badge/Mage%20AI-Data%20Pipeline-green.svg)](https://www.mage.ai)
[![BigQuery](https://img.shields.io/badge/BigQuery-Data%20Warehouse-yellow.svg)](https://cloud.google.com/bigquery)

A comprehensive **ETL (Extract, Transform, Load)** data pipeline for Uber trip data analytics using modern data engineering practices on Google Cloud Platform.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Dataset](#dataset)
- [Data Model](#data-model)
- [Pipeline Components](#pipeline-components)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Key Features](#key-features)
- [Contributing](#contributing)

## 🎯 Overview

This project demonstrates a modern data engineering pipeline that processes Uber trip data through a complete ETL workflow. The pipeline extracts data from external sources, transforms it into a dimensional model, and loads it into Google BigQuery for analytics and visualization.

### Key Objectives:
- **Data Extraction**: Automated data ingestion from external APIs
- **Data Transformation**: Dimensional modeling for analytics
- **Data Loading**: Efficient loading into cloud data warehouse
- **Scalability**: Cloud-native architecture for handling large datasets
- **Monitoring**: Pipeline observability and error handling

## 🏗️ Architecture

![Architecture Diagram](architecture.jpg)

The pipeline follows a modern data engineering architecture:

1. **Data Source**: External Uber trip data API
2. **ETL Pipeline**: Mage AI orchestrated data processing
3. **Cloud Storage**: Google Cloud Storage for data staging
4. **Data Warehouse**: BigQuery for analytics
5. **Visualization**: Looker Studio for dashboards

## 🛠️ Technology Stack

### Core Technologies
- **Python 3.8+** - Primary programming language
- **Pandas** - Data manipulation and analysis
- **Mage AI** - Modern data pipeline orchestration

### Google Cloud Platform Services
- **Google Cloud Storage** - Data lake and staging area
- **Compute Engine** - Virtual machines for pipeline execution
- **BigQuery** - Cloud data warehouse
- **Looker Studio** - Business intelligence and visualization

### Data Engineering Tools
- **Mage AI** - Open-source data pipeline tool
  - [Mage AI Documentation](https://docs.mage.ai/)
  - [Contribute to Mage AI](https://github.com/mage-ai/mage-ai)

## 📊 Dataset

### TLC Trip Record Data
This project uses the **Taxi and Limousine Commission (TLC) Trip Record Data** from New York City, which includes:

- **Pick-up and drop-off** dates/times
- **Geographic coordinates** for locations
- **Trip distances** and durations
- **Fare details** (base fare, tips, tolls, etc.)
- **Payment methods** and passenger counts
- **Rate types** and vendor information

### Data Sources
- **Primary Dataset**: [Uber Data CSV](https://github.com/darshilparmar/uber-etl-pipeline-data-engineering-project/blob/main/data/uber_data.csv)
- **Official Documentation**: [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- **Data Dictionary**: [Yellow Taxi Data Dictionary](https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf)

## 🗂️ Data Model

![Data Model](data_model.jpeg)

The pipeline implements a **dimensional data model** with the following components:

### Dimension Tables
- **datetime_dim**: Temporal attributes (hour, day, month, year, weekday)
- **passenger_count_dim**: Passenger count categories
- **trip_distance_dim**: Distance-based segments
- **rate_code_dim**: Rate type classifications
- **pickup_location_dim**: Pickup coordinates
- **dropoff_location_dim**: Dropoff coordinates
- **payment_type_dim**: Payment method categories

### Fact Table
- **fact_table**: Central fact table with trip metrics and foreign keys

## 🔧 Pipeline Components

### 1. Extract (`extract.py`)
```python
@data_loader
def load_data_from_api(*args, **kwargs):
    """
    Extracts Uber trip data from external API endpoint
    """
    url = 'https://storage.googleapis.com/uber-data-engineering-project-darshil/uber_data.csv'
    response = requests.get(url)
    return pd.read_csv(io.StringIO(response.text), sep=',')
```

### 2. Transform (`transform.py`)
- **Data Cleaning**: Handles missing values and data quality issues
- **Dimensional Modeling**: Creates star schema structure
- **Data Enrichment**: Adds derived attributes and classifications
- **Data Validation**: Ensures data integrity and consistency

### 3. Load (`load.py`)
```python
@data_exporter
def export_data_to_big_query(data, **kwargs) -> None:
    """
    Loads transformed data into BigQuery data warehouse
    """
    for key, value in data.items():
        table_id = 'data-with-darshil.uber_data_engineering_yt.{}'.format(key)
        BigQuery.with_config(ConfigFileLoader(config_path, config_profile)).export(
            DataFrame(value), table_id, if_exists='replace'
        )
```

## 🚀 Getting Started

### Prerequisites
- Python 3.8 or higher
- Google Cloud Platform account
- Mage AI installed locally or on GCP Compute Engine

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/uber-etl-pipeline-data-engineering-project.git
   cd uber-etl-pipeline-data-engineering-project
   ```

2. **Install dependencies**
   ```bash
   pip install pandas mage-ai google-cloud-bigquery requests
   ```

3. **Configure GCP credentials**
   ```bash
   gcloud auth application-default login
   ```

4. **Set up Mage AI pipeline**
   ```bash
   mage start uber_data_pipeline
   ```

### Running the Pipeline

1. **Start Mage AI**
   ```bash
   mage start uber_data_pipeline
   ```

2. **Execute the pipeline**
   - Navigate to the Mage AI web interface
   - Run the pipeline blocks in sequence: Extract → Transform → Load

3. **Monitor execution**
   - Check logs for any errors
   - Verify data in BigQuery tables

## 📁 Project Structure

```
uber-etl-pipeline-data-engineering-project/
├── mage-files/                 # Mage AI pipeline components
│   ├── extract.py             # Data extraction logic
│   ├── transform.py           # Data transformation logic
│   └── load.py               # Data loading logic
├── data/                      # Sample data files
│   └── uber_data.csv         # Uber trip data sample
├── analytics_query.sql        # Sample analytics queries
├── architecture.jpg           # System architecture diagram
├── data_model.jpeg           # Data model diagram
├── Uber_Data_Pipeline.ipynb  # Jupyter notebook for analysis
├── commands.txt              # Useful commands reference
├── .gitignore               # Git ignore rules
└── README.md                # Project documentation
```

## ✨ Key Features

- **🔄 Automated ETL Pipeline**: End-to-end data processing automation
- **☁️ Cloud-Native**: Built for Google Cloud Platform scalability
- **📊 Dimensional Modeling**: Star schema for efficient analytics
- **🔍 Data Quality**: Built-in validation and error handling
- **📈 Scalable Architecture**: Handles large datasets efficiently
- **🎯 Modern Tools**: Uses Mage AI for pipeline orchestration
- **📋 Comprehensive Documentation**: Detailed setup and usage guides

## 🤝 Contributing

We welcome contributions to improve this data engineering project! Here's how you can contribute:

### Ways to Contribute
- **🐛 Bug Reports**: Report issues and bugs
- **💡 Feature Requests**: Suggest new features or improvements
- **📝 Documentation**: Improve documentation and examples
- **🔧 Code Contributions**: Submit pull requests with enhancements

### Development Setup
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards
- Follow PEP 8 Python style guidelines
- Add comprehensive docstrings to functions
- Include unit tests for new features
- Update documentation for any changes

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- **Mage AI Team** for the excellent data pipeline orchestration tool
- **Google Cloud Platform** for providing robust cloud infrastructure
- **NYC TLC** for making trip data publicly available
- **Data Engineering Community** for best practices and inspiration

---

**⭐ If you found this project helpful, please give it a star!**

For questions or support, please open an issue or reach out to the maintainers.