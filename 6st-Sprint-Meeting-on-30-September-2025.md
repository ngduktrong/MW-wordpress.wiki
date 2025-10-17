USER STORY 13 : Creat connection DataBase
## Kết nối AIVEN ( Databade cloud ) 
### 1. Mô tả về Aiven
Aiven là nền tảng cung cấp dịch vụ cơ sở dữ liệu đám mây (Managed Database Service) hỗ trợ nhiều hệ quản trị như MySQL, PostgreSQL, Redis, Elasticsearch, Kafka,...
Trong dự án Hệ thống quản lý rạp chiếu phim, nhóm sử dụng Aiven MySQL làm database chính, thay thế cho cơ sở dữ liệu cục bộ (local MySQL), giúp hệ thống dễ triển khai, quản lý và mở rộng.
### 2. Lý do lựa chọn Aiven

| **Tiêu chí** | **Mô tả chi tiết** |
|---------------|--------------------|
| **Managed Service** | Aiven tự động quản lý hạ tầng database (backup, update, bảo mật, khôi phục sự cố) → giảm tải cho lập trình viên. |
| **Scalability (Khả năng mở rộng)** | Cho phép nâng cấp tài nguyên (CPU, RAM, dung lượng) chỉ bằng một thao tác, phù hợp cho ứng dụng tăng trưởng. |
| **Security (Bảo mật cao)** | Tích hợp **SSL**, mã hóa kết nối, **tường lửa IP whitelist**, và **tuân thủ GDPR**. |
| **High Availability** | Aiven đảm bảo **uptime cao**, có cơ chế **tự động khôi phục** khi lỗi node. |
| **Integration with Laravel** | Laravel hỗ trợ kết nối Aiven dễ dàng thông qua **PDO (PHP Data Objects)** chỉ bằng cấu hình `.env`. |

### 3. Quy trình kết nối Aiven với dự án.
Bước 1: Tạo dịch vụ MySQL trên Aiven
- Truy cập [Aiven Console](https://console.aiven.io/)
- Chọn “Create a new service” → MySQL.
- Cấu hình dịch vụ:
  - Plan: Startup-4 (dành cho môi trường dev) hoặc Business-4 (production). 
  - Region: Chọn khu vực gần nhất để tối ưu độ trễ (ví dụ: asia-southeast1 hoặc eu-west-1). 
  - Service name: cinema-management-db.
- Nhấn “Create Service” → Aiven tự động khởi tạo (khoảng 1–2 phút).
- Khi hoàn tất, trạng thái sẽ hiển thị Running.

Bước 2: Lấy thông tin kết nối

Sau khi tạo xong, vào tab “Overview” của service để sao chép các thông số:HOST ; Port ; User ; Password ; Database
<p align="center">
  <img src="https://github.com/user-attachments/assets/c283e660-380c-4494-8dda-afff2ba6e1ff" alt="Aiven Overview" width="80%">
</p>


Bước 3 : Cập nhập cấu hình trong Laravel ( .env) 
```
DB_CONNECTION=mysql
DB_HOST=mysql-36eee3b-dmanh-webplus.b.aivencloud.com
DB_PORT=11126
DB_DATABASE=quanlyrcp
DB_USERNAME=avnadmin
DB_PASSWORD=AVNS_MMTMKc8aHX3yAdu7e1r
DB_SSL_CA=ssl/aiven-ca.pem
DB_SSL_VERIFY_SERVER_CERT=false
```
<p align="center">
  <img src="https://github.com/user-attachments/assets/5d1da9b7-0d44-4df3-b3b5-07a309bc51fa" width="80%">
</p>


**Lưu ý : Không conmit file .env lên GitHub để bảo mật thông tin **

Bước 4 : Kiểm tra kết nối
- Chạy lệnh kiểm tra trong terminal : `php artisan migrate`

👉 Nếu kết nối thành công, Laravel sẽ tự động tạo các bảng trong database Aiven (ví dụ: TaiKhoan, NguoiDung, Phim, PhongChieu, Ve, ...).

Nếu gặp lỗi SSL, thêm vào file .env:`DB_SSL_MODE=require`

### 4. Màn hình minh hoa 
- Giao diện Aiven Console (  tao thành công ) 
```php
----------------------------------------------------------
| Service: cinema-management-db                         |
| Status: Running                                        |
| Host: cinema-management-db-1234.aivencloud.com        |
| Port: 3306                                             |
| Database: defaultdb                                    |
| Username: avnadmin                                     |
| SSL: Enabled                                           |
----------------------------------------------------------
```
### 5. Truy xuất dữ liệu Database từ terminal khi kết nối thành công 

<p align="center">
  <img src="https://github.com/user-attachments/assets/b03a6f7c-8b40-45a2-bcbd-86283c9df2cf" width="80%">
</p>

### 6. Kết luận
Việc sử dụng Aiven MySQL mang lại cho dự án Hệ thống quản lý rạp chiếu phim nhiều lợi ích vượt trội:
 - Tăng độ tin cậy và tính sẵn sàng cao (HA – High Availability).
 - Tối ưu chi phí vận hành khi không cần duy trì server vật lý.
 - Đảm bảo bảo mật dữ liệu người dùng, đáp ứng tiêu chuẩn quốc tế (GDPR).
 - Tích hợp liền mạch với Laravel thông qua PDO, giúp triển khai dễ dàng.

Nhờ đó, hệ thống vận hành ổn định, mở rộng linh hoạt, và luôn duy trì hiệu suất cao trong môi trường production.


