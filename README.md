# LoopBite: Returnable Food-Delivery Packaging Exchange

**Team Code Crusaders** · BU100 · Bennett University

LoopBite is a modular Python command-line prototype of a reusable food-delivery container exchange. Customers opt into durable containers, pay a refundable deposit, return them within a window, and earn a refund plus loyalty rewards for on-time returns.

> **Prototype only.** All numbers (deposit, rewards, 25 g plastic per container, demand figures) are design assumptions or simulated demo data. There are no real restaurants, containers, payments or customer trials.

## Team

| Member | Student ID | Module / responsibility |
|---|---|---|
| Shivalik Sharma | S26CSEU3533 | `main.py`: CLI navigation, validation, coordination |
| Priyanshu Tiwari | S26CSEU3508 | `rewards.py`: rebate rules, quotas, rewards |
| Prithvi Singh | S26CSEU3537 | `forecast.py`: demand forecasting and analytics |
| Vaibhav Raj Dwivedi | S26CSEU3501 | `impact.py`: daily logging, plastic-avoided estimate |
| Abhinav Bhandari | S26CSEU3528 | `storage.py` persistence support, testing assistance, documentation |

## Project stages and where to find them

| Stage | Where |
|---|---|
| Planning and problem identification | `docs/Milestone1_SDG_Technology_Mapping_Canvas.pdf` |
| Design (architecture, workflow, business rules) | `docs/Milestone2_Report.pdf`, sections 3 to 5 |
| Development | `main.py`, `rewards.py`, `storage.py`, `impact.py`, `forecast.py` |
| Implementation and demonstration | Run the CLI (below); menu option 7 loads simulated demo data |
| Testing | `test_loopbite.py` and `docs/test_results.txt` (6 of 6 tests pass) |
| Results | `docs/Milestone2_Report.pdf`, sections 6 and 7 (simulated data) |
| Conclusion, limits and future work | `docs/Milestone2_Report.pdf`, section 8 |

An interactive version of the report is in `docs/Milestone2_Report_interactive.html` (open it in a browser).

## How it works

- **Deposit:** Rs 20 per container, refunded on an on-time return only.
- **Quotas:** max 4 containers per order and 6 outstanding per customer.
- **Return window:** 7 days. On time gives a full refund, Rs 10 credit per container, and one free-delivery token per 3 on-time containers (lifetime count). Late returns are accepted but the deposit is forfeited and no rewards are issued.
- **Delivery fee:** Rs 30, waived when a token is redeemed.
- **Impact estimate:** 25 g of plastic avoided per on-time return (unverified assumption).

## Run it

Requires Python 3.10 or newer. No extra packages.

```bash
python main.py                      # launch the menu
python -m unittest test_loopbite.py -v   # run the 6 unit tests
```

- Menu option 7 loads clearly labelled **simulated** demo data.
- Set `LOOPBITE_TODAY=YYYY-MM-DD` to test the return window.
- Set `LOOPBITE_DATA=/some/folder` to change where JSON data is stored (default: a `data/` folder next to the code).

## Modules

| File | Responsibility |
|---|---|
| `main.py` | Menu, input validation, order and return flows, reports, demo data |
| `rewards.py` | Constants, quotas, return window, refunds, credits, tokens |
| `storage.py` | Atomic JSON persistence, defaults, corrupt-file preservation |
| `impact.py` | Daily issued/returned log, plastic-avoided estimate |
| `forecast.py` | 7-day series, average, next-7-day estimate, pool size |
| `test_loopbite.py` | Six unit tests |

## Known limits and future work

Local JSON suits one user only; there is no authentication, payment gateway or QR/RFID container tracking; the 25 g estimate leaves out washing, transport and breakage; the forecast is a simple moving average. Next steps: web app with roles, QR scanning, database-backed API, secure payments, wash tracking, and a measured pilot with a food outlet.
