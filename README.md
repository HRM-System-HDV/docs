# HRM Enterprise — INT1448

Hệ thống quản lý nhân sự theo chi nhánh, từ hồ sơ và phân ca đến chấm công, lập phiếu và chi lương mô phỏng. Nhóm dùng web Next.js và ứng dụng Flutter để minh họa cách năm dịch vụ nghiệp vụ giao tiếp qua HTTP.

## Viết và bảo vệ báo cáo

Mở [phân công và kịch bản demo](PHAN_CONG_BAO_CAO.md) để chọn phần ôn, sau đó điền [khung báo cáo](KHUNG_BAO_CAO_INT1448.md). Mỗi bạn viết phần phân tích ở chương 3, minh họa bằng mã nguồn ở chương 4 và ghi kết quả kiểm thử ở mục 5.3.

| Người trình bày | Luồng nghiệp vụ | Mục viết | Ca sử dụng |
|---|---|---|---|
| Đạt, nhóm trưởng | Hồ sơ, đồng bộ tài khoản và quyền truy cập | 3.1, 4.1 | UC01 |
| Đoàn | Phân ca, chấm công và công việc | 3.2, 4.2 | UC02 |
| Hiệu | Tính lương, xác nhận phiếu và chi REST | 3.3, 4.3 | UC03 |
| Tiến | Chi SOAP, xử lý đơn và thông báo | 3.4, 4.4 | UC04, UC05 |

Đạt tổng hợp chương 1, 2, 5, 6 và phần tóm tắt. Đoàn và Tiến cùng đối chiếu lịch và trạng thái đơn khi thử đổi ca.

## Tra cứu và bảo trì

| Cần tìm | Tài liệu |
|---|---|
| Ai được thao tác, dữ liệu thay đổi khi nào, tính công và lương thế nào? | [Nghiệp vụ](BUSINESS.md) |
| Một yêu cầu đi qua dịch vụ nào, chạy hệ thống và kiểm thử ra sao? | [Kiến trúc và vận hành](TECHS.md) |
| Khi sửa lỗi cần giữ những hợp đồng API, quy tắc dữ liệu và quyền truy cập nào? | [Quy ước bảo trì](RULES.md) |
| Khi dùng trợ lý lập trình, cần đọc và kiểm tra những gì? | [Hướng dẫn cho agent](AGENTS.md) |

Các liên kết tới mã nguồn dùng cấu trúc thư mục cùng cấp `docs/`, `backend/`, `frontend/` và `mobile/`. Để đối chiếu kịch bản chi lương, mở [bài kiểm thử xuyên dịch vụ](../backend/tests/service-flow.test.cjs) trong workspace có đủ các thư mục này.
