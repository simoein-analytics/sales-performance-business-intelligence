# Country Group Logic

## Overview

An additional table named `Country Group` was created in Power BI to simplify country-level sales analysis and improve report readability.

The table contains three columns:

- `Country`: Country name.
- `Country Rank`: Country ranking based on sales.
- `Country Group`: Final display group assigned to each country.

## Grouping Method

Countries were ranked based on sales performance.

- The top 18 countries retain their individual names.
- Countries ranked below the top 18 are grouped under `Others`.

This approach reduces the number of categories displayed in country-level visuals while preserving the information about the remaining countries.

## Country Groups

| Country Group | Countries |
|---|---|
| Individual Groups | USA, Germany, Austria, Brazil, France, UK, Venezuela, Sweden, Canada, Ireland, Belgium, Switzerland, Denmark, Mexico, Finland, Spain, Italy, Portugal.|
| Others | Argentina, Norway, Poland |

## Tooltip Details

A DAX measure named `Others Countries` was created to display the names of countries included in the `Others` group.

The country names are separated by line breaks using `UNICHAR(10)`, allowing them to be displayed clearly in a report tooltip.

## Purpose

The main objectives of this approach are:

- Reduce visual clutter in country-level charts.
- Highlight the leading countries individually.
- Keep lower-ranked countries represented in the report.
- Provide additional country details through tooltips.

## Implementation

**Tool:** Power BI Desktop  
**Table:** `Country Group`  
**Related Measure:** `Others Countries`

