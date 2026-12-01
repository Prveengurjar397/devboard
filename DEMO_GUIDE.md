 ~/hackthon-dev/devboard/DEMO_GUIDE.md
# 🚀 OpsMind AI — Live Demo & Application Integration Guide

This guide explains how to run a live container crash simulation, connect external applications to **OpsMind AI**, and verify automated incident and task generation.

---

## 🛠️ Step 1: Start Core Services

Ensure all core containers (`frontend`, `backend`, `postgres`, `ollama`) are running:

```bash
cd ~/hackthon-dev/devboard
docker compose up -d
```

Verify backend health:

```bash
curl http://localhost:8081/health
```

---

## 🔑 Step 2: Generate & Set Monitoring Token

1. Open the OpsMind AI Dashboard at **`http://localhost:8080`**.
2. Go to **Monitoring / Sources** and click **Add Source**.
3. Enter a source name (e.g., `Production-Docker-Host`) and copy the generated **Monitoring Token**.
4. In your terminal, set the token and start the Python monitoring agent:

```bash
export OPSMIND_MONITORING_TOKEN="YAHAN_APNA_TOKEN_PASTE_KARO"
python3 ~/hackthon-dev/devboard/monitoring/docker_monitor.py
```

> **Note:** Keep this terminal running in the background during the live demonstration.

---

## 💥 Step 3: Simulate Live Container Crashes (Practical Demo)

Open a **second terminal** and run any of the following scenarios to demonstrate real-time detection and AI root-cause analysis:

### Scenario 1: Database Connection Timeout (Payment Service)
```bash
docker rm -f opsmind-payment-service 2>/dev/null
docker run --name opsmind-payment-service alpine sh -c "echo 'CRITICAL ERROR: Database connection timeout on port 5432' && exit 1"
```

### Scenario 2: Out of Memory / OOM Crash (Auth Service)
```bash
docker rm -f opsmind-auth-service 2>/dev/null
docker run --name opsmind-auth-service alpine sh -c "echo 'FATAL ERROR: Out of memory (OOMKilled) in auth-worker' && exit 137"
```

### What Happens Automatically:
1. **Detection:** `docker_monitor.py` detects the `die` event for any container prefixed with `opsmind-`.
2. **Log Extraction:** Collects the last 50 lines of container logs (`docker logs --tail 50 <container_name>`).
3. **AI Analysis:** Local **Ollama (Llama 3.2)** analyzes the logs to identify the **Root Cause**, **Suggested Fix**, and **Severity**.
4. **Incident & Task Sync:** Sends a signed payload to `POST /monitoring/events`, creating an **Incident** and automatically linking an **Investigation Task** in PostgreSQL.

---

## 🔌 How External Applications Connect & Send Logs

If a team wants to onboard an existing application to **OpsMind AI**, there are two ways:

1. **Zero-Code Docker Integration (Recommended):**
   - Run the lightweight `docker_monitor.py` agent on the host server with the generated `OPSMIND_MONITORING_TOKEN`.
   - Prefix or label target containers with `opsmind-` (e.g., `opsmind-orders-api`). No changes to the application's source code are required.
2. **Direct REST API Ingestion:**
   - Any external service or CI/CD pipeline can push failure logs directly to `POST /monitoring/events` using the `Authorization: Bearer <TOKEN>` header.
