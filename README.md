# Practice-PowerBI-DAX-functions

# Power BI DAX Practice Portfolio – Calendar Tables, Measures & Time Intelligence

## Project Overview

This project is a collection of three Power BI practice files focused on building foundational and intermediate Data Analysis Expressions (DAX) skills.

The exercises progress from creating a calendar table to comparing aggregation and iterator functions, evaluating filter context, using logical and date calculations, and implementing time-intelligence calculations.

The portfolio demonstrates how DAX measures respond to row context, filter context, slicers, date hierarchies and period-based comparisons.

## Project Files

| Power BI File | Focus | Report Pages |
|---|---|---:|
| DAX-1-Creating Calendar Table.pbix | Calendar table and date modeling | 1 |
| DAX-2-Measures Table.pbix | Aggregation and iterator functions | 1 |
| DAX-3&4-Measures Table.pbix | Filter context, logical functions and time intelligence | 6 |

The first PBIX contains a blank report page and a calendar-table model. The second contains 12 card visuals. The third contains six report pages and 23 visual containers, including 17 cards, a matrix, three tables and two slicers.

## Tools & Technologies Used

- **Microsoft Power BI Desktop:** Semantic modeling and report development.
- **DAX:** Calculated tables, calculated columns and measures.
- **Power BI Cards:** Scalar measure evaluation.
- **Tables & Matrices:** Filter-context testing and measure comparisons.
- **Slicers:** Interactive filter-context testing.
- **Date Hierarchies:** Year, Quarter, Month and Day analysis.

## Verification Note

The supplied PBIX layouts reveal the table names, visual configurations and measure names referenced by the visuals. The underlying model uses a compressed format, and the original DAX expressions, calendar-table boundaries and measure outputs could not be reliably recovered.

All DAX below is clearly identified as illustrative reproduction code or an explicit equivalent of a verified visual aggregation. The examples use the verified table and field names wherever available. They are not claimed to be the original saved formulas.

No separate source dataset was supplied, so numerical measure results and profit figures are not invented.

# Project 1: Creating a Calendar Table

**File:** DAX-1-Creating Calendar Table.pbix

## Objective

Build a date dimension to support date-based calculations, calendar attributes and time-intelligence analysis.

## Model Structure

The model diagram contains a table named Date Table.

Although there are no report visuals on the saved page, the file focuses on semantic-model preparation rather than report design.

## DAX Calendar Table

An illustrative calendar can be created using the CALENDAR function:

```dax
Date Table =
CALENDAR(
    DATE(2021, 1, 1),
    DATE(2025, 12, 31)
)
```

The dates above provide a demonstration range, not the verified original range.

### Alternative: CALENDARAUTO

```dax
Date Table =
CALENDARAUTO()
```

CALENDARAUTO derives a date range from eligible date columns in the model. The two examples are alternatives, not two tables to create with the same name.

## Calculated Calendar Columns

The subsequent report visuals verify the existence of Month Number, Month Short name and Weekday short name in Date Table. The following expressions show how these and additional useful calendar attributes can be created.

### Year

```dax
Year = YEAR('Date Table'[Date])
```

### Quarter

```dax
Quarter = "Q" & QUARTER('Date Table'[Date])
```

### Month Number

```dax
Month Number = MONTH('Date Table'[Date])
```

### Month Short Name

```dax
Month Short name =
FORMAT('Date Table'[Date], "MMM")
```

### Weekday Number

```dax
Weekday Number =
WEEKDAY('Date Table'[Date], 2)
```

The return type 2 numbers weekdays from Monday = 1 to Sunday = 7.

### Weekday Short Name

```dax
Weekday short name =
FORMAT('Date Table'[Date], "ddd")
```

### Day

```dax
Day = DAY('Date Table'[Date])
```

### Year-Month

```dax
Year Month =
FORMAT('Date Table'[Date], "yyyy-MM")
```

### Calendar Table Best Practices

- Use a unique, contiguous date column.
- Mark the table as a date table when appropriate.
- Sort Month Short name by Month Number.
- Sort Weekday short name by Weekday Number.
- Use a chronological Year-Month field for multi-year monthly comparisons.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/9cfb8b59-5da9-4b7f-be5a-9c2193ac30ed" />

