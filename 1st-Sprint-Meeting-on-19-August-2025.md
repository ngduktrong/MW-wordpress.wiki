Welcome to the MW-wordpress wiki!

***
# 1st Sprint Meeting on 19 August 2025
## USER STORY 1- NDT
### 1.Introduction PHP
* What is PHP ? 
  * ``PHP`` là từ viết tắt của "PHP: Hypertext Preprocessor"
  * PHP là một ngôn ngữ kịch bản mã nguồn mở được sử dụng rộng rãi
  * Các tập lệnh PHP được thực thi trên máy chủ
* What Can PHP do ?
  * PHP có thể tạo nội dung trang động
  * PHP có thể tạo, mở, đọc, ghi, xóa và đóng các tệp trên máy chủ
  * PHP có thể thu thập dữ liệu biểu mẫu
  * PHP có thể gửi và nhận cookie
  * PHP có thể thêm, xóa, sửa đổi dữ liệu trong cơ sở dữ liệu của bạn
  * PHP có thể được sử dụng để kiểm soát quyền truy cập của người dùng
  * PHP có thể mã hóa dữ liệu

### 2. PHP Syntax
*  Một tập lệnh PHP bắt đầu ``<?php và kết thúc bằng ?>: ``
* Các câu lênh PHP phải kết thúc bằng dấu chấm phẩy ";" 
* Tên các hàm không phân biệt chữ hoa chữ thường # Tên biến đều cần phân biệt hoa & thường.
* // Ghi chú dòng đơn ; /* nhiều dòng */ .
### 3.PHP Variables
* Khai báo biến bắt đầu bằng `$` = tên biến , example $x = 5 ; nếu là văn bàn đặt nó trong dấu ngoặc kép . `Coi   biến là nơi storing data `
   * Rules for PHP varibales: 
     * Một biến bắt đầu bằng `$` theo sau là tên của biến  ; Biến phải bắt đầu bằng một chữ cái + ( gạch dưới )  không được bằng só ; tên biến chỉ được chứa các ký tư và só ; Phân biệt hoa và thường.
* Output Variables: 
   * Câu lệnh PHP `echo` thường được sử dụng để xuất dữ liệu ra màn hình.
```
     $txt = "W3Schools.com";
     echo "I love $txt!";
```
   * PHP không có lệnh để khai báo biến và các kiểu dữ liệu phụ thuộc vào giá trị của biến.
```$x = 5;      // $x is an integer
$y = "John"; // $y is a string
echo $x;
echo $y;
```
   * Kiểm tra loại kiểu của biến, giá trị  sữ dụng hàm `var_dump()`
```
   var_dump(5);
   var_dump("John");
   var_dump(3.14);
   var_dump(true);
   var_dump([2, 3, 56]);
   var_dump(NULL);
```
### 4. Câu lệnh echo và print của PHP 
Cả hia câu lệnh `echo` và `print` đều được sử dụng để xuất dữ liểu ra màn hình 
* Sự khác nhau : 
  * `echo` không có giá trị trả về , có thể lấy nhiều tham số , nhanh hơn print.
  *  `print` trả về giá trị 1 nên sử dụng trong các biểu thức ; có thể lấy một đối số.
* Sử dụng dấu ngoặc đơn & ngoặc kép : 
   * Khi sử dụng dấu ngoặc kép , các  biến có thể được chèn vào chuỗi : 
```
$txt1 = "Learn PHP";
$txt2 = "W3Schools.com";

print "<h2>$txt1</h2>";
print "<p>Study PHP at $txt2</p>";
```
  * Khi sử dụng dấu ngoặc đơn , các biến phải được chèn bằng toán tử `.`.
