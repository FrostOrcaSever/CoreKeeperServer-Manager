# CoreKeeperServer-Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-2563eb?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0284c7?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-1d4ed8?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
</div>

CoreKeeperServer-Manager is a comprehensive, production‑ready solution designed to simplify the deployment, monitoring, and maintenance of CoreKeeper game servers. Whether you are running a single private instance or managing a fleet of servers for a community or commercial operation, this project provides a unified interface for configuration, automation, and real‑time diagnostics.

The repository contains everything you need to get a CoreKeeper server up and running on a Linux host, including a Docker‑based deployment pipeline, a web‑based control panel, and a set of command‑line utilities. The goal is to make server administration as painless as possible while keeping the underlying architecture flexible and extensible.

> **Note**
> This README assumes a basic familiarity with Linux command line tools, Docker, and networking concepts. If you are new to any of these topics, please review the introductory documentation in the `docs/` directory before proceeding.

---

## Overview

CoreKeeper is a popular sandbox survival game that relies heavily on a persistent world and real‑time multiplayer interactions. Running a server that offers low latency, high reliability, and easy updates is critical for a good player experience. CoreKeeperServer‑Manager tackles these challenges by:

- **Automating the entire lifecycle** of a CoreKeeper server: installation, configuration, update, and shutdown.
- **Providing a unified control panel** that exposes all management actions through a secure web interface.
- **Implementing robust monitoring** with Prometheus metrics, Grafana dashboards, and alerting rules.
- **Ensuring high availability** via Docker Compose orchestration and optional clustering features.
- **Encapsulating configuration** in a single, version‑controlled YAML file, enabling repeatable deployments and easy rollback.

The project is open‑source, community‑driven, and actively maintained. Contributions are welcome through issues and pull requests. Please read the `CONTRIBUTING.md` file for guidelines on how to get started.

---

## Key Features

- **Zero‑touch Docker deployment** – All server binaries, plugins, and dependencies are bundled in a Docker image that can be pulled from a registry or built locally.
- **Web‑based admin panel** – Built with Flask and React, the panel offers real‑time status, log streaming, and configuration editing.
- **Automatic updates** – The system checks for CoreKeeper updates on a configurable schedule, downloads the latest server build, and restarts the container with minimal downtime.
- **Back‑up and restore** – Scheduled world backups are stored in an S3‑compatible bucket or local volume, and can be restored with a single button press.
- **Custom plugin support** – Drop any plugin JAR into the `plugins/` directory and the manager will automatically load it on startup.
- **Prometheus metrics** – Exposes server uptime, player count, TPS, and resource usage for integration with existing observability stacks.
- **Grafana dashboards** – Pre‑configured dashboards illustrate key performance indicators and can be imported into any Grafana instance.
- **Alerting** – Configurable alerts for high latency, low TPS, or unexpected crashes, delivered via email, Slack, or webhook.
- **Cross‑platform** – While the primary target is Linux, the Docker images run on any platform that supports Docker.
- **Extensible CLI** – A set of command‑line utilities (`cksm start`, `cksm stop`, `cksm status`, etc.) allow for quick scripting and automation.
- **Secure by default** – All network ports are isolated, and the web panel requires TLS and HTTP Basic authentication (or JWT if integrated with an identity provider).

---

## Configuration

The core configuration file is `config.yaml`, located in the root of the repository. It is intentionally written in a human‑readable YAML format and contains all tunable parameters for the server, web panel, monitoring, and backup system.

Below is an annotated example of `config.yaml`. Each section is described in detail afterward.

```yaml
# General server settings
server:
 # Path inside the container where the world data will be stored
 world_path: /data/world
 # The port that the CoreKeeper server will listen on
 port: 7777
 # The maximum number of concurrent players
 max_players: 20
 # The directory where plugin JAR files are located
 plugins_dir: /data/plugins
 # Whether to enable automatic world backups
 auto_backup: true
 # Backup frequency in minutes
 backup_interval: 120
 # Location of the backup archive (local or S3)
 backup_target:
    type: s3
    bucket: corekeeper-backups
    region: us-east-1
    access_key: ${AWS_ACCESS_KEY_ID}
    secret_key: ${AWS_SECRET_ACCESS_KEY}
    endpoint: https://s3.amazonaws.com

# Web panel configuration
webpanel:
 # Host and port for the Flask backend
 host: 0.0.0.0
 port: 5000
 # Enable TLS (requires certificate and key files)
 tls:
    enabled: false
    cert_path: /etc/ssl/certs/cksm.crt
    key_path: /etc/ssl/private/cksm.key
 # Authentication method
 auth:
    type: basic
    username: admin
    password: ${WEBPANEL_PASSWORD}

# Monitoring configuration
monitoring:
 # Enable Prometheus metrics
 prometheus_enabled: true
 # Exporter port
 exporter_port: 9100
 # Grafana dashboard provisioning
 grafana:
    enabled: true
    dashboards_path: /etc/grafana/dashboards
    datasource_url: http://prometheus:9090

# Alerting configuration
alerting:
 # Enable email alerts
 email:
    enabled: true
    smtp_server: smtp.gmail.com
    smtp_port: 587
    username: ${ALERT_EMAIL_USER}
    password: ${ALERT_EMAIL_PASS}
    from_address: alerts@cksm.example.com
    recipients:
      - ops@example.com
 # Slack webhook
 slack:
    enabled: true
    webhook_url: ${SLACK_WEBHOOK_URL}
 # Thresholds
 thresholds:
    tps_low: 10
    latency_high: 200
```

### Section Breakdown

- **server** – All runtime parameters for the CoreKeeper server. The `world_path` is a Docker volume that persists across container restarts. `max_players` is enforced by the server binary. The backup system can target either a local directory or an S3 bucket; credentials are passed via environment variables for security.

- **webpanel** – The Flask backend and optional TLS settings. Basic authentication is the default; you can swap it out for JWT or integrate with an OAuth provider by modifying the `auth.type` field. The panel exposes endpoints for log streaming, configuration editing, and backup management.

- **monitoring** – Prometheus metrics are automatically scraped if `prometheus_enabled` is set to true. Grafana dashboards are pre‑generated and can be loaded into any Grafana instance by pointing to the `dashboards_path`. The exporter port must be exposed in the Docker Compose file.

- **alerting** – Two alert channels are supported: email and Slack. Each channel has its own threshold settings. For example, if the TPS (ticks per second) falls below 10 or latency exceeds 200 ms, an alert will be sent to the configured recipients.

> **Tip**
> Use Docker secrets or environment variable files (`.env`) to store sensitive data such as passwords and keys. The `config.yaml` file references them with `${VAR_NAME}` syntax.

---
