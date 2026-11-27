# LoopBite: Packaging Exchange (Prototype)

LoopBite is a menu-driven Python program that models a **returnable food-container exchange** for food delivery. Customers pay a small deposit on reusable containers, get the deposit back when they return them on time, and earn rewards. The program also logs daily environmental impact and forecasts container demand.

Built for the Computational Thinking and Programming course (2026CSAE100) at Bennett University.

## Features

- **Customer registration and wallet:** each customer has free-delivery tokens, loyalty credits and a count of containers currently held.
- **Order placement:** the customer can opt into returnable containers and pay a deposit. The program enforces quotas (max 4 containers per order, max 6 held at once).
- **Container returns:**
  - A return within 7 days refunds the deposit and gives credits.
  - Every 3 on-time returns earns 1 free-delivery token.
  - A late return forfeits the deposit.
- **Daily impact report:** a log of containers issued and returned, with estimated plastic avoided.
- **Demand forecast and analytics:** a 7-day demand average and a recommended container pool size. It also reports the return rate and how many containers are still out.
- **Demo mode:** loads clearly labelled **simulated** data so the features can be tried quickly.

## Rules used (all are design assumptions, not measured values)

| Rule | Value |
|---|---|
| Deposit per container | Rs 20 |
| Standard delivery fee | Rs 30 |
| Max containers per order | 4 |
| Max containers held un-returned | 6 |
| Return window | 7 days |
| Credits per on-time container | 10 |
| On-time returns per free-delivery token | 3 |
| Plastic avoided per container | 25 g |

## Project structure

| File | Purpose | Owner |
|---|---|---|
| `main.py` | Menu, navigation and input validation | Shivalik Sharma |
| `storage.py` | Safe JSON file reading and writing (atomic saves, corrupt-file recovery) | Abhinav Bhandari |
| `rewards.py` | Deposit, refund, credit and token rules; quota checks | Priyanshu Tiwari |
| `impact.py` | Daily logger and environmental impact report | Vaibhav Dwivedi |
| `forecast.py` | Demand forecast and analytics | Prithvi Singh |
| `test_loopbite.py` | Automated unit tests | Team |
| `data/` | JSON data files (`customers.json`, `orders.json`, `daily_log.json`) | Created at runtime |

## How to run

Requires Python 3.8 or newer. No external libraries are needed (standard library only).

```bash
python main.py
```

Choose option 7 (Load SIMULATED demo data) to try the program with sample customers and orders.

To override today's date (useful for testing late returns):

```bash
# Linux / macOS
LOOPBITE_TODAY=2026-12-01 python main.py

# Windows (PowerShell)
$env:LOOPBITE_TODAY="2026-12-01"; python main.py
```

## How to run the tests

```bash
python test_loopbite.py
```

The tests use a temporary data folder, so they never touch your real data files.

## Data storage

All data is stored as JSON files in the `data/` folder next to the code. Writes are atomic, so a crash cannot leave a half-written file. If a file is corrupted, it is renamed to `*.corrupt` and the program starts fresh.

## Limitations

- All rule values and the plastic-per-container figure are assumptions for this prototype.
- The forecast is a simple 7-day moving average with a safety factor.
- Demo data is simulated and must not be presented as real results.

## Team

| Name | Batch/Section |
|---|---|
| Abhinav Bhandari | 118/59 |
| Shivalik Sharma | 118/59 |
| Vaibhav Dwivedi | 117/59 |
| Priyanshu Tiwari | 118/59 |
| Prithvi Singh | 118/59 |