```
$txt1 = "Learn PHP";
$txt2 = "W3Schools.com";

print '<h2>' . $txt1 . '</h2>';
print '<p>Study PHP at ' . $txt2 . '</p>';
```
### 5. Các kiểu dữ liệu trong PHP 
PHP hỗ trợ các kiểu dữ liệu sau : String
Integer
Float (floating point numbers - also called double)
Boolean
Array
Object
NULL
Resource
* Lấy kiểu dữ liệu : Hàm `var_dump()` trả về kiểu dữ liệu và giá trị:
```
$x = 5;
var_dump($x);

```
* Đối tượng PHP 
   * Lớp và đối tượng lầ hai khía cạnh chinh của lập trình hướng đối tượng.
   * Lớp là khuôn mẫu cho các đối tượng và đối tượng là một thể hiện của một lớp.
   * Khi các đối tượng riêng lẻ được tạo ra , chúng sẽ kế thừa tất cả cấc thuộc tinh và hành vi từ lớp , nhưng mỗi đói tượng sẽ có các giá trị khác nhau cho các thuộc tính.
```
class Car {
  public $color;
  public $model;
  public function __construct($color, $model) {
    $this->color = $color;
    $this->model = $model;
  }
  public function message() {
    return "My car is a " . $this->color . " " . $this->model . "!";
  }
}

$myCar = new Car("red", "Volvo");
var_dump($myCar);
```
### 6. Chuỗi trong PHP 

Chuỗi trong PHP được bao quanh bởi **dấu ngoặc kép** hoặc **dấu ngoặc đơn**.

>
***
 🔹 **Lưu ý:**  
> - Dấu ngoặc kép xử lý ký tự đặc biệt.  
> - Dấu ngoặc đơn thì không.  

---

#### 📌 Một số hàm xử lý chuỗi trong PHP

- **Chiều dài chuỗi**: Hàm `strlen()` trả về độ dài của một chuỗi.
  ```php
  echo strlen("Phenikaa University");

* Số lượng từ : Hàm ` str_word_count` đếm só từ trong một chuỗi.
* Tim kiếm văn bản trong một chuỗi : Hàm `strpos()` tìm kiếm một văn bản cụ thể trong một chuỗi. Nếu tìm thấy kết quả khớp , hàm sẽ trả về vị trí tự khớp đầu tiên. Nếu không tìm thấy, hàm sẽ trả về FALSE.
  ```php
  echo strpos(" Hello world!", "word");
* Chữ in hoa : Hàm `strtoupper()` trả về một chuỗi chữ in hoa.
* Chữ in thường : Hàm `strtolower()` trả về một chuỗi chữ thường.
* Thay thế chuỗi : Hàm `str_replace()` thay thế một số ký tự bằng một số ký tự khác trong chuỗi.

