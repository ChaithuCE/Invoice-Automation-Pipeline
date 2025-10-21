# Invoice Automation Pipeline

Automated invoice data extraction, bookkeeping, and visualization using Gmail, PDF.co, Zapier, Google Sheets, and Google Looker Studio.

---

## Project Aim

This project automates the end-to-end invoice process: capturing invoices from email, extracting key details via AI and document parsing, storing data in Google Sheets, and visualizing business insights with Looker Studio.

---

## Workflow Overview

1. **Gmail Trigger** – Captures incoming invoice emails, filters under 'Invoice' label, and exposes PDF attachment.
2. **PDF.co AI Invoice Parser** – Extracts invoice meta data (seller, invoice date, amount, due date) from the email attachment.
3. **Google Sheets Storage (Customer Sheet)** – Stores extracted invoice meta data for audit, monitoring, and downstream analytics.
4. **PDF.co Document Parser** – Further extracts product-level details (category, product ID, quantity, rate, amount) from invoice tables.
5. **Google Sheets Storage (Products Sheet)** – Populates structured product line items for quantitative analysis.
6. **Google Looker Studio Visualization** – Connects the sheets as a data source and provides interactive reports, dashboards, and KPIs.

---

## Key Features

- **Streamlined invoice ingestion** from Gmail with automated labeling and data flow.
- **AI-powered PDF parsing** for both high-level and line-item extraction.
- **Centralized spreadsheet database** for customer and product data.
- **Real-time business visualization** using Looker Studio.
- **No code/low code workflow:** Easily adapted for different business domains.

---

## Screenshots

- ![Zapier Pipeline](screenshots/Zapier_pipeline.png)
- ![Customer Sheet](screenshots/Customer_sheet.png)
- ![Products Sheet](screenshots/Products_Sheet.png)
- ![PDF.co Setup](screenshots/Pdf.co-1.png)
- ![PDF.co Parser](screenshots/Pdf.co-02.png)
- ![PDF.co Output](screenshots/Pdf.co-3.png)
- ![Looker Studio Report](screenshots/Looker_Studio_report.png)

---

## Documentation

- [High Level Design (HLD.docx)](docs/HLD.docx)
- [Detailed Level Design (DLD.docx)](docs/DLD.docx)

---

## How to Use

1. Clone/download the repository.
2. Review HLD and DLD for setup, step-by-step configurations, and test results.
3. Set up Gmail, PDF.co, Zapier, Sheets, and Looker Studio as described.
4. Run sample invoice through your workflow to validate extraction and visualization.

---

## License

MIT License – see [LICENSE](LICENSE)

---

## Author

*Name*: Nuthakki Chaitanya  
*Contact*: [GitHub Profile](https://github.com/yourusername)  
*Email*: [your.email@example.com](mailto:your.email@example.com)

---

## Support

Contributions, feedback, and feature requests are welcome.  
Give a ⭐ if you find this project useful!

