# Extended Monitoring: Alerting, Logs, Request Count and Response Time

This document extends the main [README](README.md). The base project already runs the Student App with Prometheus, Grafana, Node Exporter and cAdvisor. This guide adds the following on top of it:

| Feature | How it is done | Tools |
|---|---|---|
| Response time and request count | The backend exposes per-request metrics | Spring Boot Actuator, Micrometer, Prometheus |
| Alerting | Rules are evaluated by Prometheus and routed through Alertmanager. A Grafana alert rule is also added | Prometheus rules, Alertmanager, Grafana Alerting |
| Container logs | Logs of every container are collected and stored | Grafana Alloy, Loki |
| Request logs | Tomcat (backend) and Nginx (frontend) access logs are written to stdout and collected with the container logs | Tomcat access log, Nginx access log, Alloy, Loki |
| Server (system) logs | `/var/log/syslog` and `/var/log/auth.log` of the EC2 host are collected | Alloy, Loki |

---

## Table of Contents

1. [Architecture](#architecture)
2. [How it works](#how-it-works)
3. [What changed compared to the base README](#what-changed-compared-to-the-base-readme)
4. [Prerequisites](#prerequisites)
5. [Quick deploy (repo already contains all files)](#quick-deploy-repo-already-contains-all-files)
6. [Manual setup, step by step](#manual-setup-step-by-step)
7. [Verify everything](#verify-everything)
8. [Grafana configuration](#grafana-configuration)
9. [Demo and testing](#demo-and-testing)
10. [Optional: email notifications](#optional-email-notifications)
11. [Troubleshooting (issues we actually hit)](#troubleshooting-issues-we-actually-hit)
12. [Security notes](#security-notes)

---

## Architecture

```
Student ──► Frontend (Nginx) ──► Backend (Spring Boot) ──► MariaDB

METRICS (numbers) and ALERTS
  Backend /actuator/prometheus ─┐
  Node Exporter (server)        ├──► Prometheus :9090 ──► Alertmanager :9093
  cAdvisor (containers)         ─┘          │                     │
                                            └──────► Grafana :3000 ◄┘

LOGS (text)
  Container stdout/stderr (backend, frontend, db ...) ─┐
  Tomcat + Nginx request logs (on stdout)              ├──► Alloy ──► Loki :3100 ──► Grafana
  EC2 /var/log/syslog, /var/log/auth.log               ─┘
```

All services share the Docker network `monitoring` and reach each other by service name (for example `prometheus:9090`, `loki:3100`).

---

## How it works

### Alerts

1. Prometheus scrapes all targets every 15 seconds.
2. Every rule in `monitoring/alert-rules.yml` is evaluated on each cycle.
3. When a rule's condition becomes true, the alert is **Pending**.
4. If it stays true for the rule's `for:` duration, the alert becomes **Firing**.
5. Prometheus sends firing alerts to Alertmanager, which groups them and passes them to a receiver (UI, email or Slack).
6. Grafana shows them next to everything else.

### Logs

1. Alloy reads container logs through the Docker socket and host logs from `/var/log`.
2. It adds labels (`service`, `container`, `job`, `log_type`).
3. It pushes everything to Loki.
4. Grafana queries Loki (Explore, or a Logs panel on a dashboard).

### Response time and request count

Spring Boot Actuator with Micrometer publishes `http_server_requests_seconds_*` at `/actuator/prometheus`. Prometheus scrapes it. Request count, average response time and p95 response time are calculated with PromQL. In addition, the Tomcat access log has the response time in milliseconds as its last field.

---

## What changed compared to the base README

| File | Change |
|---|---|
| `backend/pom.xml` | Added `spring-boot-starter-actuator` and `micrometer-registry-prometheus` |
| `backend/Dockerfile` | Base image changed from `maven:3.8.5-openjdk-17` to `maven:3.9-eclipse-temurin-17` (see [Troubleshooting](#troubleshooting-issues-we-actually-hit)) |
| `frontend/Dockerfile` | Added a line that sends Nginx logs to stdout |
| `docker-compose.yml` | Backend environment variables, alert rules mount for Prometheus, new services: `alertmanager`, `loki`, `alloy`, new volume `loki_data` |
| `monitoring/prometheus.yml` | Added `rule_files`, `alerting` and the `backend` scrape job |
| `monitoring/alert-rules.yml` | **New** |
| `monitoring/alertmanager.yml` | **New** |
| `monitoring/loki-config.yml` | **New** |
| `monitoring/alloy-config.alloy` | **New** |

New project structure:

```
CDEC-studentapp/
├── backend/
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── Dockerfile
│   └── .env
├── monitoring/
│   ├── prometheus.yml
│   ├── alert-rules.yml
│   ├── alertmanager.yml
│   ├── loki-config.yml
│   └── alloy-config.alloy
├── docker-compose.yml
├── README.md
└── MONITORING-ALERTING-LOGGING.md
```

---

## Prerequisites

- Ubuntu server (AWS EC2). **Recommended: `t3.medium` (4 GB RAM) and 20 GB disk.** The Maven build, Java backend and Loki together need more than 1 GB.
- Security Group inbound rules:

| Port | Purpose | Source |
|---|---|---|
| 22 | SSH | My IP |
| 80 | Frontend | Anywhere |
| 8080 | Backend / metrics | My IP |
| 3000 | Grafana | My IP |
| 9090 | Prometheus | My IP |
| 9093 | Alertmanager | My IP |

Without these rules the browser shows `ERR_CONNECTION_TIMED_OUT` even though the containers are running.

---

## Quick deploy (repo already contains all files)

If you cloned this repository, every file above is already in place. Set your EC2 public IP in `frontend/.env` first (see the base README, Step 4), then run:

```bash
# 1. Install Docker
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git vim
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker

# 2. Clone and start
git clone https://github.com/jambhulkarcloudblitz-alt/CDEC-studentapp.git
cd CDEC-studentapp
docker compose config -q && echo "File is OK"
docker compose up -d --build
docker compose ps
```

The first build takes 5 to 10 minutes. Then continue with [Verify everything](#verify-everything).

> Always run the commands from inside the project folder (`cd ~/CDEC-studentapp`). Running them from the home directory gives "No such file or directory" errors.

---

## Manual setup, step by step

Use this section if you are rebuilding the files yourself. Run everything from the project folder.

### 1. Backend: add Actuator and Micrometer

```bash
cp backend/pom.xml backend/pom.xml.bak
python3 - <<'EOF'
p = "backend/pom.xml"
s = open(p).read()
dep = """    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
      <groupId>io.micrometer</groupId>
      <artifactId>micrometer-registry-prometheus</artifactId>
    </dependency>
"""
i = s.rfind("</dependencies>")
s = s[:i] + dep + "  " + s[i:]
open(p, "w").write(s)
print("done")
EOF
grep -n "actuator\|micrometer" backend/pom.xml
```

`grep` must show both dependencies. If the backend is built without them, `/actuator/prometheus` returns 404.

### 2. Backend Dockerfile

```bash
cat > backend/Dockerfile <<'EOF'
FROM maven:3.9-eclipse-temurin-17
COPY . /app
WORKDIR /app
RUN mvn clean package -DskipTests
EXPOSE 8080
WORKDIR /app/target
CMD ["java", "-jar", "student-registration-backend-0.0.1-SNAPSHOT.jar"]
EOF
```

### 3. Frontend Dockerfile (Nginx logs to stdout)

```bash
cat > frontend/Dockerfile <<'EOF'
FROM ubuntu:latest
RUN apt update && apt install nodejs npm nginx -y
COPY . /app
WORKDIR /app
RUN npm install
RUN npm run build
RUN cp -r /app/dist/* /var/www/html/
RUN ln -sf /dev/stdout /var/log/nginx/access.log && ln -sf /dev/stderr /var/log/nginx/error.log
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
```

### 4. Prometheus: `monitoring/prometheus.yml`

```yaml
global:
  scrape_interval: 15s

rule_files:
  - /etc/prometheus/alert-rules.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: node-exporter
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: cadvisor
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: backend
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['backend:8080']
```

### 5. Alert rules: `monitoring/alert-rules.yml`

```yaml
groups:
  - name: student-app
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels: { severity: critical }
        annotations:
          summary: "{{ $labels.job }} is down"

      - alert: ContainerDown
        expr: time() - container_last_seen{name=~"monitoring-.*"} > 60
        for: 30s
        labels: { severity: critical }
        annotations:
          summary: "Container {{ $labels.name }} is down"

      - alert: HostHighCPU
        expr: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80
        for: 2m
        labels: { severity: warning }
        annotations:
          summary: "Host CPU above 80%"

      - alert: HostHighMemory
        expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 85
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "Host memory above 85%"

      - alert: BackendSlowResponse
        expr: histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m]))) > 1
        for: 2m
        labels: { severity: warning }
        annotations:
          summary: "Backend p95 response time above 1 second"

      - alert: BackendHigh5xx
        expr: sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) > 0.1
        for: 2m
        labels: { severity: critical }
        annotations:
          summary: "Backend is returning 5xx errors"
```

| Alert | Fires when |
|---|---|
| `TargetDown` | Any scrape target is down for 1 minute |
| `ContainerDown` | A `monitoring-*` container has not been seen for 60 seconds |
| `HostHighCPU` | Host CPU above 80% for 2 minutes |
| `HostHighMemory` | Host memory above 85% for 5 minutes |
| `BackendSlowResponse` | p95 response time above 1 second for 2 minutes |
| `BackendHigh5xx` | Backend returns 5xx errors continuously |

### 6. Alertmanager: `monitoring/alertmanager.yml`

A minimal config. Alerts are visible in the Alertmanager UI and in Grafana. For email, see [Optional: email notifications](#optional-email-notifications).

```yaml
route:
  receiver: default
  group_by: ['alertname']
  group_wait: 10s
receivers:
  - name: default
```

### 7. Loki: `monitoring/loki-config.yml`

```yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
limits_config:
  retention_period: 168h        # keep logs for 7 days
compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: filesystem
```

### 8. Alloy: `monitoring/alloy-config.alloy`

```
// ---------- Container logs ----------
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
}

discovery.relabel "containers" {
  targets = []
  rule {
    source_labels = ["__meta_docker_container_name"]
    regex         = "/(.*)"
    target_label  = "container"
  }
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service"
  }
}

loki.source.docker "containers" {
  host          = "unix:///var/run/docker.sock"
  targets       = discovery.docker.containers.targets
  relabel_rules = discovery.relabel.containers.rules
  forward_to    = [loki.write.default.receiver]
}

// ---------- Server / system logs (EC2 host) ----------
local.file_match "system" {
  path_targets = [
    {"__path__" = "/var/log/syslog",   "job" = "system", "log_type" = "syslog"},
    {"__path__" = "/var/log/auth.log", "job" = "system", "log_type" = "auth"},
  ]
}

loki.source.file "system" {
  targets    = local.file_match.system.targets
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

### 9. `docker-compose.yml`

```yaml
services:
  db:
    image: mariadb:latest
    container_name: monitoring-db
    environment:
      MYSQL_ROOT_PASSWORD: Redhat123
      MYSQL_DATABASE: student_db
    volumes:
      - mariadb_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 10
    restart: always
    networks:
      - monitoring

  backend:
    build: ./backend
    container_name: monitoring-backend
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mariadb://db:3306/student_db
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: Redhat123
      # Response time and request count metrics
      MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE: health,prometheus
      SPRING_APPLICATION_JSON: '{"management":{"metrics":{"distribution":{"percentiles-histogram":{"http.server.requests":true}}}}}'
      # Request logs: Tomcat access log written to stdout (last field %D = response time in ms)
      SERVER_TOMCAT_ACCESSLOG_ENABLED: "true"
      SERVER_TOMCAT_ACCESSLOG_DIRECTORY: /dev
      SERVER_TOMCAT_ACCESSLOG_PREFIX: stdout
      SERVER_TOMCAT_ACCESSLOG_SUFFIX: ""
      SERVER_TOMCAT_ACCESSLOG_FILE_DATE_FORMAT: ""
      SERVER_TOMCAT_ACCESSLOG_ROTATE: "false"
      SERVER_TOMCAT_ACCESSLOG_PATTERN: '%h %l %u %t "%r" %s %b %D'
    depends_on:
      db:
        condition: service_healthy
    restart: always
    networks:
      - monitoring

  frontend:
    build: ./frontend
    container_name: monitoring-frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: always
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./monitoring/alert-rules.yml:/etc/prometheus/alert-rules.yml:ro
      - prometheus_data:/prometheus
    restart: always
    networks:
      - monitoring

  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    ports:
      - "9093:9093"
    volumes:
      - ./monitoring/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
    restart: always
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    restart: always
    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    pid: host
    command:
      - '--path.rootfs=/host'
    volumes:
      - /:/host:ro,rslave
    restart: always
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    restart: always
    networks:
      - monitoring

  loki:
    image: grafana/loki:latest
    container_name: loki
    command: -config.file=/etc/loki/loki-config.yml
    volumes:
      - ./monitoring/loki-config.yml:/etc/loki/loki-config.yml:ro
      - loki_data:/loki
    restart: always
    networks:
      - monitoring

  alloy:
    image: grafana/alloy:latest
    container_name: alloy
    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy
    volumes:
      - ./monitoring/alloy-config.alloy:/etc/alloy/config.alloy:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /var/log:/var/log:ro
    depends_on:
      - loki
    restart: always
    networks:
      - monitoring

volumes:
  mariadb_data:
  prometheus_data:
  grafana_data:
  loki_data:

networks:
  monitoring:
    driver: bridge
```

### 10. Validate, build and run

```bash
docker compose config -q && echo "File is OK"
docker compose up -d --build
docker compose ps
```

All services must show `Up`, and `monitoring-db` must be `healthy`.

---

## Verify everything

```bash
# Backend is healthy and exposes metrics
curl -s http://localhost:8080/actuator/health
curl -s http://localhost:8080/actuator/prometheus | head -5

# Request logs are produced
for i in $(seq 1 20); do curl -s http://localhost:8080/actuator/health > /dev/null; done
docker compose logs --tail=5 backend
```

Expected:

- `{"status":"UP"}`
- Lines starting with `# HELP ...`
- Access log lines such as `... "GET /actuator/health HTTP/1.1" 200 15 4` (the last number is the response time in ms)

Then open in the browser (replace `<ip>` with the EC2 public IP):

| Page | URL | Expected |
|---|---|---|
| Student App | `http://<ip>` | App loads |
| Prometheus targets | `http://<ip>:9090/targets` | `prometheus`, `node-exporter`, `cadvisor`, `backend` all **UP** |
| Prometheus alerts | `http://<ip>:9090/alerts` | All 6 rules listed (green) |
| Alertmanager | `http://<ip>:9093` | UI opens |
| Grafana | `http://<ip>:3000` | Login page (`admin` / `admin`) |

---

## Grafana configuration

### Data sources

Go to **Connections → Data sources → Add data source** and add:

| Type | URL | Notes |
|---|---|---|
| Prometheus | `http://prometheus:9090` | |
| Loki | `http://loki:3100` | |
| Alertmanager | `http://alertmanager:9093` | Set **Implementation** to **Prometheus**, not Mimir or Cortex |

Click **Save & test** on each one. Use service names, not `localhost`.

### Show Prometheus rules inside Grafana

Open **Connections → Data sources → Prometheus**, turn on **Manage alerts via Alerting UI** and click **Save & test**. The six rules now appear under **Alerting → Alert rules**.

### Dashboards

**Dashboards → New → Import**, enter the ID, choose the Prometheus data source and click **Import**.

| ID | Shows |
|---|---|
| 1860 | Server CPU, RAM, disk, network |
| 14282 | Per-container metrics |
| 19105 | Prometheus health |
| 4701 | Backend JVM / Spring Boot |

### A Grafana alert rule (Backend Down)

1. **Alerting → Alert rules → New alert rule**
2. Name: `Backend Down`
3. Data source: Prometheus, **Code** mode, query: `up{job="backend"}`
4. Alert condition: **WHEN QUERY IS BELOW 1**
5. Folder `student-app`, evaluation group `student-app` (interval `1m`), pending period `1m`
6. Contact point: create one under **Alerting → Contact points** (type Email) and select it
7. **Save rule and exit**

### Optional: alert from logs

Same steps, but use the Loki data source and the query below, with the condition **IS ABOVE 0**. It fires when the backend logs an `ERROR` in the last 5 minutes.

```logql
sum(count_over_time({service="backend"} |= "ERROR" [5m]))
```

### Dashboard with everything on one screen

Create a new dashboard `Student App Monitoring` with these panels:

| Panel | Data source | Query | Type |
|---|---|---|---|
| Request Count | Prometheus | `sum(rate(http_server_requests_seconds_count[1m]))` | Time series |
| Response Time p95 | Prometheus | `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` | Time series |
| Backend Logs | Loki | `{service="backend"}` | Logs |
| Server Logs | Loki | `{job="system", log_type="syslog"}` | Logs |

---

## Demo and testing

### Generate traffic

```bash
for i in $(seq 1 200); do curl -s http://localhost:8080/actuator/health > /dev/null; done
for i in $(seq 1 50);  do curl -s http://localhost/ > /dev/null; done
```

### Useful queries

**Grafana → Explore → Prometheus**

```promql
sum(rate(http_server_requests_seconds_count[1m]))                         # requests per second
sum by (uri) (increase(http_server_requests_seconds_count[5m]))           # requests per endpoint
sum(rate(http_server_requests_seconds_sum[5m])) / sum(rate(http_server_requests_seconds_count[5m]))   # average response time
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))                  # p95 response time
```

**Grafana → Explore → Loki**

```logql
{service="backend"}                       # backend container logs and request logs
{service="frontend"}                      # Nginx request logs
{service="db"}                            # database logs
{job="system", log_type="syslog"}         # server system logs
{job="system", log_type="auth"}           # login / SSH logs
{service=~".+"} |= "ERROR"                # errors from every container
```

### Alert test

```bash
docker stop monitoring-backend
```

After 2 to 3 minutes:

- `http://<ip>:9090/alerts` shows `TargetDown` and `ContainerDown` as **Firing**.
- `http://<ip>:9093` lists the alerts.
- In Grafana, **Alerting → Active notifications** shows `Backend Down`. Choose the Alertmanager data source in the dropdown at the top right to see the Prometheus alerts.

Restore the service. The alerts go back to **Resolved** within a couple of minutes:

```bash
docker start monitoring-backend
```

### Optional CPU test

```bash
timeout 150 sh -c 'while true; do :; done' &
```

On a 2-vCPU instance one loop is not enough to cross 80%. Start two loops to trigger `HostHighCPU`.

---

## Optional: email notifications

By default no email is sent. The alerts are visible in the UIs only. To receive email, create a Gmail **App Password** (Google Account → Security → 2-Step Verification → App passwords), then configure both alert paths.

**Alertmanager (Prometheus alerts)** in `monitoring/alertmanager.yml`:

```yaml
global:
  smtp_smarthost: 'smtp.gmail.com:587'
  smtp_from: 'YOUR_EMAIL@gmail.com'
  smtp_auth_username: 'YOUR_EMAIL@gmail.com'
  smtp_auth_password: 'YOUR_APP_PASSWORD'
  smtp_require_tls: true

route:
  receiver: email
  group_by: ['alertname']
  group_wait: 10s
  repeat_interval: 1h

receivers:
  - name: email
    email_configs:
      - to: 'YOUR_EMAIL@gmail.com'
        send_resolved: true
```

```bash
docker compose restart alertmanager
```

**Grafana (Grafana alert rules).** Put the credentials in a `.env` file next to `docker-compose.yml` and add `.env` to `.gitignore`:

```
SMTP_USER=YOUR_EMAIL@gmail.com
SMTP_PASSWORD=YOUR_APP_PASSWORD
```

Add to the `grafana` service in `docker-compose.yml`:

```yaml
    environment:
      GF_SMTP_ENABLED: "true"
      GF_SMTP_HOST: smtp.gmail.com:587
      GF_SMTP_USER: ${SMTP_USER}
      GF_SMTP_PASSWORD: ${SMTP_PASSWORD}
      GF_SMTP_FROM_ADDRESS: ${SMTP_USER}
      GF_SMTP_FROM_NAME: Student App Alerts
```

```bash
docker compose up -d grafana
```

Then use **Alerting → Contact points → Test** to send a test mail. Never commit real passwords to GitHub. Keep `alertmanager.yml` free of real credentials in the public repo (use placeholders or a private file).

---

## Troubleshooting (issues we actually hit)

| Problem | Cause | Fix |
|---|---|---|
| `No such file or directory` for `backend/pom.xml` | Commands were run from the home folder | `cd ~/CDEC-studentapp` first |
| `failed to read dockerfile` for the frontend | `frontend/Dockerfile` was empty or missing | Recreate it (step 3) |
| `/actuator/health` and `/actuator/prometheus` return 404 | Actuator dependency was not in `pom.xml` when the image was built | Add the dependencies, then `docker compose up -d --build backend` |
| Backend restarts: `Failed to bind properties ... percentiles.histogram ... to double[]` | The environment variable `MANAGEMENT_METRICS_DISTRIBUTION_PERCENTILES_HISTOGRAM_...` cannot express the hyphenated property | Use `SPRING_APPLICATION_JSON` as shown in the compose file |
| Backend restarts: `NullPointerException ... CgroupV2Subsystem ... anyController is null` | Java 17.0.2 (old image) cannot read cgroup v2 on newer Ubuntu | Use `maven:3.9-eclipse-temurin-17` in `backend/Dockerfile`. As a fallback add `JAVA_TOOL_OPTIONS: "-XX:-UseContainerSupport"` to the backend environment |
| Prometheus target `backend` DOWN, `lookup backend ... server misbehaving` | The backend container was not running (crash loop) | `docker compose logs --tail=40 backend` and fix the error shown |
| Browser: `ERR_CONNECTION_TIMED_OUT` on 9090 / 3000 | Ports not open in the AWS Security Group | Add inbound rules (see Prerequisites) |
| Grafana Alertmanager data source: "chosen a Mimir or Cortex implementation" | Wrong implementation selected | Set **Implementation** to **Prometheus** |
| Grafana Alert rules page is empty | Prometheus rules are not shown by default | Enable **Manage alerts via Alerting UI** on the Prometheus data source |
| Grafana contact point `grafana-default-email` not found | It does not exist in this Grafana version | Create a contact point under **Alerting → Contact points** |
| Grafana Active notifications shows only `Backend Down` | The page shows Grafana's own Alertmanager by default | Pick the Alertmanager data source in the dropdown at the top right |
| Alert rule with `IS ABOVE 0` fires while the backend is healthy | Wrong direction of the condition | Use **IS BELOW 1** for `up{job="backend"}` |
| `{job="system"}` returns nothing in Loki | `/var/log/syslog` is missing (rsyslog not installed) | `sudo apt install -y rsyslog`, then `docker compose restart alloy` |
| Loki shows no logs | Alloy or Loki not running, or time range too short | `docker compose ps \| grep -E "alloy\|loki"`, `docker compose logs --tail=20 alloy`, set the range to *Last 1 hour* |

Handy commands:

```bash
docker compose ps
docker compose logs --tail=40 backend
docker compose logs --tail=20 alloy
docker compose up -d --build backend     # rebuild only the backend
docker compose restart prometheus        # reload Prometheus configuration
```

---

## Security notes

- Do not commit passwords, SMTP app passwords or webhook URLs. Use a `.env` file and list it in `.gitignore`.
- Change the Grafana default password (`admin` / `admin`) on first login.
- Limit ports 8080, 9090, 9093 and 3000 to **My IP** in the Security Group. Only port 80 should be public.
- Alloy and cAdvisor use the Docker socket and host mounts. They are mounted read-only, but keep their ports closed to the internet.
- Pin image versions instead of `latest` before using this setup beyond a demo.
- Stop the EC2 instance when it is not in use to avoid unnecessary cost.