$x = "Hello World!";
echo str_replace("World", "Dolly", $x);
```
* Đảo ngược một chuỗi: Hàm `strrev()` đảo ngược một chuỗi.
* Xóa khoảng trắng : Hàm `trim()` sẽ xóa bất kỳ khoảng trắng nào ở đầu hoặc cuối.
* Chuyển đổi chuỗi thành mảng: Hàm `explode()` chia một chuỗi thành một mảng . Tham số đầu tiên của hàm biểu thị " dấu phân cách". " Dấu phân cách " chỉ định vị trí chia chuỗi
VD : Chia chuỗi thành một mảng. Sử dụng ký tự khoảng trắng làm dấu phân cách.
```
$x = "Hello World!";
$y = explode(" ", $x);
//Use the print_r() function to display the result:
print_r($y);
/*
Result:
Array ( [0] => Hello [1] => World! )
*
## Ký tự thoát trong PHP

Trong PHP, một số **ký tự đặc biệt** cần được viết dưới dạng *escape sequences* để hiển thị chính xác hoặc điều khiển định dạng chuỗi.

---

### 🔹 Danh sách ký tự thoát

| Ký tự   | Ý nghĩa                                                                 |
|---------|-------------------------------------------------------------------------|
| `\'`    | Hiển thị dấu nháy đơn `'` trong chuỗi được bao bởi nháy đơn.            |
| `\"`    | Hiển thị dấu nháy kép `"` trong chuỗi được bao bởi nháy kép.            |
| `\$`    | Hiển thị ký hiệu `$` thay vì để PHP hiểu đây là biến.                   |
| `\n`    | Xuống dòng (New Line).                                                  |
| `\r`    | Carriage return (đưa con trỏ về đầu dòng).                              |
| `\t`    | Tab ngang.                                                              |
| `\f`    | Form feed (ít dùng, chủ yếu điều khiển máy in).                         |
| `\ooo`  | Ký tự theo giá trị bát phân (octal).                                    |
| `\xhh`  | Ký tự theo giá trị hệ thập lục phân (hexadecimal).                      |

---

### 🔹 Ví dụ minh họa

```php
<?php
echo "Xin chào\nPHP";
// Kết quả:
// Xin chào
// PHP

echo "Giá là 100\$";
// Kết quả: Giá là 100$
```
### 7. Cấu trúc điều khiển
### Vòng lặp
- Vòng lặp trong PHP cho phép thực thi mã nhiều lần, với các loại như for, while, và foreach.

```php
// while
$i = 1;
while ($i < 6) {
  echo $i;
  $i++;
}
// do while
$i = 1;

do {
  echo $i;
  $i++;
} while ($i < 6);
// for
for ($x = 0; $x <= 10; $x++) {
  echo "The number is: $x <br>";
}
//foreach
$colors = array("skybluue", "green", "blue");

foreach ($colors as $x) {
  echo "$x <br>";
}

```
### If-else
```php
if ($tuoi >= 18) {
    echo "Đủ tuổi.";
} else {
    echo "Chưa đủ tuổi.";
}
```
### Switch case
```php
$ngay = "Thứ 2";
switch ($ngay) {
    case "Thứ 2":
        echo "Đầu tuần!";
        break;
    case "Thứ 6":
        echo "Sắp cuối tuần!";
        break;
    default:
        echo "Ngày bình thường.";
}
```

### PHP trong phát triển wed
- PHP là ngôn ngữ lập trình phía máy chủ, cho phép tạo trang wed hoạt động bằng cách xử lý mã trên máy chủ.
- Được sử dụng rộng rãi trên nhiều trang web lớn như Facebook và WordPress.
- PHP tích hợp tốt với MySQL, PostgreSQL và SQLite, hỗ trợ xây dựng ứng dụng dựa trên dữ liệu.
- Là nền tảng cho nhiều ứng dụng webvà các framework như Laravel.

***

# User story 2 

***
## Lavarel
### Giới thiệu về Lavarel
- Laravel là một framework phổ biến cho phát triển web, dựa trên Symfony, giúp tổ chức mã nguồn theo mô hình MVC.
- MVC giúp tách biệt dữ liệu, logic và giao diện người dùng, làm cho mã nguồn dễ quản lý và tái sử dụng.
### Các tính năng nổi bật của Laravel
- Eloquent ORM: Cung cấp khả năng kết nối cơ sở dữ liệu dễ dàng thông qua Object Relational Mapping.
- Blade Templating Engine: Giúp tạo ra các trang web động một cách đơn giản và dễ hiểu.
- Bảo mật: Laravel có các tính năng bảo mật tích hợp như mã hóa mật khẩu và ngăn chặn các cuộc tấn công XSS, SQL injection.
### Lợi ích của Lavarel
- Dễ học và sử dụng, phù hợp cho cả người mới bắt đầu.
- Hỗ trợ cộng đồng lớn và nhiều gói mở rộng giúp phát triển ứng dụng nhanh chóng.
- Ứng dụng Laravel có khả năng mở rộng tốt và bảo mật cao, giúp bảo vệ ứng dụng khỏi các truy cập trái phép.
### Cấu trúc mã nguồn Laravel
laravel_project/

| Thư mục       | Mô tả                                                                 |
|----------------|----------------------------------------------------------------------|
| `app/`         | Chứa mã nguồn chính (Models, Controllers, Middleware, ...)           |
| `bootstrap/`   | Khởi tạo framework                                                   |
| `config/`      | Các file cấu hình                                                    |
| `database/`    | Migration, Seeder, Factory                                           |
| `public/`      | Tài nguyên công khai (index.php, CSS, JS)                            |
| `resources/`   | View (Blade), file ngôn ngữ, asset gốc                               |
| `routes/`      | Định nghĩa các tuyến đường (web.php, api.php)                        |
| `storage/`     | Log, cache, file upload                                              |
| `tests/`       | Mã kiểm thử                                                          |
| `vendor/`      | Thư viện cài qua Composer                                            |

