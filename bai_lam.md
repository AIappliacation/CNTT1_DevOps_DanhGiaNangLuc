# Bài làm DevOps – ShopLite

Họ tên: Bùi Tuấn Giang
Mã sinh viên: 101088
Lớp: HCM-K24-CNTT1
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` lỗi khi tạo web | Web mount cả thư mục `nginx` vào đường dẫn file `default.conf`; `depends_on` tham chiếu dịch vụ `api` không tồn tại | Mount `./nginx/default.conf` đúng file, cho web phụ thuộc `shop` | `docker compose -f junior/docker-compose.yml config`; `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | Qua proxy bị lỗi hoặc health báo DB lỗi; shop đôi lúc khởi động trước DB | Proxy dùng cổng 8080 trong khi shop chạy 9090; DB tạo database `shop` nhưng app kết nối `shoplite`; chưa có healthcheck/điều kiện chờ DB | Proxy tới `shop:9090`, đồng bộ tên database, thêm healthcheck cho db/shop và `depends_on: condition: service_healthy` | `docker compose -f junior/docker-compose.yml ps`; `curl -i http://localhost:8085/api/products`; `curl http://localhost:8085/actuator/health` |

### Pipeline phát hành (release.yml): lỗi đã sửa

Workflow cũ chạy khi tạo GitHub Release, không chạy khi push tag `phat-hanh-*`; đồng thời `push: false` nên không đẩy image. Đã chuyển trigger sang tag, cấp quyền `packages: write`, chạy test trước bước publish, chuẩn hoá owner thành chữ thường và truyền tên tag vào `APP_VERSION`. Kiểm chứng sau khi push tag: xem Actions, rồi `docker pull ghcr.io/<owner-lowercase>/shoplite-shop:<tag>` và chạy image. Cần chuyển package sang Public trong GitHub Packages nếu GHCR để mặc định Private.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ AI rà yêu cầu và cấu hình hiện có, đề xuất cách khắc phục lỗi junior/ và pipeline phát hành | AI nhận diện lỗi mount Nginx, tên service `api` sai, proxy sai cổng, DB chưa có healthcheck/đồng bộ tên; workflow trigger/push sai | Giữ các sửa lỗi đã xác minh bằng cấu hình Compose và workflow; không sửa mã Java; ghi lại các bước kiểm chứng. Việc dùng AI trong Pha 1 đã được giám thị cho phép ngoại lệ. |
