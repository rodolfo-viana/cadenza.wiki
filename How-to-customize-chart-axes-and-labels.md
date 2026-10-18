A chart should make its units, scale and main comparison clear. This guide adds axis titles and a target line to the coffee-sales example, then adjusts its legend and point shapes.

## Start with an editable chart

Open [coffee-sales.csv](files/coffee-sales.csv) through **Chart > From Data…** and choose **Line**. See [[How to make a chart from a CSV file]] for the import steps. Select the inserted chart and open **Format**.

The Chart section contains the data grid first; scroll down inside the inspector to reach the formatting controls.

![The coffee-sales line chart with its series colors and point-shape controls marked](images/chart-format-1-series.png)

1. Rename each series in the data grid so the legend is meaningful.
2. Choose its color below the grid. For this example, give Espresso a **Circle**, Latte a **Square**, and Cold brew a **Triangle** using **Point shape**.
3. Turn **Legend** on. Leave **Value labels** off while comparing several lines; showing every number can crowd the chart.

Point shapes are available for line, dot and scatter charts. The controls shown change with the chart type.

## Set the scale and units

Scroll further down to the axis controls. These change the chart's numerical scale, not the values in its data grid.

![The line chart with the axis range, axis titles and reference-line controls marked](images/chart-format-2-axes.png)

1. Under **Y axis**, set **Min** to `0` and **Max** to `700`. Clear either field to restore **Auto** for that end.
2. Set **X-axis title** to `Month` and **Y-axis title** to `Cups sold`.
3. Click **Add Reference Line**, set its value to `500`, and enter `Target` as its label. Use the **×** beside a reference line to remove it.

For horizontal bar charts, **X axis** holds the numerical limits. These are value-axis limits; scatterplots do not have a separate pair of editable X-axis limits here.

Keep all values and error bars you intend to show inside the chosen range. When comparing similar charts on different slides, use the same limits. For bars and columns, a zero baseline keeps their lengths proportional to their values.

## Make labels readable

Use **Text size** and **Text color** for the chart's labels. **Grid lines** can help readers compare positions, while **Value labels** put numbers directly on supported chart types. Resize the chart if its legend, labels or axis titles need more space.

Check the slide with **Shift+F5** at the size your audience will see. A label that fits in the editor may still be too small on a projector or in a video call.

## Show uncertainty when your data provides it

Column, bar, line and dot charts support error bars, including the stacked column and bar variants. Use **Error bars** to choose symmetric amounts, separate negative and positive amounts, or lower and upper ends; then fill the additional grid columns.

Cadenza draws supplied bounds; it does not calculate confidence intervals or standard deviations. Explain what the bounds mean in a caption. The [coffee-tasting.csv](files/coffee-tasting.csv) example in [[How to make a chart from a CSV file]] demonstrates lower and upper ends with illustrative numbers.

For other chart types and matching datasets, see [[Chart gallery and data recipes]]. To reveal the series as you speak, follow [[How to animate a chart]].
