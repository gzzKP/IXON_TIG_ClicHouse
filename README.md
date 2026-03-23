# IXON → TIG Stack with InfluxDB 3 Explorer

Industrial IoT data pipeline that collects PLC data from IXON Fleet Manager via MQTT, stores it in InfluxDB 3, and visualizes it in Grafana and InfluxDB 3 Explorer.

---

## Architecture

```mermaid
flowchart LR
    subgraph FIELD["Field Layer"]
        PLC["CompactLogix PLC\n192.168.35.43:44818\nEtherNet/IP"]
    end

    subgraph IXON["IXON Fleet Manager"]
        DS["Data Source\nCompactLogixTelegraf\nTags: Corriente, Estatus,\nVariador, FocoActivado"]
    end

    subgraph BROKER["Cloud MQTT Broker"]
        EMQX["EMQX Cloud\nssl://...emqxsl.com:8883\nTopic: ixon/compactlogix/test_emqx/"]
    end

    subgraph DOCKER["Docker Stack"]
        TEL["Telegraf\nMQTT Consumer +\nSystem Metrics\nXPath JSON parser\nStarlark processor"]
        IDB["InfluxDB 3 Core\n:8181\nTables: ixon_data\nixon_errors, cpu,\nmem, disk..."]
        EXP["InfluxDB 3 Explorer\n:8888\nSQL queries\nDashboards\nCode snippets"]
        GRF["Grafana\n:3000\nDashboards\nAlerting"]
    end

    PLC -->|"EtherNet/IP polling\nevery 10s"| DS
    DS -->|"MQTT publish\nJSON payload"| EMQX
    EMQX -->|"MQTT subscribe\nQoS 1"| TEL
    TEL -->|"influxdb_v2\nHTTP write"| IDB
    IDB --> EXP
    IDB --> GRF
```

---

## Data Flow Detail

| Stage | Component | Protocol | Detail |
|-------|-----------|----------|--------|
| 1 | IXON Fleet Manager | EtherNet/IP | Polls CompactLogix PLC at `192.168.35.43:44818` every 10 seconds |
| 2 | EMQX Cloud Broker | MQTT over SSL (8883) | IXON publishes tag data as JSON to `ixon/compactlogix/test_emqx/` |
| 3 | Telegraf | MQTT Consumer | Subscribes to topic, parses `xpath_json`, routes errors via Starlark processor |
| 4 | InfluxDB 3 Core | HTTP API (8181) | Stores data in `local_system` database — tables: `ixon_data`, `ixon_errors`, `cpu`, `mem`, `disk`... |
| 5a | InfluxDB 3 Explorer | HTTP (8888) | SQL query interface, schema browser, code snippet generator |
| 5b | Grafana | HTTP (3000) | Real-time dashboards, alerting |

---

## IXON Tags

The following tags are logged from the CompactLogix PLC every 10 seconds:

| Tag Name | Identifier | Type | Description |
|----------|-----------|------|-------------|
| Corriente1 | corriente-1 | Float32 | Current sensor 1 |
| Corriente2 | corriente-2 | Float32 | Current sensor 2 |
| Estatus | estatus | String | Machine status |
| FocoActivado1 | foco-activado-1 | Boolean | Focus/light activated 1 |
| FocoActivado2 | foco-activado-2 | Boolean | Focus/light activated 2 |
| String1 | string-1 | String | Generic string tag |
| Variador1 | variador-1 | Int16 | Variable frequency drive 1 |
| Variador2 | variador-2 | Int16 | Variable frequency drive 2 |

---

## Screenshots

### IXON Fleet Manager — Data Source Configuration
![IXON Data Source](docs/ixon-datasource.png)

### IXON Fleet Manager — Tags
![IXON Tags](docs/ixon-tags.png)

### Grafana Dashboard
![Grafana Dashboard](docs/grafana-dashboard.png)

### InfluxDB 3 Explorer — Data Explorer
![InfluxDB 3 Explorer](docs/influxdb-explorer.png)

### InfluxDB 3 Explorer — Generated Code Snippets
![InfluxDB 3 Explorer Code Snippets](docs/influxdb-explorer-snippets.png)

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- IXON Fleet Manager account with a device configured
- EMQX Cloud account (or any MQTT broker)
- Git (optional)

---

## Setup

### 1. Clone the repository

```sh
git clone https://github.com/gzzKP/IXON_TIG_ClicHouse.git
cd IXON_TIG_ClicHouse
```

### 2. Generate the InfluxDB admin token

Start InfluxDB first and generate an operator token:

```sh
docker compose up -d influxdb3-core
docker compose exec influxdb3-core influxdb3 create token --admin
```

Copy the token output.

### 3. Configure the `.env` file

Open [.env](.env) and fill in your values:

```env
# InfluxDB
INFLUXDB_TOKEN=<paste token from step 2>
INFLUXDB_BUCKET=local_system
INFLUXDB_NODE_ID=node0

# MQTT Broker (EMQX Cloud or your broker)
MQTT_BROKER_HOST=ssl://<your-broker-host>
MQTT_BROKER_PORT=8883
MQTT_USERNAME=<your-username>
MQTT_PASSWORD=<your-password>

# Grafana
GRAFANA_PORT=3000
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=admin
```

### 4. Start the full stack

```sh
docker compose up -d
```

### 5. Verify services are running

```sh
docker compose ps
docker compose logs telegraf
```

---

## Accessing the Services

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | http://localhost:3000 | From `.env` (default: admin/admin) |
| InfluxDB 3 Explorer | http://localhost:8888 | No login — connect to `http://influxdb3-core:8181` with your token |
| InfluxDB 3 API | http://localhost:8181 | Bearer token from `.env` |

---

## Grafana Setup

1. Open `http://localhost:3000` and log in
2. Go to **Connections > Data Sources > Add new**
3. Select **InfluxDB**, configure:
   - Query language: **SQL**
   - URL: `http://influxdb3-core:8181`
   - Database: `local_system`
   - Token: value of `INFLUXDB_TOKEN` from `.env`
   - Toggle **Insecure Connection: ON**
4. Save and test the connection

Example SQL query for IXON machine data:

```sql
SELECT time, name, value_float, value_string
FROM ixon_data
WHERE time >= $__timeFrom AND time <= $__timeTo
ORDER BY time DESC
```

---

## InfluxDB 3 Explorer Setup

1. Open `http://localhost:8888`
2. Go to **Configure > Servers** and add a new server:
   - URL: `http://influxdb3-core:8181`
   - Token: value of `INFLUXDB_TOKEN` from `.env`
3. Use **Data Explorer** to write and run SQL queries against your data

---

## Telegraf Inputs

| Input | Data |
|-------|------|
| `mqtt_consumer` | IXON PLC tags via EMQX — table: `ixon_data`, errors routed to `ixon_errors` |
| `cpu` | Host/container CPU metrics |
| `mem` | Memory usage |
| `disk` | Disk usage on `/` |
| `diskio` | Disk I/O (sda, sdb, nvme0n1) |
| `net` | Network interfaces (eth*, en*) |
| `system` | System uptime and load |

---

## Stopping the Stack

```sh
# Stop services (data is preserved)
docker compose down

# Stop and delete all data volumes
docker compose down -v
```

---

## Project Structure

```
.
├── docker-compose.yml       # All services: InfluxDB3, Telegraf, Explorer, Grafana
├── .env                     # Environment variables (tokens, credentials)
├── telegraf/
│   └── telegraf.conf        # Telegraf inputs, processors, and output config
└── docs/                    # Screenshots
```
