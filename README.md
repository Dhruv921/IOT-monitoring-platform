

# IoT Monitoring Platform

An end-to-end IoT monitoring system that runs entirely in Docker, with **no physical hardware**. Five simulated sensors publish temperature and humidity over MQTT. A Python service stores the readings in InfluxDB, and Grafana shows them on a live dashboard with an alert for temperature spikes. One command starts everything.

![Dashboard](docs/dashboard.png)


```mermaid
flowchart LR
    S[Simulator<br/>5 sensors] -->|MQTT publish| B[Mosquitto broker<br/>:1883]
    B -->|MQTT subscribe| I[Ingestor<br/>Python]
    I -->|write| D[(InfluxDB<br/>:8086)]
    D -->|Flux queries| G[Grafana<br/>:3000]
```

## Architecture

```mermaid
flowchart LR
    S[Simulator<br/>5 sensors] -->|MQTT publish| B[Mosquitto broker<br/>:1883]
    B -->|MQTT subscribe| I[Ingestor<br/>Python]
    I -->|write points| D[(InfluxDB 2<br/>:8086)]
    D -->|Flux queries| G[Grafana<br/>:3000]
```

The simulator and the ingestor never talk to each other. Both connect only to the broker, and the **topic** is the link between them. This keeps the parts independent: sensors can be added, removed or replaced without changing the ingestor.

### MQTT topic design

| Topic | Payload | Purpose |
|---|---|---|
| `building/<room>/<sensor-id>/telemetry` | JSON | Sensor readings (QoS 1) |
| `building/<room>/<sensor-id>/status` | `online` / `offline` (retained) | Device availability, with MQTT last will |

Example telemetry payload:

```json
{
  "sensor_id": "sensor-01",
  "temperature": 24.31,
  "humidity": 40.12,
  "timestamp": "2026-11-21T21:40:07.828682+00:00"
}
```

The ingestor subscribes to `building/+/+/telemetry`. The `+` wildcard matches exactly one level, so the plain-text status topics never reach the JSON parser.

## Tech stack

- **MQTT:** Eclipse Mosquitto 2, `paho-mqtt` 2.x
- **Python 3.12:** simulator and ingestor
- **InfluxDB 2:** time-series storage (Flux)
- **Grafana:** dashboard and alerting, provisioned from files
- **Docker Compose:** runs all five services

## Quick start

Requirements: Docker Desktop (or Docker Engine with the Compose plugin) and Git.

```bash
git clone https://github.com/Dhruv921/IOT-monitoring-platform.git
cd IOT-monitoring-platform

# create your own .env from the template, then edit the values
cp .env.example .env        # Windows (cmd): copy .env.example .env

docker compose up -d --build
```

Edit `.env` before starting:

| Variable | Meaning |
|---|---|
| `INFLUX_USERNAME` / `INFLUX_PASSWORD` | InfluxDB admin login (password: at least 8 characters) |
| `INFLUX_ORG` | InfluxDB organization name |
| `INFLUX_BUCKET` | Bucket for the sensor data |
| `INFLUX_TOKEN` | A long random string you choose; used by the ingestor and Grafana |

After about 40 seconds:

- **Grafana:** http://localhost:3000 (login `admin` / `admin`, you are asked to change the password). The data source and the dashboard are already there.
- **InfluxDB UI:** http://localhost:8086 (login with the values from `.env`)
- **MQTT broker:** `localhost:1883`

Useful commands:

```bash
docker compose ps                      # service status
docker compose logs -f ingestor        # watch data being stored
docker compose down                    # stop, keep data
docker compose down -v                 # stop and delete all data (clean start)
```

Watch the raw MQTT traffic:

```bash
docker compose exec mosquitto mosquitto_sub -t "building/#" -v
```

## Screenshots

| Dashboard | Alert firing |
|---|---|
| ![Dashboard](docs/dashboard.png) | ![Alert](docs/alert-firing.png) |

## How it works

**Simulator** (`simulator/`)
- Five sensors, each a `Sensor` object with its own MQTT client and unique client ID.
- Values follow a **random walk** (small steps from the previous value), so they change gradually like real sensors.
- About 2 % of readings are a temperature spike of 35 to 40 °C, which the alert detects. A spike affects only that one reading.
- Each sensor registers an MQTT **last will** (`offline`, retained) and publishes `online` after connecting. On a clean shutdown it publishes `offline` itself, because the broker discards the will when a client disconnects properly.
- Host, port and interval come from environment variables.

**Ingestor** (`ingestor/`)
- Subscribes inside `on_connect`, so the subscription is renewed after a reconnect.
- Validates every message: valid JSON, a JSON object, and all required keys. Bad data is logged and skipped, and the service keeps running.
- Writes to InfluxDB with measurement `environment`, tags `sensor_id` and `room`, and fields `temperature` and `humidity`.
- A database error is caught and logged, so it does not stop the ingestor.

**Grafana** (`grafana/`)
- The data source and the dashboard are loaded from files at startup, so a fresh `docker compose up` needs no manual setup.
- The data source has a fixed `uid`, so the dashboard always finds it.
- Alert rule `High Temperature`: query the last minute with `max()`, fire when the value is above 33 °C, evaluation every 10 s, pending period 0 s (a spike lasts only one reading).

## Key design decisions

- **Tags vs. fields:** `sensor_id` and `room` are tags (indexed metadata you filter by). `temperature` and `humidity` are fields (the measured values).
- **Separate MQTT client per sensor:** a last will belongs to one connection, so each sensor can fail and be reported independently.
- **Retained status messages:** a new subscriber learns each sensor's state immediately.
- **UTC timestamps** everywhere. Grafana shows them in the browser's time zone.
- **No secrets in Git:** the token and passwords live in `.env` (listed in `.gitignore` and `.dockerignore`). Only `.env.example` with fake values is committed.
- **Healthcheck on InfluxDB:** Grafana and the ingestor start only after InfluxDB is healthy.
- **Service names instead of `localhost`:** inside Docker the containers reach each other as `mosquitto` and `influxdb`.

## Project structure

```
.
├── docker-compose.yml
├── .env.example
├── mosquitto/
│   └── mosquitto.conf
├── simulator/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── simulator.py
├── ingestor/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── ingestor.py
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/datasource.yml
│   │   └── dashboards/dashboards.yml
│   └── dashboards/iot-monitoring.json
└── docs/                      # screenshots
```

## Known limitations

This is a development setup, and the limitations are deliberate first steps:

- The MQTT broker allows **anonymous connections** (no username or password).
- **No TLS:** MQTT and HTTP traffic are not encrypted.
- The alert has **no contact point** (email or chat), so it only appears inside Grafana.
- The sensors are simulated. Real hardware (for example an ESP32) is not part of this project yet.

## Next steps

- **Project 2: secure version.** TLS for MQTT, username and password authentication, per-client ACLs and a short threat analysis.
- Provision the Grafana alert rule from a file.
- Add a notification contact point.
- Industry 4.0 extension with OPC UA.

