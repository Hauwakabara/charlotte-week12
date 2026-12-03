# Class Energy EDA - Day 4

## What is this?
Exploratory Data Analysis (EDA) of oil production for 4 wells over 30 days.

Notebook: `Class_Energy_EDA_STARTER.ipynb`

## Data
- File: `Class_Energy_EDA_STARTER.ipynb` (data loaded inside notebook)
- Date range: 2026-02-01 to 2026-03-02 (30 days)
- Wells: W-ALPHA, W-BRAVO, W-CHARLIE, W-DELTA

## Grain
1 row = 1 well per day.
120 rows = 4 wells x 30 days. No duplicates, no missing values.

## Key Findings (Cautious Summary)
- Operating status: RUN 116, DOWN 4 (BRAVO 2, DELTA 2)
- W-ALPHA: Highest oil (847.7 bpd on RUN days) but declining over time.
- W-BRAVO: 687.0 bpd on RUN days (654.0 if DOWN days included - shows why we use RUN-only).
- W-CHARLIE: Most stable, ~484 bpd, no DOWN days.
- W-DELTA: Lowest oil + highest water (352 bpd) + 2 DOWN days - needs investigation.
- Choke is similar for all wells (~48%), so choke does not explain DELTA being low.

## How to run
1. Open the notebook in VS Code
2. Run all cells top to bottom
3. Charts show oil trend per well

## Lesson learned
Using RUN-only averages avoids DOWN-day 0s dragging averages down.