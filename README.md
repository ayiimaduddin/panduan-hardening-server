# Panduan Hardening Server

> Repo ini merupakan dokumentasi latihan hardening server di VirtualBox. Berisi catatan step-by-step, config aman, dan checklist dari lab lokal sampai siap deploy ke VPS.

Lab ini mensimulasikan environment produksi: App Server berbasis Docker terpisah dengan Database VM private.

**Stack:** AlmaLinux 9 • Docker (Go REST API + Nuxt + Nginx) • PostgreSQL 17 • firewalld • SELinux • SSH ProxyJump

### 🖥️ Arsitektur Lab
