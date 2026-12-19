# WhereDaFuq v1.0

<img src="assets/logo.png" alt="WhereDaFuq neon dollar-sign logo" width="150">

> Where da fuq did my money go?\
> Pay comes in, then the rent says hello.\
> Bills roll deep, little coffees stack high,\
> Now every dollar's got a flow you can spy.

**WhereDaFuq** is a free, local budget visualiser for the day your bank balance starts looking like a crime scene. Drop in your bank CSV, organise the chaos, and follow the money through an interactive Sankey diagram.

Payday hits. Bills pull up. Where da fuq did it go? Your CSV stays local. Your money, your business.

Dressed in midnight black, acid lime and hot pink, with a graffiti cash-flow logo. Your data gets the same respect as your drip.

![WhereDaFuq cash-flow dashboard with sample data](assets/preview.png)

## Drop the beat

**[Get straight into WhereDaFuq](https://evlpanda.github.io/WhereDaFuq/)** — live on GitHub Pages.

**[Download the v1.0 offline release](https://github.com/evlPanda/WhereDaFuq/releases/download/v1.0/WhereDaFuq.html)** — one file, fully loaded.

1. Open the live app, hit **Get offline copy**, or download this repo and open `index.html` in your browser. That's the whole install.
2. Hit **Run the demo** for a warm-up, or **Drop a bank CSV** to bring your own receipts.
3. Check the CSV columns. Pick the date, description and amount fields, or separate debit and credit columns.
4. Watch the cash flow. Click any category to see its merchants and transactions.
5. Sort, search and recategorise until every dollar knows where it belongs.

## The money moves

| Feature | What's it doing? |
| --- | --- |
| Cash flow | Shows money coming in, money going out and the difference. |
| Grouping rules | Match descriptions like `WOOLWORTHS \| COLES` and send them both to Groceries. |
| Transaction edits | Change one category or tick a whole crew of transactions and move them together. |
| Bring another CSV | Bring in another statement. Review overlapping transactions before adding the new ones. |
| Date filters | Pick your period and see what went down. |
| Sortable table | Click Date, Description, Category or Amount to change the order. |
| Light and dark mode | Light mode by default. Pick your look with the Theme control and the browser remembers your choice. |

Use exclusion rules for internal transfers or credit-card repayments when you have imported the underlying purchases. Nobody needs to pay the same bill twice in the chart.

When you add another CSV, keep the same account name for statements from the same account. A different account gets its own name. Overlap detection uses transaction IDs when present and otherwise matches date, description and amounts within the account. Identical-looking transactions within a statement retain their count.

## Save your bag

**Save project** writes your original CSVs, account mappings, grouping rules and manual category edits into a local JSON file. **Open saved project** brings your whole setup back. In supported browsers, choose your project folder on the first save and the browser remembers that location.

**Export categorised CSV** gives you the results for Excel, Numbers or whatever spreadsheet you're rolling with. It includes credits, debits, categories, merchants, exclusions and accounts.

GitHub Pages serves the app. Your CSVs are read and processed in your browser, your rules and category edits stay in local browser storage, and your saved projects and exports go to files on your device. The app has no server-side transaction storage or analytics. Download `index.html` for fully offline use.

Keep your real bank files, saved projects and private rule exports out of Git. The repo includes ignore patterns for those files.

## Under the hood

One HTML file with embedded JavaScript, CSS and the logo. Open it straight from disk and it comes fully dressed. Canvas draws the Sankey and everything runs in the browser. The app uses AUD and supports common bank CSV layouts, including separate debit and credit columns.

Give your money a map. Find out where da fuq it went.
