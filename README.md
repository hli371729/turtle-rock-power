# ⚡ Turtle Rock Power

Live electricity-price status for **Turtle Rock, Irvine, CA** (SCE territory, ZIP 92603/92612).

Residential electricity here is billed on Southern California Edison **time-of-use** schedules — the price changes by hour, season, and day type, not minute-to-minute. This site computes the live rate period entirely client-side from the published 2026 schedules using the real Pacific-time clock, so it's always current with zero backend.

## Features

- Live current price (¢/kWh) and rate period (On-Peak / Mid-Peak / Off-Peak / Super Off-Peak), theme-colored by period
- Countdown to the next rate change and what it changes to
- Today's 24-hour rate timeline with a live NOW marker
- Next-24-hours price bar chart
- Plan toggle: **TOU-D-4-9PM** (default) and **TOU-D-5-8PM**
- Summer (Jun–Sep) / winter seasons, weekend rules, and SCE observed holidays (computed, no hardcoded dates)
- Baseline-credit and appliance-cost context cards; OCPA generation note for Irvine

## Stack

Single static `index.html` — vanilla JS, no dependencies, no build step. Timezone math via `Intl.DateTimeFormat` with `America/Los_Angeles`, so it renders correctly for viewers anywhere.

## Rate data

SCE 2026 residential TOU schedules (before baseline credit; taxes/adders excluded). Sources: [SCE rate plans](https://www.sce.com/save-money/rates-financing/residential-rate-plans/time-of-use-plans), [OCPA rates](https://www.ocpower.org/residential-rates/). Update the `PLANS` table in `index.html` when SCE revises rates.

Informational only — check your bill for your exact plan and rates.
