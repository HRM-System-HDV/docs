<!--
HƯỚNG DẪN VIẾT CHUNG — Xóa khối này khi hoàn tất.
Mỗi bạn viết trực tiếp vào mục của mình, thay nội dung trong ngoặc vuông bằng bài viết hoặc minh chứng.
Giữ nguyên số mục để Đạt ghép bài. Chỗ chưa kiểm chứng ghi “Chưa kiểm tra”. Nếu có lỗi, ghi kết quả thực tế và giới hạn.
Đạt viết chương 1, 2, mục 3.1, 4.1, 5.1, 5.2, tổng hợp 5.4 và chương 6. Đoàn viết 3.2, 4.2. Hiệu viết 3.3, 4.3. Tiến viết 3.4, 4.4.
Cả bốn cùng điền mục 5.3, góp nhận xét ở 5.4, tài liệu tham khảo và phụ lục theo phần mình. Đạt viết tóm tắt sau cùng.
Mỗi người có thể bắt đầu ở chương 3 ngay khi học. Không cần chờ chương 1 và 2.
Tra cứu PHAN_CONG_BAO_CAO.md để đọc mã và tập demo, BUSINESS.md để đối chiếu quy tắc, TECHS.md để vẽ sơ đồ và mô tả triển khai.
Khung bám đề cương INT1448, tr. 3–4 và 9–12. Đây là bố cục nhóm đề xuất.
-->

# HỌC VIỆN CÔNG NGHỆ BƯU CHÍNH VIỄN THÔNG

**KHOA CÔNG NGHỆ THÔNG TIN**

# BÁO CÁO BÀI TẬP LỚN

**Học phần Phát triển phần mềm hướng dịch vụ (INT1448)**

## Xây dựng hệ thống quản lý nhân sự HRM Enterprise theo kiến trúc hướng dịch vụ

| Thông tin | Nội dung |
|---|---|
| Giảng viên hướng dẫn | [Họ và tên] |
| Nhóm lớp học phần | [Mã lớp học phần] |
| Nhóm thực hiện | [Số nhóm] |
| Học kỳ, năm học | [Điền học kỳ và năm học] |

| Vai trò | Họ và tên | Mã sinh viên | Lớp |
|---|---|---|---|
| Nhóm trưởng | [Họ và tên đệm] Đạt | [Mã SV] | [Lớp] |
| Thành viên | [Họ và tên đệm] Đoàn | [Mã SV] | [Lớp] |
| Thành viên | [Họ và tên đệm] Hiệu | [Mã SV] | [Lớp] |
| Thành viên | [Họ và tên đệm] Tiến | [Mã SV] | [Lớp] |

[Địa điểm], tháng [MM] năm [YYYY]

---

## Tóm tắt

[Viết sau khi hoàn thành báo cáo. Trong khoảng 150–200 từ, trình bày vấn đề quản lý nhân sự, cách nhóm phân tách dịch vụ, vai trò của REST và SOAP, một kết quả đã kiểm chứng và giới hạn đáng chú ý.]

**Từ khóa** — HRM, kiến trúc hướng dịch vụ, microservices, REST, SOAP.

## Phân công và đóng góp cá nhân

[Điền công việc thực tế của từng người. Phân biệt phần viết và bảo vệ với phần đã lập trình hoặc kiểm thử.]

| Thành viên | Phần viết và bảo vệ | Đóng góp thực tế | Minh chứng |
|---|---|---|---|
| Đạt | Kiến trúc, tài khoản, tổ chức và tổng hợp | [Công việc] | [Tệp, sơ đồ, kiểm thử hoặc PR] |
| Đoàn | Phân ca, chấm công và công việc | [Công việc] | [Minh chứng] |
| Hiệu | Tính lương, phiếu lương và chi REST | [Công việc] | [Minh chứng] |
| Tiến | Tích hợp SOAP, đơn và thông báo | [Công việc] | [Minh chứng] |

## Mục lục

