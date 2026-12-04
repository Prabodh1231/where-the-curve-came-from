# Where the Curve Came From

## The prototype's purpose

Public charts show what changed. They rarely show the journey behind the line: which decisions shaped it, how people took part, who benefited or carried costs, and what happened to communities and the environment.

This prototype explores a way to tell that fuller story. It connects a public time series to source-linked policy decisions, public participation, impacts and trade-offs, while making gaps in the evidence visible. The aim is to help people investigate how today's outcome came about—not to imply that a policy caused a change just because its date appears beside the trend.

## The story experience

The reader follows the measure through time, encounters decisions and evidence along the way, considers who is affected and what the chart leaves out, then reflects on what should happen next. A user can also bring a CSV and add sources and context, so the story can start from another public measure.

This is an experience prototype, not yet a complete public-data discovery platform. Its built-in renewable-electricity examples demonstrate the format; the context is curated, and context for uploaded data is supplied by the user. It does not automatically find policies, verify claims, measure social or environmental impacts, or prove causation. Those limits are part of what the prototype is meant to surface.

## Try it

Open `index.html` in a modern browser. No build step, dependencies, API keys, or local server are required.

Upload a CSV with `year` and `value` columns and at least two observations:

```csv
year,value
2018,12.4
2019,13.1
2020,14.8
```

In the optional story-context form, add links and notes for the data source, public participation, and trade-offs. Policy timeline entries use one entry per line:

```text
year | decision | what changed | source URL
```

Years must be unique and values numeric. Uploaded data and context are not independently verified. Policy events alongside a trend are context, not proof of cause.

## Example data

The built-in examples compare renewable electricity generation shares for India, the United States, and the EU-27. They use Our World in Data's electricity mix data, sourced from Ember:

- [India](https://ourworldindata.org/grapher/electricity-mix?tab=chart&time=2010..2024&country=IND&frequency=annual&metric=share_of_generation&source=renewables)
- [United States](https://ourworldindata.org/grapher/electricity-mix?tab=chart&time=2010..2024&country=USA&frequency=annual&metric=share_of_generation&source=renewables)
- [European Union (27 countries)](https://ourworldindata.org/grapher/electricity-mix?tab=chart&time=2010..2024&country=OWID_EU27&frequency=annual&metric=share_of_generation&source=renewables)

The measure includes hydropower and is not installed capacity. EU renewable-energy targets often use total energy consumption as their denominator, which differs from this chart's measure. The chart interpolates visually between annual observations; interpolated values are not new observations.

## Extend the prototype

To add a built-in dataset, edit the inline JSON in the `<script id="dataset-data">` block in `index.html`. Provide a unique key, descriptive metric and units, source name and URL, caveats, sourced policy and people/impact context, evidence limits, and a decision prompt. Put observations in `series` as `{ "year": 2020, "value": 12.4 }` and keep years unique. The app computes the trend insights from the observations; story claims and context should remain tied to evidence.
