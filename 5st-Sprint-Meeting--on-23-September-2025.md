# User Story 11: Thiết Kế CRUD 
## CRUD - Quản lý người dùng
- Người dùng ( admin) có thể tạo ,xem, chỉnh sửa và xóa dữ liệu.
- Laravel hỗ trọ các thao tác này thôg qua Controller(eloquent), Model và Blade Template
### Creat ( Thêm mới ) 
- Mô tả : Sử dụng CSRF Token (@csrf) để chống CSRF. Áp dụng validate() để kiểm tra dữ liệu trước khi thêm vào cơ sở dữ liệu. Sinh MaNguoiDung tự động và tạo bản ghi phụ (KhachHang/NhanVien) trong transaction.
> Đoạn mã xử lý thêm người dùng: 
```php
public function store(Request $request)
{
    $data = $request->validate([
        'HoTen' => 'required|string|max:100',
        'SoDienThoai' => 'required|string|max:15|unique:NguoiDung,SoDienThoai',
        'Email' => 'required|email|unique:NguoiDung,Email',
        'LoaiNguoiDung' => 'required|in:KhachHang,NhanVien',
    ]);

    $maNguoiDung = $this->generateMaNguoiDung();

    DB::transaction(function() use ($data, $maNguoiDung, &$nguoiDung) {
        $nguoiDung = NguoiDung::create([
            'MaNguoiDung' => $maNguoiDung,
            'HoTen' => $data['HoTen'],
            'SoDienThoai' => $data['SoDienThoai'],
            'Email' => $data['Email'],
            'LoaiNguoiDung' => $data['LoaiNguoiDung'],
        ]);
        // Tạo bản ghi phụ tương ứng (KhachHang / NhanVien)
        $this->taoBanGhiPhu($nguoiDung);
    });

    return redirect()->route('admin.nguoidung.index')->with('success', 'Thêm người dùng thành công!');
}

```
> form Blade ( ví dụ tạo ) : 
```php
<form method="POST" action="{{ route('admin.nguoidung.store') }}">
    @csrf
    <input name="HoTen" value="{{ old('HoTen') }}" required>
    <input name="SoDienThoai" value="{{ old('SoDienThoai') }}" required>
    <input name="Email" value="{{ old('Email') }}" required>
    <select name="LoaiNguoiDung" required>
        <option value="KhachHang">Khách hàng</option>
        <option value="NhanVien">Nhân viên</option>
    </select>
    <button type="submit">Thêm</button>
</form>

```