# Project 2: Aggregation & Iterator Functions

**File:** DAX-2-Measures Table.pbix

## Objective

Understand the differences between basic aggregation functions and iterator functions.

The report contains 12 card visuals, each displaying a separate measure.

The formulas below use Month Number, a field confirmed in the subsequent practice file. The original aggregation source columns and expressions could not be verified.

## 1. SUM

**Verified measure name:** Sum fun

```dax
Sum fun =
SUM('Date Table'[Month Number])
```

**Purpose:** Adds values from a single numeric column in the current filter context.

## 2. SUMX

**Verified measure name:** SumX Fn

```dax
SumX Fn =
SUMX(
    'Date Table',
    'Date Table'[Month Number]
)
```

**Purpose:** Evaluates an expression for each row of a table and adds the results.

SUMX can calculate row-level expressions before aggregating. When it iterates the same numeric column, the result is comparable to SUM.

## 3. MIN

**Verified measure name:** Min Fun

```dax
Min Fun =
MIN('Date Table'[Month Number])
```

**Purpose:** Returns the minimum value from the selected numeric column.

## 4. MINX

**Verified measure name:** MinX Fun

```dax
MinX Fun =
MINX(
    'Date Table',
    'Date Table'[Month Number]
)
```

**Purpose:** Iterates a table and returns the smallest evaluated expression.

## 5. MAX

**Verified measure name:** Max Fun

```dax
Max Fun =
MAX('Date Table'[Month Number])
```

**Purpose:** Returns the maximum numeric column value.

## 6. MAXX

**Verified measure name:** MaxX Fuc

```dax
MaxX Fuc =
MAXX(
    'Date Table',
    'Date Table'[Month Number]
)
```

**Purpose:** Returns the maximum evaluated expression across the rows of a table.

## 7. AVERAGE

**Verified measure name:** Avg Fuc

```dax
Avg Fuc =
AVERAGE('Date Table'[Month Number])
```

**Purpose:** Returns the arithmetic mean of the numeric column values.

## 8. AVERAGEX

**Verified measure name:** AvgX Fun

```dax
AvgX Fun =
AVERAGEX(
    'Date Table',
    'Date Table'[Month Number]
)
```

**Purpose:** Evaluates an expression for each row and averages the numeric results.

## 9. COUNT

**Verified measure name:** Count Fun

```dax
Count Fun =
COUNT('Date Table'[Month Number])
```

**Purpose:** Counts nonblank numeric values in the selected column.

This calculation is not a distinct count of months.

## 10. COUNTX

**Verified measure name:** CountX Fun

```dax
CountX Fun =
COUNTX(
    'Date Table',
    'Date Table'[Month Number]
)
```

**Purpose:** Counts the evaluated numeric expression values across the rows of a table.

## 11. PRODUCT

**Verified measure name:** Prod Func

```dax
Prod Func =
PRODUCT('Date Table'[Month Number])
```

**Purpose:** Multiplies numeric values in a column.

## 12. PRODUCTX

**Verified measure name:** ProdX Fun

```dax
ProdX Fun =
PRODUCTX(
    'Date Table',
    'Date Table'[Month Number]
)
```

**Purpose:** Evaluates a numeric expression row by row and multiplies the results.

For PRODUCT and PRODUCTX, test using a small filtered subset. Multiplying month numbers across a multi-year calendar can overflow numeric limits.

## Aggregation vs. Iterator Functions

| Aggregation Function | Iterator Function | Key Difference |
|---|---|---|
| SUM | SUMX | Column sum vs. evaluated row expressions |
| MIN | MINX | Column minimum vs. minimum evaluated expression |
| MAX | MAXX | Column maximum vs. maximum evaluated expression |
| AVERAGE | AVERAGEX | Column average vs. average evaluated expression |
| COUNT | COUNTX | Column count vs. count of evaluated values |
| PRODUCT | PRODUCTX | Column product vs. product of evaluated expressions |

Iterator functions establish a row context while evaluating their expression. Both basic and iterator functions respond to the enclosing filter context.

