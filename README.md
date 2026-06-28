# SPC XmR Charting Tool for Microsoft Excel

![Excel](https://img.shields.io/badge/Microsoft%20Excel-365-green)
![Office Scripts](https://img.shields.io/badge/Office%20Scripts-Supported-blue)
![Platform](https://img.shields.io/badge/Platform-Excel%20Online-lightgrey)
![Licence](https://img.shields.io/badge/Licence-Non--Commercial-orange)

An Excel-based **Statistical Process Control (SPC) XmR Charting Tool** developed by **Assegai Studios** for **Microsoft 365** using **Office Scripts**.

The project enables users to create professional-quality XmR (Individuals and Moving Range) control charts directly within Microsoft Excel **without using VBA**.

The workbook automatically calculates control limits, detects common SPC signals, and generates publication-quality charts inspired by the **NHS Making Data Count** methodology.

---

# Features

* Microsoft Excel and Excel Online compatible
* Office Scripts (no VBA required)
* Automated XmR chart generation
* Automatic calculation of:

  * Mean
  * Moving Range
  * Upper and Lower Process Limits
  * Upper Moving Range Limit
* Automatic detection of:

  * Points outside control limits
  * Shifts (runs)
  * Trends
  * Two-of-three warning signals
* Intervention annotations
* Process recalculation (step changes)
* Automatic chart regeneration
* Summary statistics
* Configurable number and date formats
* Automatic axis scaling
* NHS-style chart presentation

---

# Workbook Structure

The workbook consists of four worksheets.

| Worksheet             | Purpose                                                       |
| --------------------- | ------------------------------------------------------------- |
| **Version**           | Version history                                               |
| **Instructions**      | User guidance                                                 |
| **Front sheet**       | Data entry, chart configuration and outputs                   |
| **Calculation Sheet** | Automatically generated calculations used to build the charts |

The **Calculation Sheet** is rebuilt every time the Office Script is executed and should not be edited manually.

---

# Installation

Download both:

* The Excel workbook
* The Office Script (`.txt` file)

Open the workbook in **Excel for the Web (Microsoft 365)**.

From the **Automate** ribbon:

1. Select **New Script**.
2. Delete the sample code.
3. Copy the contents of the supplied Office Script file.
4. Paste it into the script editor.
5. Save the script (for example **SPC XmR Tool**).

The script is now available whenever the workbook is opened.

---

# Using the Workbook

1. Enter your chart title and settings.
2. Enter your time-series data.
3. (Optional) Add intervention or process recalculation annotations.
4. Run the Office Script.
5. Review the generated SPC and Moving Range charts.

Whenever the data changes, simply run the script again to regenerate the charts.

---

# SPC Rules Implemented

The workbook automatically identifies:

* Special cause variation outside process limits
* Shift (run) detection
* Trend detection
* Two-of-three warning rule

Signal markers are automatically coloured as **Improvement** or **Concern**, depending on whether higher or lower values represent improvement.

---

# Requirements

* Microsoft 365
* Excel for the Web
* Office Scripts enabled

No VBA is required.

---

# Documentation

Additional documentation is included within this repository:

* `INSTRUCTIONS.md`
* `DISCLAIMER.md`
* `LICENSE.md`
* `CHANGELOG.md`
* `RELEASE_NOTES.md`

---

# Licence

This project is released under the **Assegai Studios Non-Commercial Licence**.

You are welcome to use, copy and modify the workbook for personal, educational and non-commercial purposes.

Commercial use requires prior written permission.

---

# Disclaimer

This workbook is provided for educational and quality-improvement purposes.

Although every effort has been made to ensure the calculations are accurate, users remain responsible for validating the outputs and interpreting SPC signals appropriately before using them to support operational, managerial or clinical decision-making.

---

# About Assegai Studios

Assegai Studios develops practical analytical tools for Microsoft 365, Microsoft Power Platform and Excel to support quality improvement, operational management and data-driven decision making.
