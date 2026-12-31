# Hướng dẫn làm điểm (tóm tắt từ tài liệu của người dùng)

1. Vào **IU → Nhập điểm giảng viên**. Chọn **LỚP HỌC PHẦN**, đúng **học kỳ**, đúng **học phần/cấp độ**; ấn **Chọn**. Chọn **Tải bảng điểm** và lưu tên lớp (ví dụ 308).
2. Dùng mẫu Excel **Làm điểm** có công thức sẵn:
   - **Chuyên cần (CC)**: Lịch giảng → Danh sách người học theo lớp → đánh dấu các lớp phụ trách → Báo cáo → Kết quả điểm danh (toàn bộ). Sao chép STT, MSV, Họ tên, các cột C, K, P vào sheet CC.
   - **Bài tập (BT) trên Cambridge One**: chọn lớp → Actions → Manage reports → Create report → Assignments Summary → tải báo cáo Digital Workbook. Sao chép First name, Last name, Email, Class name, Best score average of assigned activities, Percentage (%) of assigned activities completed vào sheet Cambridgeone.
   - **Kiểm tra giữa kỳ (KTGK)**: tổng hợp điểm midterm và project theo điểm đã có.
3. Trong mẫu điểm cho lớp, cập nhật STT, Mã sinh viên, Họ đệm, Tên, Ngày sinh, Lớp. Dùng **VLOOKUP** để lấy các cột điểm.
4. Công thức tổng điểm theo tài liệu: `CC*0.05 + BT*0.15 + KTGK*0.2 + NGHE*0.15 + NOI*0.15 + DOC*0.15 + VIET*0.15`.
5. Sao chép kết quả về bảng điểm tải từ IU (**Paste values**), sau đó vào IU → LỚP HỌC PHẦN → chọn lớp → **Nhập điểm qua file** → Import → Lưu.

*Lưu ý: đây là bản xem nhanh dạng Markdown; tài liệu Word gốc giữ nguyên định dạng vẫn cần được tải lên repository.*
