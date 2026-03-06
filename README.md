# 📝 Notes App — Dockerized Full-Stack Application

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

> 🚀 10 Adımlı DevOps Serisi — Proje 2/10

## 📌 Proje Hakkında

Bu proje, bir **Notes (Not Alma) uygulamasının** Docker ve Docker Compose kullanılarak
tam anlamıyla containerize edilmesini göstermektedir.

Tek bir komutla (`docker compose up`) tüm uygulama ayağa kalkar:
- Node.js REST API
- MongoDB veritabanı
- HTML/CSS/JS arayüzü

## 🏗️ Mimari
```
┌─────────────────────────────────────┐
│         Docker Compose              │
│                                     │
│  ┌─────────────┐  ┌──────────────┐  │
│  │  Node.js    │  │   MongoDB    │  │
│  │  Port:3000  │──│  Port:27017  │  │
│  └─────────────┘  └──────────────┘  │
│         app-network (bridge)        │
└─────────────────────────────────────┘
```

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
- Docker
- Docker Compose (V2)

### Çalıştır
```bash
git clone https://github.com/KULLANICI_ADIN/nodejs-mongodb-app.git
cd nodejs-mongodb-app
docker compose up -d --build
```

Tarayıcıda aç: `http://localhost:3000`

### Durdur
```bash
docker compose down
```

## 📡 API Endpoints

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| GET | `/health` | API sağlık kontrolü |
| GET | `/notes` | Tüm notları getir |
| GET | `/notes/:id` | Tek not getir |
| POST | `/notes` | Yeni not oluştur |
| DELETE | `/notes/:id` | Not sil |

## 📂 Proje Yapısı
```
nodejs-mongodb-app/
├── public/
│   └── index.html        # Frontend UI
├── src/
│   └── index.js          # Node.js REST API
├── docker-compose.yml    # Multi-container orchestration
├── Dockerfile            # API container tarifi
└── .dockerignore
```

## 🧠 Öğrenilenler

- Docker Compose ile multi-container yönetimi
- Container'lar arası Docker networking (DNS)
- Persistent data storage (MongoDB volumes)
- Environment variables ile konfigürasyon
- Express.js static file serving

## 🗺️ Seri Hakkında

Bu proje **10 Adımlı DevOps Serisi**'nin 2. projesidir.

| # | Proje | Stack |
|---|-------|-------|
| 1 | Statik Web Sitesi Containerization | Docker |
| **2** | **Full-Stack App: Node.js + MongoDB** | **Docker Compose** |
| 3 | Image Optimizasyonu & DockerHub | Docker Multi-stage |
| 4 | Jenkins CI Pipeline | Jenkins |
| ... | ... | ... |