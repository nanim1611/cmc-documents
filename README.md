# CMC Writing Assessment Hub

Website hướng dẫn chấm Writing Level 2, 3, 4 và quản lý điểm. Giao diện: `index.html`.

## Triển khai GitHub Pages
1. Vào **Settings → Pages** của repository.
2. **Build and deployment → Source: Deploy from a branch**.
3. Chọn **Branch: main**, thư mục **/(root)**, chọn **Save**.
4. Website dự kiến: https://nanim1611.github.io/cmc-documents/

## Tài liệu
- **Rubric Level 3**: bản Word gốc đã được nhúng trực tiếp trong trang và tải được qua mục Rubric.
- **Rubric Level 2/4**: chưa có Word gốc; trang hỗ trợ nạp Word để lưu trên trình duyệt hiện tại.
- **Cách làm điểm.docx**: đã nhận từ người dùng nhưng chưa tải được lên repository bằng kết nối hiện tại; cần bổ sung file này trong thư mục gốc để nút tải trực tiếp hoạt động. Nội dung hướng dẫn có trong `HUONG_DAN_LAM_DIEM.md`.

## An toàn dữ liệu
Điểm và tệp tự nạp được lưu vào trình duyệt (localStorage/IndexedDB), **không** được đồng bộ hoặc sao lưu ở GitHub. Không đưa danh sách/điểm thực của sinh viên lên repository công khai. Hãy xuất CSV và sao lưu định kỳ.
