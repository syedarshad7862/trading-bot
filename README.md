# Trading Bot

## Setup
pip install -r requirements.txt

## Run

Market Order:
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.005

Limit Order:
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.005 --price 30000