## Report Visualization

- **Visual type:** Card visuals.
- **Number of cards:** 12.
- **Purpose:** Display and compare each individual DAX measure.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f2988c31-29c1-42fb-896b-c574fe552693" />

# Project 3 & 4: Filter Context, Logical Functions & Time Intelligence

**File:** DAX-3&4-Measures Table.pbix

## Model Structure

The saved model diagram contains:

- Date Table
- Measures Table
- Calculated Table
- Calender Table 1

The first date table supports weekday and month-based exercises. Calender Table 1 also contains a Profits field used in the time-intelligence visuals.

The Calculated Table node is present, but its original expression and purpose could not be verified.

## Page 1: Aggregation & Iterator Cards

The first page repeats the 12 basic aggregation and iterator measures from the second PBIX file.

**Visual type:** 12 cards.

**Purpose:** Provide a reference set of aggregation results while extending the DAX exercises.

<img width="884" height="505" alt="image" src="https://github.com/user-attachments/assets/74800a7d-92bc-45a7-ab96-61c07ab66f43" />

## Page 2: Matrix Visual – Filter Context

**Visual type:** Matrix.

| Field bucket | Field |
|---|---|
| Rows | Date Table[Month Short name] |
| Columns | Date Table[Weekday short name] |
| Values | Sum of Date Table[Month Number] |

Equivalent explicit measure:

```dax
Sum of Month Number =
SUM('Date Table'[Month Number])
```

**Purpose:** Demonstrates how each matrix cell evaluates an aggregation within the intersection of the month and weekday filters.

A month number is a calendar attribute, not a business sales or profit metric. The sum is useful here as a DAX practice value.

<img width="892" height="499" alt="image" src="https://github.com/user-attachments/assets/9100966b-3584-4d69-a3d2-eb363df99e00" />

## Page 3: CALCULATE, ALL, DIVIDE, ALLSELECTED & ALLEXCEPT

### Visual Configuration

**Table fields:**

- Month Short name
- Weekday short name
- Sum of Month Number
- Calculate FUnction
- All Function
- Divide Function
- All Selected FUntion
- All Except Func

**Slicer:** Weekday short name.

The examples below use the verified Sum fun measure name as their base. They demonstrate representative filter-context behavior, rather than recovered original formulas.

### 1. CALCULATE

**Verified measure name:** Calculate FUnction

```dax
Calculate FUnction =
CALCULATE(
    [Sum fun],
    'Date Table'[Weekday short name] = "Mon"
)
```

**Purpose:** Evaluates a measure after modifying the existing filter context.

This illustrative formula applies a Monday filter. By default, a new filter on the same column replaces an existing filter on that column. Use KEEPFILTERS when intersection behavior is intended.

### 2. ALL

**Verified measure name:** All Function

```dax
All Function =
CALCULATE(
    [Sum fun],
    ALL('Date Table')
)
```

**Purpose:** Removes filters from the date table and evaluates the measure over the unfiltered table.

### 3. DIVIDE

**Verified measure name:** Divide Function

```dax
Divide Function =
DIVIDE(
    [Sum fun],
    [All Function],
    0
)
```

**Purpose:** Divides the selected-context value by the unfiltered total, handling zero or blank denominators using the alternate result.

Format this measure as a percentage.

### 4. ALLSELECTED

**Verified measure name:** All Selected FUntion

```dax
All Selected FUntion =
CALCULATE(
    [Sum fun],
    ALLSELECTED('Date Table')
)
```

**Purpose:** Demonstrates a visual-total calculation that generally retains external selections, such as the weekday slicer, while removing row/column grouping filters for the table expression.

### 5. ALLEXCEPT

**Verified measure name:** All Except Func

```dax
All Except Func =
CALCULATE(
    [Sum fun],
    ALLEXCEPT(
        'Date Table',
        'Date Table'[Month Short name]
    )
)
```

**Purpose:** Removes filters from the date table except the month short-name filter. This example retains the selected month and removes the weekday filter.

### Filter Context Comparison

