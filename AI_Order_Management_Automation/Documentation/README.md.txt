# AI-Powered Order Management Automation

## Project Overview
An AI-powered order management system that automates Excel-based order processing, validates order data, generates AI-driven risk assessments and recommendations, and stores results in MySQL for Power BI reporting.

## Project Architecture
Excel Upload → n8n → Data Validation → Google Gemini AI → MySQL → Power BI Dashboard

##Technologies Used
-   Automation:   n8n
-   AI:   Google Gemini API
-   Database:   MySQL
-   Data Visualization:   Microsoft Power BI
-   Input:   Microsoft Excel
-   Scripting:   JavaScript

## Key Features
- Upload order data through an n8n form.
- Validate required fields and identify duplicate Order IDs.
- Generate AI-based risk levels, reasons, explanations, and recommended actions.
- Insert new orders and update existing orders in MySQL.
- Retain existing records when processing subsequent uploads.
- Visualize order status, priority, team distribution, data quality, and AI risk levels in Power BI.
- Filter dashboard results by assigned team, priority, and order status.

## Testing
- Processed a 300-order Excel dataset.
- Tested a second upload containing 10 new orders.
- Verified 315 total records in MySQL.
- Verified Power BI dashboard totals against MySQL.
- Tested dashboard slicers and data-quality validation.

## Project Purpose
To demonstrate how workflow automation, AI-based analysis, database management, and business intelligence can work together to improve order tracking and operational visibility.

## Note
All project test records are fictional and created for demonstration purposes.