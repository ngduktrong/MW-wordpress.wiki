#User Story 14: Phát triển Resfful API trong Lavarel

### 1. Miêu tả
RESTful API là kiến trúc giúp frontend (client) và backend (Laravel) giao tiếp với nhau thông qua các HTTP endpoint (ví dụ: GET, POST, PUT, DELETE).

Mỗi tài nguyên (resource) như user, product, order... được đại diện bởi một URL duy nhất (endpoint).

Trong dự án Rạp Chiếu Phim, Laravel được sử dụng để xây dựng các API quản lý:
🎬 Phim
🪑 Ghế
🧾 Hóa đơn
🎟️ Vé
👤 Người dùng / Khách hàng
🧑‍💼 Nhân viên
.....

Laravel hỗ trợ mạnh mẽ qua các thành phần sau:
| Thành phần                  | Mô tả                                                              |
| --------------------------- | ------------------------------------------------------------------ |
| **Route (web.php)**         | Định nghĩa endpoint API hoặc route xử lý request.                  |
| **Controller**              | Chứa logic nghiệp vụ, xử lý dữ liệu và trả kết quả JSON hoặc view. |
| **Middleware (auth, role)** | Bảo vệ các route, chỉ cho phép truy cập với quyền hợp lệ.          |
| **Model & Eloquent ORM**    | Tương tác trực tiếp với cơ sở dữ liệu.                             |
| **Response**                | Dữ liệu được trả về ở định dạng JSON hoặc View Blade.              |

### 2. Code minh họa 
📂 routes/web.php

Ví dụ một đoạn RESTful API quản lý vé (VeController) — sử dụng chuẩn CRUD trong Laravel:
```php
Route::prefix('admin')->group(function () {
    // Danh sách vé
    Route::get('/ve', [VeController::class, 'index'])->name('admin.ve.index');
    // Thêm vé mới
    Route::post('/ve', [VeController::class, 'store']);
    // Xem chi tiết vé
    Route::get('/ve/{id}', [VeController::class, 'show']);
    // Cập nhật vé
    Route::put('/ve/{id}', [VeController::class, 'update']);
    // Xóa vé
    Route::delete('/ve/{id}', [VeController::class, 'destroy']);
});

```
### 3. Middleware ( Auth & Role)
Laravel sử dụng middleware để kiểm soát quyền truy cập:
```php
Route::middleware(['auth', 'role:admin'])->group(function () {
    Route::get('/dashboard', [AdminDashboardController::class, 'index'])->name('admin.dashboard');
});
```

auth: Kiểm tra người dùng đã đăng nhập chưa.

role:admin: Giới hạn quyền truy cập chỉ dành cho admin.

Người dùng bình thường (role:user) chỉ truy cập được các route như /home, /my-tickets, /profile, v.v.

### 4. Demo
Truy cập: http://127.0.0.1:8000/admin/ve

→ Hiển thị danh sách vé (nếu có quyền admin).

# User Story 15: API Controller
### 1. Mô tả 
API Controllers trong WebBookingTravel xử lý requests từ API endpoints, sử dụng Service để tách logic, trả về JSON responses.
### 2.Code
```php
public function store(Request $request)
{
    try {
        $request->validate([
            'MaSuatChieu' => 'required|integer|exists:SuatChieu,MaSuatChieu',
            'MaPhong' => 'required|integer|exists:PhongChieu,MaPhong',
            'SoGhe' => 'required|string|max:5',
            'MaHoaDon' => 'nullable|integer|exists:HoaDon,MaHoaDon',
            'GiaVe' => 'required|numeric|min:0',
        ]);

        // Kiểm tra trùng ghế trong cùng suất chiếu
        $veTrung = Ve::where('MaSuatChieu', $request->MaSuatChieu)
                    ->where('SoGhe', $request->SoGhe)
                    ->exists();
        if ($veTrung) {
            return response()->json([
                'success' => false,
                'message' => 'Ghế đã được đặt cho suất chiếu này'
            ], 422);
        }

        $veData = [
            'MaSuatChieu' => $request->MaSuatChieu,
            'MaPhong' => $request->MaPhong,
            'SoGhe' => $request->SoGhe,
            'GiaVe' => $request->GiaVe,
            'TrangThai' => 'pending',
            'NgayDat' => null
        ];

        if (!empty($request->MaHoaDon)) {
            $veData['MaHoaDon'] = $request->MaHoaDon;
        }

        $ve = Ve::create($veData);

        return response()->json([
            'success' => true,
            'message' => 'Vé đã được tạo thành công',
            've' => $ve
        ], 201);

    } catch (\Illuminate\Validation\ValidationException $e) {
        return response()->json([
            'success' => false,
            'message' => 'Lỗi validate dữ liệu',
            'errors' => $e->errors()
        ], 422);
    }
}
```
### 3.Demo
<img width="1092" height="103" alt="image" src="https://github.com/user-attachments/assets/9c587b9e-2138-4cd0-bb2f-b40c228002e4" />


