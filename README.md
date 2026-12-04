# Where the Curve Came From

A self-contained prototype for exploring the decisions and people behind a public-data trend. It pairs a scroll-driven chart with sourced policy milestones, public participation, costs and trade-offs, and the limits of what a time series can show.

## Run it

Clone the repository and open `index.html` in a modern browser. No build step, dependencies, API keys, or local server are required.

## Explore

- Compare renewable electricity generation shares for India, the United States, and the EU-27.
- Scroll through each story to reveal the chart progressively. Between annual observations, the chart interpolates visually; interpolated values are not new observations.
- Follow links to the data and policy sources, and switch between light and dark themes.
- Upload a CSV to build a story from your own annual series.

The built-in series use Our World in Data's electricity mix data, sourced from Ember:

- [India](https://ourworldindata.org/grapher/electricity-mix?tab=chart&time=2010..2024&country=IND&frequency=annual&metric=share_of_generation&source=renewables)
- [United States](https://ourworldindata.org/grapher/electricity-mix?tab=chart&time=2010..2024&country=USA&frequency=annual&metric=share_of_generation&source=renewables)
- [European Union (27 countries)](https://ourworldindata.org/grapher/electricity-mix?tab=chart&time=2010..2024&country=OWID_EU27&frequency=annual&metric=share_of_generation&source=renewables)

The measure is renewable electricity generation as a share of electricity generation, including hydropower. It is not installed capacity. EU renewable-energy targets often use total energy consumption as their denominator, which differs from this chart's measure. Policy events provide context, not proof of cause; consult the linked sources and the caveats in each story.

## Upload a CSV

The CSV must have `year` and `value` columns and at least two rows of data. Years must be unique, and both columns must contain numeric values. Additional columns are ignored.

```csv
year,value
2018,12.4
2019,13.1
2020,14.8
```

In the optional story-context form, add links and notes for the public data source, participation, and trade-offs. Policy timeline entries use one entry per line:

```text
year | decision | what changed | source URL
```

Uploaded data and context are user-provided and are not independently verified. A policy timeline beside a trend does not establish causation.

## Add a built-in dataset

Edit the inline JSON in the `<script id="dataset-data">` block in `index.html`. Add a dataset entry with its title, metric, unit, source name and URL, caveats, policy events, participation and trade-off context, evidence limits, and decision prompt. Add observations under `series`, each as `{ "year": 2020, "value": 12.4 }`, and use a unique key and unique years. The app computes the trend insights from the observations; keep policy and impact claims linked to their sources.
