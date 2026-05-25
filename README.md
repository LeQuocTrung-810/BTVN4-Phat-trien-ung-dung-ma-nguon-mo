# ĐỀ BÀI

## KHAI THÁC N8N ĐỂ TỰ ĐỘNG ĐĂNG BÀI LÊN WORDPRESS

**Môn:** Phát triển ứng dụng với mã nguồn mở - TEE0421  
**Lớp:** 58KTPM  
**Bài tập:** Bài tập 04  
**Deadline:** 23h59 ngày 25/05/2026  

---

# SV THỰC HIỆN

**Họ và tên:** Lê Quốc Trung
**MSSV:** K225480106065
**Lớp:** 58KTPM  

# CÁC BƯỚC THỰC HIỆN BÀI TẬP 4

## 1. Mục tiêu bài tập

Bài tập yêu cầu xây dựng một hệ thống tự động đăng bài lên WordPress bằng n8n.

Luồng hoạt động cuối cùng là:

```text
Người dùng nhắn tin vào Telegram Bot
        ↓
n8n nhận nội dung tin nhắn
        ↓
Google Gemini tạo bài viết HTML/CSS
        ↓
Code JavaScript tách tiêu đề và nội dung
        ↓
WordPress tự động đăng bài
```

---

# PHẦN 1: CÀI ĐẶT DOCKER VÀ CHẠY CÁC SERVICE

## 2. Tạo thư mục bài tập

Trên Ubuntu, tạo thư mục riêng cho bài tập 4:

```bash
mkdir ~/bt4-n8n
cd ~/bt4-n8n
```

Thư mục này dùng để chứa file `docker-compose.yml`.

---

## 3. Tạo file docker-compose.yml

Tạo file:

```bash
nano docker-compose.yml
```

Nội dung file gồm 5 service:

```yaml
version: '3.8'

services:
  # 1. Cơ sở dữ liệu MariaDB
  db:
    image: mariadb:latest
    container_name: wp_mariadb
    restart: always
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      MYSQL_ROOT_PASSWORD: "root123" # Mật khẩu tài khoản root
      MYSQL_DATABASE: "wordpress_db"             # Tên database khởi tạo sẵn
      MYSQL_USER: "trung"                  # Tạo sẵn user cho Wordpress
      MYSQL_PASSWORD: "123"       # Mật khẩu cho user trên
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - automation_net

  # 2. Công cụ Quản trị phpMyAdmin
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: wp_phpmyadmin
    restart: always
    ports:
      - "8080:80"
    environment:
      PMA_HOST: db
      PMA_ARBITRARY: 1
      TZ: "Asia/Ho_Chi_Minh"
    networks:
      - automation_net
    depends_on:
      - db

  # 3. Mã nguồn WordPress
  wordpress:
    image: wordpress:latest
    container_name: wp_wordpress
    restart: always
    ports:
      - "8000:80"
    environment:
      TZ: "Asia/Ho_Chi_Minh"
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: "wordpress_db"
      WORDPRESS_DB_USER: "trung"
      WORDPRESS_DB_PASSWORD: "123"
    volumes:
      - wp_data:/var/www/http
    networks:
      - automation_net
    depends_on:
      - db

  # 4. Hệ thống Tự động hoá n8n
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: wp_n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - TZ=Asia/Ho_Chi_Minh
      - WEBHOOK_URL=http://n8n.lungquoctre.id.vn/
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - automation_net

  # 5. Cloudflare Tunnel (Public toàn bộ hệ thống ra Internet)
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: wp_cloudflared
    restart: always
    # THAY CÁI TOKEN LẤY TỪ DASHBOARD CLOUDFLARE VÀO ĐÂY
    command: tunnel run --token eyJhIjoiOWJjNjczZjhjZWYyOWM3Y2IxZjkyYjk3Njk5MTg5YzUiLCJ0IjoiODgxOWRlNjgtM2IwZS00NTM0LTk>
    networks:
      - automation_net
    depends_on:
      - wordpress
      - phpmyadmin
      - n8n

networks:
  automation_net:
    driver: bridge

volumes:
  db_data:
  wp_data:
  n8n_data:

```
Lấy token của cloudflare
```
eyJhIjoiOWJjNjczZjhjZWYyOWM3Y2IxZjkyYjk3Njk5MTg5YzUiLCJ0IjoiODgxOWRlNjgtM2IwZS00NTM0LTk3OGQtYTgxMDM5ZjVkMjUyIiwicyI6Ik1qVTBPR0l5TVRBdE0yVmxNaTAwWVdJMUxXRm1NelF0WWpBek9EWTRaVE0yTVdaaiJ9
```
Khởi chạy docker
<img width="1730" height="397" alt="image" src="https://github.com/user-attachments/assets/1826236a-5167-4bfe-9795-9461fae27f67" />
