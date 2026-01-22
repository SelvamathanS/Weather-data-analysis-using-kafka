# Weather-data-analysis-using-kafka

A real-time weather data analysis and prediction project built using **Apache Kafka**, **Docker**, **PostgreSQL**, and **Python**.  
The system ingests live weather data from **WeatherAPI**, streams it through Kafka, stores it in PostgreSQL, and enables analysis and prediction using Jupyter notebooks.

---

## Project Overview

This project demonstrates an **end-to-end data pipeline** for real-time weather analytics:

- **Producer** fetches live weather data from WeatherAPI
- **Kafka** streams weather events in real time
- **Consumer** processes and stores data into PostgreSQL
- **PostgreSQL** acts as the analytical data store
- **Jupyter Notebook** performs analysis and prediction

The project is designed to be **practical, scalable, and ML-ready**.

---

## System Architecture

```
WeatherAPI
   |
   v
Kafka Producer  --->  Kafka Broker  --->  Kafka Consumer
   |
   v
PostgreSQL
   |
   v
Jupyter Notebook
(Analysis & Prediction)

```
---

## How to Run the Project

### 1 Build Docker images

```bash
docker-compose build
```

### 2 Start all services

```bash
docker-compose up -d
```

### 3 Verify containers

```bash
docker ps
```

### 4 Verify logs

```bash
docker logs kafka
docker logs producer
docker logs consumer
```

### 5 Enter Postgres container

```bash
docker exec -it postgres psql -U root -d weatherdb
```

### 6 Verify database

```bash
\dl
Select * from weather_data;
```

### 7 Save data locally with commands

```bash
\copy weather_data TO '/tmp/weather_data.csv' CSV HEADER;

docker cp postgres:/tmp/weather_data.csv ./weather_data.csv
```
---

## Data Analysis (Jupyter)

Connect to PostgreSQL from Jupyter:

```python
import psycopg2
import pandas as pd

conn = psycopg2.connect(
    dbname="weatherdb",
    user="root",
    password="root",
    host="127.0.0.1",
    port="5432"
)

df = pd.read_sql("SELECT * FROM weather_data;", conn)
conn.close()

df.head()
```

---

## Prediction Model (Temperature Prediction)

* Linear Regression
* Uses lag-based time-series features

---

## Key Features

* ✅ Real-time streaming with Kafka
* ✅ Fault-tolerant producer & consumer
* ✅ Dockerized, reproducible setup
* ✅ ML-ready weather dataset
* ✅ End-to-end data engineering workflow

---

## Future Improvements

* Multi-city support
* Hourly / daily forecasts
* Scheduled CSV exports
* Live dashboards (Grafana / Streamlit)
* Cloud deployment (AWS / GCP)

---

Feel free to fork, star ⭐, and explore!

```
