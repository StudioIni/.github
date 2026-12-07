<div align="center">

<img src="./public/logo.png" alt="{{CLIENT_NAME}}" width="116" />

# {{PROJECT_TITLE}}

**{{PROJECT_TAGLINE}}**  
Dikembangkan oleh **StudioIni** untuk **{{CLIENT_NAME}}**

<p>
  <img src="https://img.shields.io/badge/Client-{{CLIENT_BADGE}}-{{BRAND_HEX}}?style=flat-square" alt="Client" />
  <img src="https://img.shields.io/badge/Agency-StudioIni-111827?style=flat-square" alt="StudioIni" />
  <img src="https://img.shields.io/badge/Domain-{{DOMAIN}}-0F766E?style=flat-square" alt="Domain" />
  <img src="https://img.shields.io/badge/Fitur%20Proposal-{{DONE_COUNT}}%2F{{TOTAL_COUNT}}%20Selesai-16A34A?style=flat-square" alt="Progress" />
</p>

<p>
  <img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white" alt="Express 5" />
  <img src="https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL 8" />
  <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

<p>
  <a href="#-status-implementasi">Status Proposal</a> •
  <a href="#-dokumentasi-client-docs">Dokumentasi</a> •
  <a href="#-alur-operasional-sistem-rbac">Alur RBAC</a> •
  <a href="#%EF%B8%8F-arsitektur--tech-stack">Arsitektur</a> •
  <a href="#-menjalankan-dengan-docker-production--turnkey">Docker Deploy</a> •
  <a href="#-menjalankan-lokal-development">Development</a> •
  <a href="#-keamanan-production">Keamanan</a>
</p>

</div>

---

## 📋 Informasi Proyek

| Atribut | Detail |
| :--- | :--- |
| **Nama Client** | {{CLIENT_PIC}} — **{{CLIENT_NAME}}** |
| **Pengembang** | **StudioIni** |
| **Target Domain** | `https://{{DOMAIN}}` |
| **Ruang Lingkup** | {{PROJECT_SCOPE}} |
| **Status Saat Ini** | **{{CURRENT_STATUS}}** |

---

## 📊 Status Implementasi

Ringkasan progres pengerjaan yang diselaraskan langsung dengan tabel ruang lingkup pada proposal **{{CLIENT_NAME}}**. Bar progres diperbarui seiring milestone selesai.

### Ringkasan Milestone

