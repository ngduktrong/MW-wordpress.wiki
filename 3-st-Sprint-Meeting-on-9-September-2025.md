# Laravel MVC Flow ( R - C - M - V ) 
### 1. Route
* Vai trò : Xác định đường dẫn URL mà người dùng sẽ truy cập và ánh xạ tới hàm xử lý trong controller.
* Có các phương thức HTTP :

| **Phương thức** | **Mục đích sử dụng**                   | **Ví dụ**                     |
|------------------|----------------------------------------|--------------------------------|
| `GET`            | Dùng để lấy và hiển thị dữ liệu        | Hiển thị danh sách hóa đơn     |
| `POST`           | Dùng để gửi dữ liệu từ form lên server  | Gửi dữ liệu tạo mới hóa đơn    |
| `PUT / PATCH`    | Dùng để cập nhật dữ liệu hiện có        | Cập nhật ngày lập hóa đơn      |
| `DELETE`         | Dùng để xóa dữ liệu                     | Xóa hóa đơn theo mã            |

> Ví dụ : 
```php
use App\Http\Controllers\HoaDonController;

// Lấy hóa đơn theo mã khách hàng
Route::get('/hoadon/khachhang/{maKhachHang}', [HoaDonController::class, 'getByMaKhachHang']);
// Lấy hóa đơn theo ngày lập
Route::get('/hoadon/ngay/{ngay}', [HoaDonController::class, 'getByNgayLap']);
// Lấy hóa đơn theo khoảng ngày
Route::post('/hoadon/khoangngay', [HoaDonController::class, 'getByKhoangNgay']);
// Tính tổng doanh thu theo ngày
Route::get('/hoadon/doanhthu/ngay/{ngay}', [HoaDonController::class, 'getTongDoanhThuTheoNgay']);
// Tính tổng doanh thu theo khoảng ngày
Route::post('/hoadon/doanhthu/khoangngay', [HoaDonController::class, 'getTongDoanhThuTheoKhoangNgay']);
// Cập nhật ngày lập hóa đơn
Route::put('/hoadon/capnhatngaylap/{maHoaDon}', [HoaDonController::class, 'capNhatNgayLapTuVe']);
```
### 2. Controller ( điều khiển ) 
* Vai trò : 
  - Tiếp nhận request từ Route.
  - Xử lý nghiệp vụ hoặc gọi Model để thao tác dữ liệu.
  - Trả kết quả về cho View để hiển thị.
* Đặt tại : `app/Http/Controllers/`.
> Ví dụ: CustomerAuthController.php
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Http\Requests;
use App\Models\KhachHang;
use App\Models\NguoiDung;
use App\Models\TaiKhoan;
use App\Models\NhanVien;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Auth;

class CustomerAuthController extends Controller
{
    // 🔹 Đăng nhập
    public function login(Request $request)
    {
        $request->validate([
            'ten_dang_nhap' => 'required|string',
            'mat_khau' => 'required|string'
        ]);

        if (Auth::guard('web')->attempt([
            'TenDangNhap' => $request->ten_dang_nhap,
            'password' => $request->mat_khau,
        ])) {
            return redirect()->intended(route('home'))->with('success', 'Đăng nhập thành công');
        }

        return back()->with('error', 'Sai tài khoản hoặc mật khẩu!');
    }

    // 🔹 Đăng ký
    public function register(Request $request)
    {
        $request->validate([
            'ho_ten' => ['required', 'string', 'max:255'],
            'email' => 'required|string|max:255|unique:nguoidung,Email',
            'mat_khau' => 'required|string|min:6',
            'so_dien_thoai' => 'required|string|max:15|unique:nguoidung,SoDienThoai',
            'ten_dang_nhap' => 'required|string|max:50|unique:taikhoan,TenDangNhap'
        ]);

        // Tạo người dùng
        $user = NguoiDung::create([
            'HoTen' => $request->ho_ten,
            'Email' => $request->email,
            'SoDienThoai' => $request->so_dien_thoai,
            'LoaiNguoiDung' => NguoiDung::LOAI_KHACHHANG
        ]);

        // Tạo tài khoản
        TaiKhoan::create([
            'TenDangNhap' => $request->ten_dang_nhap,
            'MatKhau' => Hash::make($request->mat_khau),
            'LoaiTaiKhoan' => TaiKhoan::USER,
            'MaNguoiDung' => $user->MaNguoiDung
        ]);

        // Tạo khách hàng kèm điểm tích lũy mặc định
        KhachHang::create([
            'MaNguoiDung' => $user->MaNguoiDung,
            'DiemTichLuy' => 0,
        ]);

        return redirect()->route('login')->with('success', 'Đăng ký thành công, vui lòng đăng nhập');
    }
}

