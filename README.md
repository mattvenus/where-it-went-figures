# where-it-went-figures

Reference figures for the **Where It Went** spending analyser.

The app downloads [`reference.json`](reference.json) from this repository about once a week when it opens, or when you press **Check now** in its Savings tab. The download is one-way: the app sends nothing about you or your statements.

The file contains only general, public UK figures:

| Figure | Source |
|---|---|
| Average monthly household spending by category | Office for National Statistics, *Family spending in the UK* |
| Energy price cap (typical yearly bill) | Ofgem |
| Average household size | Office for National Statistics, *Families and households in the UK* |

## Updating the figures

1. Edit `reference.json`.
2. Change the `"updated"` date to today (format `YYYY-MM-DD`). The app only replaces its figures with a file dated the same or later than the one it has.
3. Commit the change to the `main` branch.

Copies of the app pick up the new file at their next weekly check, or straight away with **Check now**. GitHub can take a few minutes to serve the new version.

### When figures change

- **Energy price cap:** every three months, on 1 January, 1 April, 1 July and 1 October. Ofgem announces each new level about five weeks before. Update `energy_price_cap` (`annual_typical`, `period`, `next_change`, `source`, `url`).
- **Household spending:** once a year, when the ONS publishes a new *Family spending in the UK* edition. Update `spending` (`period`, `source`, `url`, and the `monthly` figure in each category).

### Rules the app checks

The app rejects the file, and keeps its current figures, if:

- `schema` isn't `1`
- a monthly figure isn't between £0 and £10,000
- the household size isn't between 1 and 5
- the energy price cap isn't between £300 and £10,000

`app_categories` must use the app's category names, for example `"Groceries"` or `"Fuel & Car"`.
