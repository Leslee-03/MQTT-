# Smart Home MQTT Pub/Sub System
### Node-RED + Mosquitto · Complete Setup Guide

---

## System Overview

| Role | Details |
|---|---|
| **Publisher 1** | Temperature & Humidity sensor (injects every 5 s) |
| **Publisher 2** | Motion & Security sensor (injects every 7 s) |
| **Wildcard Subscriber** | `home/#` — receives ALL home/ messages |
| **Broker** | Mosquitto MQTT on `localhost:1883` |
| **Dashboard** | Node-RED Dashboard (`node-red-dashboard`) |

### Topic Tree

```
home/
├── livingroom/
│   ├── temperature   QoS 1, retain=false  (Publisher 1)
│   └── humidity      QoS 1, retain=false  (Publisher 1)
├── frontdoor/
│   └── motion        QoS 2, retain=false  (Publisher 2)
├── garage/
│   └── motion        QoS 2, retain=false  (Publisher 2)
├── backyard/
│   └── motion        QoS 2, retain=false  (Publisher 2)
└── status/
    ├── security      QoS 0, retain=TRUE   (Publisher 2 heartbeat)
    └── nodered       QoS 1, retain=TRUE   (LWT — auto-publish on disconnect)
```

---

## Prerequisites

- Node.js 18+ and npm
- Node-RED 3.x
- Mosquitto MQTT broker

---

## Step 1 — Install Mosquitto

### Ubuntu / Debian
```bash
sudo apt update
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
```

### macOS (Homebrew)
```bash
brew install mosquitto
brew services start mosquitto
```

### Windows
Download the installer from https://mosquitto.org/download/

**Verify it's running:**
```bash
mosquitto_pub  -t test -m hello
mosquitto_sub  -t test
# You should see "hello" printed
```

---

## Step 2 — Install Node-RED

```bash
npm install -g --unsafe-perm node-red
node-red
# Open browser: http://localhost:1880
```

---

## Step 3 — Install Node-RED Dashboard

In the Node-RED UI:
1. Click the hamburger menu (top-right) → **Manage palette**
2. Search for **node-red-dashboard**
3. Click **Install**

Or via terminal:
```bash
cd ~/.node-red
npm install node-red-dashboard
# Restart Node-RED
```

---

## Step 4 — Import the Flow

1. Open Node-RED at http://localhost:1880
2. Click **≡ Menu → Import**
3. Paste the contents of `smart_home_flow.json`
4. Click **Import** then **Deploy**

---

## Step 5 — Verify the MQTT Broker Config

In the flow, double-click any **mqtt out** or **mqtt in** node, then click the pencil icon next to the broker. Confirm:

| Setting | Value |
|---|---|
| Server | `localhost` |
| Port | `1883` |
| Client ID | `nodered-smarthome` |
| Protocol | MQTT v3.1.1 |

---

## Step 6 — Open the Dashboard

Navigate to: **http://localhost:1880/ui**

You should see:
- 🌡 Temperature gauge (live, updates every 5 s)
- 💧 Humidity gauge (live, updates every 5 s)
- 🚨 Motion events bar chart (updates every 7 s)
- 📡 Security status text panel

---

## Step 7 — Monitor Messages (CLI)

Open a terminal and subscribe to the wildcard topic:

```bash
# Subscribe to everything under home/
mosquitto_sub -v -t "home/#"

# Expected output:
# home/livingroom/temperature {"value":23.4,"unit":"C","ts":"..."}
# home/livingroom/humidity    {"value":61.2,"unit":"%","ts":"..."}
# home/frontdoor/motion       {"detected":true,"room":"frontdoor","ts":"..."}
# home/status/security        {"online":true,"lastSeen":"...","activeSensor":"frontdoor"}
```

Subscribe with specific QoS:
```bash
mosquitto_sub -v -t "home/#" -q 2
```

Check retained messages:
```bash
# Status is retained — you'll get it immediately on connect:
mosquitto_sub -v -t "home/status/security" -C 1
```

---

## QoS Demonstration

### QoS 0 — Fire and forget
```bash
# Publisher: no acknowledgement
mosquitto_pub -t "home/status/security" -m '{"test":true}' -q 0 -r
# Message delivered once, no retry, broker stores due to retain flag
```

### QoS 1 — At least once
```bash
# Publisher retries until broker ACKs
mosquitto_pub -t "home/livingroom/temperature" -m '{"value":25.0}' -q 1
# Node-RED shows message even if first delivery was lost
```

### QoS 2 — Exactly once (4-way handshake)
```bash
# PUBLISH → PUBREC → PUBREL → PUBCOMP
mosquitto_pub -t "home/frontdoor/motion" -m '{"detected":true}' -q 2
# Critical: security event guaranteed to arrive exactly once
```

### Retained messages
```bash
# Subscribe after publisher has already sent — you still get last status:
mosquitto_sub -t "home/status/security" -v
# Output: home/status/security {"online":true,...}  ← immediately
```

---

## Flow Architecture

```
[Inject every 5s]
       │
       ▼
[Publisher 1: fn_temp_sensor]
  ├──► MQTT OUT: home/livingroom/temperature  (QoS 1)
  └──► MQTT OUT: home/livingroom/humidity     (QoS 1)

[Inject every 7s]
       │
       ▼
[Publisher 2: fn_motion_sensor]
  ├──► MQTT OUT: home/+/motion                (QoS 2)
  └──► MQTT OUT: home/status/security         (QoS 0, retain)

[MQTT IN: home/#]  ← Wildcard Subscriber
       │
       ▼
[fn_router] ──► out1: temperature ──► ui_gauge_temp
            ──► out2: humidity    ──► ui_gauge_hum
            ──► out3: motion      ──► ui_chart_motion
            ──► out4: status      ──► ui_text_status
```

---

## Video Demo Script

### Section 1: Pub/Sub Roles (2 min)
- Point at Inject + Function nodes: "These are our publishers"
- Show fn_temp_sensor code — two output wires, two MQTT topics
- Point at `mqtt in home/#`: "This single node is our wildcard subscriber"
- Show fn_router: "It sorts incoming messages to the right dashboard widget"

### Section 2: Wildcards (1.5 min)
- Explain `+` vs `#`: single-level vs multi-level
- Show `home/+/motion` would match frontdoor, garage, backyard but NOT status
- Show `home/#` matches everything — one subscriber for all rooms
- Demo with mosquitto_sub in a terminal window

### Section 3: QoS vs Retained (2 min)
- Open Mosquitto logs or Node-RED debug sidebar
- Publish QoS 0 to status — show it arrives once, no handshake log
- Publish QoS 1 to temperature — show PUBACK in debug
- Publish QoS 2 to motion — show the 4-message exchange
- Stop Node-RED, subscribe via CLI, restart Node-RED — show retained message arrives before any new publish

---

## File Index

| File | Purpose |
|---|---|
| `smart_home_flow.json` | Import into Node-RED |
| `message_log.txt`      | Sample log showing 3 topics + status |
| `dashboard.html`       | Standalone browser dashboard (no broker needed) |
| `README.md`            | This setup guide |