```
### 3. Model ( dữ liệu ) 
* Vai trò : 
 - Đại diện  cho một bảng trong cơ sở dữ liệu.
 - Giúp truy vấn dữ liệu
 - Kết nối với các model khác thông qua mối quan hệ

* Đặt tại : `app/Models/`.
* Model thường implement từ `Illumnate\database\eloquent\model`.
> Ví dụ : Ve.php
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Ve extends Model
{
    use HasFactory;
    // Tên bảng trong cơ sở dữ liệu
    protected $table = 'Ve';
    // Khóa chính của bảng
    protected $primaryKey = 'MaVe';
    // Không sử dụng created_at, updated_at
    public $timestamps = false;
    // Các cột cho phép gán dữ liệu hàng loạt
    protected $fillable = [
        'MaSuatChieu',
        'MaPhong',
        'SoGhe',
        'MaHoaDon',
        'GiaVe',
        'TrangThai',
        'NgayDat',
    ];
    // Kiểu dữ liệu tự động chuyển đổi
    protected $casts = [
        'NgayDat' => 'datetime',
    ];
    public function suatChieu()
    {
        return $this->belongsTo(SuatChieu::class, 'MaSuatChieu', 'MaSuatChieu');
    }
    public function hoaDon()
    {
        return $this->belongsTo(HoaDon::class, 'MaHoaDon', 'MaHoaDon');
    }
    public function phongChieu()
    {
        return $this->belongsTo(PhongChieu::class, 'MaPhong', 'MaPhong');
    }
    public function ghe()
    {
        return Ghe::where('MaPhong', $this->MaPhong)
                  ->where('SoGhe', $this->SoGhe)
                  ->first();
    }
}
```
### 4. View ( Giao diện ) 
* Vai trò : 
 - Là thành phần hiển thị dữ liệu cho người dùng.
 - Thương được viết bằng Blade Template ( đuôi file .blade.php).
 - Cho phép chèn biến , điều kiện, vòng lặp và kế thừa layout một cách linh hoạt
* Đặt tại : `resources/views/`.
> Ví dụ : layout.blade.php - Giao diện khung 
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">

    <!-- Bootstrap & FontAwesome -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

    <title>WELCOME</title>
    <link rel="stylesheet" href="{{ asset('css/style.css') }}">
</head>
<body>

    <div class="d-flex flex-column min-vh-100">
        <main class="flex-grow-1">
            {{-- Nội dung trang con sẽ được chèn tại đây --}}
            @yield('content')
        </main>

        <footer class="text-light text-center py-3 bg-dark mt-auto">
            <p>© 2025 Rạp phim Laravel</p>
        </footer>
    </div>

</body>
</html>

```
## Summary : Luồng hoạt dộng của Request/Response
```
1.Client (người dùng) gửi request tới server qua HTTP/HTTPS.
  Ví dụ: GET /book hoặc POST /book/request.

2. Route trong Laravel nhận request, tìm đường dẫn phù hợp.

3. Controller được gọi:

   Nếu chỉ hiển thị thông tin → Controller trả dữ liệu sang View.

   Nếu cần thao tác dữ liệu → Controller gọi Model để lấy/tạo/sửa/xóa dữ liệu.

4. Model làm việc với Database, trả dữ liệu về Controller.

5. Controller gửi dữ liệu cho View.

6. View hiển thị HTML (kèm CSS/JS nếu có) và trả về cho Client.

7. Client thấy kết quả trong trình duyệt.
```
