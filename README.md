# MEXC Trading App

![MEXC Trading App trading desk: bot panel with five modes, BTCUSDT chart, order book, deposits, balances of nine assets and the live trade tape (lab copy, invented data)](assets/mexc-trading-app-desktop-demo.png)

Building my own trading interface with bots, completely from the ground up, was a dream of mine for many years. I wanted full control over how I trade, with manual trading and automation in one workstation that I understand to the last detail.

MEXC Trading App is that desk, for my own MEXC Spot account. On one page I have a TradingView chart, the live order book and trades, my balances and open orders, and a panel for buying and selling by hand. Next to it is the bot panel with five modes, which place limit orders inside the price range I give them. Everything moves live, without reloading the page. There is no public demo.

> **About the screenshots:** they come from a lab copy filled with invented account data, because the real data is private. The app itself is fully working and deployed: it runs on my own server with my own exchange account.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI on Uvicorn, aiohttp |
| Exchange feeds | MEXC Spot WebSocket: trades, order book, account, orders and fills |
| Browser | One HTML page with plain JavaScript, Tailwind CSS, the TradingView chart widget, html2canvas for screen snapshots; WebSocket |
| Storage | SQLite for order, fill, funds and bot-log history; browser storage for layout, presets and bot profiles |

## Market view

At the top you search for a symbol or click one of your favourites, and the whole desk moves to that market. There is also a live counter for every feed: trades, balances, orders, fills, notifications, order book, bot logs, status and API.

The order book has up to 20 levels on each side, with price, quantity, value in USDT and running totals in coins and USDT, and the spread. Switch on **My orders** and the levels where your own orders are waiting light up. The trades run beside it with time, price, amount, value and side, and the chart is TradingView for the chosen symbol.

## Manual orders

![Trading desk scrolled down: execution range, Mode 1 controls and bot status on the left, 26 open buy and sell orders with cancel and edit buttons in the middle, trade tape on the right (lab copy, invented data)](assets/mexc-trading-app-open-orders.png)

<img src="assets/mexc-trading-app-trading-panel.png" width="420" alt="Trading Panel set to Buy and Market: quantity field with 25, 50, 75 and 100 percent buttons, amount in USDT with the same percent buttons and fixed 25, 50, 100 and 250 dollar buttons, Buy button">

In the Trading Panel you buy or sell by hand, with a limit or a market order. You do not have to count in your head: the buttons for 25, 50, 75 and 100 percent take a part of what you have free, and those for 25, 50, 100 and 250 dollars put in an amount in USDT, or turn it into a quantity at your price when it is a limit order. A market order in USDT is sent as an amount to spend. If it is smaller than the market allows, the app stops it before it gets to the exchange.

![Trading desk with the panels in another order: trading panel with a limit sell, latency table, chart, order history with filled and cancelled orders, funds and balances (lab copy, invented data)](assets/mexc-trading-app-order-history.png)

What you have done is in the Activity panel: open orders, order history and bot logs. An open order can be cancelled or edited. Edit puts it back into the Trading Panel, and when you save it, the old one is cancelled and a new one placed. The table of balances shows what is available, locked and the total for each coin, and you can hide it.

## Bot modes

There are five bots, and each does one simple thing. A bot trades one symbol on one side, buying or selling, and never leaves the range between the minimum and maximum price you gave it. You can limit how much goes into one order and how much in total, in coins or in USDT. When the total is reached, it stops and cancels the order it still has open. The size can also be picked at random between two values. And if you only want to see what it would do, **Dry Run** writes the orders into the log and sends nothing.

**Mode 1: Instant Execution** watches the order book and takes what it likes. When somebody on the other side offers a price inside your range (an ask when you buy, a bid when you sell), it trades with them. How it does that is up to you:

- **TAKE** buys or sells at that price at once, and what cannot be filled immediately is cancelled. Nothing is left waiting.
- **PING** places a normal limit order, leaves it there for a moment and cancels what has not been filled.
- **50/50** takes turns between TAKE and PING, and **RANDOM** picks one of them for every order.

<img src="assets/mexc-trading-app-mode1-styles.png" width="420" alt="Mode 1 controls: execution style buttons TAKE, PING, 50/50 and RANDOM, ping hold in milliseconds and minimum order value in USDT">

