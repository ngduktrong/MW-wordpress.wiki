# Laravel MVC Flow ( R - C - M - V ) 
### 1. Route
* Vai trò : Xác định đường dẫn URL mà người dùng sẽ truy cập và ánh xạ tới hàm xử lý trong controller.
* Có các phương thức HTTP :
   ```php
   GET → thường dùng để hiển thị dữ liệu.
   POST → dùng để gửi dữ liệu từ form.
   PUT/PATCH → cập nhật dữ liệu.
   DELETE → xóa dữ liệu.

   ```
> Ví dụ : 
```php
use App\Http\Controllers\BookController;

Route::get('/book', [BookController::class, 'printBook']);
Route::post('/book/request', [BookController::class, 'requestProcess']);

```
👾 Khi người dùng truy cập https://tên-miền/book , sẽ gọi tới hàm printBook() trong BookController.
### 2. Controller ( điều khiển ) 
* Vai trò : Nhận request từ Route, xử lý nghiệp vụ, gọi model để lấy dữ liệu nếu cần , cuối cùng trả dữ liệu sang View để hiển thị.
* Đặt tại : `app/Http/Controllers/`.
> Ví dụ: BookController.php
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class BookController extends Controller
{
    // Hiển thị thông tin sách
    public function printBook()
    {
        $bookname = 'Web'; // dữ liệu mẫu
        // Trả về view 'book' cùng với biến $bookname
        return view('book', compact('bookname'));
    }

    // Xử lý dữ liệu người dùng gửi từ form
    public function requestProcess(Request $req)
    {
        // Lấy dữ liệu từ input 'myRequest'
        $data = $req->input('myRequest');

        // Có thể gọi Model để lưu vào DB
        // Book::create(['name' => $data]);

        // Trả về view với dữ liệu phản hồi
        return view('book', ['bookname' => $data]);
    }
}

```
### 3. Model ( dữ liệu ) 
* Vai trò : Đại diện cho bảng trong cơ sở dữ liệu , giúp truy vấn , lưu trữ chỉnh sửa hoặc xóa dữ liệu.
* Đặt tại : `app/Models/`.
* Model thường implement từ `Illumnate\database\eloquent\model`.
> Ví dụ : Book.php
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    // Cho phép gán dữ liệu hàng loạt
    protected $fillable = ['name', 'author'];
}

```
### 4. View ( Giao diện ) 
* Vai trò : Hiển thị dữ liệu cho người dùng , thường viết bằng Blade Template ( đuôi `.blade.php`).
* Đặt tại : `resources/views/`.
> Ví dụ : book.blade.php
```php
<!DOCTYPE html>
<html>
<head>
    <title>Book Page</title>
</head>
<body>
    <h1>Tên sách: {{ $bookname }}</h1>

    <!-- Form gửi dữ liệu POST -->
    <form action="/book/request" method="post">
        @csrf
        <input id="myRequest" name="myRequest" placeholder="Nhập tên sách" />
        <input type="submit" value="Submit" />
    </form>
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
