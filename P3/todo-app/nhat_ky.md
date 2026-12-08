# Nhật ký phản biện báo cáo tuần

Bản agent giao đã được commit trước khi đọc mã và chạy kiểm tra: `43fc19a`.
Các dòng dưới đây tính theo mã nguồn sau sửa (vị trí dòng không đổi).

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `src/filters.js` dòng 9 | Sửa | Quá hạn phải có hạn trước hôm nay và chưa xong; loại hạn trống. | `npm test` trước sửa: 2 đạt, 2 lỗi, T1,T2 thay vì T1; sau sửa: 4/4 đạt. |
| `src/report.js` dòng 9, gọi `localeCompare` | Sửa | Lọc việc có hạn trước khi so sánh để tránh lỗi null. | `node thu_bao_cao.js` trước sửa báo TypeError tại dòng 9; sau sửa in đủ báo cáo. |
| `src/report.js` dòng 9, `tasks.sort` | Loại bỏ | Không nhận cách sắp xếp trực tiếp của agent vì tác động danh sách lịch sử nằm ngoài phạm vi báo cáo; thay bằng sắp xếp mảng mới từ filter. | `node -e` gọi báo cáo với thứ tự B,A: trước sửa thành A,B. Sau sửa kiểm tra JSON bằng assert giữ nguyên; script mẫu cũng có Trước/Sau cùng T1,T2,T3,T4. |
| `src/report.js` dòng 6–8,12 | Giữ | Các phép đếm tổng, xong, chưa có hạn đúng yêu cầu. | `node thu_bao_cao.js`: Tổng 4 · Xong 1 · Quá hạn 1 · Chưa có hạn 1. |
| `src/report.js` dòng 10 | Giữ | Chọn việc chưa xong, hạn từ hôm nay trở đi sau sắp xếp. | Lệnh assert trực tiếp bằng `node -e` với việc Xa, Xong, Hom nay, Khong han trả Hom nay; mẫu trả Họp nhóm. |
| `src/report.js` dòng 11 | Giữ | Có thông báo khi không còn việc thích hợp. | `node -e` assert với mảng rỗng và mảng chỉ có việc quá hạn đều trả Gần nhất: không có. |
| `src/filters.js` dòng 1–6 | Giữ | Mốc ngày lấy theo lịch địa phương, phù hợp Date truyền vào. | `npm test` xác nhận mốc 09:00 ngày 07/12 và 06:30 ngày 08/12 đều đúng. |

Không sửa tệp test. `git diff` chỉ có hai dòng mã sửa trong filters/report; `git diff --check` đạt. Không có đề xuất riêng nào khác ngoài mã agent giao; quyết định không nhận `tasks.sort` đã ghi ở trên.

Các lệnh kiểm chứng: `npm test`, `node thu_bao_cao.js`, `git diff`, `git diff --check` và `node -e` dùng `node:assert/strict` kiểm tra chọn việc hôm nay, bỏ việc xong, bất biến dữ liệu, mảng rỗng, chỉ có việc quá hạn. Tất cả kiểm tra sau sửa đều đạt.
