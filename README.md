# Panduan Hardening Server

> Repo ini merupakan dokumentasi latihan hardening server di VirtualBox. Berisi catatan step-by-step, config aman, dan checklist dari lab lokal sampai siap deploy ke VPS.

Lab ini mensimulasikan environment produksi: App Server berbasis Docker terpisah dengan Database VM private.

**Stack:** AlmaLinux 9 • Docker (Go REST API + Nuxt + Nginx) • PostgreSQL 17 • firewalld • SELinux • SSH ProxyJump

### 🖥️ Arsitektur Lab
Laptop
|
| SSH key-only
v
[alma-app 192.168.56.10] --> Docker: Go:8080 + Nuxt:3000 + Nginx:80/443
|
| Private Host-Only, firewall rich-rule only
v
[alma-db 192.168.56.11] --> PostgreSQL 17 listen private only, NO public IP

    DB tidak bisa diakses langsung dari laptop
    Remote via ProxyJump, Query via SSH Tunnel

### 🗺️ Roadmap
- [ ] **Week-1: Basic OS Hardening**
  - [ ] Install AlmaLinux 9 Minimal di VirtualBox
  - [ ] User non-root + SSH key-only
  - [ ] firewalld + SELinux enforcing
  - [ ] dnf-automatic, chrony, auditd, fail2ban, lynis 70+
- [ ] **Week-2: Docker + Private DB**
  - [ ] Private network + ProxyJump (Hari 8)
  - [ ] PostgreSQL 17 private only (Hari 9)
  - [ ] Hardening Docker daemon (Hari 10)
  - [ ] Go + Nuxt + Nginx compose aman (Hari 11)
  - [ ] Tunnel DBeaver + Backup encrypted (Hari 12-13)

### 📁 Struktur Repo
/
├── README.md
├── week-1-basic/
│ └── Panduan_Hardening_AlmaLinux_7_Hari.docx
├── week-2-docker-pg17/
│ ├── Panduan_Hardening_AlmaLinux_Week2_Go_Nuxt_PG17.docx
│ ├── docker-compose.yml
│ └── ssh-config-example
└── checklist-vps.md


### 🚀 Cara Pakai
1. Clone repo ini sebagai catatan, jangan copy password asli.
2. Semua password / secret di docs pakai placeholder `GANTI_xxx`.
3. Jangan pernah commit `.env`, `*.key`, `*.pem` ke GitHub.

### 📊 Hasil Scan
- Lynis Week-1 Before: 58 -> After: (isi punyamu)
- docker-bench-security: (isi punyamu)

---
Progress harian di-update di sini. Lab: VirtualBox 7 + AlmaLinux 9 Minimal.
