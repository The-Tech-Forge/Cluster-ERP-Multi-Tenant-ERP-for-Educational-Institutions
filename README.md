# 📚 Cluster ERP Documentation

> **Cluster ERP** is a modern multi-tenant Educational ERP platform built to digitally transform educational institutions through a scalable, cloud-native architecture. The platform enables organizations to manage multiple schools from a single deployment while providing dedicated portals for administrators, teachers, students, and parents.

---

# Table of Contents

* Product Overview
* Key Features
* System Architecture
* Repository Structure
* Technology Stack
* Deployment Architecture
* Repository Details
* Monitoring & Observability
* Security
* Future Roadmap
* License

---

# Product Overview

Cluster ERP is designed as a **Software as a Service (SaaS)** platform where a single deployment serves multiple organizations while ensuring complete tenant isolation.

An organization can onboard itself, create one or more schools, manage users, and operate all educational workflows from a centralized platform.

The system follows a modular architecture with separate repositories for:

* Web ERP
* Super Admin Portal
* Backend APIs
* Mobile Application
* Monitoring Infrastructure
* VPN Infrastructure

---

# Key Features

## Multi-Tenant SaaS

* Single deployment
* Multiple organizations
* Multiple schools per organization
* Tenant isolation
* Centralized administration

## Academic Management

* Student Management
* Teacher Management
* Staff Management
* Admissions
* Attendance
* Timetable
* Fees
* Library
* Examination
* Learning Management System (LMS)
* Notifications

## Platform Management

* Organization Management
* School Management
* User Management
* Role Based Access Control
* Authentication
* Audit Logging

---

# System Architecture

```text
                    Internet
                        │
                        ▼
                Reverse Proxy / Load Balancer
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
 Cluster Frontend              Cluster Admin Frontend
        │                               │
        └───────────────┬───────────────┘
                        │
                        ▼
              Cluster Monolith Backend
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
    PostgreSQL       Redis         File Storage
                        │
                        ▼
              Prometheus Metrics
                        │
                        ▼
                   Grafana Dashboard
                        ▲
                        │
                 WireGuard VPN Only
```

---

# Repository Structure

```text
cluster-erp/

├── cluster-frontend/
│
├── cluster-admin-frontend/
│
├── cluster-monolith-backend/
│
├── cluster-app/
│
├── monitoring/
│
└── vpn/
```

---

# Technology Stack

## Frontend

* React
* TypeScript
* Tailwind CSS
* Zustand
* React Router
* Axios

## Backend

* NestJS
* TypeScript
* PostgreSQL
* TypeORM
* Redis
* JWT Authentication
* Docker

## Mobile

* Flutter
* Dart

## Infrastructure

* Docker
* Docker Compose
* Nginx
* WireGuard VPN

## Monitoring

* Prometheus
* Grafana
* Node Exporter
* NestJS Metrics

---

# Deployment Architecture

The platform is deployed as a cloud-hosted multi-tenant application.

Each request passes through the reverse proxy before reaching the backend. The backend identifies the tenant, applies tenant-specific configuration, and serves data from the shared infrastructure while maintaining logical isolation.

Infrastructure components include:

* Frontend
* Backend
* PostgreSQL
* Redis
* Monitoring Stack
* VPN Gateway

---

# Repository Details

## 1. Cluster Frontend

The primary ERP web application used by schools for day-to-day operations.

### Responsibilities

* Authentication
* Dashboard
* Student Management
* Teacher Management
* Attendance
* Fees
* Examination
* LMS
* Reports
* Settings

---

## 2. Cluster Admin Frontend

Platform administration portal used by the SaaS provider.

### Responsibilities

* Create Organizations
* Manage Organizations
* Create Schools
* Manage Schools
* Platform Users
* Subscription Management (future)
* Platform Analytics
* Global Configuration

---

## 3. Cluster Monolith Backend

The core NestJS backend powering the complete platform.

### Responsibilities

* REST APIs
* Authentication
* Authorization
* Tenant Resolution
* Business Logic
* Database Operations
* Metrics Export
* Notification Services
* File Management

---

## 4. Cluster App

Flutter application for students and teachers.

### Features

* Attendance
* Timetable
* Homework
* LMS
* Notifications
* Exam Results
* Profile
* Academic Updates

---

## 5. Monitoring

Infrastructure observability stack.

### Components

* Prometheus
* Grafana
* Node Exporter
* Application Metrics

### Monitored Metrics

* CPU
* Memory
* Disk
* Network
* API Response Time
* Request Count
* Error Rate
* JVM/Node Process Metrics
* Application Health

---

## 6. VPN

Secure infrastructure access using WireGuard.

### Purpose

Monitoring dashboards are intentionally isolated from the public internet.

Only authenticated VPN users can access:

* Grafana
* Internal monitoring services
* Infrastructure dashboards

This design reduces the attack surface while ensuring secure operational access.

---

# Monitoring & Observability

Cluster ERP includes an integrated observability stack to monitor infrastructure and application performance.

Features include:

* Real-time system metrics
* Application metrics
* Performance dashboards
* Resource utilization
* API monitoring
* Historical trends
* Alert-ready architecture

---

# Security

Security is built into every layer of the platform.

* Multi-tenant data isolation
* JWT Authentication
* Role-Based Access Control (RBAC)
* Secure API access
* VPN-protected monitoring
* Environment-based configuration
* Dockerized deployments
* Secure internal networking

---

# Future Roadmap

## Artificial Intelligence Integration

Cluster ERP is evolving into an AI-powered educational platform. Planned capabilities include:

### AI-powered Learning Management System (LMS)

* Automatic note generation from uploaded learning materials
* Intelligent summaries of lectures and study content
* Personalized learning assistance for students
* AI-generated quizzes and practice questions
* Context-aware academic chatbot for students and teachers

### AI-powered Examination System

* Automatic generation of conceptual examination schemes based on curriculum, learning outcomes, and academic regulations
* AI-assisted question paper generation aligned with the generated examination scheme
* Difficulty balancing and syllabus coverage analysis
* Learning outcome mapping for each question
* Smart evaluation assistance and analytics (future)

### Platform Intelligence

* Predictive student performance analytics
* Attendance risk prediction
* Personalized academic recommendations
* AI-assisted administrative workflows

---

# Contributing

To contribute to this project and get repository access, please email: [thetechforgeofficial@gmail.com](mailto:thetechforgeofficial@gmail.com)