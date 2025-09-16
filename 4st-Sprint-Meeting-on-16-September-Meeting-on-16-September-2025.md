Sprint meeting 4
## User story 8 : Database 
### Khái Niệm
* Model trong Lavarel là một class đại diện cho bảng trong cơ sở dữ liệu.
* Model đóng vai trò là một đối tượng OOP, mô tả dữ liệu thông qua :
  * Thuộc tính ( biến thành viên ) => ánh xạ tới cột trong bảng.
  * Quan hệ và phương thức => mô tả hành vi , ràng buộc , tương tác với bảng khác.
### Ví dụ :
Trong hệ thống quản lý rạp chiếu phim:
 * NguoiDung lưu thông tin cơ bản của người dùng ( tên , số điện thoại email , loại ) .
 * KhachHang hay NhanVien có thể mở rộng từ bảng NguoiDung.

💻 Tạo Model NguoiDung: 

Câu lệnh :
```php
php artisan make:model NguoiDung

```
🔹 Code: Model NguoiDung
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class NguoiDung extends Model
{
    // Tên bảng (do Laravel mặc định sẽ dùng dạng số nhiều -> "nguoi_dungs")
    protected $table = 'NguoiDung';

    // Khóa chính
    protected $primaryKey = 'MaNguoiDung';

    // Khóa chính tự tăng
    public $incrementing = true;

    // Kiểu dữ liệu của khóa chính
    protected $keyType = 'int';

    // Không dùng timestamps (vì bảng không có created_at, updated_at)
    public $timestamps = false;

    // Các trường có thể gán dữ liệu
    protected $fillable = [
        'HoTen',
        'SoDienThoai',
        'Email',
        'LoaiNguoiDung',
    ];

    // Quan hệ: Nếu là Khách hàng
    public function khachHang()
    {
        return $this->hasOne(KhachHang::class, 'MaNguoiDung', 'MaNguoiDung');
    }

    // Quan hệ: Nếu là Nhân viên
    public function nhanVien()
    {
        return $this->hasOne(NhanVien::class, 'MaNguoiDung', 'MaNguoiDung');
    }
}

```
🟢Giải thích 
* Model `NguoiDung` ánh xạ tới bảng `NguoiDung`.
* ` $fillable` định nghĩa những cột có thể gán dữ liệu.
* Quan hệ : 
  * `hasOne ( KhachHang : : class ) ` ➡️ Một người dùng có thể là khách hàng.
  * `hasOne ( NhanVien : : class ) `➡️ Một người dùng có thể là khách hàng.
* `LoaiNguoiDung` cho phép phân biệt rõ kiểu người dùng ( KhachHang | NhanVien ) .

💻 Ví dụ sử dụng
```php
    // Tạo một người dùng mới
NguoiDung::create([
    'HoTen' => 'Nguyễn Đức Trọng ',
    'SoDienThoai' => '0983241301',
    'Email' => '23010594@st.phenikaa-uni.edu.vn',
    'LoaiNguoiDung' => 'KhachHang',
]);

// Lấy danh sách tất cả khách hàng
$khachHangs = NguoiDung::where('LoaiNguoiDung', 'KhachHang')->get();

// Lấy nhân viên đầu tiên
$nhanVien = NguoiDung::where('LoaiNguoiDung', 'NhanVien')->first();

```
***

***

## User story 9 : Migration

***

## User story 10 : Eloquent ORM
