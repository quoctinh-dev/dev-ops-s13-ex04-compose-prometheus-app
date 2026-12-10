# Bài 4: Liên minh Docker Compose (Prometheus + App)

## 1. Kiến trúc mạng nội bộ & Bind Mount
- **Mạng nội bộ Docker Compose:** Khi khai báo `ecommerce-api` và `prometheus` trong cùng một file `docker-compose.yml`, Docker Compose tự động tạo một bridge network mặc định cho cả hai container. Nhờ cơ chế DNS nội bộ của Docker, Prometheus có thể scrape trực tiếp qua tên service `ecommerce-api:8080` mà không cần mở (`ports`) cổng của `ecommerce-api` ra máy Host hay Internet.
- **Bind Mount file cấu hình:** Trong `docker-compose.yml`, sử dụng thẻ `volumes`:
  ```yaml
  volumes:
    - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro