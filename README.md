Invoice Automation Pipeline
Automated invoice data extraction, bookkeeping, and visualization using Gmail, PDF.co, Zapier, Google Sheets, and Google Looker Studio.

Project Aim
This project automates the end-to-end invoice process: capturing invoices from email, extracting key details via AI and document parsing, storing data in Google Sheets, and visualizing business insights with Looker Studio.

Workflow Overview
Gmail Trigger – Captures incoming invoice emails, filters under 'Invoice' label, and exposes PDF attachment.
PDF.co AI Invoice Parser – Extracts invoice meta data (seller, invoice date, amount, due date) from the email attachment.
Google Sheets Storage (Customer Sheet) – Stores extracted invoice meta data for audit, monitoring, and downstream analytics.
PDF.co Document Parser – Further extracts product-level details (category, product ID, quantity, rate, amount) from invoice tables.
Google Sheets Storage (Products Sheet) – Populates structured product line items for quantitative analysis.
Google Looker Studio Visualization – Connects the sheets as a data source and provides interactive reports, dashboards, and KPIs.
Key Features
Streamlined invoice ingestion from Gmail with automated labeling and data flow.
AI-powered PDF parsing for both high-level and line-item extraction.
Centralized spreadsheet database for customer and product data.
Real-time business visualization using Looker Studio.
No code/low code workflow: Easily adapted for different business domains.
Screenshots
Zapier Pipeline
Customer Sheet
Products Sheet
PDF.co Setup
PDF.co Parser
PDF.co Output
Looker Studio Report
Documentation
High Level Design (HLD.docx)
Detailed Level Design (DLD.docx)
How to Use
Clone/download the repository.
Review HLD and DLD for setup, step-by-step configurations, and test results.
Set up Gmail, PDF.co, Zapier, Sheets, and Looker Studio as described.
Run sample invoice through your workflow to validate extraction and visualization.
License
MIT License – see LICENSE

Author
Name: Nuthakki Chaitanya
Contact: GitHub Profile
Email: your.email@example.com

Support
Contributions, feedback, and feature requests are welcome.
Give a ⭐ if you find this project useful!
