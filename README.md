This project provides a comprehensive Python-based analysis of bus reliability across Greater Sydney using **GTFS Static** and **GTFS-Realtime** data sourced from the [Transport for NSW (TfNSW) Open Data Portal](https://opendata.transport.nsw.gov.au).

## 🚀 Overview
The analysis measures "On-Time Performance" based on the TfNSW standard: a departure is considered on-time if it occurs between **1 minute early** and **5 minutes late** compared to the static schedule.

### Key Features
* **GTFS Processing:** Parses static GTFS feeds (`stops`, `routes`, `trips`, `stop_times`).
* **Real-time Integration:** Ingests GTFS-RT `tripUpdate` snapshots to compare actual vs. scheduled times.
* **Data Simulation:** Includes a built-in simulation engine to generate realistic delay distributions if live data snapshots are unavailable.
* **Exploratory Analytics:**
    * Identification of the 20 worst-performing routes.
    * Delay distribution histograms.
    * Hourly performance trends (Peak vs. Off-Peak).
    * Stop-level reliability mapping.
