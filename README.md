# Scalable-Big-Data-Pipeline-for-Brain-Tumour-Patient-Analytics-PySpark-

# Scalable Big Data Pipeline for Brain Tumor Patient Analytics

## Overview
End-to-end data engineering pipeline built with Apache Spark and PySpark to integrate, 
clean, and transform large-scale healthcare datasets. Demonstrates modern data 
architecture principles using a three-layer (Bronze/Silver/Gold) design pattern.

## Project Objectives
- Integrate fragmented healthcare data from multiple sources (medical records + lifestyle data)
- Perform comprehensive data cleaning, standardization, and deduplication
- Engineer meaningful features for clinical decision-making (Risk Scores, patient segmentation)
- Optimize data storage and retrieval for efficient analytics workflows

## Key Features
- **Bronze Layer**: Raw data ingestion with audit trail preservation
- **Silver Layer**: Data cleaning, null value handling, duplicate detection, schema alignment
- **Gold Layer**: Feature engineering, aggregations, analytics-ready datasets
- **Optimization**: CSV to Parquet format conversion for efficient querying

## Technical Stack
- **Big Data**: Apache Spark, PySpark
- **Environment**: Jupyter Notebook
- **Languages**: Python
- **Data Formats**: CSV, Parquet
- **Storage**: Local filesystem (scalable to cloud)

## Dataset
- 20,000+ patient records
- Medical data: Demographics, tumor characteristics, treatment records
- Lifestyle data: Patient habits, medical history, risk factors
- 30+ engineered features

## Key Challenges Solved
1. Schema mismatches during dataset joins
2. Missing values in critical fields (Stage, Histology, Tumor Size)
3. Duplicate patient records (deduplication logic)
4. Complex feature engineering (composite Risk Scores)
5. Performance optimization for large-scale processing

## Results
- Successfully transformed 20,000+ records into analysis-ready dataset
- Created 6+ meaningful engineered features
- Implemented scalable three-layer architecture
- Generated both CSV and Parquet outputs for different use cases

## Usage
1. Clone repository
2. Place data files in `data/input/` directory
3. Run Jupyter Notebook with PySpark environment
4. View processed outputs in `data/output/`

## Technologies & Skills Demonstrated
- Data pipeline architecture and design
- ETL (Extract, Transform, Load) workflows
- PySpark DataFrame operations (joins, aggregations, transformations)
- Data quality validation and error handling
- Performance optimization (format conversion)
- Modular code design and documentation

---

## Shorter Version (If Too Long)

