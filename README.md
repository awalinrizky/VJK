# Docker Flask + Redis + Nginx

## Deskripsi
Aplikasi web sederhana menggunakan Flask dengan Redis sebagai penyimpan counter dan Nginx sebagai reverse proxy.

## Cara Menjalankan

1. Clone repository
2. Masuk ke folder project

3. Jalankan:
docker compose up -d --build

4. Buka browser:
http://localhost:8080

## Fitur
- Counter bertambah setiap refresh
- Menggunakan Redis sebagai database
- Reverse proxy dengan Nginx

## Struktur Project
- app/ → aplikasi Flask
- nginx/ → konfigurasi Nginx
- docker-compose.yml → konfigurasi multi-container
