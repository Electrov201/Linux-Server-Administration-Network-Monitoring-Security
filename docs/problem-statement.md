# 📌 Problem Statement

## The Problem

Linux servers power the majority of enterprise infrastructure — from web applications to databases to CI/CD pipelines. Yet, **server misconfiguration remains one of the leading causes of security breaches.** Common issues include:

- 🔓 **Default SSH settings** — port 22 open with password auth, inviting brute-force attacks
- 🧱 **No firewall policies** — unrestricted inbound traffic with no deny-by-default stance
- 🚫 **Zero intrusion prevention** — no automated mechanism to detect and block repeated login failures
- 📉 **Blind operations** — no real-time monitoring, so outages and attacks go unnoticed until damage is done
- 🔧 **Manual administration** — updates, backups, and audits done by hand, leading to drift and human error
- 📄 **No incident documentation** — when breaches occur, there's no structured process to record, analyze, and prevent recurrence

> **The Gap:** Aspiring IT professionals often learn individual tools in isolation (SSH, firewalls, Nginx, etc.) but lack a **cohesive, end-to-end project** that mirrors real production environments — from initial deployment through hardening, monitoring, automation, and incident response.

---

## Why This Project Was Created

### 🎯 1. From Theory to Real-World Practice

This project connects the dots across the full infrastructure lifecycle. Each phase builds on the previous one — just like in production:

```
Deploy Server → Harden Access → Deploy Web Services → Simulate Attack →
Detect & Respond → Automate Everything → Monitor & Alert → Document & Report
```

### 💼 2. Interview-Ready for Multiple Roles

Every phase maps directly to skills that interviewers evaluate:

| Interview Question | Project Answer |
|---|---|
| *"Harden a Linux server"* | SSH key-only auth, custom port, UFW, password policies (Phase 1) |
| *"Deploy a web server with HTTPS"* | Nginx + self-signed SSL + security headers (Phase 2) |
| *"Handle a brute-force attack"* | Hydra simulation → log analysis → Fail2Ban auto-ban (Phase 3) |
| *"Do you automate or do it manually?"* | Bash scripts + Cron + Ansible playbooks (Phase 4) |
| *"How do you monitor servers?"* | Prometheus + Grafana dashboards (Phase 5) |
| *"Write an incident report"* | Formal reports with RCA + corrective actions (Phase 6) |

### 🛡️ 3. Defense-in-Depth Security

Instead of relying on a single control, this project implements **5 layers of defense**:

```
Layer 1 │ Network      │ UFW firewall (deny-by-default)
Layer 2 │ Access       │ SSH key-only auth, custom port, user/group policies
Layer 3 │ Prevention   │ Fail2Ban (auto-ban after 3 failed attempts)
Layer 4 │ Visibility   │ Prometheus + Grafana (real-time metrics & alerting)
Layer 5 │ Response     │ Incident reports, root-cause analysis, runbooks
```

### ⚡ 4. Manual → Automated → Infrastructure as Code

The project demonstrates operational maturity progression:

```
Manual Config (Phase 1–3) → Bash Scripts (Phase 4A) → Ansible IaC (Phase 4B)
```

### 💻 5. Runs on Minimal Hardware

Designed to work on a **single machine with 8 GB RAM** using VirtualBox — no cloud subscription required. This makes it accessible to students and job-seekers.

---

## Project Scope

| | Details |
|---|---|
| **Target Roles** | IT Support · System Administrator · DevOps Engineer |
| **Environment** | Ubuntu Server 22.04 on VirtualBox |
| **Tech Stack** | SSH, UFW, Nginx, Fail2Ban, Prometheus, Grafana, Rsyslog, Bash, Ansible, Nmap, Hydra |
| **Phases** | 6 — Hardening → Web Services → Attack Sim → Automation → Monitoring → Reporting |
| **Min. Resources** | 8 GB RAM (single-VM setup) |

---

## Expected Outcomes

After completing this project, you will be able to:

1. **Deploy & secure** a Linux server with industry-standard hardening practices
2. **Configure & troubleshoot** Nginx with HTTPS and network connectivity issues
3. **Simulate, detect & respond** to a brute-force attack with evidence-based remediation
4. **Automate** routine tasks using Bash, Cron, and Ansible
5. **Monitor infrastructure** with a Prometheus + Grafana observability stack
6. **Document incidents** with formal reports, timelines, and corrective action plans
7. **Articulate every decision** in interviews using the STAR method backed by this project