| | Kategori | Progress | Ringkasan |
| :---: | :--- | :---: | :--- |
| ✅ | **A. Role {{ROLE_1_NAME}}** | ![100%](https://geps.dev/progress/100) | **X / X fitur** selesai (`/{{ROLE_1_ROUTE}}`). |
| ✅ | **B. Role {{ROLE_2_NAME}}** | ![100%](https://geps.dev/progress/100) | **X / X fitur** selesai (`/{{ROLE_2_ROUTE}}`). |
| ✅ | **C. Data Awal (Seed Data)** | ![100%](https://geps.dev/progress/100) | **X / X item** selesai (logo, data awal, akun). |
| 🚧 | **D. Infrastruktur & Go-Live** | ![67%](https://geps.dev/progress/67) | Docker stack & audit keamanan selesai; menunggu deploy ke `{{DOMAIN}}`. |

---

### A. Role {{ROLE_1_NAME}}

| | Fitur | Progress | Keterangan |
| :---: | :--- | :---: | :--- |
| ✅ | **Dashboard** | ![100%](https://geps.dev/progress/100) | Ringkasan KPI utama, grafik tren, dan monitoring real-time (`/{{ROLE_1_ROUTE}}`). |
| ✅ | **{{FITUR_A_2}}** | ![100%](https://geps.dev/progress/100) | {{DESKRIPSI_A_2}}. |

### B. Role {{ROLE_2_NAME}}

| | Fitur | Progress | Keterangan |
| :---: | :--- | :---: | :--- |
| ✅ | **Login Pribadi** | ![100%](https://geps.dev/progress/100) | Autentikasi akun pribadi berbasis JWT & proteksi sesi (`/login`). |
| ✅ | **{{FITUR_B_2}}** | ![100%](https://geps.dev/progress/100) | {{DESKRIPSI_B_2}}. |

### C. Data Awal (Seed Data)

| | Item | Progress | Keterangan |
| :---: | :--- | :---: | :--- |
| ✅ | **Logo & Branding** | ![100%](https://geps.dev/progress/100) | Logo client, favicon, tema warna, dan ikon PWA (`public/`). |
| ✅ | **Data Master & Akun Awal** | ![100%](https://geps.dev/progress/100) | Data awal produk/layanan dan akun sesuai proposal. |

### D. Infrastruktur, Keamanan & Deployment

| | Bagian | Progress | Keterangan |
| :---: | :--- | :---: | :--- |
| ✅ | **Docker & Auto-Schema** | ![100%](https://geps.dev/progress/100) | Stack turnkey `docker-compose.yml` lengkap dengan health check `/api/health`. |
| ✅ | **Audit Keamanan & Logika** | ![100%](https://geps.dev/progress/100) | Validasi backend, proteksi IDOR/RBAC, dan pengujian end-to-end lolos. |
| 🚧 | **Deploy Production & Serah Terima** | ![0%](https://geps.dev/progress/0) | Menunggu provisioning server, pointing domain `{{DOMAIN}}` + SSL HTTPS, dan serah terima. |

---

## 📚 Dokumentasi Client (`docs/`)

| Dokumen | Deskripsi |
| :--- | :--- |
| [**Showcase-{{CLIENT_SLUG}}.pdf**](./docs/Showcase-{{CLIENT_SLUG}}.pdf) | Galeri tampilan visual terbaru seluruh halaman versi **Desktop & Mobile**. |
| [**Tutorial-Panduan-{{CLIENT_SLUG}}.pdf**](./docs/Tutorial-Panduan-{{CLIENT_SLUG}}.pdf) | Buku panduan & tutorial penggunaan langkah demi langkah untuk semua role. |
| [**Proposal-{{DOMAIN}}.pdf**](./docs/Proposal-{{DOMAIN}}.pdf) | Dokumen proposal ruang lingkup proyek {{CLIENT_NAME}}. |

---

## 🔄 Alur Operasional Sistem (RBAC)

Sistem memisahkan alur kerja secara ketat berdasarkan peran (**RBAC**):

### 1. Alur Role {{ROLE_1_NAME}} (`/{{ROLE_1_ROUTE}}`)

```mermaid
flowchart LR
    O1["1. Login {{ROLE_1_NAME}}\n(/login)"] --> O2["2. Kelola Data Master\n& Pengaturan"]
    O2 --> O3["3. Pantau Operasional\nReal-Time"]
    O3 --> O4["4. Audit & Persetujuan"]
    O4 --> O5["5. Laporan & Export\n(PDF / Excel)"]
```

### 2. Alur Role {{ROLE_2_NAME}} (`/{{ROLE_2_ROUTE}}`)

```mermaid
flowchart LR
    U1["1. Login Akun\n(/login)"] --> U2["2. {{STEP_2}}"]
    U2 --> U3["3. {{STEP_3}}"]
    U3 --> U4["4. {{STEP_4}}"]
    U4 --> U5["5. {{STEP_5}}"]
```

---

## 🛠️ Arsitektur & Tech Stack

| Layer | Teknologi |
| :--- | :--- |
| **Frontend** | {{FRONTEND_STACK}} |
| **Backend** | {{BACKEND_STACK}} |
| **Database** | {{DATABASE_STACK}} |
| **Deployment** | Docker & Docker Compose (`docker-compose.yml`, health check `/api/health`) |

<details>
<summary><strong>📁 Lihat Struktur Direktori Utama</strong></summary>

```text
{{REPO_NAME}}/
├── docs/                   # Proposal, Showcase PDF, dan Tutorial/Panduan PDF
├── public/                 # Logo client, favicon, PWA assets
├── server/                 # Backend API, database, export, dan seed
├── src/                    # Frontend aplikasi (components, pages, config)
├── docker-compose.yml      # Stack turnkey production
└── Dockerfile              # Multi-stage production build
```

</details>

---

## 🐳 Menjalankan dengan Docker (Production / Turnkey)

Pastikan [Docker](https://docs.docker.com/get-docker/) sudah terpasang di server.

### 1. Siapkan Environment
```bash
cp .env.example .env
```
Sesuaikan variabel penting di `.env` (jangan pernah commit `.env`):
- `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`
- `APP_PORT` / `PORT`
- `CORS_ORIGIN=https://{{DOMAIN}}`
- `JWT_SECRET` — minimal 32 karakter acak (`openssl rand -hex 32`)
- `NODE_ENV=production`

### 2. Build & Jalankan Container
```bash
docker compose up -d --build
```
- **Aplikasi**: `http://localhost:{{APP_PORT}}`
- **Health Check**: `http://localhost:{{APP_PORT}}/api/health`

### Menghentikan Container
```bash
docker compose down      # menyimpan data volume database
docker compose down -v   # menghapus container + volume database
```

---

## 💻 Menjalankan Lokal (Development)

```bash
# 1. Install dependency
npm install

# 2. Siapkan .env & pastikan database aktif

# 3. Jalankan frontend & backend bersamaan
npm run dev

# 4. Typecheck & build production
npx tsc --noEmit && npm run build
```

---

## 🔒 Keamanan Production

> [!IMPORTANT]
> Sebelum go-live ke **`{{DOMAIN}}`**, pastikan checklist berikut terpenuhi:
> - Jalankan aplikasi di belakang reverse proxy **HTTPS** (Nginx / Caddy / Cloudflare).
> - Pastikan `NODE_ENV=production`, `CORS_ORIGIN=https://{{DOMAIN}}`, dan `JWT_SECRET` ≥ 32 karakter acak.
> - Aktifkan backup berkala untuk database dan folder media/uploads.

---

<div align="center">
  <sub>Dikembangkan dengan ❤️ oleh <strong>StudioIni</strong> untuk <strong>{{CLIENT_NAME}}</strong></sub>
</div>
