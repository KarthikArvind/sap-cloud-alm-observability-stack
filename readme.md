# SAP Cloud ALM Observability Stack
### Prometheus + Grafana Integration for SAP Platform Governance

---

## 🚀 Overview

This project extends SAP Cloud ALM monitoring capabilities into an open observability stack using:

- Prometheus (Metric collection & storage)
- Grafana (Visualization & KPI dashboards)
- Docker (Containerized deployment)

The solution enables independent monitoring, KPI governance, SLA validation, and business transaction performance visibility outside SAP native dashboards.

Designed for:
- SAP Basis / Platform Teams
- RISE with SAP Governance
- Cloud Operations & Architecture
- Technical Leadership Reporting

---

## 🏗 Architecture

![Architecture Diagram](architecture/architecture-diagram.png)

### Data Flow

SAP Cloud ALM → Prometheus → Grafana

1. Prometheus scrapes SAP Cloud ALM Metrics API
2. OAuth2 client credentials used for secure access
3. Metrics stored in Prometheus TSDB (30-day retention)
4. Grafana consumes Prometheus via PromQL
5. Custom recording rules generate governance KPIs

---

## 📊 Metrics Collected

### Health Monitoring (HM)
- ABAP Response Time
- Running Workprocesses
- HANA Disk Usage
- Instance Availability

### Real User Monitoring (RUM)
- VA01 Response Time
- VA02 Response Time
- ME21N Response Time

Custom example metric:va01_avg_response_time


---

## 🔐 Security Design

- OAuth2 client credentials authentication
- Secrets externalized via environment variables
- .env excluded from version control
- Designed for production hardening (Docker secrets supported)

---

## ⚙️ Deployment

### 1️⃣ Clone Repository

```bash
git clone https://github.com/KarthikArvind/sap-cloud-alm-observability-stack.git
cd sap-cloud-alm-observability-stack