### Read 
- Dữ liệu lấy bằng các phương thức của Eloquent như all(), get() hoặc paginate().
> Đoạn code lấy diwx liệu:
```php
public function adminIndex()
{
    $nguoiDungs = NguoiDung::with(['khachHang', 'nhanVien', 'taiKhoan'])
        ->orderBy('created_at', 'desc')
        ->paginate(15);

    return view('AdminNguoiDung', compact('nguoiDungs'));
}

```
> Hiển thị trong Blade(ví dụ ) : 
```php
<table>
@foreach ($nguoiDungs as $nd)
  <tr>
    <td>{{ $nd->MaNguoiDung }}</td>
    <td>{{ $nd->HoTen }}</td>
    <td>{{ $nd->Email }}</td>
    <td>{{ $nd->LoaiNguoiDung }}</td>
    <td>
      <a href="{{ route('admin.nguoidung.edit', $nd->MaNguoiDung) }}">Sửa</a>
      <!-- form xóa phía dưới -->
    </td>
  </tr>
@endforeach
</table>

{{ $nguoiDungs->links() }}

```
### Edit ( @CSRF, userValidate : quyền truy cập )
- Khi mở form sửa cần kiểm tra quyền ( middleware/policy). Trả về dữ liệu cho ( JSON ch0o AJAX hoặc view chứa form. Form cập nhập phải có @csrf và @medthod('PUT').
> Đoạn mã edit : 
```php
public function edit($id)
{
    $nguoiDung = NguoiDung::with(['khachHang', 'nhanVien', 'taiKhoan'])->findOrFail($id);
    return response()->json($nguoiDung);
    // hoặc: return view('nguoidung.edit', compact('nguoiDung'));
}

```
### Update 
- Kho người dùng muốn chỉnh sửa, Laravel yêu cầu CSRT token. Kết hợp validation để kiểm tra dữ liẹu trước khi lưu. Nếu thay đổi LoaiNguoiDung, cần đồng bộ bản ghi phụ ( xóa/tạo) trong transaction.
> Đoạn mã update : 
```php
public function update(Request $request, $id)
{
    $data = $request->validate([
        'HoTen' => 'required|string|max:100',
        'SoDienThoai' => 'required|string|max:15|unique:NguoiDung,SoDienThoai,' . $id . ',MaNguoiDung',
        'Email' => 'required|email|unique:NguoiDung,Email,' . $id . ',MaNguoiDung',
        'LoaiNguoiDung' => 'required|in:KhachHang,NhanVien',
    ]);

    DB::transaction(function() use ($data, $id, $request, &$nguoiDung) {
        $nguoiDung = NguoiDung::findOrFail($id);
        $nguoiDung->update([
            'HoTen' => $data['HoTen'],
            'SoDienThoai' => $data['SoDienThoai'],
            'Email' => $data['Email'],
            'LoaiNguoiDung' => $data['LoaiNguoiDung'],
        ]);

        // Đồng bộ bản ghi phụ: xóa bản ghi không phù hợp, tạo nếu cần
        $this->capNhatBanGhiPhu($nguoiDung);
    });

    return redirect()->route('admin.nguoidung.index')->with('success', 'Cập nhật người dùng thành công!');
}

```
> Form Blade(update) 
```php
<form method="POST" action="{{ route('admin.nguoidung.update', $nguoiDung->MaNguoiDung) }}">
    @csrf
    @method('PUT')
    <input name="HoTen" value="{{ old('HoTen', $nguoiDung->HoTen) }}" required>
    <input name="SoDienThoai" value="{{ old('SoDienThoai', $nguoiDung->SoDienThoai) }}" required>
    <input name="Email" value="{{ old('Email', $nguoiDung->Email) }}" required>
    <select name="LoaiNguoiDung" required>
        <option value="KhachHang" {{ $nguoiDung->LoaiNguoiDung == 'KhachHang' ? 'selected' : '' }}>Khách hàng</option>
        <option value="NhanVien" {{ $nguoiDung->LoaiNguoiDung == 'NhanVien' ? 'selected' : '' }}>Nhân viên</option>
    </select>
    <button type="submit">Lưu</button>
</form>
```
### Delete ( xóa ) 
- Laravel yêu cầu xác nhận ( @csrf) và sử dụng phương thức DELETE . Khi xóa, cần xóa đồng bộ các bản ghi liên quan ( TaiKhoan, KhachHang, NhanVien) trong transaction để tránh dữ liệu mồ côi.
```php
public function destroy($id)
{
    DB::transaction(function() use ($id) {
        $nguoiDung = NguoiDung::findOrFail($id);

        TaiKhoan::where('MaNguoiDung', $id)->delete();
        KhachHang::where('MaNguoiDung', $id)->delete();
        NhanVien::where('MaNguoiDung', $id)->delete();

        $nguoiDung->delete();
    });

    return redirect()->route('admin.nguoidung.index')->with('success', 'Xóa người dùng thành công!');
}

```
> Form Balde ( xóa )  : 
```php
<form method="POST" action="{{ route('admin.nguoidung.destroy', $nguoiDung->MaNguoiDung) }}" onsubmit="return confirm('Bạn có chắc muốn xóa?')">
    @csrf
    @method('DELETE')
    <button type="submit">Xóa</button>
</form>

```
### Giao diện quản lý người dùng đầy đủ chức năng CRUD : 
<p align="center">
  <img src="https://github.com/user-attachments/assets/aa1d956d-65f7-4f7d-bd3c-b41c0079b27d" alt="Giao diện CRUD


***

# User Story 12 : Authecation Thẩm định 