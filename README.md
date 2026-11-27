LoopBite: Packaging Exchange (Prototype)

LoopBite is a menu-driven Python program that models a returnable food-container exchange for food delivery. Customers pay a small deposit on reusable containers, get the deposit back when they return them on time, and earn rewards. The program also logs daily environmental impact and forecasts container demand.

Built for the Computational Thinking and Programming course (2026CSAE100) at Bennett University.

Features
Customer registration and wallet: each customer has free-delivery tokens, loyalty credits and a count of containers currently held.
Order placement: the customer can opt into returnable containers and pay a deposit. The program enforces quotas (max 4 containers per order, max 6 held at once).
Container returns:
A return within 7 days refunds the deposit and gives credits.
Every 3 on-time returns earns 1 free-delivery token.
A late return forfeits the deposit.
Daily impact report: a log of containers issued and returned, with estimated plastic avoided.
Demand forecast and analytics: a 7-day demand average and a recommended container pool size. It also reports the return rate and how many containers are still out.
Demo mode: loads clearly labelled simulated data so the features can be tried quickly.
Rules used (all are design assumptions, not measured values)
Rule	Value
Deposit per container	Rs 20
Standard delivery fee	Rs 30
Max containers per order	4
Max containers held un-returned	6
Return window	7 days
Credits per on-time container	10
On-time returns per free-delivery token	3
Plastic avoided per container	25 g
Project structure
File	Purpose	Owner
main.py	Menu, navigation and input validation	Shivalik Sharma
storage.py	Safe JSON file reading and writing (atomic saves, corrupt-file recovery)	Abhinav Bhandari
rewards.py	Deposit, refund, credit and token rules; quota checks	Priyanshu Tiwari
impact.py	Daily logger and environmental impact report	Vaibhav Dwivedi
forecast.py	Demand forecast and analytics	Prithvi Singh
test_loopbite.py	Automated unit tests	Team
data/	JSON data files (customers.json, orders.json, daily_log.json)	Created at runtime
