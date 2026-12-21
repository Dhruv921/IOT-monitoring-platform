# Threat Model: IoT Monitoring Platform

This document analyses the security of the platform **before** hardening it. It is written first on purpose: the fixes in Project 2 (authentication, ACLs, TLS) are chosen to answer the threats listed here.

Status of the analysis: describes **Project 1 (v1.0)**, the unsecured baseline.

## 1. System overview

```mermaid
flowchart LR
    S[Simulator<br/>5 sensors] -->|1. MQTT :1883| B[Mosquitto broker]
    B -->|2. MQTT :1883| I[Ingestor]
    I -->|3. HTTP :8086| D[(InfluxDB)]
    G[Grafana :3000] -->|4. HTTP :8086| D
    U[User browser] -->|5. HTTP :3000| G
```

| # | Connection | Protocol | Authentication today | Encrypted today |
|---|---|---|---|---|
| 1 | Sensors to broker | MQTT, port 1883 | None (anonymous) | No |
| 2 | Broker to ingestor | MQTT, port 1883 | None (anonymous) | No |
| 3 | Ingestor to InfluxDB | HTTP, port 8086 | Admin token | No |
| 4 | Grafana to InfluxDB | HTTP, port 8086 | Admin token | No |
| 5 | User to Grafana | HTTP, port 3000 | Default `admin` login | No |

Every arrow is a place where an attacker can listen, impersonate or change data.

## 2. Assets

| Asset | Why it matters |
|---|---|
| Sensor data (temperature, humidity) | Private building information, and the basis for alerts |
| Data integrity | False readings lead to wrong decisions or hidden alarms |
| InfluxDB admin token | Full control over the database |
| Grafana login | Access to the dashboard and the data source configuration |
| MQTT broker | If it is compromised or flooded, all data flow stops |
| Secrets in `.env` | Token and passwords for all services |

## 3. Method

The analysis uses **STRIDE**: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. Each connection above was checked against each letter.

Attacker assumption: someone who can reach the host's network ports (for example on the same local network) but has no existing login.

## 4. Threats

| ID | Component | Threat (STRIDE) | Attack scenario | Impact | Fix | Status |
|---|---|---|---|---|---|---|
| T1 | MQTT broker | Anonymous access (Information disclosure) | Anyone on the network runs `mosquitto_sub -t "#"` and receives all sensor data, because the broker allows anonymous login | Private building data is exposed | `allow_anonymous false` and a password file | Planned in Project 2 |
| T2 | Sensors | Spoofing | An attacker connects to the broker and publishes fake readings to `building/room1/sensor-01/telemetry`; or a compromised sensor-04 publishes as sensor-01 | Wrong data is stored and shown, alerts can be triggered or hidden | One login per sensor plus ACLs so each sensor can publish only to its own topics. Input validation (range checks) is a second layer that only limits the damage | Planned in Project 2 |
| T3 | MQTT broker | Excessive read access (Information disclosure) | A logged-in sensor subscribes to `#` and reads the data of all other sensors | Passwords alone do not separate devices | ACLs: sensors may read nothing, the ingestor may read only `building/+/+/telemetry` | Planned in Project 2 |
| T4 | Network | Traffic interception (Information disclosure, Tampering) | An attacker on the same network sniffs port 1883 or 8086 and reads or modifies messages, including the InfluxDB token in HTTP headers | Data and credentials are exposed, data can be altered in transit | TLS on MQTT (port 8883, clients verify the CA). TLS for InfluxDB and Grafana is a later step | MQTT: planned in Project 2. HTTP services: open |
| T5 | InfluxDB token | Overprivileged credential (Elevation of privilege) | The token leaks from `.env` or a container; both the ingestor and Grafana use the **admin** token | Attacker can read, overwrite or delete all data and manage users | Scoped tokens: write-only for one bucket (ingestor), read-only (Grafana). Admin token only for setup | Planned in Project 2 |
| T6 | Git repository | Credential leak (Information disclosure) | A token, password, private key or certificate is committed and published | Secrets are public, and stay in Git history even after deletion | `.env`, `certs/` and the password file are in `.gitignore` and `.dockerignore`; only `.env.example` with fake values is committed | `.env`: mitigated in Project 1. Keys and certificates: planned in Project 2. Any secret that was ever committed must be rotated |
| T7 | Grafana | Default credentials (Spoofing, Elevation of privilege) | Grafana starts with `admin` / `admin`. An attacker logs in and reads or changes the data source and dashboards | Full dashboard control; the data source holds the database token | Set the admin password from `.env`, disable anonymous access, give viewers the Viewer role | Planned in Project 2 |
| T8 | Host ports | Unnecessary exposure (Information disclosure) | InfluxDB (8086), Grafana (3000) and MQTT (1883) are published on all interfaces (`0.0.0.0`) | Services are reachable from the whole network, and 1883 stays open next to TLS | Remove the 1883 mapping after TLS; bind to `127.0.0.1` for services that need no outside access | Partly planned in Project 2 |
| T9 | MQTT broker | Denial of service | A client floods the broker with connections or very large messages | Broker slows or stops, data is lost, alerts do not fire | Authentication blocks anonymous floods; Mosquitto limits such as `max_connections` and `message_size_limit` | Partly mitigated by T1. Rate limiting is open |
| T10 | Status topics | Tampering | Someone publishes a fake retained `online` message for a dead sensor, so it looks alive | Monitoring shows a wrong device state | ACL: only the sensor itself may publish to its own `status` topic | Planned in Project 2 |
| T11 | Container images | Supply chain risk | Floating image tags (`influxdb:2`, `grafana/grafana-oss`) pull changed or vulnerable versions on a rebuild | Unexpected behaviour or a vulnerable component | Pin image versions, update deliberately | Open |
| T12 | Actions | Repudiation | Nobody can prove which client sent a message or changed a setting | No traceability after an incident | Per-device logins (T2) allow connection logs per device. Audit logging for Grafana and InfluxDB is not planned | Partly planned in Project 2 |

## 5. Risk priority

The threats that matter most for this system, and why:

1. **T1, T2, T3:** the broker is the center of the system. Anyone who controls it controls what the dashboard shows.
2. **T5:** a single leaked admin token compromises the whole database.
3. **T4:** unencrypted credentials and data on the network.

These are fixed first, in this order: authentication (T1), ACLs (T2, T3, T10), TLS (T4), token scoping (T5).

## 6. Out of scope

This model does not cover:

- **Physical access** to devices or the host machine
- **A compromised Docker host or laptop** (if the host is owned, containers are too)
- **Firmware security** of real devices (the sensors here are simulated)
- **Vulnerabilities inside the software** (Mosquitto, InfluxDB, Grafana, Python libraries) beyond keeping versions pinned and updated
- **Advanced attackers** with nation-state resources

The project is a learning platform on a local network. A production deployment would need these topics handled.

## 7. Remaining risk after Project 2

Even after the planned fixes, these stay open and are documented honestly:

- HTTP traffic to InfluxDB and Grafana is not encrypted (T4, second part)
- Rate limiting and flood protection are basic (T9)
- Image versions need regular manual updates (T11)
- Secrets still live in a plain-text `.env` on the host

## 8. How this is verified

Each fix is tested with an attack. Results go in `docs/security-tests.md` (Block 5), for example: anonymous connect must be refused, a sensor must not be able to publish to another sensor's topic, a plain-text connection to the TLS port must fail.