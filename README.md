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
