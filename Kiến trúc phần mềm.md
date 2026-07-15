---
layout: page
title: Kiến trúc phần mềm
permalink: /kien-truc-phan-mem/
---

# Kiến trúc phần mềm

Online Boutique được tổ chức thành nhiều microservice giao tiếp qua gRPC. Frontend nhận HTTP request và gọi các service phía sau để xử lý catalog, giỏ hàng, thanh toán, checkout, vận chuyển, tiền tệ và đề xuất sản phẩm.

## Luồng triển khai local

```text
Client
  ↓ :8081
Nginx frontend-proxy
  ↓ round-robin
frontend-1 / frontend-2 / frontend-3
  ↓
Các microservice + Redis
```

## Các thành phần chính

- Frontend: giao diện web và HTTP handlers.
- Product Catalog: danh sách sản phẩm.
- Cart + Redis: giỏ hàng theo session.
- Checkout: điều phối quy trình đặt hàng.
- Payment, Email, Shipping, Currency, Recommendation và Ad service.

