These examples show all **19 chart types** available in Cadenza. Download the [editable chart gallery](files/chart-gallery.cadenza) to inspect the finished slides, or use the CSV recipes below to make the charts yourself. All values are **illustrative**, including the scores, prices and country figures; they are not research results or measured statistics.

## Load a recipe

Use **Chart > From Data… > Open File…**, choose a CSV, and leave **First row names the columns** enabled. Check the roles before choosing the chart. The gallery only offers chart types that fit the selected roles and values.

For ordinary tables, the first column is **Labels** and the following numerical columns are **Values**. The special cases are described below. Once inserted, the chart can be resized and edited in **Format**, or reopened with **Edit as CSV…**.

| Dataset | Charts to try | Column roles |
| --- | --- | --- |
| [coffee-sales.csv](files/coffee-sales.csv) | Column, stacked column, bar, stacked bar, line, area, stacked area, streamgraph, heatmap | Month → Labels; each drink → Values |
| [coffee-tasting.csv](files/coffee-tasting.csv) | Dot plot with supplied error-bar ends | Roast → Labels; Score → Values; Low → Lower end; High → Upper end |
| [coffee-menu-shares.csv](files/coffee-menu-shares.csv) | Pie, donut, treemap | Drink → Labels; Cups → Values |
| [tasting-panel-seats.csv](files/tasting-panel-seats.csv) | Parliament | Group → Labels; Seats → Values |
| [coffee-temperature.csv](files/coffee-temperature.csv) | Scatterplot | Temperature → Labels; Score → Values |
| [coffee-prices.csv](files/coffee-prices.csv) | Candlestick | Day → Labels; Open, High, Low, Close → Values, in that order |
| [coffee-flows.csv](files/coffee-flows.csv) | Sankey diagram | From → Labels; To → Groups; Value → Values |
| [coffee-network.csv](files/coffee-network.csv) | Network graph | From → Labels; To → Groups; Value → Values |
| [coffee-countries.csv](files/coffee-countries.csv) | Map | Country → Labels; Coffee → Values |

For the general import workflow, see [[How to make a chart from a CSV file]].

## Compare values

**Column** places the drink series side by side for each month. Use it when the individual values are the comparison you want readers to make.

![Column chart comparing Espresso, Latte and Cold brew for January through June](images/gallery-column.png)

**Stacked column** combines the series within each month. The full height shows the total; the segments show each drink's contribution. It requires at least two value series in Chart from Data.

![Stacked column chart showing monthly totals divided into three drinks](images/gallery-stacked-column.png)

**Bar** uses horizontal bars, which can give category names more room.

![Horizontal bar chart comparing the three drinks for each month](images/gallery-bar.png)

**Stacked bar** shows the same part-to-total relationship horizontally.

![Stacked horizontal bars showing monthly totals and contributions](images/gallery-stacked-bar.png)

**Dot plot** marks each value with a point. This example also shows the supplied lower and upper ends from `coffee-tasting.csv`. The example bounds are not calculated confidence intervals.

![Dot plot showing three roast scores with supplied lower and upper bounds](images/gallery-dot.png)

## Show change across an ordered sequence

The following examples use `coffee-sales.csv`. Keep its months in chronological order; the chart uses the order of the rows.

**Line** connects each drink's values, making its change over time easy to follow.

![Line chart showing Cold brew increasing and Latte generally declining across six months](images/gallery-line.png)

**Area** fills under the lines. Overlapping areas can hide each other, so use a line chart when comparing the individual trajectories is more useful than the filled shapes.

![Area chart with overlapping filled regions for the three drinks](images/gallery-area.png)

**Stacked area** accumulates the series so its outer edge shows the total.

![Stacked area chart showing the composition of monthly sales totals](images/gallery-stacked-area.png)

**Streamgraph** stacks the series around a moving baseline. It emphasizes changing composition; use an axis chart when readers need to compare exact heights from zero. Chart from Data requires at least two series, three rows, and nonnegative values with a positive total.

![Streamgraph showing changes in the relative sizes of the drink series](images/gallery-streamgraph.png)

