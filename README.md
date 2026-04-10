About this project
A live futures calendar spread monitoring tool built on the Zerodha KiteConnect API. It tracks current-month and next-month futures contracts simultaneously for multiple symbols across NSE (NFO) and MCX exchanges, computing real-time entry spread, exit spread, spread difference, and Z-score on every WebSocket tick.
The Z-score is calculated against pre-computed historical mean and standard deviation for each symbol, flagging statistically significant spread deviations as potential calendar spread arbitrage opportunities.
Key features:

Real-time WebSocket tick feed via KiteTicker (full order book depth mode)
Tracks multiple symbols across NFO and MCX in a single session
Selective current/next month contract selection with manual override support for unavailable expiries
Z-score based signal detection using per-symbol historical statistics
Data logging to CSV — both a combined log and per-symbol individual files
Configurable speed, logging toggle, and auto vs. manual month selection

Included: A standalone browser-based simulator (futures_spread_simulator.html) that replicates the full logic with simulated price feeds — no API key needed, useful for demos and understanding the strategy.
Stack: Python 3, kiteconnect, csv, websocket
