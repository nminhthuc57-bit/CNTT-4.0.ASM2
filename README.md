# Personal Notes – CNTT 4.0
Ứng dụng quản lý ghi chú cá nhân chạy trên trình duyệt.

## Chức năng
- 10 ghi chú mẫu, có ngày minh họa trải dài 5 ngày.
- Thêm, sửa, xóa, ghim ghi chú.
- Phân loại Học tập / Cá nhân.
- Tìm kiếm và sắp xếp.
- Lưu dữ liệu trong LocalStorage.
- Giao diện có hình minh họa SVG, tương thích màn hình nhỏ.

## Chạy trong VS Code
1. Giải nén thư mục.
2. VS Code → File → Open Folder → chọn `PersonalNotes_CNTT40`.
3. Cài extension Live Server.
4. Mở `index.html` → chuột phải → Open with Live Server.

## Đưa lên GitHub
Tạo repository Public tên `personal-notes-cntt40`, sau đó mở Terminal trong VS Code:
```bash
git init
git add .
git commit -m "Create Personal Notes app"
git branch -M main
git remote add origin https://github.com/TEN-GITHUB/personal-notes-cntt40.git
git push -u origin main
```
Thay `TEN-GITHUB` bằng tên tài khoản của bạn. Trên GitHub: Settings → Pages → Deploy from a branch → chọn `main` và `/ (root)` → Save.

## Lưu ý quan trọng
10 ghi chú ban đầu là dữ liệu mẫu để kiểm tra giao diện, không chứng minh bạn đã sử dụng ứng dụng đủ 5 ngày. Hãy thay bằng ghi chú thật, sử dụng và lưu lại minh chứng trong ít nhất 5 ngày. Y6 (AI) là yêu cầu mở rộng; bản này chưa kết nối API AI.
