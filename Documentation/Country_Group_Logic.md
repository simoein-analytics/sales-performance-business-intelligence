# Country Group Logic

## Overview

The `Country Group` table is an additional table created in the Power BI data model to simplify country-level analysis and improve report readability.

It groups countries based on their assigned ranking.

## Grouping Rules

The table contains three columns:

- `Country`: Country name.
- `Country Rank`: Assigned ranking of the country.
- `Country Group`: Final grouping used in report visuals.

The grouping logic is:

- Countries ranked from 1 to 18 retain their individual country names as their group.
- Countries ranked below 18 are assigned to the `Others` group.

## Country Group Mapping

| Country | Rank | Country Group |
|---|---:|---|
| USA | 1 | USA |
| Germany | 2 | Germany |
| Austria | 3 | Austria |
| Brazil | 4 | Brazil |
| France | 5 | France |
| UK | 6 | UK |
| Venezuela | 7 | Venezuela |
| Sweden | 8 | Sweden |
| Canada | 9 | Canada |
| Ireland | 10 | Ireland |
| Belgium | 11 | Belgium |
| Denmark | 12 | Denmark |
| Switzerland | 13 | Switzerland |
| Mexico | 14 | Mexico |
| Finland | 15 | Finland |
| Spain | 16 | Spain |
| Italy | 17 | Italy |
| Portugal | 18 | Portugal |
| Argentina | 19 | Others |
| Norway | 20 | Others |
| Poland | 21 | Others |

## Purpose

This grouping approach reduces the number of individual country categories displayed in report visuals.

It helps users focus on the main countries while keeping the remaining countries available under a single `Others` category.

## Additional Measure

The `Others Countries` measure returns the names of countries assigned to the `Others` group.

It uses line breaks to display the country names separately, making it suitable for tooltip information.

## Important Note

The documentation describes the current country-to-group mapping in the Power BI model. It does not claim that country rankings or group assignments are automatically recalculated when the underlying sales data is refreshed.

