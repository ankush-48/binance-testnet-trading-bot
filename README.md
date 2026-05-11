# Binance Futures Testnet Trading Bot

A simplified Python trading bot for Binance Futures Testnet (USDT-M).

## Features

- Place MARKET orders
- Place LIMIT orders
- BUY and SELL support
- CLI input support
- Logging system
- Error handling
- Modular project structure

---

## Project Structure

```txt
trading_bot/
│
├── bot/
│   ├── client.py
│   ├── orders.py
│   ├── validators.py
│   ├── logging_config.py
│   └── cli.py
│
├── logs/
├── .env
├── main.py
├── requirements.txt
└── README.md
```

---

## Installation

### Clone repository

```bash
git clone <repo-link>
cd trading_bot
```

### Create virtual environment

```bash
python -m venv venv
```

### Activate virtual environment

Windows:

```bash
venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file:

```env
BINANCE_API_KEY=your_api_key
BINANCE_SECRET_KEY=your_secret_key
```

---

## Run MARKET Order

```bash
python main.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001
```

---

## Run LIMIT Order

```bash
python main.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 95000
```

---

## Logs

Logs are stored in:

```txt
logs/trading.log
```

---

## Assumptions

- Binance Futures Testnet account is configured
- API keys are valid
- User has sufficient testnet balance