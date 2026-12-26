# BodyComp Tracker

A simple web app for tracking weekly body composition and health metrics:
weight, sleep (duration, score, deep sleep, time in bed, efficiency, HRV,
resting heart rate), macros, calories vs. goal, and steps.

It runs entirely in your browser and is hosted on GitHub Pages. There's no
login, no account and no server: your entries are saved in your own browser.

## Running it

Open the GitHub Pages site. There's nothing to install.

To try changes on your computer first, open `docs/index.html` in a browser.
Entries you add there are separate from the ones on the live site. You need an
internet connection, because the chart and CSV libraries load from a CDN.

## Using it

- **Log an entry** — fill in whatever metrics you have for a date and click
  _Save entry_. Leave anything blank you don't have; it just won't show up
  on that day's charts. If you leave sleep efficiency blank, it's worked out
  from sleep and time in bed.
- **Editing** — click _Edit_ on a row in the History table to load it back
  into the form, change values, and save again.
- **Import a CSV** — use _Download CSV template_ to get the expected column
  layout, fill it in (or export from whatever app you're currently using),
  then _Upload CSV_. Rows are matched by date, so importing the same file
  twice just updates existing entries instead of duplicating them. Metrics
  whose columns aren't in the file are left as they were.
- **Export** — _Export all data as CSV_ downloads all the entries saved in
  this browser, e.g. for a backup.

## Your data

Entries are saved in your browser's local storage on your device. They are never
uploaded, so nobody else who uses the site can see them. This also means:

- **Entries don't sync.** Each browser and device has its own. To move them,
  export a CSV from one and import it into the other.
- **Entries can be lost.** Clearing the browser's site data deletes them, private
  windows don't keep them, and some browsers remove them if you don't visit for
  a while. Export a CSV regularly as a backup.

## Publishing changes

The site is the `docs/` folder: `index.html`, `style.css` and `app.js`. There's
no build step. With GitHub Pages set to publish from `main` and `/docs`, pushing
to `main` updates the live site, usually within a few minutes.
