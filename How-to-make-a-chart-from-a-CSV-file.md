Cadenza can turn a table of numbers into a chart: open a CSV file or paste cells from a spreadsheet, and it shows every chart the data can make. To follow along, download [coffee-sales.csv](files/coffee-sales.csv). The examples use illustrative values, not measured sales or tasting results:

```csv
Month,Espresso,Latte,Cold brew
Jan,420,610,95
Feb,390,580,110
…
```

## 1. Open Chart from Data

![The Chart menu, with From Data marked](images/csv-1-menu.png)

1. In the toolbar, click **Chart** and choose **From Data…**.

## 2. Give it your data

![The Chart from Data dialog, with the data, the column roles and the chart gallery marked](images/csv-2-dialog.png)

1. Click **Open File…** to read a CSV (or TSV, or text) file, or paste cells copied from a spreadsheet into the box. Commas, semicolons and tabs all work as separators. For decimal commas (`3,5`), separate cells with semicolons or tabs; comma-separated data uses a decimal point.
2. Cadenza guesses what each column is: here, the months are **Labels** and each drink is a column of **Values**, which becomes a series. Change a column's role in its menu, or set it to **Ignore** to leave it out. If the first row isn't column names, or the series run across rows instead of down columns, use the two switches above.
3. Every chart the data can make appears on the right, drawn with your numbers. Click one to insert it on the current slide.

> **Tip:** data in "long" form, with one row per value and a column that says which series it belongs to (`Month, Drink, Sales`), works too: set that column to **Groups**, and each group becomes a series. If the labels are country names, a world **Map** is among the choices.

## 3. Adjust the chart

![The inserted line chart, with its data grid and Edit as CSV marked](images/csv-3-chart.png)

The chart is a normal object: move and resize it like any other. With it selected, the **Format** inspector shows:

1. The **data grid**, where you can change any value, rename series and labels, and add or delete rows and series.
2. **Edit as CSV…**, which reopens Chart from Data with the chart's data: paste new data, or click another chart type to switch.

Further down are the series colors and point shapes, axis titles and ends, value labels, the legend, grid lines and reference lines (a dashed line at a value, such as a target).

## Error bars

Columns can also hold the uncertainty of each value. Download [coffee-tasting.csv](files/coffee-tasting.csv):

```csv
Roast,Score,Low,High
Light,7.8,7.1,8.4
…
```

These bounds demonstrate the column roles; they are not calculated confidence intervals. Cadenza plots the bounds or error amounts you supply.

![Chart from Data with the Low and High columns set as error bar ends](images/csv-4-errors-dialog.png)

1. Columns named `Low` and `High` (or `Lower`, `Upper`, `Min`, `Max` and similar) are recognized as the **Lower end** and **Upper end** of each bar. Other roles give the error as an amount instead: **± error** for the same amount both ways, **− error** and **+ error** for different amounts.
2. Choose a chart that shows error bars: column, bar, line or dot plot.

![A column chart with error bars](images/csv-5-errors-chart.png)

## See also

- [[Chart gallery and data recipes]]: sample data and finished examples for all chart types
- [[How to customize chart axes and labels]]: scales, units, legends and reference lines
- [[How to animate a chart]]: make its series appear one at a time
- [[How to make a map]]
