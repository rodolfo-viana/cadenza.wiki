A **map** chart colors regions by their values: countries on a world or continent map, or the states and provinces of a country. The maps are built into Cadenza, so they work offline. (The numbers in these examples are rounded and only for illustration.)

## A world map from data

Download [coffee-countries.csv](files/coffee-countries.csv): one row per country, with its name and a value.

```csv
Country,Coffee (thousand tonnes)
Brazil,3400
Vietnam,1850
…
```

Open it in **Chart > From Data…** (see [[How to make a chart from a CSV file]]). When the labels are country names, **Map** is among the charts on the right: click it.

![A world map colored by coffee production, with the Map setting and the data grid marked](images/map-1-chart.png)

1. **Map** chooses the map: the **World**, a continent, or a country.
2. The data grid has one row per region: its name or code, and its value. The more, the darker the color; regions without a row stay gray. Names work in English and in Cadenza's other languages, and so do ISO codes (`BR`, `BRA`).

If a name isn't on the map, a note under the grid says which (for example, a country on a continent map that doesn't include it).

## A map of states or provinces

Choose a country in **Map** to color its states or provinces instead.

![A map of Brazil's states, with the Map setting and Add All Regions marked](images/map-2-country.png)

1. Here the map is **Brazil**, and the rows name its states.
2. **Add All Regions** adds a row for every region of the map that has none yet. Fill in the values you have and delete the rest.

To start a map from scratch, choose **Chart > Map** in the toolbar and edit the sample rows.

## Tips

- The color comes from the series color (**Color**, below the grid); the legend shows the range of values.
- Countries far from the mainland (such as overseas territories) are shown in small insets, so the map isn't mostly ocean.
- A map appears all at once when it builds; it can't build one region at a time.

## See also

- [[How to make a chart from a CSV file]]
- [[How to animate a chart]]
