---
version: alpha
name: Rare Bird Forecast
description: "Cloud jobs and a JSON API for rare bird predictions. It has no interface."
---

# Rare Bird Forecast design

This is a set of cloud jobs and a JSON API. It has no screens.

Layout follows Apple's [Human Interface Guidelines: Layout](https://developer.apple.com/design/human-interface-guidelines/layout), as revised on 9 September 2026. Read this file before changing anything people see. If it and Apple's page disagree, Apple's page wins: fix this file in the same change.

## The API

The response is the interface, so design it for the screens that will show it.

- Keep field names and units stable. `rarity_prob` is a probability from 0 to 1, and `elevation_m` is in meters.
- Send values, not formatted text. The app formats them for the person's language and text size.
- Optional values are `null`, never an empty string or zero, so a screen can leave the row out.
- "No predictions" is a normal result for a screen to explain. Its message should be plain enough to show.

## Before you finish

1. Call `/predictions` for a species with results and one without.
2. Check that a small screen could show the first result without needing the rest.

## If this gets a window or a screen

A forecast map would be the likely first case. The map fills the screen, the species and month come first, and each value has its uncertainty beside it.

Follow the Layout page in full. The rules that shape a first version:

- Start from system structures, such as `NavigationSplitView`, `TabView` or a `Form`.
- Put the most important thing at the top, on the leading edge.
- Choose layouts from size classes and available space, never from the device model or orientation.
- Stay inside the safe areas. Only backgrounds run past them.
- Use text styles so text follows Dynamic Type, and let rows stack as it grows.
- Set controls apart from content with Liquid Glass and scroll edge effects, not solid bars.
- On the Mac, keep controls and critical information away from the bottom of the window.

Then replace this section with the real design: colors, type, spacing, components and known gaps.
