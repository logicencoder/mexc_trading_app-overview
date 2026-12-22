# MEXC Trading App

![MEXC Trading App trading desk: bot panel with five modes, BTCUSDT chart, order book, deposits, balances of nine assets and the live trade tape (lab copy, invented data)](assets/mexc-trading-app-desktop-demo.png)

> **About the screenshots:** they come from a lab copy filled with invented account data, because the real data is private. The app itself is fully working and deployed: it runs on my own server with my own exchange account.

MEXC Trading App is a self-hosted web trading desk for one trader's own MEXC Spot account. One browser page shows a TradingView chart, the live order book and trade tape, balances, open orders and a trading panel for manual orders, next to a bot panel with five automation modes that place limit orders inside a price range the trader sets. Market data and account events arrive over MEXC's WebSocket streams, so the page updates without reloading. There is no public demo: it runs on the trader's own machine with their own exchange key.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI on Uvicorn, aiohttp for signed MEXC REST calls |
| Exchange feeds | MEXC Spot V3 WebSocket with protobuf frames: trades every 100 ms, order book 20 levels deep, private account, order and fill streams |
| Browser | One HTML page with plain JavaScript, Tailwind CSS, the TradingView chart widget, html2canvas for screen snapshots; nine WebSocket feeds from the server |
| Storage | SQLite for order, fill, funds and bot-log history; browser storage for layout, presets and bot profiles |

## Market view

The header holds the symbol search, buttons for favourite symbols and a live counter for each feed (trades, balances, orders, fills, notifications, order book, bot logs, status, API). Switching the symbol moves the trade and order book subscriptions to the new market, and order book messages still tagged with the previous symbol are dropped so the old market cannot overwrite the new one.

The order book shows up to 20 levels per side with price, quantity, value in USDT and running totals in coins and USDT, plus the spread. With **My orders** on, levels at the price of one of the trader's own open orders are highlighted. The trade tape lists each trade with time, price, amount, value and side, and the chart panel shows the TradingView chart of the selected symbol.

## Manual orders

![Trading desk scrolled down: execution range, Mode 1 controls and bot status on the left, 26 open buy and sell orders with cancel and edit buttons in the middle, trade tape on the right (lab copy, invented data)](assets/mexc-trading-app-open-orders.png)

<img src="assets/mexc-trading-app-trading-panel.png" width="420" alt="Trading Panel set to Buy and Market: quantity field with 25, 50, 75 and 100 percent buttons, amount in USDT with the same percent buttons and fixed 25, 50, 100 and 250 dollar buttons, Buy button">

The Trading Panel places limit and market orders, buy or sell. The 25, 50, 75 and 100 percent buttons fill the quantity from the free balance of the coin being spent; the 25, 50, 100 and 250 dollar buttons fill a USDT amount, or for a limit order convert it to a quantity at the entered price. A market order given in USDT is sent as a quote amount, and one below the symbol's minimum order value is refused before it reaches the exchange.

![Trading desk with the panels in another order: trading panel with a limit sell, latency table, chart, order history with filled and cancelled orders, funds and balances (lab copy, invented data)](assets/mexc-trading-app-order-history.png)

The Activity panel lists open orders, order history and bot logs. Each open order has a cancel button and an edit button: edit loads the order into the Trading Panel, and saving it cancels the old order and places the new one. The balances table shows available, locked and total amounts per asset and can be hidden.

## Bot modes

Every mode trades one symbol on one side (buy or sell) and only inside the minimum and maximum price of the execution range. Size can be capped per order and in total, in coins or in USDT; when the total is reached the bot stops placing orders and cancels the one it has open. An optional random amount picks each order size between a minimum and a maximum, and **Dry Run** writes the orders to the bot log instead of sending them.

**Mode 1: Instant Execution** watches the order book. When a level on the opposite side (asks for a buy, bids for a sell) is inside the range, it trades against it, at most once per second and only when no earlier bot order is still pending. The execution style decides how:

- **TAKE** sends an immediate-or-cancel limit order at that level's price, so nothing is left resting.
- **PING** places a normal limit order, holds it for the ping hold time (0 to 60,000 ms) and then cancels whatever has not filled.
- **50/50** alternates between TAKE and PING; **RANDOM** picks one of the two for every order.

<img src="assets/mexc-trading-app-mode1-styles.png" width="420" alt="Mode 1 controls: execution style buttons TAKE, PING, 50/50 and RANDOM, ping hold in milliseconds and minimum order value in USDT">

