A chart can build on the slide one piece at a time: first its axes, then each series (or each slice of a pie) with every click. It's a good way to tell the story behind the numbers.

![A line chart building one series per click during the show](images/animchart-2-show.gif)

## Steps

You need a chart on the slide: see [[How to make a chart from a CSV file]].

![The Animate inspector for a chart, with the tab, Build in, Delivery and the Build Order marked](images/animchart-1-build.png)

1. Select the chart and open the **Animate** tab of the inspector.
2. Choose a **Build in** effect. **Wipe from left** suits line and area charts; **Appear (fade)** and **Fade up** suit columns and bars.
3. Set **Delivery** to **By series**. The hint below says what happens: here, the chart appears at step 1 (its axes and legend), then one series per step until step 4.
4. The **Build Order** list shows every build on the slide, with the steps each one takes. Use its arrows to play the chart earlier or later than other objects.

Press **Shift+F5** to play from the current slide (or **Play** in the toolbar), and click or press → to bring in each series.

## What each chart builds by

The **Delivery** option names the unit for the chart type:

| Chart | One step per |
| --- | --- |
| Column, bar, line, dot plot, area (stacked or not), streamgraph | series |
| Scatterplot | group of points |
| Heatmap | column |
| Pie, donut | slice |
| Treemap | rectangle (with one column of values) or group (with several) |
| Parliament | party |
| Sankey diagram | column of nodes |
| Network graph | node |

Maps and candlestick charts appear all at once.

## Tips

- To hide the chart later, choose **Build out > Fade out** and the step it happens at. Choose **Dim** to leave it visible at reduced opacity.
- Objects with the same step appear together. Give a caption the same step as one of the series to explain it as it appears.
- A chart's steps move along when you change its delivery: if they would overlap other builds, Cadenza renumbers the slide's builds for you.

## See also

- [[How to build a slide step by step]]
- [[How to make a chart from a CSV file]]
