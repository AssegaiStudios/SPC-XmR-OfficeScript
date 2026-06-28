# User Instructions

## SPC XmR Charting Tool for Microsoft Excel

Welcome to the **SPC XmR Charting Tool**, an Excel-based Statistical Process Control (SPC) workbook developed by **Assegai Studios**. The workbook creates Individuals and Moving Range (XmR) charts using Microsoft Office Scripts and is designed to work in **Microsoft 365 / Excel for the Web**.

---

# Before You Begin

To use this workbook you will need:

* Microsoft 365
* Excel for the Web
* The SPC XmR workbook
* The accompanying Office Script supplied with this repository

The Office Script only needs to be installed once.

---

# Installing the Office Script

1. Download both the Excel workbook and the Office Script from this repository.
2. Open the workbook in **Excel for the Web**.
3. Select the **Automate** tab.
4. Choose **New Script**.
5. Delete the sample code that is created automatically.
6. Open the downloaded Office Script file.
7. Copy the entire contents of the script.
8. Paste the script into the Office Script editor.
9. Save the script with a meaningful name, for example **SPC XmR Tool**.

The script is now available whenever you open the workbook.

---

# Workbook Layout

The workbook contains four worksheets.

| Worksheet             | Purpose                                                             |
| --------------------- | ------------------------------------------------------------------- |
| **Version**           | Version history                                                     |
| **Instructions**      | User guidance                                                       |
| **Front sheet**       | Data entry, chart settings and outputs                              |
| **Calculation Sheet** | Automatically generated calculation table used by the Office Script |

The **Calculation Sheet** is recreated each time the Office Script is run. Do **not** edit this worksheet manually.

---

# Creating a Chart

## Step 1 – Enter Chart Information

On the **Front sheet**, complete the chart information:

* Chart title
* Team or Service
* Measure name
* Improvement direction

Choose:

* **High is Good**, or
* **Low is Good**

This determines whether detected SPC signals are classified as **Improvement** or **Concern**.

---

## Step 2 – Enter Your Data

Enter observations into the Date and Value columns.

The workbook supports up to **112 observations**, arranged across four blocks of Date/Value columns.

For each observation:

* Enter the observation date.
* Enter the corresponding value.

Leave unused rows blank.

---

## Step 3 – Configure the Chart

The workbook allows you to configure:

* Target value (optional)
* Baseline length
* Number format (Number or Percentage)
* Date format
* Significance rule length
* Vertical axis minimum (optional)
* Vertical axis maximum (optional)

In most cases the automatic settings will produce appropriate charts.

---

## Step 4 – Add Optional Annotations

### Chart Annotation

Use this section to label an important point on the SPC chart.

Enter:

* Date
* Annotation text

The date must match an observation in the dataset.

---

### Process Recalculation

If the process genuinely changes (for example following a service redesign), control limits can be recalculated from a specified date.

Enter:

* Recalculation date
* Description of the change

The workbook will begin a new SPC calculation from that point onwards.

Process recalculation should only be used where there is genuine evidence that the process has fundamentally changed.

---

# Running the Workbook

After entering or updating data:

1. Open the **Automate** tab.
2. Select the **SPC XmR Tool** script.
3. Choose **Run**.

The Office Script will automatically:

* Read all data from the Front sheet.
* Rebuild the Calculation Sheet.
* Calculate SPC statistics.
* Calculate Moving Range statistics.
* Detect SPC signals.
* Generate the SPC chart.
* Generate the Moving Range chart.
* Update the summary statistics.
* Return the cursor to cell **A1** on the Front sheet.

---

# Understanding the Charts

The workbook produces two charts.

## XmR Chart

The main SPC chart displays:

* Individual observations
* Mean
* Upper Process Limit (UPL)
* Lower Process Limit (LPL)
* Optional target line
* SPC signal markers
* Optional annotations

## Moving Range Chart

The Moving Range chart displays:

* Point-to-point variation
* Average Moving Range
* Upper Moving Range Limit

---

# SPC Signals

The workbook automatically detects:

* Points outside the process limits
* Shifts (runs)
* Trends
* Two-of-three warning signals

Signal markers are coloured automatically according to the selected improvement direction.

---

# Important Notes

* Do not edit the Calculation Sheet.
* Do not rename worksheet tabs.
* Run the Office Script after changing data or settings.
* Keep an original copy of the workbook before making structural changes.
* Always review the charts before using them to support operational or quality improvement decisions.

---

# Troubleshooting

## The script does not run

Check that:

* You are using Excel for the Web.
* Office Scripts are enabled.
* The workbook still contains **Front sheet** and **Calculation Sheet**.
* The Calculation Sheet is not protected.
* The Office Script has been installed correctly.

## Charts do not update

Run the Office Script again after changing the data.

## Percentage values appear incorrect

Ensure all percentage values have been entered consistently and that the workbook is configured for the correct number format.

---

# Disclaimer

This workbook is intended to support Statistical Process Control and quality improvement activities. It does not replace professional judgement, organisational governance or local policies. Users are responsible for validating source data, reviewing the generated outputs and interpreting SPC signals appropriately before using them to support operational, managerial or clinical decision-making.