| Function | Behavior in This Exercise |
|---|---|
| CALCULATE | Modifies filter context for a measure |
| ALL | Removes date-table filters |
| DIVIDE | Safely calculates a ratio |
| ALLSELECTED | Calculates a visual total while retaining outside selections |
| ALLEXCEPT | Removes filters except explicitly preserved columns |

Select a weekday in the slicer and observe how the table measures change. A standard SUM follows both the month and weekday filters; the illustrative ALL measure removes them; ALLEXCEPT retains the month filter.

<img width="921" height="509" alt="image" src="https://github.com/user-attachments/assets/49c635d0-a156-4df2-b5fc-7bc87ec0b2ec" />

## Page 4: Logical & Date Functions

Five card visuals display logical and date calculations.

The following formulas demonstrate the named functions with simple illustrative conditions.

### 1. AND

**Verified measure name:** And Func

```dax
And Func =
AND(
    [Sum fun] > 0,
    [Count Fun] > 0
)
```

Returns TRUE only when both conditions are true.

### 2. OR

**Verified measure name:** OR Func

```dax
OR Func =
OR(
    [Sum fun] > 0,
    [Count Fun] = 0
)
```

Returns TRUE when at least one condition is true.

### 3. NOT

**Verified measure name:** Not Func

```dax
Not Func =
NOT([Count Fun] = 0)
```

Reverses a Boolean result.

### 4. IF

**Verified measure name:** If Fun

```dax
If Fun =
IF(
    [Count Fun] > 0,
    "Records Available",
    "No Records"
)
```

Returns different values based on whether a condition is satisfied.

### 5. DATEDIFF

**Verified measure name:** Datediff Fun

```dax
Datediff Fun =
DATEDIFF(
    MIN('Date Table'[Date]),
    MAX('Date Table'[Date]),
    DAY
)
```

Calculates the number of day boundaries between the minimum and maximum selected dates. The Date column is assumed to be the column created in the illustrative calendar.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/38c01147-cfb2-4462-8a31-57875fe2b544" />

## Page 5: Month-to-Date, Quarter-to-Date & Year-to-Date

**Visual type:** Table.

### Fields Used

- Date hierarchy: Year
- Sum of Profits
- Total MTD
- TOTAL QTD
- Total YTD

The Calender Table 1 table contains the Date and Profits fields referenced in the report.

### Base Profit Measure

```dax
Total Profits =
SUM('Calender Table 1'[Profits])
```

### 1. TOTALMTD

**Verified measure name:** Total MTD

```dax
Total MTD =
TOTALMTD(
    [Total Profits],
    'Calender Table 1'[Date]
)
```

**Purpose:** Accumulates profit from the start of the month through the last date in the current date context.

### 2. TOTALQTD

**Verified measure name:** TOTAL QTD

```dax
TOTAL QTD =
TOTALQTD(
    [Total Profits],
    'Calender Table 1'[Date]
)
```

**Purpose:** Accumulates profit from the start of the quarter through the last date in the current date context.

### 3. TOTALYTD

**Verified measure name:** Total YTD

```dax
Total YTD =
TOTALYTD(
    [Total Profits],
    'Calender Table 1'[Date]
)
```

**Purpose:** Accumulates profit from the start of the calendar year through the last date in the current date context.

### Time Intelligence Comparison

| Function | Period Start |
|---|---|
| TOTALMTD | First day of the month |
| TOTALQTD | First day of the quarter |
| TOTALYTD | First day of the year |

The visual groups by Year. MTD and QTD values at yearly granularity represent the relevant period ending at the last date in that year context; they are not annual totals.

<img width="823" height="483" alt="image" src="https://github.com/user-attachments/assets/c7d73043-2c9b-4f1a-9a32-5bf3eacd1266" />

## Page 6: Same Period Last Year

**Visual type:** Table and hierarchical date slicer.

### Table Fields

- Year
- Quarter
- Month
- Day
- TOTAL QTD
- SPLY Total QTD
- Total YTD
- SPLY Total YTD

### 1. Same Period Last Year – QTD

**Verified measure name:** SPLY Total QTD