## Show parts of a whole

These examples use `coffee-menu-shares.csv`: five drink categories and one column of nonnegative cup counts. The pie and donut choices need at least two rows and one value series with a positive total.

**Pie** divides a circle into portions. Keep the number of categories small enough to label clearly.

![Pie chart showing the five drinks as shares of 500 cups](images/gallery-pie.png)

**Donut** shows the same proportions with an open center.

![Donut chart showing the five drink shares](images/gallery-donut.png)

**Treemap** uses rectangle area for each value. One value column gives one rectangle per category; multiple value columns can form groups.

![Treemap showing Latte as the largest rectangle and Decaf as the smallest](images/gallery-treemap.png)

**Parliament** arranges whole-number counts as seats. The fictional tasting panel has 60 seats split across four groups. For this import option, values must be nonnegative integers, with a positive total no greater than 1,000.

![Parliament chart showing 60 illustrative tasting-panel seats in four groups](images/gallery-parliament.png)

## Show relationships and patterns

**Scatterplot** needs numerical X and Y values. In `coffee-temperature.csv`, set Temperature to **Labels** even though it contains numbers: Cadenza uses those numerical labels as X, and Score as Y. Add axis titles through Format. This fictional pattern does not establish that changing temperature causes a particular score.

![Scatterplot of five illustrative temperature and tasting-score pairs](images/gallery-scatter.png)

**Heatmap** colors the cells of a matrix. With `coffee-sales.csv`, months and drink series form that matrix. It needs at least two rows and two value series. Enable **Value labels** to include the numbers, as in this example.

![Heatmap with values printed in cells for six months and three drinks](images/gallery-heatmap.png)

## Draw flows and connections

Sankey diagrams and network graphs use a link list. Each row names the two ends of a connection and its value. Explicitly set **From → Labels**, **To → Groups**, and **Value → Values**; the automatic guess can swap the two text columns.

```csv
From,To,Value
Green beans,Roasting,100
Roasting,Retail,60
Roasting,Cafe,30
Roasting,Roasting loss,10
```

**Sankey diagram** uses ribbon widths to show quantities flowing between stages. Open `coffee-flows.csv`, assign the three roles above, and choose **Sankey diagram**. Use positive link values and at least two links. Keep the flows forward through stages and check that intermediate totals match the quantities you intend to show.

![Sankey diagram splitting 100 illustrative units into retail, cafe use and roasting loss](images/gallery-sankey.png)

After insertion, the inspector shows a **From / To / Value** grid. Edit a connection there or add another row. This example sends 100 units into Roasting and 100 out; it is a diagram of invented quantities, not a measured processing yield.

**Network graph** emphasizes connections between named nodes rather than a left-to-right process. Open `coffee-network.csv` with the same roles and choose **Network graph**. The example values indicate connection strength; thicker lines show stronger connections.

![Network graph connecting a farm, cooperative, roastery, cafe, shop and customers](images/gallery-network.png)

Node positions are laid out automatically. Moving the chart moves the whole object; the nodes are not separate slide shapes. Include a caption explaining what a connection and its value mean in your own data.

## Show ranges or geography

**Candlestick** needs four value columns in this exact order: **Open, High, Low, Close**. Use `coffee-prices.csv`, with Day as Labels and all four number columns as Values. Each row's High must be at least its opening and closing values, and Low must be no greater than either. Missing values prevent this recipe from being offered.

![Candlestick chart showing five days of illustrative opening, high, low and closing values](images/gallery-candlestick.png)

The body spans opening to closing; the thin line reaches the low and high. The colors distinguish rising and falling rows. These are invented prices solely for demonstrating the data format.

**Map** uses region names or codes and a value column. Open `coffee-countries.csv` and choose **Map**. Cadenza recognizes the country names and offers a world map; use **Format > Map** for other built-in maps.

![World map shading the countries listed in the illustrative coffee dataset](images/gallery-map.png)

Use [[How to make a map]] for state and province maps, unmatched names and region codes. For finishing any of these examples, continue with [[How to customize chart axes and labels]] or [[How to animate a chart]].
