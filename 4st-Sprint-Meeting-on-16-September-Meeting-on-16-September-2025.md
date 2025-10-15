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

## User story 9 : Migration
### Migration
- Khái niệm : Migration trong laravel là công cụ giúp quản lý cấu trúc cơ sở dữ liệu bằng mã nguồn PHP thay vì thao tác thủ công trong SQL.
- Nó đóng vai trò giống như "version control" cho database giúp nhóm phát triển "'
  - Tạo , sửa, xóa bảng dễ dàng
  - Chia sẻ cấu trúc dữ liệu thống nhất giữa các thành viên
  - Dễ dàng khôi phục hoặc cập nhập cấu trúc thực thi.
- Vị trí : nằm trong thư mục `database/migrations/`
- Cấu trục tên file thường theo định dạng : `YYYY_MM_DD_HHMMSS_create_tên_bảng_table.php`
- Mỗi file migration bao gồm hai hàm chính : 
```php
public function up() {
    // Lệnh tạo hoặc chỉnh sửa bảng
}

public function down() {
    // Lệnh rollback (hoàn tác)
}

```
### Cách tạo migraion
  - DÙng lệnh Artisan : `php artisan make:migration create_ten_bảng_table`
> Ví dụ : `php artisan make:migration create_users_table`
***
> Ví dụ Migration : 
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });

        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }
    public function down(): void
    {
        Schema::dropIfExists('users');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('sessions');
    }
};

```
### Thực thi Migration
| Lệnh | Chức năng |
|------|------------|
| `php artisan migrate` | Chạy tất cả migration chưa thực thi |
| `php artisan migrate:rollback` | Hoàn tác lần migration gần nhất |
| `php artisan migrate:reset` | Hoàn tác toàn bộ migration |
| `php artisan migrate:refresh` | Reset và chạy lại toàn bộ migration |
| `php artisan migrate:fresh` | Xóa tất cả bảng và chạy lại migration từ đầu |

## User story 10 : Eloquent ORM
### Khái niệm
- Eloquent ORM ( Object-Relational Mapping ) là thư viện ORM mặc định của Laravel, cho phép làm việc với cơ sở dữ liệu thôn qua mô hình đối tượng thay vì truy vấn SQL thủ công.
- Mỗi model Eloquent tương ứng với một bảng trong cơ sở dữ liệu, mỗi bản ghi được biểu diễn dưới dạng đối tượng PHP.
### Cấu trúc và vị trí
- Model Eloquent được lưu trong thư mục: `app/Models/`
> Ví dụ : app/Models/Phim.php
- Tạo model mới : dùng lệnh `php artisan make:model TênModel`
> Ví dụ cơ bản về Model:
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use HasFactory;

    // Tên bảng (mặc định: tên model ở dạng số nhiều)
    protected $table = 'products';

    // Các cột được phép ghi dữ liệu
    protected $fillable = ['name', 'price', 'description'];
}

```
### 🔹 Các thao tác CRUD với Eloquent

| Hành động | Cú pháp | Mô tả |
|------------|----------|-------|
| **Tạo mới** | `Product::create(['name' => 'Laptop', 'price' => 1500]);` | Thêm bản ghi mới |
| **Lấy tất cả** | `Product::all();` | Lấy toàn bộ dữ liệu |
| **Tìm theo ID** | `Product::find(1);` | Lấy bản ghi có ID = 1 |
| **Cập nhật** | `$product->update(['price' => 2000]);` | Cập nhật dữ liệu |
| **Xóa** | `$product->delete();` | Xóa bản ghi |
| **Điều kiện** | `Product::where('price', '>', 1000)->get();` | Lọc dữ liệu theo điều kiện |

### 🔹 Quan hệ giữa các model

| Quan hệ | Hàm Eloquent | Ví dụ |
|----------|---------------|--------|
| **1 - 1** | `hasOne`, `belongsTo` | User ↔ Profile |
| **1 - N** | `hasMany`, `belongsTo` | User ↔ Posts |
| **N - N** | `belongsToMany` | Students ↔ Courses |
| **Has Many Through** | `hasManyThrough` | Country → Posts thông qua Users |

> Ví dụ : 
```php
publc function ticket()
{
    return $this->hasMany(ticket::class);
}
// Một người có thể có nhiều vé
```

## Summary : 
- Eloquent giúp làm việc với cơ sở dữ liệu nhanh, rõ ràng và dễ bảo trì.
- Tận dụng sức mạnh của ORM + quan hệ mô hình giúp code gọn và linh hoạt.
- Khi kết hợp cùng Migration, Eloquent tạo thành bộ đôi mạnh mẽ trong Laravel để quản lý dữ liệu hiệu quả.