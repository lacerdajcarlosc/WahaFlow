# Automate your WhatsApp workflows with WAHA + n8n

# 🚀 WAHA + n8n + PostgreSQL + Redis (Docker on WSL)

This project spins up a complete environment using **Docker Compose** running inside **WSL (Ubuntu on Windows)**, integrating:

- 🟢 **WAHA** (WhatsApp HTTP API)
- 🟡 **n8n** (Workflow automation)
- 🐘 **PostgreSQL** (Database)
- 🔴 **Redis** (Cache / queues)
- 🌐 Dedicated Docker network (`waha-network`)
- 💾 Persistent volumes for data

---

## 📦 Services Overview

- **redis**  
  Used by WAHA for cache/queues  
  Port: `6379`

- **postgres**  
  Database for n8n and other services  
  Port: `5432`  
  Persistent volume: `pgdata`

- **waha**  
  WhatsApp HTTP API  
  Port: `3000`  
  Volumes:
  - `waha_sessions` → WhatsApp sessions  
  - `waha_media` → Received/sent media  

- **n8n**  
  Workflow automation tool  
  Port: `5678`  
  Volume: `n8n_data`  
  Basic auth enabled:
  - User: `admin`
  - Password: `admin`

---

## 🖥️ Requirements

- Windows 10/11
- **WSL** with **Ubuntu** installed
- **Docker Desktop** with WSL integration enabled
- **Docker Compose** working inside WSL

Check versions:

```bash
docker --version
docker compose version

## ▶️ How to Run

In your WSL Ubuntu terminal, inside the project folder:

docker compose up -d


## To see logs:

docker compose logs -f


## To stop everything:

docker compose down

## 🌐 Access URLs

WAHA API:
👉 http://localhost:3000

n8n:
👉 http://localhost:5678

Login:

User: admin

Password: admin

PostgreSQL:
Host: localhost
Port: 5432
User: default
Password: default
Database: default

Redis:
Host: localhost
Port: 6379
Password: default

## 🔗 WAHA + n8n Integration

WAHA is configured to send webhooks to n8n:

WHATSAPP_HOOK_URL=http://n8n:5678/webhook
WHATSAPP_HOOK_EVENTS=message


This means:

Every incoming WhatsApp message can trigger a n8n workflow

You must create a Webhook node in n8n to receive these events

## 💾 Persistent Volumes

Data is not lost when containers restart:

pgdata → PostgreSQL data

waha_sessions → WhatsApp sessions

waha_media → WhatsApp media

n8n_data → n8n data and workflows

## 🛠️ Important Notes

The project uses a dedicated Docker network: waha-network

All containers communicate using service names (e.g. postgres, redis, n8n)

Even though Docker runs inside WSL (Ubuntu on Windows), all ports are exposed to localhost on Windows

## 📄 docker-compose.yml

This project is based on a docker-compose.yml file that defines:

Redis

PostgreSQL

WAHA

n8n

A dedicated bridge network

Persistent volumes

## 📌 Tip

If you plan to use this in production, make sure to:

Change default passwords

Secure n8n with stronger credentials

Review exposed ports and firewall rules