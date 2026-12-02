# 🚀 SCRIPT AUTO INSTALL SSH & XRAY MULTIPORT

**Base Script by:** Arya Blitar  
**Modified by:** Fahri Alimudin

---

## 📢 PERHATIAN
Mohon baca sampai selesai sebelum melakukan instalasi!

---

## 💻 OS SUPPORT & SPESIFIKASI

<p align="center">
  <img src="https://assets.ubuntu.com/v1/29985a98-ubuntu-logo32.png" alt="Ubuntu Logo" width="180"/>
  <br/>
  <img src="https://img.shields.io/badge/Ubuntu-22.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"/>
  <img src="https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"/>
</p>

⚡ **CPU:** Minimal 1 Core  
🧠 **RAM:** Minimal 1GB  
🌐 **Domain:** Wajib Pointing ke IP VPS  

---

## 🌐 SETTING DOMAIN & SLOWDNS DI CLOUDFLARE

### 1. Tambahkan DNS Record (Menu DNS → Records)
*(Contoh: `sg1.domain.com`)*

| Type | Name | Target | Proxy |
|------|------|--------|-------|
| **A** | `sg1` | `IP_VPS` | **DNS Only** (Abu-abu) |
| **NS** | `dns.sg1` | `sg1.domain.com` | **DNS Only** (SlowDNS) |

> 💡 **Catatan:** Target **NS** wajib **DNS Only (abu-abu)**. Jika `sg1` memakai **Proxied (oranye)** setelah SSL terbit, buat record `A` tambahan (misal `ns-sg1` → `IP_VPS`, **DNS Only**) lalu arahkan `NS` `dns.sg1` ke `ns-sg1.domain.com`.

### 2. Pengaturan SSL/TLS & Network Cloudflare
- **SSL/TLS:** `FULL`
- **SSL/TLS Recommender:** `OFF`
- **gRPC:** `ON`
- **WebSockets:** `ON`
- **Always Use HTTPS:** `OFF`
- **Under Attack Mode:** `OFF`

---

## 📊 DAFTAR SERVICE & PORT LENGKAP

| Nama Service                  | Port / Protokol          |
|-------------------------------|--------------------------|
| 🔑 OpenSSH                    | 22, 2222, 2223           |
| 🛡️ Dropbear                  | 109, 143                 |
| 🌐 SSH WS / Xray WS (HTTP)    | 80, 55, 8880, 2082       |
| 🔐 SSH WSS / Xray WSS (HTTPS) | 443, 8443, 2087, 2096    |
| 🚀 Xray Vless WS              | 80 (NTLS) / 443 (TLS)    |
| 🚀 Xray Vmess WS              | 80 (NTLS) / 443 (TLS)    |
| 🚀 Xray Trojan WS             | 80 (NTLS) / 443 (TLS)    |
| 🚀 Xray Shadowsocks WS        | 80 (NTLS) / 443 (TLS)    |
| 🧬 Xray Vless gRPC            | 443, 8443, 2087, 2096    |
| 🧬 Xray Vmess gRPC            | 443, 8443, 2087, 2096    |
| 🧬 Xray Trojan gRPC           | 443, 8443, 2087, 2096    |
| 🧬 Xray Shadowsocks gRPC      | 443, 8443, 2087, 2096    |
| 🌍 OpenVPN TCP / UDP          | 1194 / 2200              |
| 🌍 OpenVPN WS / WSS           | 80 / 443 (`/openvpn`)    |
| 🟣 NoobzVPNs TCP / SSL        | 8080 / 7443              |
| 📡 UDP Custom                 | 1-65535 (`36712/UDP`)    |
| 🎮 BadVPN / UDP Mini          | 7100, 7200, 7300         |
| 🐢 SlowDNS                    | 53 → 5300 (UDP)          |
| ⚙️ Nginx Panel / OVPN         | 81 (HTTPS)               |

---

## 🛠️ CARA INSTALLASI (BASH SCRIPT)

Login ke VPS Anda sebagai **root** (`sudo -i`), lalu salin dan jalankan kode berikut:

```bash
apt update -y && apt install -y wget curl ca-certificates && wget -q https://raw.githubusercontent.com/fahrialimudin/autoscript-vip/main/setup.sh && chmod +x setup.sh && ./setup.sh
```

> ✅ Saat diminta **`Masukan Domain`**, masukkan subdomain Anda (contoh: `sg1.domain.com`), lalu tunggu proses selesai hingga VPS reboot otomatis.

---

## 📱 TAMPILAN MENU

<p align="center">
  <img src="https://raw.githubusercontent.com/fahrialimudin/autoscript-vip/main/gambar/menu.jpg" alt="Tampilan Menu" width="100%"/>
</p>

---

## ✨ FITUR UTAMA

- 🌐 **Nginx & HAProxy** — Web server & reverse proxy multiport  
- ⚡ **Xray Core** — Vless, Vmess, Trojan, Shadowsocks (WS & gRPC)  
- 🔒 **SSL Let's Encrypt** — Sertifikat SSL otomatis  
- 🔑 **OpenSSH & Dropbear** — Multi port (22, 2222, 2223, 109, 143)  
- 🌐 **ePro WebSocket Proxy** — SSH & OpenVPN over WebSocket  
- 🌍 **OpenVPN** — TCP, UDP, & WebSocket (`.ovpn` siap unduh di port 81)  
- 🟣 **NoobzVPNs** — TCP & SSL  
- 📡 **UDP Custom & BadVPN** — Support gaming & call  
- 🐢 **SlowDNS (dnstt)** — Tunnel via DNS (`MTU 512`, stabil di ISP & DNS publik)  
- 💨 **Speedtest VPS** by Ookla & **Gotop** monitoring resource  
- 📊 **Vnstat** — Monitoring bandwidth  
- 🚦 **Limit IP, Quota, & Speed** — Kontrol pemakaian user  
- 🔄 **Auto Reboot, Auto Delete Expired, & Auto Backup** (Lokal / Google Drive)  
- 🧠 **Swap Memory 1GB & BBR** — Optimasi RAM & jaringan  
- 🎨 **Custom Menu Color** — 25 tema warna menu utama  

---

## 📞 KONTAK & BANTUAN

Jika ada pertanyaan atau butuh bantuan, hubungi saya di:

- 🟢 **WhatsApp:** [https://wa.me/6282328013583](https://wa.me/6282328013583)
- 🔵 **Telegram:** [@fahrialimudin](https://t.me/fahrialimudin)

---

## 🙏 PENUTUP & KREDIT

Terima kasih banyak kepada **ARYA BLITAR** atas script dasarnya yang luar biasa sehingga saya bisa melakukan modifikasi ini.

Gunakan script ini dengan bijak. Dilarang keras untuk diperjualbelikan karena script ini didapatkan secara gratis.

> © 2026 Fahri Alimudin - Autoscript VIP
