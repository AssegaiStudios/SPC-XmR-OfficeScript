# Technical Documentation

## SPC XmR Charting Tool for Microsoft Excel

This document describes the internal architecture of the SPC XmR Charting Tool, including workbook design, Office Script workflow and the Statistical Process Control (SPC) rules implemented within the project.

---

# System Architecture

The solution consists of two components:

* An Excel workbook that provides the user interface and chart outputs.
* A Microsoft Office Script that performs all statistical calculations and chart generation.

The Office Script is the calculation engine for the workbook.

```
User Data
      ?
      ?
 Front Sheet
      ?
      ?
 Office Script
      ?
      ?
Calculation Sheet
      ?
      ?
SPC Statistics
      ?
      ?
Charts + Summary
```

---

# Workbook Architecture

The workbook contains four worksheets.

| Worksheet         | Purpose                                                        |
| ----------------- | -------------------------------------------------------------- |
| Version           | Version information                                            |
| Instructions      | User guidance                                                  |
| Front sheet       | User interface, data entry, chart configuration and outputs    |
| Calculation Sheet | Automatically generated calculation data used to create charts |

Only the **Front sheet** is intended for routine user interaction.

---

# Front Sheet

The Front sheet provides the primary user interface.

It contains:

* Chart title
* Team or service name
* Measure name
* Improvement direction
* Time-series data entry
* Chart configuration
* Target value
* Baseline settings
* Number format selection
* Date format selection
* Annotation entry
* Process recalculation entry
* SPC chart
* Moving Range chart
* Summary statistics

After the Office Script has run, all charts and summary information are displayed on this worksheet.

---

# Calculation Sheet

The Calculation Sheet is a temporary working sheet rebuilt every time the Office Script is executed.

It contains:

* Sequential observation numbers
* Observation dates
* Observation values
* Target values
* Mean values
* Upper Process Limit (UPL)
* Lower Process Limit (LPL)
* Moving Range values
* Moving Range mean
* Upper Moving Range Limit
* Special cause marker series
* Annotation helper series
* Recalculation helper series
* Summary statistics

Users should not edit this worksheet manually.

---

# Office Script Workflow

Each time the Office Script is run, the following sequence is performed:

1. Read configuration settings from the Front sheet.
2. Read all observation dates and values.
3. Read intervention annotations.
4. Read recalculation information.
5. Read chart annotation information.
6. Sort observations by date.
7. Divide observations into calculation segments.
8. Calculate:

   * Mean
   * Moving Range
   * Three Sigma
   * Upper Process Limit
   * Lower Process Limit
   * Upper Moving Range Limit
9. Detect SPC signals.
10. Populate the Calculation Sheet.
11. Update summary statistics.
12. Rebuild the SPC chart.
13. Rebuild the Moving Range chart.
14. Apply chart formatting.
15. Return the user to cell A1 on the Front sheet.

The Calculation Sheet is cleared and recreated during every execution.

---

# SPC Rules Implemented

The workbook currently supports the following SPC rules.

## 1. Point Outside Control Limits

Any observation outside the calculated Upper or Lower Process Limit is identified as a special cause.

---

## 2. Shift (Run)

A shift is identified when the configured number of consecutive observations occur on the same side of the process mean.

The default threshold is:

* 7 consecutive observations

The threshold may be changed within the workbook settings.

---

## 3. Trend

A trend is identified when there are six consecutive increasing or decreasing observations.

Default threshold:

* 6 consecutive observations

---

## 4. Two-of-Three Rule

The workbook detects when two out of three consecutive observations occur beyond two standard deviations on the same side of the process mean.

---

## Signal Classification

Signal markers are automatically classified as:

* Improvement
* Concern

The classification depends upon the selected Improvement Direction:

* High is Good
* Low is Good

---

# Process Recalculation

Where a genuine process change has occurred, users may specify a recalculation date.

The Office Script:

* identifies the recalculation date;
* splits the dataset into separate calculation segments; and
* recalculates all SPC statistics from the specified point onwards.

Each segment therefore has its own:

* Mean
* Upper Process Limit
* Lower Process Limit
* Moving Range statistics

This enables step changes in process performance to be represented correctly.

---

# Chart Annotations

The workbook supports two forms of annotation.

## Point Annotation

A single observation may be annotated using:

* Date
* Annotation text

The Office Script identifies the matching observation and adds a data label to the corresponding chart marker.

---

## Process Recalculation Annotation

Recalculation events are also plotted on the chart to indicate where a new calculation segment begins.

---

# Chart Generation

The Office Script recreates both charts during every execution.

This approach:

* guarantees chart consistency;
* avoids stale chart references;
* ensures formatting remains standardised; and
* allows future enhancements without manual intervention.

---

# Chart Formatting

The workbook applies a consistent visual style inspired by the NHS **Making Data Count** programme.

Features include:

* Grey observation series
* Black mean line
* Grey dashed control limits
* Optional red target line
* Blue improvement markers
* Orange concern markers
* Automatic axis scaling
* Configurable date formatting
* Configurable number formatting

---

# Known Limitations

Current limitations include:

* Microsoft Office Scripts are required.
* Excel for the Web provides the best compatibility.
* The workbook currently supports **XmR charts only**.
* The workbook does not support subgroup control charts.
* Control chart rules are limited to the implemented SPC tests.
* Charts are regenerated each time the Office Script is executed.
* Structural changes to worksheet names or layouts will require corresponding changes to the Office Script.

---

# Future Development

Potential future enhancements include:

* p Charts
* np Charts
* c Charts
* u Charts
* Laney p? and u? charts
* Additional Western Electric or Nelson rules
* Export to PDF
* Automatic report generation
* Additional chart themes
* Multiple annotation support
* Dynamic chart sizing
* Improved accessibility

---

# Version

This document relates to Version 1.0 of the SPC XmR Charting Tool.