```dax
SPLY Total QTD =
CALCULATE(
    [TOTAL QTD],
    SAMEPERIODLASTYEAR('Calender Table 1'[Date])
)
```

**Purpose:** Evaluates quarter-to-date profit in the corresponding previous-year date context.

### 2. Same Period Last Year – YTD

**Verified measure name:** SPLY Total YTD

```dax
SPLY Total YTD =
CALCULATE(
    [Total YTD],
    SAMEPERIODLASTYEAR('Calender Table 1'[Date])
)
```

**Purpose:** Evaluates year-to-date profit in the corresponding previous-year date context.

### Additional Recommended Measures

```dax
YTD Profit Change =
[Total YTD] - [SPLY Total YTD]
```

```dax
YTD Profit Growth % =
DIVIDE(
    [YTD Profit Change],
    [SPLY Total YTD]
)
```

These two measures are optional extensions, not confirmed original measures. Format the growth measure as a percentage.

### Date Slicer

The report includes a hierarchical slicer with:

- Year
- Quarter
- Month
- Day

The saved visual query includes 1 January selections for 2022, 2023, 2024 and 2025. This confirms a year-comparison exercise, not the full original calendar range.

### Time Intelligence Implementation Notes

- Use a unique, contiguous Date column suitable for time-intelligence functions.
- Mark the date table when required by the modeling approach.
- Verify that filters propagate to the profit values.
- Test previous-year calculations at individual date or contiguous period contexts. Non-contiguous multi-year selections can produce errors or unexpected results with classic date-column time intelligence.
- The original date-table data and numerical profit results were not available for independent verification.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/34b7ff39-24c5-4c6c-a128-065e0d39bbbc" />

## DAX Functions Demonstrated

| Category | Functions |
|---|---|
| Calendar Creation | CALENDAR, CALENDARAUTO, DATE |
| Date Attributes | YEAR, QUARTER, MONTH, DAY, WEEKDAY, FORMAT |
| Aggregation | SUM, MIN, MAX, AVERAGE, COUNT, PRODUCT |
| Iterators | SUMX, MINX, MAXX, AVERAGEX, COUNTX, PRODUCTX |
| Filter Context | CALCULATE, ALL, ALLSELECTED, ALLEXCEPT |
| Safe Arithmetic | DIVIDE |
| Logical Functions | AND, OR, NOT, IF |
| Date Difference | DATEDIFF |
| Time Intelligence | TOTALMTD, TOTALQTD, TOTALYTD, SAMEPERIODLASTYEAR |

The list includes both functions indicated by verified measure names and illustrative calendar-creation functions supplied for reproduction.

## Skills Demonstrated

- Calendar table creation
- Calculated columns and date hierarchies
- Organizing measures
- Row context and filter context
- Iterator functions
- Visual totals
- Measure-based percentage calculations
- Logical calculations
- Date calculations
- Time intelligence
- Previous-year comparisons
- Matrix, table, card and slicer visualizations
- DAX debugging and measure validation

## Project Structure

```text
Power-BI-DAX-Practice/
├── README.md
├── DAX-1-Creating Calendar Table.pbix
├── DAX-2-Measures Table.pbix
├── DAX-3&4-Measures Table.pbix
└── Screenshots/
    ├── 01_Calendar_Table.png
    ├── 02_Aggregation_Iterator_Cards.png
    ├── 03_Aggregation_Reference.png
    ├── 04_Filter_Context_Matrix.png
    ├── 05_Filter_Context_Measures.png
    ├── 06_Logical_Date_Functions.png
    ├── 07_Time_Intelligence.png
    └── 08_Same_Period_Last_Year.png
```

The screenshot filenames are placeholders. Replace illustrative DAX expressions with the original Power BI model definitions wherever exact documentation is required.

## Conclusion

This practice portfolio demonstrates how to build date dimensions, use basic and iterator functions, manipulate filter context and implement time-intelligence calculations using DAX in Power BI.

The three files provide a progressive learning experience that connects semantic modeling, DAX calculations and interactive visual validation.

---

**Author:** Preetham Chinthakindi

**Tools:** Power BI Desktop | DAX | Data Modeling | Time Intelligence
