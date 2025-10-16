Project Title: Automated Product Data Pipeline using Python

Description:
This project builds an end-to-end automated data pipeline that fetches real-time product information from an external API, processes and cleans the data using Pandas,
stores it in a SQLite database, and generates category-wise analytical summaries.
The pipeline is designed for continuous execution with scheduling support, enabling regular updates to datasets and insights. 
It demonstrates data collection, cleaning, storage, and reporting—all within a reproducible, script-based workflow.

Key Features:

Fetches product data dynamically via REST API

Cleans and validates raw data for consistency

Stores structured data into a SQLite database

Generates category-wise summary reports in CSV format

Automates periodic updates using the schedule library

Utilizes SQLAlchemy, Pandas, and OpenPyXL for ETL and reporting

Tech Stack:
Python, Pandas, Requests, SQLAlchemy, SQLite, Schedule, TextBlob, NLTK