- [Chương 1. Tổng quan bài toán và yêu cầu](#chương-1-tổng-quan-bài-toán-và-yêu-cầu)
- [Chương 2. Mô hình hóa và kiến trúc dịch vụ](#chương-2-mô-hình-hóa-và-kiến-trúc-dịch-vụ)
- [Chương 3. Phân tích và thiết kế các luồng nghiệp vụ](#chương-3-phân-tích-và-thiết-kế-các-luồng-nghiệp-vụ)
- [Chương 4. Cài đặt và minh họa kết quả](#chương-4-cài-đặt-và-minh-họa-kết-quả)
- [Chương 5. Triển khai, kiểm thử và đánh giá](#chương-5-triển-khai-kiểm-thử-và-đánh-giá)
- [Chương 6. Kết luận và hướng phát triển](#chương-6-kết-luận-và-hướng-phát-triển)
- [Tài liệu tham khảo](#tài-liệu-tham-khảo)
- [Phụ lục](#phụ-lục)

<!-- Khi chuyển sang Word, tạo mục lục từ các cấp tiêu đề và cập nhật số trang sau khi dàn trang. -->

---

# Chương 1. Tổng quan bài toán và yêu cầu

<!-- Đạt tổng hợp. Đoàn, Hiệu, Tiến rà soát các yêu cầu thuộc phần mình. -->

## 1.1. Bối cảnh và lý do chọn đề tài

[Mô tả một tình huống cụ thể từ phân ca đến trả lương. Dữ liệu nào cần đi qua nhiều bộ phận? Nếu thiếu giờ ra hoặc gửi lại một lệnh chi thì có thể phát sinh vấn đề gì?]

## 1.2. Mục tiêu và phạm vi

[Viết mục tiêu nghiệp vụ và mục tiêu kỹ thuật có thể kiểm chứng. Nêu phạm vi một doanh nghiệp, nhiều chi nhánh, web quản trị, ứng dụng di động và giới hạn của mô phỏng chi lương. Phân biệt với kết nối ngân hàng thật.]

## 1.3. Tác nhân và yêu cầu chức năng

| Mã | Tác nhân | Nhu cầu | Điều kiện để coi là hoàn thành |
|---|---|---|---|
| UC01 | Quản trị viên, nhân viên | Tạo hồ sơ và truy cập đúng quyền | [Cách kiểm tra liên kết tài khoản và quyền] |
| UC02 | Quản lý, nhân viên | Phân ca và ghi nhận công | [Điều kiện của một ca hợp lệ] |
| UC03 | Quản trị viên, người xác nhận | Lập, xác nhận phiếu và chi lương qua REST | [Trạng thái phiếu và số dư mong đợi] |
| UC04 | Quản trị viên qua giao diện SOAP | Gửi lệnh chi bằng XML | [Phản hồi đúng khi thành công và khi lỗi] |
| UC05 | Nhân viên, người xử lý đơn | Gửi, duyệt đơn và nhận thông báo | [Dữ liệu thay đổi theo loại đơn] |

[Chèn Hình 1.1 – Sơ đồ ca sử dụng tổng quát. Bổ sung các chức năng hỗ trợ có trong phạm vi nhóm báo cáo.]

## 1.4. Yêu cầu phi chức năng

[Nêu cách kiểm tra từng yêu cầu về phân quyền theo chi nhánh, tính nhất quán số dư, xử lý lỗi dịch vụ và khả năng bảo trì. Chỉ ghi số liệu hiệu năng khi có phép đo.]

# Chương 2. Mô hình hóa và kiến trúc dịch vụ

<!-- Đạt viết. Dùng những khái niệm thực sự cần để giải thích thiết kế. -->

## 2.1. Cơ sở lý thuyết và lựa chọn kiến trúc

[Giải thích SOA, microservices và hợp đồng dịch vụ. So sánh REST/JSON với SOAP/XML theo cách mô tả hợp đồng, định dạng thông điệp, xử lý lỗi và chi phí tích hợp. Liên hệ trực tiếp hai cách gửi lệnh chi của HRM và trích nguồn đã đọc.]

## 2.2. Từ nghiệp vụ đến các dịch vụ

[Trình bày các bước nhận diện tác nhân, nhóm thao tác theo dữ liệu và quy tắc nghiệp vụ, xác định dịch vụ sở hữu dữ liệu, sau đó xác định giao tiếp cần thiết. Giải thích vì sao tách hồ sơ khỏi tài khoản, chấm công khỏi tính lương và chuyển đổi XML khỏi xử lý số dư.]

| Thành phần | Cổng mặc định | Trách nhiệm | Cơ sở dữ liệu |
|---|---:|---|---|
| API Gateway | 4000 | Xác thực đầu vào, phân quyền theo tuyến, chuyển tiếp | Không có DB riêng |
| Identity | 4001 | Tài khoản, vai trò và phiên | hrm_identity |
| Organization | 4002 | Tổ chức, hồ sơ và thỏa thuận lương | hrm_organization |
| Work | 4003 | Lịch ca, chấm công và công việc | hrm_work |
| Payroll | 4004 | Phiếu lương, tài khoản nguồn và lệnh chi | hrm_payroll |
| Integration | 4005 | SOAP, đơn, thông báo, nội dung và cấu hình Wi-Fi | hrm_integration |

## 2.3. Kiến trúc tổng thể và giao tiếp

[Chèn Hình 2.1 – Web và mobile đi qua Gateway đến năm dịch vụ. Vẽ DB riêng cho từng dịch vụ. Ghi giao thức và chiều gọi trên các mũi tên nội bộ.]

[Giải thích đường đi của một yêu cầu REST và một yêu cầu SOAP. Chỉ rõ nơi kiểm tra quyền, nơi tổng hợp dữ liệu và nơi ghi số dư. Mô tả một tình huống dịch vụ phụ thuộc không phản hồi.]

## 2.4. Thiết kế dữ liệu và hợp đồng dùng chung

[Chèn Hình 2.2 – Các thực thể cốt lõi theo từng DB. Phân biệt quan hệ trong DB với tham chiếu bằng ID giữa các dịch vụ. Giải thích userId, employeeId, branchId, shiftId và payslipId bằng ví dụ.]

[Mô tả cấu trúc phản hồi REST thành công, lỗi JSON, SOAP Fault và quy ước ngày, kỳ lương ở API công khai so với nội bộ. Dẫn một ví dụ từ kiểm thử hợp đồng.]

# Chương 3. Phân tích và thiết kế các luồng nghiệp vụ

<!-- Mỗi người hoàn thành mục của mình độc lập. Với từng hình, viết đoạn giải thích ngay dưới hình. -->

## 3.1. Hồ sơ nhân viên, tài khoản và phân quyền

<!-- Đạt – UC01 -->

### 3.1.1. Phân tích nghiệp vụ

[Ai tạo hồ sơ? Hồ sơ cần những dữ liệu nào? Tài khoản có quyền gì sau khi đăng nhập? Phân biệt chức danh, vai trò hệ thống và phạm vi chi nhánh. Nêu điều kiện trước và kết quả sau khi tạo thành công.]

### 3.1.2. Thiết kế dịch vụ và dữ liệu

[Chèn Hình 3.1 – Organization lưu Employee và gọi Identity đồng bộ User. Vẽ thêm bước đăng nhập qua Gateway. Chỉ rõ trường liên kết hai bản ghi và cách xử lý nếu đồng bộ thất bại.]

### 3.1.3. Hợp đồng và ngoại lệ

[Mô tả POST /api/employees, tuyến nội bộ POST /api/auth/sync-employee, POST /api/auth/login và GET /api/auth/me. So sánh cookie trên web với Bearer trên mobile. Cho ví dụ phân biệt lỗi 401 và 403.]

## 3.2. Phân ca, chấm công và quản lý công việc

<!-- Đoàn – UC02 -->

### 3.2.1. Phân tích nghiệp vụ

[Phân biệt ca mẫu, ca được phân và bản ghi công. Mô tả đăng ký ca, trùng ca, ca liền kề, chấm công thường và kép. Nêu cách xử lý ca thiếu giờ ra, đi muộn và về sớm. Phân biệt công việc chung với công việc riêng.]

### 3.2.2. Thiết kế dịch vụ và dữ liệu

[Chèn Hình 3.2 – Work kiểm tra hồ sơ từ Organization và tra Wi-Fi tại Integration khi bật requireWifi. Thể hiện nhánh từ chối và nhánh ghi nhận công. Giải thích vì sao hai thao tác của chấm công kép cần cùng giao dịch.]

### 3.2.3. Hợp đồng và ngoại lệ

[Mô tả POST /api/shifts, POST /api/attendance/checkin, POST /api/attendance/checkout và GET /api/attendance. Nêu dữ liệu Payroll sử dụng. Cho một ví dụ phân ca trùng và một ví dụ sai Wi-Fi khi bật kiểm tra.]

## 3.3. Tính lương, xác nhận phiếu và chi qua REST

<!-- Hiệu – UC03 -->

### 3.3.1. Phân tích nghiệp vụ

[Viết công thức cho lương giờ, lương tháng theo số ca hoàn thành và thực lĩnh sau thưởng, phạt. Tính tay một ví dụ. Giải thích sự khác nhau giữa lương thỏa thuận và lương tích lũy.]

### 3.3.2. Thiết kế dịch vụ và dữ liệu

[Chèn Hình 3.3 – Payroll lấy hồ sơ từ Organization và công từ Work để tính phiếu. Vẽ vòng đời phiếu từ chờ xác nhận đến đã xác nhận và đã thanh toán. Chỉ rõ thời điểm tính lại lương và thời điểm trừ số dư.]

### 3.3.3. Hợp đồng và ngoại lệ

[Mô tả POST /api/payroll/payslips/generate, POST /api/payroll/payslips/:id/confirm và POST /api/payroll/payouts. Giải thích idempotencyKey, trường hợp gửi lại cùng lệnh, dùng cùng khóa cho lệnh khác và thiếu số dư. Nêu phạm vi giao dịch tại DB Payroll.]

## 3.4. Tích hợp SOAP, xử lý đơn và thông báo

<!-- Tiến – UC04 và UC05 -->

### 3.4.1. Hợp đồng chi lương SOAP

[Đọc GET /soap/payroll?wsdl. Trình bày thao tác CreatePayout và cấu trúc PayoutRequest, PayoutResponse, soap:Fault. Giải thích sự khác nhau giữa kiểm tra WSDL và gửi lệnh chi.]

### 3.4.2. Chuyển đổi SOAP sang REST

[Chèn Hình 3.4 – Gateway chuyển XML đến Integration, Integration gọi Payroll qua REST và trả XML. Chỉ ra cách ánh xạ payslipId sang payslipIds, giữ khóa chống trùng và chuyển lỗi thành Fault. Dẫn mục 3.3 cho logic chi tiền.]

### 3.4.3. Xử lý đơn và thông báo

[Chèn Hình 3.5 – So sánh duyệt bổ sung công với đổi ca. Nêu ai có quyền duyệt hoặc chấp nhận, khi nào Integration gọi Work, nếu Work từ chối thì trạng thái đơn ra sao và ai nhận thông báo. Mô tả ngắn các chức năng hỗ trợ như bảng tin, nội quy, Wi-Fi và tệp.]

# Chương 4. Cài đặt và minh họa kết quả

<!-- Mỗi bạn chọn một đoạn mã ngắn thể hiện quyết định nghiệp vụ, ghi đường dẫn tệp, tên hàm và giải thích. Gắn ảnh với đúng phiên bản chạy thử. -->

## 4.1. Hồ sơ và đăng nhập

<!-- Đạt -->
[Theo dấu createEmployee, syncEmployeeUseCase, loginUseCase và middleware của Gateway. Nêu phần nào kiểm tra danh tính, phần nào kiểm tra quyền.]

[Chèn Hình 4.1 – Hồ sơ và tài khoản tương ứng. Bổ sung kết quả truy cập bị từ chối khi thiếu quyền. Che dữ liệu cá nhân, cookie và token.]

## 4.2. Lịch ca và kết quả chấm công

<!-- Đoàn -->
[Theo dấu createShift, attendanceAccess và attendanceEvaluation trong WorkService.js. Đối chiếu cấu hình với giờ vào, giờ ra, số giờ hợp lệ và tiền phạt.]

[Chèn Hình 4.2 – Lịch ca và bản ghi công cùng nhân viên. Ghi rõ dữ liệu do nhân viên chấm hay quản lý nhập.]

## 4.3. Phiếu lương và giao dịch REST

<!-- Hiệu -->
[Giải thích calculateSalary, confirmPayslip, duplicateResult và createPayoutUseCase trong PayrollService.js. Đối chiếu kết quả với phép tính ở mục 3.3.1.]

[Chèn Hình 4.3 – Phiếu đã xác nhận, phản hồi hai lần gửi cùng yêu cầu và số dư sau mỗi lần. Phân biệt ID lệnh với mã giao dịch bankReference.]

## 4.4. Giao dịch SOAP và kết quả duyệt đơn

<!-- Tiến -->
[Giải thích parsePayoutRequest, handlePayout và reviewRequest. Chọn một trường trong XML để theo dấu đến lời gọi REST.]

[Chèn Hình 4.4 – Cặp XML yêu cầu và phản hồi thành công, kèm một Fault. Chèn Hình 4.5 – Kết quả duyệt đơn, thông báo và dữ liệu ca sau xử lý.]

# Chương 5. Triển khai, kiểm thử và đánh giá

## 5.1. Môi trường và cách chạy

<!-- Đạt -->
[Điền phiên bản thực tế của Node.js, PostgreSQL, Prisma, Next.js, Flutter, hệ điều hành và thiết bị. Ghi mã commit hoặc phiên bản thử nghiệm. Nêu cách khởi động năm DB bằng Docker Compose, chạy các dịch vụ, kiểm tra /health và kết nối web, mobile. Không đưa bí mật cấu hình vào báo cáo.]

## 5.2. Kịch bản tích hợp từ chấm công đến chi lương

<!-- Đạt ghép kết quả của Đoàn, Hiệu, Tiến. Có thể dùng bộ dữ liệu khác nếu ghi lại phép tính tương ứng. -->

Kịch bản mẫu dùng hai nhân viên cùng làm 5 giờ, không thưởng phạt. Tài khoản nguồn có số dư ban đầu 1.000.000 đồng. Mỗi nhân viên có một phiếu đã xác nhận trước khi chi. Hai lệnh REST và SOAP dùng hai khóa riêng. Khi gửi lại một lệnh, giữ nguyên khóa và nội dung của lệnh đó.

| Bước | Dữ liệu thử | Kết quả kỳ vọng | Kết quả quan sát |
|---|---|---|---|
| Tính lương X | 5 giờ × 40.000 đồng/giờ | 200.000 đồng | [Điền] |
| Chi REST cho X | Gửi hai lần cùng khóa và nội dung | Một lệnh, còn 800.000 đồng | [Điền] |
| Tính lương Y | 5 giờ × 30.000 đồng/giờ | 150.000 đồng | [Điền] |
| Chi SOAP cho Y | Phiếu Y đã xác nhận, gửi lại cùng XML | Một lệnh cho Y, còn 650.000 đồng | [Điền] |

[Đối chiếu số dư cuối, số lệnh và trạng thái hai phiếu. Ghi rõ dùng dữ liệu trong bộ nhớ hay PostgreSQL, kiểm thử tự động hay thao tác giao diện.]

## 5.3. Bảng kiểm thử theo yêu cầu

<!-- Mỗi người điền dòng của mình. Thêm dòng khi cần. Ghi môi trường, kết quả thực tế và số hình hoặc tên bài test. -->

| Mã | Người | Tình huống | Kỳ vọng | Thực tế và minh chứng | Đánh giá |
|---|---|---|---|---|---|
| UC01-T1 | Đạt | Tạo hồ sơ hợp lệ | Tài khoản liên kết đúng employeeId | [Điền] | [Chưa kiểm tra] |
| UC01-T2 | Đạt | Staff đọc tài khoản nguồn | HTTP 403 | [Điền] | [Chưa kiểm tra] |
| UC02-T1 | Đoàn | Phân trùng ca | HTTP 409, không có ca trùng | [Điền] | [Chưa kiểm tra] |
| UC02-T2 | Đoàn | Ca thiếu giờ ra | Không cộng lương ca đó | [Điền] | [Chưa kiểm tra] |
| UC03-T1 | Hiệu | Gửi lại cùng lệnh REST | Cùng ID, không trừ thêm | [Điền] | [Chưa kiểm tra] |
| UC03-T2 | Hiệu | Số dư không đủ | HTTP 422, số dư giữ nguyên | [Điền] | [Chưa kiểm tra] |
| UC04-T1 | Tiến | Gửi SOAP cho phiếu chưa xác nhận | soap:Fault, không chi | [Điền] | [Chưa kiểm tra] |
| UC04-T2 | Tiến | Gửi SOAP hợp lệ, sau đó lặp lại cùng XML | PayoutResponse có mã giao dịch, số dư chỉ giảm một lần | [Điền] | [Chưa kiểm tra] |
| UC05-T1 | Tiến, Đoàn | Duyệt đơn bổ sung công | Giờ công giữ nguyên | [Điền] | [Chưa kiểm tra] |
| UC05-T2 | Tiến, Đoàn | Work từ chối đổi ca | Đơn vẫn chờ xử lý | [Điền] | [Chưa kiểm tra] |

## 5.4. Nhận xét và giới hạn

[Mỗi bạn nêu một điểm thiết kế có lợi và một giới hạn có minh chứng. Đạt tổng hợp số ca đạt, chưa đạt và chưa kiểm tra. Phân biệt kết quả kiểm thử cô lập với kết quả khi chạy cả hệ thống. Chỉ nhận định về Saga, CQRS hoặc Event Sourcing nếu có căn cứ từ mã nguồn.]

# Chương 6. Kết luận và hướng phát triển

## 6.1. Kết quả đạt được

[Đối chiếu từng mục tiêu ở chương 1 với kết quả chương 5. Dùng một ví dụ để giải thích lợi ích của việc tái sử dụng nghiệp vụ Payroll cho REST và SOAP.]

## 6.2. Hạn chế và hướng phát triển

[Nêu giới hạn còn tồn tại, tác động và hướng xử lý có thể nghiên cứu sau này. Tách rõ ý tưởng tương lai với chức năng đã cài đặt.]

# Tài liệu tham khảo

[Chỉ liệt kê tài liệu đã sử dụng. Đánh số theo thứ tự trích dẫn và đặt số nguồn cạnh nhận định tương ứng trong bài.]

1. [Tác giả hoặc tổ chức]. [Tên sách hoặc tài liệu]. [Nhà xuất bản hoặc URL], [năm hoặc ngày truy cập].
2. [Tác giả hoặc tổ chức]. [Tên tài liệu kỹ thuật và phiên bản]. [URL], [ngày truy cập].

# Phụ lục

## Phụ lục A. Đặc tả ca sử dụng

[Nhân bản bảng này cho mỗi ca sử dụng cần mô tả chi tiết. Dùng cùng mã với mục 1.3.]

| Thuộc tính | Nội dung |
|---|---|
| Mã và tên | [UCxx – Tên nghiệp vụ] |
| Tác nhân và mục tiêu | [Ai cần đạt điều gì?] |
| Điều kiện trước | [Quyền, dữ liệu và trạng thái ban đầu] |
| Luồng chính | [Đánh số từng bước giữa tác nhân và hệ thống] |
| Luồng thay thế hoặc lỗi | [Tại bước nào, xử lý ra sao?] |
| Điều kiện sau | [Dữ liệu thay đổi hoặc giữ nguyên] |
| Mã kiểm thử | [Đối chiếu mục 5.3] |

## Phụ lục B. Hợp đồng dịch vụ

[Nhân bản bảng cho từng API tiêu biểu. Dùng dữ liệu giả lập và bỏ thông tin xác thực.]

| Thuộc tính | Nội dung |
|---|---|
| Dịch vụ cung cấp và bên gọi | [Tên hai bên, công khai hay nội bộ] |
| Phương thức và đường dẫn | [HTTP method, URL hoặc thao tác WSDL] |
| Điều kiện truy cập | [Vai trò và phạm vi dữ liệu] |
| Đầu vào | [Tên trường, kiểu, bắt buộc, ràng buộc] |
| Thành công | [Mã HTTP và mẫu JSON hoặc XML] |
| Ngoại lệ | [Mã lỗi hoặc Fault và ảnh hưởng đến dữ liệu] |

## Phụ lục C. Minh chứng và hướng dẫn tái hiện

[Điền liên kết mã nguồn, phiên bản, lệnh kiểm thử, dữ liệu đầu vào và hình ảnh bổ sung. Gắn từng minh chứng với mã UC hoặc mã kiểm thử để người đọc tìm lại được.]
