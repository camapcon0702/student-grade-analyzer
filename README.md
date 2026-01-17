# Phân Tích Bảng Điểm Sinh Viên

Website tĩnh (client-side only) để phân tích và tính toán GPA từ file HTML bảng điểm sinh viên.

## Mô Tả Dự Án

Ứng dụng web cho phép người dùng upload file HTML chứa bảng điểm sinh viên, tự động parse dữ liệu và thực hiện các phép tính:
- Tính tổng số tín chỉ
- Tính GPA theo hệ 4
- Filter theo học kỳ
- Include/Exclude từng môn học
- Thêm môn học mới để tính toán

## Chức Năng Chính

1. **Upload File HTML**: Upload file HTML bảng điểm từ máy tính
2. **Parse Dữ Liệu**: Tự động đọc và phân tích dữ liệu từ thẻ `<table>` trong file HTML
3. **Hiển Thị Bảng**: Hiển thị đầy đủ thông tin môn học với các cột:
   - Checkbox Include/Exclude
   - Mã HP, Lớp HP, Tên học phần
   - Số tín chỉ, ĐTK, Điểm chữ, Điểm hệ 4
   - Học kỳ
4. **Tính Toán**: 
   - Tổng số tín chỉ (chỉ tính các môn active và có điểm hợp lệ)
   - GPA hệ 4 (tự động cập nhật realtime)
5. **Filter**: Lọc môn học theo học kỳ
6. **Include/Exclude môn học**: Bật/tắt từng môn học để tính toán
7. **Include/Exclude học kỳ**: Bật/tắt từng học kỳ để tính toán
8. **Thêm Môn Học**: Thêm môn học mới với form nhập liệu

## Công Nghệ Sử Dụng

- **HTML5**: Cấu trúc trang web
- **JavaScript ES6+**: Logic xử lý dữ liệu
- **Tailwind CSS** (CDN): Styling và layout
- **Alpine.js** (CDN): Quản lý state và reactivity
- **DOMParser**: Parse HTML từ file upload
- **File API**: Đọc file từ máy tính

## Cấu Trúc Table HTML

File HTML cần có cấu trúc table với các cột theo thứ tự:
1. Mã HP
2. Lớp HP
3. Tên học phần
4. Số TC
5. ĐTK (điểm thang 10)
6. Đ.chữ (điểm chữ: A, B, C, D, F)
7. Học kỳ
8. Tích lũy (không dùng để tính)
9. Ghi chú (không dùng để tính)

## Quy Đổi Điểm Chữ

- **A** = 4.0
- **B** = 3.0
- **C** = 2.0
- **D** = 1.0
- **F** = 0.0

## Cách Chạy

### Chạy Trực Tiếp Bằng Browser

1. Mở file `index.html` bằng trình duyệt web (Chrome, Firefox, Edge, etc.)
2. Upload file HTML bảng điểm
3. Sử dụng các chức năng phân tích và tính toán

## Cấu Trúc Project

```
report-card/
├── index.html      # File HTML chính chứa toàn bộ code
└── README.md       # Tài liệu hướng dẫn
```

## Lưu Ý

- Website hoàn toàn chạy phía client, không cần backend
- Dữ liệu chỉ tồn tại trong session trình duyệt, không được lưu trữ
- Refresh trang sẽ mất dữ liệu đã upload
- File HTML cần có cấu trúc table đúng như mô tả

## License

MIT


---
<div align="center">
©2026 - Lê Văn Quý
</div>
