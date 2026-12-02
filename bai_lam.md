# Bài làm DevOps – ShopLite

Họ tên: Dương Đức Lộc
Mã sinh viên:
Lớp: CNTT4
Repository: https://github.com/loccloccc/HN-KS24-CNTT4_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | GitHub Actions bị Failed tại bước Run tests. Xem trong GitHub Actions → CI → build. Log báo `./gradlew: No such file or directory`, exit code 127. | File Gradle Wrapper `gradlew` nằm trong thư mục `app/`, không nằm ở thư mục gốc repository. | Sửa lệnh chạy Gradle trong `ci.yml` thành `./app/gradlew -p app test` và `./app/gradlew -p app bootJar`. | Chạy `./app/gradlew -p app test`, `./app/gradlew -p app bootJar` và kiểm tra lại GitHub Actions. |
| 2 | Khi truy cập `http://localhost:8080/actuator/health`, nhận lỗi `Connection reset by peer`. | Chưa xác định được nguyên nhân gốc từ log lỗi. | Kiểm tra trạng thái container, log của service shop và database, kiểm tra cổng Docker Compose. Sau đó ứng dụng hoạt động trở lại. | `docker compose ps -a`, `docker compose logs --tail=100 shop`, `docker compose logs --tail=100 database`, `curl http://localhost:8080/actuator/health`. Kết quả cuối cùng: `{"status":"UP"}`. |

### Pipeline phát hành (release.yml): lỗi đã sửa

Chưa có thông tin cụ thể về lỗi trong `release.yml` và cách sửa nên chưa ghi nhận nội dung.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Tại sao Docker Compose chạy nhưng khi truy cập Health API lại bị lỗi Connection reset by peer? | AI hướng dẫn kiểm tra trạng thái container, log của service shop và database, kiểm tra cổng được publish. | Giữ các lệnh kiểm tra để xác định tình trạng hệ thống. Sau đó Health API trả về UP. |
| 2 | Tại sao GitHub Actions CI bị lỗi tại bước Run tests? | AI phân tích log và phát hiện không tìm thấy `./gradlew` vì file Gradle Wrapper nằm trong thư mục app. Đề xuất sửa thành `./app/gradlew -p app`. | Giữ đề xuất vì phù hợp với cấu trúc thư mục thực tế của project. |