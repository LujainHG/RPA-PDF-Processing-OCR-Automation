# RPA PDF Processing & OCR Automation

This project focuses on building an automated Robotic Process Automation (RPA) workflow using UiPath for PDF processing and OCR-based text extraction. The system automates the extraction of specific PDF pages based on Excel input data, performs OCR text recognition, and generates structured reports automatically.

The project was designed to reduce manual effort in handling large PDF collections by combining Excel automation, PDF manipulation, OCR processing, and error handling within a scalable UiPath workflow.

---

# Project Overview

The workflow processes an Excel file containing:
- Book names
- Page numbers

For each record, the system:
1. Locates the corresponding PDF file
2. Extracts the required page
3. Saves the extracted page as a separate PDF
4. Performs OCR text extraction
5. Stores the extracted text into a final Excel report

---

# Main Features

- Automated Excel data processing
- PDF page extraction
- OCR-based text recognition
- Dynamic PDF file handling
- Structured report generation
- Workflow error handling
- Automated file organization

---

# Workflow Process

```text
Read Excel File
    ↓
Locate PDF File
    ↓
Extract Requested Page
    ↓
Save Extracted PDF
    ↓
Perform OCR
    ↓
Generate Final Excel Report
```

---

# OCR & Automation

Implemented OCR functionality using:
- UiPath Intelligent OCR
- UiPath Document OCR

The workflow supports:
- Text extraction from scanned PDF pages
- Automated OCR processing
- Dynamic document handling

---

# Error Handling

Implemented workflow validation and exception handling for:
- Missing PDF files
- Invalid page numbers
- OCR extraction failures
- File processing errors

---

# Technologies Used

- UiPath
- Intelligent OCR
- Document OCR
- Excel Automation
- PDF Processing
- Robotic Process Automation (RPA)

---

# Project Structure

```text
Main.xaml                -> Main workflow
ExtractPdfPage.xaml      -> PDF page extraction workflow
Book Notes.xlsx          -> Input Excel file
project.json             -> UiPath project configuration
project.uiproj           -> UiPath project file
entry-points.json        -> Workflow entry point configuration
```

---

# UiPath Dependencies

The project uses several UiPath packages including:
- UiPath.Excel.Activities
- UiPath.IntelligentOCR.Activities
- UiPath.PDF.Activities
- UiPath.System.Activities
- UiPath.UIAutomation.Activities

---

# Key Functionalities

- Automated document processing
- OCR text extraction
- Batch PDF handling
- Excel report generation
- Workflow modularization
- Process automation optimization
