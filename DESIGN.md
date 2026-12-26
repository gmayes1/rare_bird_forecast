---
version: alpha
name: Rare Bird Forecast
description: "Cloud jobs and a JSON API for rare bird predictions. It has no interface."
---

# Rare Bird Forecast design

This is a set of cloud jobs and a JSON API. It has no screens.

This file takes Apple's [Human Interface Guidelines: Layout](https://developer.apple.com/design/human-interface-guidelines/layout), as revised on 9 September 2026, and settles what it means for a JSON API that a screen will show. Read it before changing anything people see. If it and Apple's page disagree, Apple's page wins: fix this file in the same change.

## The API

The response is the interface, so design it for the screens that will show it.

- Keep field names and units stable. `rarity_prob` is a probability from 0 to 1, and `elevation_m` is in meters.
- Send values, not formatted text. The app formats them for the person's language and text size.
- Optional values are `null`, never an empty string or zero, so a screen can leave the row out.
- "No predictions" is a normal result for a screen to explain. Its message should be plain enough to show.

## Before you finish

1. Call `/predictions` for a species with results and one without.
2. Check that a small screen could show the first result without needing the rest.

## The screen this data is for

The response is already in the order a screen needs: most likely place first.

| Field | On a small screen | On a wide one |
|---|---|---|
| `species`, `month` | The title. They are what the person asked | The same, above the map |
| `rarity_prob` | First in each row, as a percentage in words and digits | Also the map's color, with a pattern for low values |
| `lat`, `lon` | A place name, never raw numbers | A point on the map |
| `elevation_m` | Second line, in the person's own units | The same |
| `habitat_type` | Second line. Left out when `null` | The same |

1. **Compact width:** a list, with the map behind one button. **Regular width:** the list on the leading side and the map filling the rest.
2. The map runs to every edge. Month and species controls float over it on Liquid Glass.
3. A 404 means no predictions. Show it as an answer in the list's place, with the month still changeable, not as an error.
4. There can be 1,000 results. Show the first ten and let people ask for more.

Then replace this section with the real screens and their known gaps.

## Known gaps

- The response has no measure of uncertainty and no date for when the model last ran, and a screen should show both.
