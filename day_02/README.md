# Day 02 - Understanding the ELK Stack

ELK Stack is the core of this lab's SIEM setup. Here's a breakdown of what it is and how it works.

## What is the ELK Stack?

ELK stands for three main open-source tools that work together:

- **Elasticsearch** — The core database. Stores, indexes, and queries data in JSON format with high efficiency
- **Logstash** — The pipeline. Collects logs from various sources, transforms and normalizes them, then sends to Elasticsearch
- **Kibana** — The UI. Connects to Elasticsearch and lets you explore data, build charts, and design dashboards

## Data Collection — Beats vs Elastic Agent

To get data into Elastic, you need agents installed on your servers.

- **Beats** — Lightweight standalone binaries. You install a separate one for each data type
- **Elastic Agent** — Single binary that does everything. The modern replacement for Beats.

### Types of Beats

| Beat       | Collects                           |
| ---------- | ---------------------------------- |
| Filebeat   | Logs                               |
| Metricbeat | System metrics (CPU, memory, disk) |
| Packetbeat | Network traffic                    |
| Winlogbeat | Windows event logs                 |
| Auditbeat  | Audit framework data               |
| Heartbeat  | Uptime monitoring                  |

## Why does it matter?

In this lab, the Windows and Ubuntu servers use Elastic Agent to forward logs to Elasticsearch.
Kibana is then used to search through those logs and investigate alerts — which is the core SOC analyst workflow.
