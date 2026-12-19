# Splitwise — Offline Expense Splitter

A small, single-page group expense splitter built with vanilla HTML, CSS, and JavaScript.

## Run

Open `index.html` in a modern browser. No build step or server is required. Expense and group data is stored in that browser's `localStorage` under `splitwise-offline-v1`.

## Features

- Add expenses and split them evenly among group members.
- Greedy debt simplification matches the largest debtor with the largest creditor to produce a short settlement list.
- Edit group name and members.
- Share the trip summary using the Web Share API, or download a summary card as PNG. If sharing is unavailable, the app copies a WhatsApp-ready text summary.
- Summary-card image export uses `html2canvas` when its CDN script is reachable; text sharing and expense tracking work without it.

All state is local to the browser. The starter trip is sample data; edit its members or add your own expenses to get started.
