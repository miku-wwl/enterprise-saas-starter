# enterprise-saas-starter

# 🚀 Enterprise SaaS Starter Kit

> **Status:** 🚧 Architectural Design & Prototyping (Target Release: 2026)
> **Stack:** .NET 9 | React 19 | AWS EKS | Terraform

## 📖 Vision
**Enterprise SaaS Starter** is an opinionated, production-ready boilerplate for building multi-tenant SaaS applications on **AWS**.

Unlike traditional monoliths, this project implements a **Modular Monolith** architecture that can be easily split into microservices. It bridges the gap between **Clean Architecture** principles and **Cloud-Native** infrastructure (Kubernetes).

## 🏗️ Architecture & Tech Stack

This project is designed with the **"Strictly Senior"** standard in mind:

### 1. The Core (Backend)
* **Framework:** .NET 9 (Web API)
* **Design Pattern:** Clean Architecture (Onion Architecture) with CQRS (MediatR).
* **Multi-tenancy:** Database-per-tenant isolation strategy.
* **Communication:** SignalR for real-time WebSockets push.

### 2. The Face (Frontend)
* **Framework:** React 19 + TypeScript + Vite.
* **State Management:** Zustand (Lightweight & Fast).
* **Styling:** Tailwind CSS.

### 3. The Infrastructure (DevOps)
* **Cloud Provider:** AWS (Amazon Web Services).
* **Orchestration:** Amazon EKS (Kubernetes) managed via **Terraform**.
* **CI/CD:** GitHub Actions -> ECR -> ArgoCD (GitOps).
* **Observability:** OpenTelemetry + Grafana / Prometheus.

---

## 🗺️ Roadmap (2026-2027)

I am currently focusing on obtaining my **AWS Solutions Architect Professional** and **CKAD** certifications. Active coding on this project is scheduled to align with my cloud migration milestones.

- [ ] **Phase 1: Core Foundation**
    - [ ] Setup .NET 9 Solution with Clean Architecture layers.
    - [ ] Implement IdentityServer / JWT Auth.
- [ ] **Phase 2: Cloud Infrastructure**
    - [ ] Write Terraform modules for VPC, EKS, and RDS.
    - [ ] Configure GitHub Actions pipelines.
- [ ] **Phase 3: SaaS Features**
    - [ ] Implement Multi-tenancy middleware.
    - [ ] Build React Dashboard with Real-time notifications.

---

## 💡 Why this exists?
To demonstrate how to build a **scalable, maintainable, and cost-effective** SaaS platform that meets New Zealand & Australian enterprise standards.

---
*© 2025 [Your Name]. Code is Poetry, Infrastructure is Art.*
