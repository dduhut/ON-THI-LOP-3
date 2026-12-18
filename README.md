# Ôn thi cùng cô

Phần mềm ôn tập thi cuối học kì I lớp 3: 30 đề Toán, 30 đề Tiếng Việt. Chạy trên trình duyệt (iPad, điện thoại, máy tính).

## Cấu trúc thư mục
- `index.html` – phần mềm
- `config.js` – cài đặt sổ thi chung (Google Sheets)
- `data/de.json` – ngân hàng đề và đáp án
- `img/` – hình minh hoạ của đề Toán
- `apps-script/Code.gs` – mã dán vào Google Apps Script để làm sổ thi chung

## Đưa lên GitHub Pages
1. Tạo kho (repository) mới trên github.com, chế độ Public.
2. Add file → Upload files → kéo thả toàn bộ nội dung thư mục này (giữ nguyên các thư mục con) → Commit changes.
3. Settings → Pages → Source: Deploy from a branch → Branch: main, thư mục /(root) → Save.
4. Sau 1–2 phút, phần mềm chạy tại: https://<tên-tài-khoản>.github.io/<tên-kho>/

## Sổ thi chung (lịch sử dùng chung trên nhiều thiết bị)
1. Tạo một Google Sheet mới (ví dụ "Sổ thi Ôn thi cùng cô").
2. Tiện ích mở rộng → Apps Script → xoá mã mẫu, dán toàn bộ `apps-script/Code.gs`, đổi `KEY` thành mã bí mật riêng → Lưu.
3. Triển khai → Tùy chọn triển khai mới → loại: Ứng dụng web; Thực thi với tư cách: Tôi; Người có quyền truy cập: Bất kỳ ai → Triển khai → cấp quyền → sao chép URL kết thúc bằng /exec.
4. Trên GitHub, sửa `config.js`: dán URL vào `sheetUrl`, mã bí mật vào `sheetKey` → Commit.
5. Mở phần mềm, dòng trạng thái góc trên hiện "Sổ thi Google Sheets đã đồng bộ" là xong. Lịch sử thi cũng xem được trực tiếp trong Google Sheet (trang "Lịch sử thi").

Lưu ý: khi sửa Code.gs, phải Triển khai → Quản lý triển khai → sửa → Phiên bản mới thì thay đổi mới có hiệu lực.
