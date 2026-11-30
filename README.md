# home-energy-otel

A Go application that subscribes to the local MQTT feed of a [Hildebrand Glow](https://glowforhomes.com/) display (Display and CAD) and exports smart meter readings via OpenTelemetry (OTLP gRPC) to any compatible backend.

Each MQTT message the display publishes is exported as it arrives: there's no polling and no batching.

## Metrics

| Metric | Unit | Source |
|---|---|---|
| `energy.live.electricity` | W | Instantaneous electricity import power |
| `energy.meter.electricity` | kWh | Cumulative electricity import |
| `energy.meter.gas` | kWh | Cumulative gas import |
| `energy.meter.gas_volume` | m³ | Cumulative gas import volume, on firmware that reports it |
| `energy.unit_rate.electricity` / `.gas` | GBP/kWh | Unit rate, when the supplier has sent one |
| `energy.standing_charge.electricity` / `.gas` | GBP/day | Standing charge, when the supplier has sent one |
| `glow.signal.rssi` | dBm | Signal strength between the display and the meters |
| `glow.signal.lqi` | – | Link quality between the display and the meters |

All metrics are gauges, exported once per message and never repeated. The display publishes every message type about every 10 seconds, but a gas message often repeats the previous one's timestamp: messages whose timestamp isn't newer than the last one seen for the same meter are dropped, so gas is exported roughly every 30 seconds. If a gap in the data bothers you, join points in Datadog with `.fill(linear)`.

There's no live gas metric: the display doesn't report gas power. To approximate it, take the rate of `energy.meter.gas`, e.g. in Datadog `per_second(energy.meter.gas) * 3600000` for watts. The gas meter's cumulative reading moves in steps, so this is coarse.

Units are attached to each metric, but the Datadog Agent doesn't carry OTLP units into Datadog's metric metadata: set them in Datadog under Metrics → Summary.

## Getting started

### 1. Run a broker

`docker-compose.yml` includes a [Mosquitto](https://mosquitto.org/) broker, published on port 1883 so the display can reach it over your network. It refuses anonymous clients, so create a password file first, with one user for the display and one for this app:

```sh
touch mosquitto/passwd && chmod 0700 mosquitto/passwd
docker run --rm -it -v "$PWD/mosquitto:/work" eclipse-mosquitto:2 mosquitto_passwd /work/passwd glow
docker run --rm -it -v "$PWD/mosquitto:/work" eclipse-mosquitto:2 mosquitto_passwd /work/passwd home-energy-otel
```

`mosquitto/passwd` is gitignored.

### 2. Point the display at the broker

In the Glow display's local MQTT settings, set the broker host to the IP address of the machine running Docker, port 1883, and the `glow` user's credentials. Leave the topic prefix as `glow` (or set `MQTT_TOPIC_PREFIX` to match). See Glow's [MQTT article](https://glowforhomes.com/home/articles/mqtt) and [this guide](https://medium.com/@joshua.cooper/glow-local-mqtt-f69b776b7af4) for where to find the settings.

The display publishes to `glow/<device id>/STATE`, `glow/<device id>/SENSOR/electricitymeter` and `glow/<device id>/SENSOR/gasmeter`. The app subscribes to every device under the prefix, so there's no device ID to configure.

### 3. Configure and run the app

| Variable | Default | |
|---|---|---|
| `MQTT_BROKER_URL` | `tcp://mosquitto:1883` | |
| `MQTT_USERNAME` | | |
| `MQTT_PASSWORD` | | |
| `MQTT_TOPIC_PREFIX` | `glow` | |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | | OTel export is off unless set |
| `OTEL_HOSTNAME` | `localhost` | Sent as the `host.name` resource attribute |

Put them in a `.env` file, then:

```sh
docker compose up
```

To run outside Docker, point `MQTT_BROKER_URL` at the broker, e.g. `tcp://localhost:1883`, and `go run .`.

A `docker-compose-hyperdx.yml` file is included for running [HyperDX](https://www.hyperdx.io/) locally as an OTLP backend for testing:

```sh
docker compose -f docker-compose-hyperdx.yml up
```

## Health checks

The app serves on port 8080:

- `/healthz` always returns 200.
- `/readyz` returns 200 while connected to the MQTT broker, 503 otherwise.

A display that stops publishing doesn't make the app unready. Instead the app logs a warning after 5 minutes without an electricity message, and logs again when messages resume.
