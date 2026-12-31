# Hướng dẫn bảo trì tài liệu HRM

Viết bằng tiếng Việt. Bắt đầu từ [mục lục](README.md) và đọc phần liên quan trong [quy ước bảo trì](RULES.md). Phạm vi hiện tại của nhóm là ôn tập, báo cáo và sửa lỗi trên các chức năng đã có.

## Đối chiếu trước khi sửa

- Kiểm tra trạng thái Git trong đúng thư mục. `docs/`, `backend/`, `frontend/` và `mobile/` là các kho riêng. Giữ phần người dùng đang viết dở.
- Xác minh hành vi trên tuyến thực tế, hàm xử lý, schema Prisma, migration và kiểm thử liên quan. Với luồng giao diện, xem thêm nơi web hoặc mobile gọi API. Khi các nguồn khác nhau, ghi rõ điều kiện tái hiện và kết quả quan sát được.
- Khi chỉ sửa tài liệu, giới hạn thay đổi trong `docs/`. Phân công thuyết trình mô tả ai trình bày từng luồng. Phạm vi chỉnh mã theo yêu cầu cụ thể của nhóm.
- Mỗi dịch vụ truy cập DB của chính mình. Dùng kiểm thử cô lập để xác minh ví dụ. Với môi trường có dữ liệu, tránh reset, seed và chạy migration ngoài yêu cầu.

## Cập nhật đúng tài liệu

- Ghi quy tắc, ngoại lệ và ví dụ vào [BUSINESS.md](BUSINESS.md). Ghi công nghệ, cổng, đường gọi và cách chạy vào [TECHS.md](TECHS.md). Giữ số mục đang được mã nguồn dẫn chiếu khi biên tập.
- Khi sửa kịch bản demo, đối chiếu [phân công](PHAN_CONG_BAO_CAO.md) với [khung báo cáo](KHUNG_BAO_CAO_INT1448.md) theo tên người, số mục, mã ca sử dụng và dữ liệu mẫu. Giữ nguyên các phần sinh viên đã hoàn thành trừ khi được yêu cầu sửa.
- Dùng liên kết tương đối. Ghi tiến độ ở Git hoặc trong trao đổi của nhóm. Tránh chép nhật ký công việc, thông tin đăng nhập hay dữ liệu nhân viên vào tài liệu.

## Kiểm tra trước khi bàn giao

Rà liên kết, bảng, tiêu đề, khối mã và tham chiếu đến tệp đã đổi tên hoặc xóa. Đối chiếu lệnh với script của từng kho. Báo chính xác phép kiểm tra đã chạy, môi trường và giới hạn của kết quả.