**Mode 2: Grid Limit Orders** always keeps one limit order waiting: a buy at the minimum price, a sell at the maximum, or anywhere inside the range with **Random Price**. When that one is gone, it places another.

**Mode 3: Step Re-entry Ladder** goes step by step. It begins at your start price, and each time an order is completely filled, the next one goes lower or higher by the percentage you set. It ends at a stop price, if you give it one, or when the budget or the balance runs out.

![Mode 3 ladder running as a dry run: start price, step percent and stop settings, 148 executions, the settings summary and the bot log with placed and filled orders (lab copy, invented data)](assets/mexc-trading-app-bot-running.png)

**Mode 4: Front of Book** wants to be first in the queue. It keeps one order at the best bid when buying or the best ask when selling, and when somebody gets in front of it, it moves back to the front.

<img src="assets/mexc-trading-app-mode4-front-of-book.png" width="420" alt="Mode 4 controls: re-quote when displaced switch, poll seconds and jump ticks">

**Mode 5: Scheduled Exact** waits for its time. You give it an exact price and a time of day (HH:MM:SS), and it places one limit order. If that time has already passed today, it means tomorrow.

<img src="assets/mexc-trading-app-mode5-scheduled.png" width="420" alt="Mode 5 controls: side, unit and countdown cards, time in HH:MM:SS, exact price, exact quantity where 0 means automatic, and the jump one tick option">

Before you start a bot, the Bot Settings Summary shows once more what it is going to do. While it runs, the status card counts how many times it traded and for how much. Settings that work for you can be saved under a name and loaded again.

## Multi Bots

![Multi Bots workspace with bot profiles for several markets, each with executions, volume, value, open orders, its last log lines and start and stop buttons (lab copy, invented data)](assets/mexc-trading-app-multi-bots.png)

One bot is not always enough. In Multi Bots you prepare profiles with a name, a symbol, a mode and a note, and each is started and stopped on its own. They run on the server as separate bots, so more markets or modes can work at the same time.

## Funds and history

![Funds History workspace: deposits and withdrawals with asset, status, amount, network, transaction and time, filters by type and asset (lab copy, invented data)](assets/mexc-trading-app-funds-history.png)

When you are waiting for a deposit, you want to know where it is. The Funds panel shows deposits and withdrawals as they come, with the network, confirmations and status, and leaves a confirmed one on the screen for as many seconds as you set. All of them are in Funds History with asset, status, amount, network, transaction and time, and you filter them by type and asset.

Orders, fills, funds and bot logs are saved in SQLite, so the history is still there after a restart.

## Layout and notifications

![Settings drawer over the trading desk: row counts, panel heights, notification chips, timestamps and coin search width (lab copy, invented data)](assets/mexc-trading-app-settings.png)

You can put the desk together your way: drag the panels, resize them, fold them, and set how many trades you want to see and how high the trades, order book, chart, activity and funds should be. **Save Layout** remembers it in the browser, **Reset Layout** brings back the original and **Snapshot UI** saves the screen as a PNG picture.

Alerts, bot events and movements of money appear in the notification bar. You choose how many there are, how long they stay and whether they show the time. Ordinary messages about the connection do not disturb you there, they go only to the bot log.

## Diagnostics

![System Stats workspace: message count of each feed, API state, stale feeds, average feed age and the last data of each feed (lab copy, invented data)](assets/mexc-trading-app-system-stats.png)

![Debug Logs workspace: counters for total, client, warnings, errors and order traces above a live list of events with source, level, kind and message (lab copy, invented data)](assets/mexc-trading-app-debug-logs.png)

When you trade by live data, you have to know that they really are live. System Stats counts the messages of every feed and shows the state of the API, how many feeds are stale and how old the data are on average.

When something behaves strangely, open Debug Logs. Everything from the browser, the server and the bots runs there live. You filter it by level, source and kind (orders, balances, bot, order book, funds, WebSocket, performance, UI) and search by a trace ID or an order ID. How fast the bot reacts is in the Performance panel.

---

Private code: [mexc_trading_app](https://github.com/logicencoder/mexc_trading_app)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
