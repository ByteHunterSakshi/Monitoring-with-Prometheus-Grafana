# CDEC Student App – Dockerized Deployment with Monitoring

A full-stack **Student Registration** application deployed with **Docker Compose**, along with a complete **monitoring stack** (Prometheus, Grafana, Node Exporter, cAdvisor).

With a single command, you get the whole system running: database, backend, frontend, and dashboards.

---

## Table of Contents

1. [Architecture](#architecture)
2. [Tech Stack](#tech-stack)
3. [Project Structure](#project-structure)
4. [Prerequisites](#prerequisites)
5. [Step 1: Install Docker and Tools](#step-1-install-docker-and-tools)
6. [Step 2: Clone the Repository](#step-2-clone-the-repository)
7. [Step 3: Create the Dockerfiles](#step-3-create-the-dockerfiles)
8. [Step 4: Configure the Frontend](#step-4-configure-the-frontend)
9. [Step 5: Configure Prometheus](#step-5-configure-prometheus)
10. [Step 6: Create docker-compose.yml](#step-6-create-docker-composeyml)
11. [Step 7: Validate, Build and Run](#step-7-validate-build-and-run)
12. [Access the Services](#access-the-services)
13. [Verify the Database](#verify-the-database)
14. [Set Up Grafana Dashboards](#set-up-grafana-dashboards)
15. [Testing the Monitoring](#testing-the-monitoring)
16. [Useful Commands](#useful-commands)
17. [Security Notes](#security-notes)

---

## Architecture

```
                        ┌─────────────┐
   User Browser ──────► │  Frontend   │ :80   (Nginx serving built app)
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │   Backend   │ :8080 (Spring Boot, Java 17)
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │   MariaDB   │ :3306 (student_db)
                        └─────────────┘

   Monitoring:
   Node Exporter (host metrics) ─┐
   cAdvisor (container metrics) ─┼──► Prometheus :9090 ──► Grafana :3000
   Prometheus (self metrics)    ─┘
```

All services run on a shared Docker bridge network called `monitoring`, so they can reach each other by container/service name (for example, the backend connects to `db`).

---

## Tech Stack

| Layer        | Technology                          |
|--------------|-------------------------------------|
| Frontend     | Node.js / npm build, served by Nginx |
| Backend      | Java 17, Spring Boot, Maven          |
| Database     | MariaDB                              |
| Containers   | Docker, Docker Compose v2            |
| Monitoring   | Prometheus, Grafana, Node Exporter, cAdvisor |

---

## Project Structure

```
CDEC-studentapp/
├── backend/
│   └── Dockerfile              # Builds and runs the Spring Boot app
├── frontend/
│   ├── Dockerfile              # Builds the frontend and serves it with Nginx
│   └── .env                    # Frontend environment variables (e.g. backend URL)
├── monitoring/
│   └── prometheus.yml          # Prometheus scrape configuration
└── docker-compose.yml          # Defines and connects all services
```

---

## Prerequisites

- An Ubuntu server or VM (cloud instance such as AWS EC2 works well)
- A user with `sudo` access
- Open ports in your firewall / security group: **80, 8080, 9090, 3000**

---

## Step 1: Install Docker and Tools

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git vim
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

What this does:

- Installs Docker, Docker Compose v2, Git and Vim.
- Enables Docker to start automatically on boot.
- Adds your user to the `docker` group so you can run Docker commands without `sudo`.
- `newgrp docker` applies the group change immediately (no re-login needed).

---

## Step 2: Clone the Repository

```bash
git clone https://github.com/jambhulkarcloudblitz-alt/CDEC-studentapp.git
cd CDEC-studentapp
```

---

## Step 3: Create the Dockerfiles

### Backend – `backend/Dockerfile`

```dockerfile
FROM maven:3.8.5-openjdk-17
COPY . /app
WORKDIR /app
RUN mvn clean package -DskipTests
EXPOSE 8080
WORKDIR /app/target
CMD ["java", "-jar", "student-registration-backend-0.0.1-SNAPSHOT.jar"]
```

Explanation:

1. Starts from an image that already has Maven and Java 17.
2. Copies the backend source code into `/app`.
3. Builds the project into a JAR file (tests are skipped to make the build faster).
4. Exposes port `8080` and runs the generated JAR.

### Frontend – `frontend/Dockerfile`

```dockerfile
FROM ubuntu:latest
RUN apt update && apt install nodejs npm nginx -y
COPY . /app
WORKDIR /app
RUN npm install
RUN npm run build
RUN cp -r /app/dist/* /var/www/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Explanation:

1. Starts from Ubuntu and installs Node.js, npm and Nginx.
2. Copies the frontend code, installs dependencies and builds the production files into `dist/`.
3. Copies the built files into Nginx's web root (`/var/www/html/`).
4. Runs Nginx in the foreground so the container stays alive.

---

## Step 4: Configure the Frontend

Create or edit the environment file:

```bash
vim frontend/.env
```

Put the backend API URL in this file (for example, pointing to `http://<server-ip>:8080`). Because the frontend runs in the user's browser, use the server's public IP or domain, not the Docker service name.

---

## Step 5: Configure Prometheus

```bash
mkdir -p monitoring
vim monitoring/prometheus.yml
```

```yaml
global:
  scrape_interval: 15s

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
```

Prometheus collects (scrapes) metrics every **15 seconds** from three sources:

| Job             | What it monitors                         |
|-----------------|------------------------------------------|
| `prometheus`    | Prometheus itself                        |
| `node-exporter` | The host server (CPU, RAM, disk, network)|
| `cadvisor`      | Every Docker container                   |

---

## Step 6: Create docker-compose.yml

```bash
vim docker-compose.yml
```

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
      - prometheus_data:/prometheus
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

volumes:
  mariadb_data:
  prometheus_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

### Services at a glance

| Service         | Container Name        | Port  | Purpose                                      |
|-----------------|-----------------------|-------|----------------------------------------------|
| `db`            | `monitoring-db`       | 3306 (internal) | MariaDB database with a health check |
| `backend`       | `monitoring-backend`  | 8080  | Spring Boot REST API                         |
| `frontend`      | `monitoring-frontend` | 80    | Web UI served by Nginx                       |
| `prometheus`    | `prometheus`          | 9090  | Collects and stores metrics                  |
| `grafana`       | `grafana`             | 3000  | Dashboards and visualization                 |
| `node-exporter` | `node-exporter`       | 9100 (internal) | Host machine metrics               |
| `cadvisor`      | `cadvisor`            | 8080 (internal) | Per-container metrics              |

### Key design points

- **Startup order:** The backend waits until the database is *healthy* (`service_healthy`), not just started. This prevents connection errors on first boot.
- **Persistent data:** Named volumes (`mariadb_data`, `prometheus_data`, `grafana_data`) keep your data safe even if containers are removed.
- **Auto-restart:** `restart: always` brings services back after a crash or server reboot.
- **Read-only mounts:** Host paths are mounted with `:ro` so monitoring tools can read but never modify the host.
- **Shared network:** All services communicate over the `monitoring` bridge network using service names.

---

## Step 7: Validate, Build and Run

**1. Validate the compose file** (prints nothing but the message if the syntax is correct):

```bash
docker compose config -q && echo "File is OK"
```

**2. Build images and start all containers in the background:**

```bash
docker compose up -d --build
```

**3. Check that everything is running:**

```bash
docker compose ps
```

All services should show a status of `running` (and `healthy` for the database).

---

## Access the Services

Replace `<ip>` with your server's IP address.

| Service        | URL                          |
|----------------|------------------------------|
| Student App (Frontend) | `http://<ip>`        |
| Backend API    | `http://<ip>:8080`           |
| Prometheus     | `http://<ip>:9090`           |
| Prometheus Targets | `http://<ip>:9090/targets` |
| Grafana        | `http://<ip>:3000`           |

Grafana default login: `admin` / `admin` (you will be asked to change the password on first login).

---

## Verify the Database

Check that student records are being saved:

```bash
docker exec -it monitoring-db mariadb -uroot -pRedhat123 student_db -e "select * from user;"
```

Register a student through the frontend, then run this command to confirm the data appears in the table.

---

## Set Up Grafana Dashboards

### 1. Verify Prometheus targets

Open `http://<ip>:9090/targets`. All three targets (`prometheus`, `node-exporter`, `cadvisor`) should show **UP**.

### 2. Add Prometheus as a data source in Grafana

1. Open `http://<ip>:3000` and log in.
2. Go to **Connections → Data sources → Add data source → Prometheus**.
3. Set the URL to: `http://prometheus:9090`
4. Click **Save & test**.

> Use `prometheus` (the service name), not `localhost`, because Grafana runs inside its own container on the Docker network.

### 3. Import ready-made dashboards

Go to **Dashboards → New → Import**, enter the ID, choose your Prometheus data source, and click **Import**.

| Dashboard ID | Name          | What it shows                                                                 |
|--------------|---------------|-------------------------------------------------------------------------------|
| **1860**     | Node Exporter Full | Your server's CPU, RAM, disk and network usage                           |
| **14282**    | cAdvisor      | CPU, RAM and network of every container (frontend, backend, db, Grafana, Prometheus) |
| **19105**    | Prometheus    | Health and performance of Prometheus itself                                   |

---

## Testing the Monitoring

Generate some activity and watch the graphs change in Grafana.

### Test host CPU load (Dashboard 1860)

Runs a busy loop for 60 seconds in the background:

```bash
timeout 60 sh -c 'while true; do :; done' &
```

You should see CPU usage spike on the Node Exporter dashboard.

### Test container metrics (Dashboard 14282)

Stop and start the frontend container and watch it disappear and reappear in the cAdvisor dashboard:

```bash
docker stop monitoring-frontend
docker start monitoring-frontend
```

### Test backend traffic

Send 200 requests to the backend and observe the network/CPU graphs for the backend container:

```bash
for i in $(seq 1 200); do curl -s http://localhost:8080/api/health > /dev/null; done
```

### Check Prometheus itself (Dashboard 19105)

Open this dashboard to confirm Prometheus is scraping targets correctly and running healthily.

---

## Useful Commands

| Task                              | Command                                   |
|-----------------------------------|-------------------------------------------|
| View running containers           | `docker compose ps`                       |
| View logs of all services         | `docker compose logs -f`                  |
| View logs of one service          | `docker compose logs -f backend`          |
| Restart one service               | `docker compose restart backend`          |
| Stop everything                   | `docker compose down`                     |
| Stop and delete all data (volumes)| `docker compose down -v`                  |
| Rebuild after code changes        | `docker compose up -d --build`            |

---

## Security Notes

This setup is meant for **learning and demos**. Before using anything like it in production:

- **Do not hardcode passwords** (`Redhat123`) in `docker-compose.yml`. Use a `.env` file or Docker secrets, and add it to `.gitignore`.
- **Change the default Grafana password** (`admin/admin`).
- **Do not use the `root` database user** for the application. Create a dedicated user with limited permissions.
- **Pin image versions** instead of using `latest` so builds are reproducible.
- **Restrict open ports.** Only expose 80 publicly; keep 8080, 9090 and 3000 behind a firewall, VPN or reverse proxy.
- cAdvisor runs with `privileged: true`, which is powerful. Limit access to the monitoring network.

---

## Troubleshooting

| Problem | Possible fix |
|---------|--------------|
| `permission denied` when running Docker | Run `newgrp docker` or log out and log in again |
| Backend keeps restarting | Check `docker compose logs backend`; usually the DB credentials or URL are wrong |
| Frontend cannot reach backend | Check the API URL in `frontend/.env` and that port 8080 is open |
| Prometheus target shows **DOWN** | Verify the container is running and the name in `prometheus.yml` matches the service name |
| Grafana shows "No data" | Confirm the data source URL is `http://prometheus:9090` and the correct dashboard data source is selected |
