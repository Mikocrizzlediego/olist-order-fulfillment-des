# Olist Order Fulfillment Discrete Event Simulation (DES)

Companion repository for modeling and simulating e-commerce order fulfillment workflows using **Discrete Event Simulation (DES)** in Python (`SimPy`) calibrated on the **Brazilian E-Commerce Public Dataset by Olist**.

## Overview
This notebook models order arrivals, seller-stage processing (order approval to carrier handover), and courier-stage transit using calibrated empirical/lognormal parameters, alongside finite-horizon ($T = 336$ hours) and long-run ($T = 7,000$ hours) experiments, Work-in-Progress (WIP) / Little's law checks, and sensitivity comparisons against bounded Normal durations.

## Dataset & Calibration Summary
- **Source:** Brazilian E-Commerce Public Dataset by Olist (`olist_orders_dataset.csv`).
- **Filtering:** Delivered orders with valid, logically ordered timestamps and positive durations (`95,073` retained records after filtering out non-delivered orders, missing timestamps, and non-positive durations).
- **Estimated Arrival Rate ($\lambda$):** `5.5550` orders/hour overall (`0.18002` hours mean inter-arrival time; `5.56` orders/hour rounded), with strong monthly growth across 2017–2018.
- **Stage Durations (Lognormal, moment-matched):**
  - **Seller stage:** mean `68.42` hours ($\mu = 3.76928, \sigma = 0.95534$)
  - **Courier stage:** mean `224.76` hours ($\mu = 5.10024, \sigma = 0.79347$)

## Repository Structure
- `*.ipynb` — Main Jupyter Notebook containing data preprocessing, parameter calibration, SimPy DES simulation runs, and WIP/lead-time analysis.
- `README.md` — Project overview, calibration summary, and usage instructions.

## How to Run
1. Clone this repository and open the Jupyter Notebook locally (e.g., Anaconda / VS Code / Jupyter) or in Google Colab.
2. Place the required Olist dataset file(s) in the working directory as referenced in the notebook.
3. Install dependencies (`numpy`, `pandas`, `scipy`, `simpy`, `matplotlib`) and run the cells sequentially.

## Notes on Model Assumptions
- Parameters are pooled across sellers, carriers, and the observation window, representing an idealized queueing abstraction rather than exact real-world fleet/staffing counts.
- Short-horizon runs ($T = 336$ hours) exhibit finite-horizon unfinished orders because mean total fulfillment time (`293.18` hours) is comparable to the simulation horizon.
