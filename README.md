# OpenTelemetry Learning

Project done to understand better how Open Telemetry works.

## Running the project

Make sure the jar is up to date using:

```bash
mvn clean install
```

Run the whole thing using:

```bash
docker-compose up
```

If you changed Java code, rebuild first:

```bash
mvn clean install
docker compose up --build
```

## Services

Application:
http://localhost:8080/rolldice

Grafana:
http://localhost:3000/
login: `admin`
password: `admin`

Prometheus:
http://localhost:9090/

Loki:
http://localhost:3100/

Tempo:
http://localhost:3200/

Collector exported metrics endpoint:
http://localhost:8889/metrics

Collector file logs:
`./logs/otel-logs.txt`

## Quick checks

Generate some traffic:

```bash
curl "http://localhost:8080/rolldice?player=test"
```

You can call that endpoint a few times to create fresh metrics, logs, and traces.

Check metrics in Prometheus:

- Open http://localhost:9090/
- Query `dice_roll_requests_total`
- Query `up`

Check logs in Grafana:

- Open Grafana Explore
- Select the `Loki` datasource
- Query `{service_name="otel-java-app-code"}`
- If you want both app service names, query `{service_name=~"otel-java-app|otel-java-app-code"}`

Check traces in Grafana:

- Open Grafana Explore
- Select the `Tempo` datasource
- Search recent traces for service `otel-java-app`
- You can also jump from logs to traces using the `trace_id` field

## What each service does

- `java-app` exposes `/rolldice` and sends telemetry using OpenTelemetry
- `otel-collector` receives OTLP data and forwards it to the backends
- `prometheus` stores metrics scraped from the collector
- `loki` stores logs sent by the collector
- `tempo` stores traces sent by the collector
- `grafana` is the UI for exploring metrics, logs, and traces

## Useful troubleshooting

- If metrics do not appear in Grafana, first check Prometheus at http://localhost:9090/targets and make sure the `otel-collector` target is `UP`
- If logs do not appear in Grafana, check `./logs/otel-logs.txt` first to confirm the collector is receiving logs
- If traces do not appear in Grafana, check Tempo readiness at http://localhost:3200/ready
- If you have stale containers after changing config, recreate them with:

```bash
docker compose up -d --force-recreate
```

## Outcome

Throughout the course I learnt how to add OpenTelemetry to my application, but also how these signals connect to observability backends such as Prometheus, Tempo, Loki, and Grafana.
It was interesting exploring the steps needed to generate the metrics rather than just having them ready and just creating dashboards/alerts based on them.
Never used traces before so this was also fascinating to learn about.

## Grafana setup

Grafana is provisioned automatically with:

- Prometheus for metrics exported by the OpenTelemetry Collector
- Tempo for traces exported by the OpenTelemetry Collector
- Loki for logs exported by the OpenTelemetry Collector

This means the collector is the single place receiving OTLP data from the app and forwarding it to the backends Grafana uses.
