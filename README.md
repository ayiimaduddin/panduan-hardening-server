# Panduan Hardening Server

> Repo ini merupakan dokumentasi latihan hardening server di VirtualBox. Berisi catatan step-by-step, konfigurasi aman, dan checklist dari lab lokal sampai siap deploy ke VPS.

Lab ini mensimulasikan environment produksi: **App Server berbasis Docker** terpisah dengan **Database VM private**.

**Stack:** AlmaLinux 9 • Docker (Go REST API + Nuxt + Nginx) • PostgreSQL 17 • firewalld • SELinux • SSH ProxyJump

---

### 🖥️ Arsitektur Lab

```text
Laptop (Host)
  │
  │ SSH Key-Only (Port 2222)
  ▼
[alma-app: 192.168.56.10] ──► Docker: Go (:8080) + Nuxt (:3000) + Nginx (:80/:443)
  │
  │ Private Network (Host-Only) + Firewall Rich-Rule Only
  ▼
[alma-db: 192.168.56.11]  ──► PostgreSQL 17 (Listen private IP only, NO public IP)

Aturan Akses Database:
• Akses langsung dari laptop : DIBLOKIR
• Remote maintenance (SSH)   : Via ProxyJump (ssh alma-db)
• Query GUI (DBeaver)        : Via SSH Tunnel (localhost:54333)
```

---

### 🗺️ Roadmap

- [ ] **Week-1: Basic OS Hardening**
  - [ ] Install AlmaLinux 9 Minimal di VirtualBox
  - [ ] User non-root + SSH key-only
  - [ ] firewalld + SELinux enforcing
  - [ ] dnf-automatic, chrony, auditd, fail2ban, lynis 75+
- [ ] **Week-2: Docker + Private DB**
  - [ ] Private network + ProxyJump (Hari 8)
  - [ ] PostgreSQL 17 private only (Hari 9)
  - [ ] Hardening Docker daemon (Hari 10)
  - [ ] Go + Nuxt + Nginx compose aman (Hari 11)
  - [ ] Tunnel DBeaver + Backup encrypted (Hari 12-13)

---

### 📁 Struktur Repo

```text
panduan-hardening-server/
├── README.md
├── .gitignore
├── checklist-vps.md
├── week-1-basic/
│   ├── catatan.md
│   └── Panduan_Hardening_AlmaLinux_7_Hari.docx
└── week-2-docker-pg17/
    ├── catatan.md
    ├── docker-compose.yml
    ├── ssh-config-example
    └── Panduan_Hardening_AlmaLinux_Week2_Go_Nuxt_PG17.docx
```

---

### 🚀 Aturan Keamanan Repo

1. Gunakan repo ini sebagai catatan dan template, jangan copy password asli.
2. Semua password / secret di dokumentasi menggunakan placeholder `GANTI_xxx`.
3. Jangan pernah commit file `.env`, `*.key`, `*.pem`, atau file backup ke GitHub.

---

### 📊 Hasil Scan

- **Lynis Hardening Index (OS):** Before: `TBD` -> After: `TBD` *(Target: 75+)*
- **CIS Docker Benchmark (`docker-bench-security`):** `TBD (Menunggu Week-2)`

---
*Progress harian di-update di repo ini. Lab: VirtualBox + AlmaLinux 9 Minimal.*
