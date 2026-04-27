# 🛡️ CyberShield Ops

A full-stack cybercrime detection and response system that simulates a lightweight Security Operations Center (SOC).  
It ingests simulated attack data, detects suspicious behaviour using rule-based logic, and visualises alerts through a real-time dashboard.

---

## 🚀 Overview

CyberShield Ops demonstrates how modern security engineering systems are built by combining:

- Attack simulation (Python)
- Backend detection engine (.NET)
- Structured data storage (SQL)
- Real-time dashboard (Next.js)

The system mimics real-world cybercrime detection workflows used in fraud prevention, trust & safety, and SOC environments.

---

## 🧱 Architecture

```
+---------------------------+
|  Python Attack Simulator  |
|  (Log Generation Layer)   |
+------------+--------------+
             |
             v
+---------------------------+
|   .NET Core API          |
| (Ingestion + Detection)  |
+------------+--------------+
             |
             v
+---------------------------+
|   SQL Database           |
| (Logs + Alerts Storage)  |
+------------+--------------+
             |
             v
+---------------------------+
| Next.js Dashboard        |
| (Monitoring & UI Layer)  |
+---------------------------+
```

## ⚙️ Tech Stack

### Backend
- C#
- .NET Web API

### Frontend
- Next.js (TypeScript)

### Simulation Layer
- Python

### Database
- PostgreSQL / SQL Server

---

## 🔥 Features

### 🐍 Attack Simulation
- Generates realistic cyber events:
  - Login failures
  - Suspicious IP behaviour
  - Normal traffic patterns

---

### 🧠 Detection Engine
- Rule-based anomaly detection:
  - Brute force login detection
  - IP spike detection
  - Behavioural anomalies

---

### 🚨 Alert System
- Severity-based classification:
  - Low
  - Medium
  - High
- Structured incident storage

---

### 📊 Security Dashboard
- Real-time log monitoring
- Alert investigation interface
- Security metrics overview

Built with Next.js for fast, modern UI rendering.

---

## 🔄 System Flow

1. Python simulator generates synthetic attack data  
2. Data is ingested by .NET API  
3. Detection engine evaluates and processes events  
4. Alerts are stored in SQL database  
5. Dashboard visualises logs and incidents  

---

## 🎯 Purpose

This project was built to demonstrate:

- Full-stack engineering capability  
- Cybersecurity and SOC-style thinking  
- Backend API design using .NET  
- Event-driven data processing  
- Basic cybercrime detection logic  

---

## 🛠️ Running the Project (MVP)

### Backend (.NET)
```bash
dotnet run