**Mode 2: Grid Limit Orders** keeps one limit order on the book: a buy at the minimum price, a sell at the maximum, or a random price inside the range when **Random Price** is on. Every 3 seconds it checks the order, and when it has been filled, cancelled or has expired it places the next one.

**Mode 3: Step Re-entry Ladder** places one limit order at the start price. After each full fill it moves the next order by the step percentage, lower or higher, measured from the last fill or from the start price. It stops at an optional stop price, or keeps going until the budget or the balance runs out.

![Mode 3 ladder running as a dry run: start price, step percent and stop settings, 148 executions, the settings summary and the bot log with placed and filled orders (lab copy, invented data)](assets/mexc-trading-app-bot-running.png)

**Mode 4: Front of Book** keeps one limit order at the best bid (buy) or best ask (sell). Every poll interval (2 seconds by default) it reads the top of the book and, when its order is one tick or more away from the target, cancels it and quotes again. With **Re-quote when displaced** on, the target is the set number of jump ticks in front of the best price; with it off, the order joins the best price.

<img src="assets/mexc-trading-app-mode4-front-of-book.png" width="420" alt="Mode 4 controls: re-quote when displaced switch, poll seconds and jump ticks">

**Mode 5: Scheduled Exact** places one limit order at an exact price at a set time of day (HH:MM:SS); a time already past today means tomorrow. Quantity 0 lets the bot size the order from the limits above. With the jump option on, the order is moved in front of the best price just before it is sent.

<img src="assets/mexc-trading-app-mode5-scheduled.png" width="420" alt="Mode 5 controls: side, unit and countdown cards, time in HH:MM:SS, exact price, exact quantity where 0 means automatic, and the jump one tick option">

The Bot Settings Summary lists the active configuration before start, and the status card counts executions and traded volume. Bot settings can be saved as named presets and loaded again.

## Multi Bots

![Multi Bots workspace with bot profiles for several markets, each with executions, volume, value, open orders, its last log lines and start and stop buttons (lab copy, invented data)](assets/mexc-trading-app-multi-bots.png)

The Multi Bots workspace stores bot profiles with a name, a symbol, a mode and a note. Each profile is started and stopped on its own and runs as a separate bot on the server, so several modes or symbols can run at the same time.

## Funds and history

![Funds History workspace: deposits and withdrawals with asset, status, amount, network, transaction and time, filters by type and asset (lab copy, invented data)](assets/mexc-trading-app-funds-history.png)

The Funds panel shows deposits and withdrawals as they arrive, with network, confirmations and status, and keeps a confirmed deposit visible for a set number of seconds. The Funds History workspace lists all deposits and withdrawals with asset, status, amount, network, transaction and time, filtered by type and asset. Orders, fills, funds and bot logs are written to SQLite, so the history is still there after a restart.

## Layout and notifications

![Settings drawer over the trading desk: row counts, panel heights, notification chips, timestamps and coin search width (lab copy, invented data)](assets/mexc-trading-app-settings.png)

Panels can be dragged into a new order, resized and collapsed, and Settings sets the number of trade rows and the height of the trade tape, order book, chart, activity and funds panels. **Save Layout** keeps the arrangement in the browser, **Reset Layout** returns to the default, and **Snapshot UI** downloads the current screen as a PNG image. The notification bar shows alerts, bot events and funds movements as chips; the settings choose how many chips are shown, how long they stay and whether they carry a timestamp. Routine connection messages are kept out of the bar and stay in the bot log.

## Diagnostics

![System Stats workspace: message count of each feed, API state, stale feeds, average feed age and the last data of each feed (lab copy, invented data)](assets/mexc-trading-app-system-stats.png)

![Debug Logs workspace: counters for total, client, warnings, errors and order traces above a live list of events with source, level, kind and message (lab copy, invented data)](assets/mexc-trading-app-debug-logs.png)

System Stats shows the message count of every feed, the API state, the number of stale feeds (no data for 15 seconds) and the average feed age. Debug Logs is a live stream of browser, server and bot events, filtered by level, kind (orders, balances, bot, order book, funds, WebSocket, performance, UI) and source, with a search by trace ID or order ID. The Performance panel shows the bot's latency measurements.

---

Private code: [mexc_trading_app](https://github.com/logicencoder/mexc_trading_app)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
