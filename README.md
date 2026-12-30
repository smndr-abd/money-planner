# Money Planner

A personal finance web app for tracking earnings, spending and savings goals month by month. It is a single `index.html` file with no server or build step.

# Created by Samandar Abdujabbar

## Features

- **Monthly summary:** how much is left after spending and savings
- **Earnings and expenses:** add, edit and delete; expenses can repeat every month
- **Savings goals:** set a monthly amount or a deadline, and include money already saved
- **Yearly overview:** chart and table for all twelve months
- **Reports:** save the selected month as PDF or Word (`.docx`)
- **Backup:** copy your data as text and restore it later
- **Currencies:** KRW, USD and UZS labels (amounts are not converted)

## Tech stack

HTML, CSS and vanilla JavaScript. Data is stored in the browser's `localStorage`. Word export uses [docx](https://www.npmjs.com/package/docx) 8.5.0 from jsDelivr.

## Run locally

With VS Code:

1. Open the project folder.
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.

Or with Python:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## How to use

1. Choose a month at the top (format `YYYY-MM`).
2. Add your earnings and expenses.
3. Add savings goals. A goal starts in the month selected when you add it.
4. Tick a goal once you have set the money aside. Past months left unticked count as zero.

## Limitations

- Data stays in one browser at one address, with no login or syncing.
- Clearing browser data erases your entries, so keep a backup.
- Word export needs an internet connection.