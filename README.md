# SD Khánh Duyên — Website nghệ sĩ

Website tĩnh HTML/CSS/JavaScript, không cần Node.js hoặc database.

## Mở trên MacBook
1. Giải nén ZIP.
2. Mở index.html trong Chrome hoặc Safari.
3. Chỉnh sửa index.html bằng VS Code; ảnh nằm trong assets/.

## Chạy local với Python (tùy chọn)
Trong Terminal, cd vào thư mục đã giải nén rồi chạy:
```bash
python3 -m http.server 8080
```
Mở http://localhost:8080.

## Deploy lên Vercel
1. Tạo GitHub repository mới, upload index.html, assets/ và README.md.
2. Trong Vercel, Add New > Project > import repository.
3. Framework Preset: Other. Không cần Build Command hoặc Install Command; phục vụ thư mục gốc.
4. Deploy. Sau đó thêm tên miền tại Settings > Domains và cấu hình DNS theo hướng dẫn Vercel.

## Cập nhật nội dung
Danh sách releases ở phần script của index.html; sửa title, art, language và pending.
Ảnh trong assets/ cần đúng tên tương ứng. Spotify và Apple Music đang dùng link tìm kiếm; thay bằng liên kết hồ sơ/bài hát thật khi có.
