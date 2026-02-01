# Real-Time Monitoring of ECS Fargate Tasks Using Amazon CloudWatch

## 📌 Project Overview
This project demonstrates the deployment of a **containerized Grafana application on Amazon ECS using Fargate** and the configuration of a **CloudWatch dashboard** to monitor ECS task performance metrics in real time.

A custom CloudWatch dashboard was created with **CPUUtilization and MemoryUtilization widgets** to observe live performance behavior of the running ECS task.

---

## 🛠️ Services Used
- Amazon ECS (Fargate)
- Amazon CloudWatch
- Amazon VPC
- AWS Security Groups
- Docker (Grafana container image)

---

## 📋 Task Summary
- Deployed a Grafana container on **Amazon ECS using Fargate**
- Configured ECS **task definition with CPU and memory settings**
- Created a **CloudWatch dashboard** to monitor ECS task performance
- Added **CPUUtilization and MemoryUtilization widgets**
- Verified **real-time metric changes** during runtime

---

## ⚙️ Configuration Details

### ECS Task Definition
- **Launch Type:** Fargate
- **CPU Allocation:** Configured in task definition
- **Memory Allocation:** Configured in task definition
- **Container Image:** grafana/grafana
- **Exposed Port:** 3000

---

### CloudWatch Dashboard Configuration
The CloudWatch dashboard was configured to display:

- **CPUUtilization**
- **MemoryUtilization**

These widgets allow **real-time monitoring** of ECS task resource usage, enabling proactive troubleshooting and performance optimization.

---

## 📊 Monitoring Metrics

### Key Metrics Observed
- CPU utilization percentage
- Memory utilization percentage
- Real-time metric fluctuations based on container activity

---

## 📸 Screenshots Evidence

### 1️⃣ ECS Cluster & Running Service
![ECS Cluster and Service](Week-7/one.png)

### 2️⃣ ECS Task Definition (CPU & Memory Settings)
![Task Definition CPU & Memory](Week-7/two.png)

### 3️⃣ CloudWatch Dashboard (CPU & Memory Widgets)
![CloudWatch Dashboard](Week-7/three.png)

### 4️⃣ Real-Time Change in Metrics
![Real-Time Metrics](Week-7/four.png)

---

## 🎯 Key Learnings
- Deploying containerized workloads using ECS Fargate
- Configuring CPU and memory allocations for ECS tasks
- Creating custom CloudWatch dashboards
- Monitoring application performance in real time
- Understanding performance behavior of containerized workloads

---

## 🚀 Use Case
This setup is ideal for:
- Application performance monitoring
- Capacity planning
- Troubleshooting ECS workloads
- Observability in container-based cloud architectures
