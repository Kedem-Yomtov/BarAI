# BarSense AI

## Overview

BarSense AI is a Java application that analyzes bar sales data and uses AI-generated insights to help managers make better business decisions.

The application imports sales data from CSV or Excel exports, performs trend analysis, identifies top-performing products and categories, and generates actionable recommendations using a Large Language Model (LLM) API.

The goal is to transform raw sales records into practical suggestions for:

* Menu optimization
* Targeted promotions
* Event planning
* Revenue growth

---

## Features

### Data Import

* Import sales data from CSV or Excel files
* Parse and validate transaction records
* Convert raw exports into structured Java objects

### Sales Analytics

* Rank best-selling items
* Analyze category performance
* Track event-based sales trends
* Identify seasonal and day-of-week patterns
* Generate summarized business metrics

### AI-Powered Insights

* Integrates with an AI API (Claude)
* Uses custom prompt engineering to generate recommendations
* Produces business-focused suggestions based on actual sales performance

### Automated Reporting

* Executive summary generation
* Actionable recommendations
* Console-based reporting

---

## Project Architecture

### Main

Application entry point.

Responsibilities:

* Initialize application components
* Load configuration
* Execute the analysis workflow

### DataImporter

Handles data ingestion.

Responsibilities:

* Read CSV and Excel files
* Parse sales records
* Convert data into application objects

### SaleRecord

Represents a single sales transaction.

Stores:

* Date
* Item name
* Category
* Price
* Quantity
* Event type

### DataAnalyzer

Processes sales information.

Responsibilities:

* Aggregate sales statistics
* Identify trends
* Calculate category performance
* Produce AI-ready summaries

### AIInsightsGenerator

Manages communication with the AI API.

Responsibilities:

* Build prompts
* Send requests
* Process AI responses
* Structure recommendations

### ReportGenerator

Produces the final output.

Responsibilities:

* Format analytics results
* Display recommendations
* Export reports

### Config

Centralized configuration management.

Stores:

* API keys
* File paths
* Application settings

---

## Workflow

1. Import sales data from CSV or Excel.
2. Aggregate and analyze sales trends.
3. Generate structured business summaries.
4. Send summaries to the AI model.
5. Receive recommendations.
6. Produce a final business report.


---

## Technologies Used

### Core

* Java

### Data Processing

* Java Streams
* Apache Commons CSV
* Apache POI (Excel support)

### AI Integration

* Claude API

---

## Author

Kedem Yomtov

Computer Science Student | Software Development | AI Integration | Data Analytics
