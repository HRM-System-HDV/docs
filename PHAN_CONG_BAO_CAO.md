# HRM Enterprise — Phân công ôn tập và bảo vệ INT1448

**Câu chuyện của nhóm** — Một nhân viên có tài khoản, được phân ca, làm đủ giờ và nhận lương. Nếu gửi lại lệnh chi vì chưa thấy phản hồi, hệ thống làm gì để tránh trừ tiền hai lần?

Mỗi bạn tự viết và trình bày phần mình, mở một màn hình web hoặc mobile rồi chỉ ra API và hàm xử lý. Khi tập gặp lỗi, ghi lại thao tác, dữ liệu mẫu, kết quả mong đợi và kết quả thực tế để nhóm xử lý sau. [Mở khung báo cáo](KHUNG_BAO_CAO_INT1448.md).

| Người và mục viết | Câu hỏi khi bảo vệ | Minh chứng chính |
|---|---|---|
| Đạt (nhóm trưởng) · 3.1, 4.1 | Hệ thống liên kết hồ sơ với tài khoản và xác định quyền truy cập thế nào? | Sơ đồ tổng thể, phân ranh giới dịch vụ, luồng đồng bộ tài khoản và kiểm tra quyền |
| Đoàn · 3.2, 4.2 | Từ lịch phân ca, khi nào một ca đủ điều kiện tính lương? | Mô hình ca và công, quy tắc kiểm tra, một ca hợp lệ và một ca trùng |
| Hiệu · 3.3, 4.3 | Tiền thực lĩnh đến từ đâu và vì sao gửi lại lệnh vẫn chỉ trừ một lần? | Sơ đồ tổng hợp dữ liệu, phép tính, trạng thái phiếu và đối chiếu số dư REST |
| Tiến · 3.4, 4.4 | Hệ thống nhận XML thế nào và dịch vụ nào thực sự chi tiền? | Hợp đồng WSDL, luồng SOAP sang REST, phản hồi thành công và Fault |

Cả nhóm điền kết quả vào mục 5.3. Đạt tổng hợp các chương chung và điều phối chuyển phần. Mỗi bạn ghi đóng góp cá nhân theo công việc thực tế.

## 1. Chuẩn bị theo cách chấm điểm

Theo đề cương INT1448 (trang 3–4 và bảng điểm mẫu trang 12), **báo cáo viết chiếm 40%** và **bảo vệ chiếm 30%** điểm môn học. Mỗi phần có thang điểm 10 riêng. Các con số dưới đây là điểm tối đa của từng tiêu chí, áp dụng cho nội dung cả nhóm cần chuẩn bị.

| Báo cáo viết | Điểm tối đa | Minh chứng |
|---|---:|---|
| Mô hình hóa dịch vụ | 2 | Sơ đồ tác nhân, ca sử dụng và dịch vụ sở hữu dữ liệu. |
| Phân tích dịch vụ | 2 | Điều kiện, luồng chính, ngoại lệ và lý do tách trách nhiệm. |
| Thiết kế dịch vụ | 3 | Sơ đồ tuần tự, hợp đồng API, dữ liệu và cách xử lý lỗi. |
| Viết báo cáo | 3 | Bài viết có ví dụ, hình minh họa, nguồn và đóng góp cá nhân. |
| **Tổng** | **10** | **Đóng góp tối đa 4 điểm vào điểm môn học.** |

| Bảo vệ | Điểm tối đa | Minh chứng |
|---|---:|---|
| Cài đặt và demo | 7 | Từ màn hình, chỉ ra yêu cầu, hàm xử lý và dữ liệu trước và sau thao tác. |
| Trình bày và vấn đáp | 3 | Giải thích quyết định thiết kế, trường hợp lỗi và giới hạn từ ví dụ vừa demo. |
| **Tổng** | **10** | **Đóng góp tối đa 3 điểm vào điểm môn học.** |

**Đề xuất cho từng người** — Chuẩn bị 1–2 trang viết, một sơ đồ tuần tự, hai slide, một ví dụ thành công và một ngoại lệ. Dành khoảng 3 phút trình bày. Đây là mốc tập nội bộ, có thể co giãn theo thời lượng giảng viên cho phép.

## 2. Kịch bản tập chung trong 12 phút

Dùng dữ liệu thử riêng. Chuẩn bị hai nhân viên X và Y có hồ sơ, tài khoản, thông tin nhận lương và ca cùng kỳ. Mỗi người làm 07:00–12:00, đủ 5 giờ, không thưởng phạt. X hưởng 40.000 đ/giờ, Y hưởng 30.000 đ/giờ. Tài khoản nguồn mô phỏng có 1.000.000 đ. Hiệu chuẩn bị sẵn phiếu Y đã xác nhận, chưa chi và gửi ID phiếu cho Tiến. Dùng ca đã qua để tránh phụ thuộc giờ chấm công trực tiếp.

| Thời gian | Thao tác | Điều cả nhóm phải nhìn thấy |
|---|---|---|
| 0–3 phút · Đạt | Mở sơ đồ, đăng nhập admin trên web, đối chiếu hồ sơ X và tài khoản X. Mở [kiểm thử quyền](../backend/api-gateway/tests/authorize.test.js) cho `GET /api/payroll/bank-accounts`. | Hai ID khác nhau nhưng tài khoản có `employeeId` liên kết hồ sơ. Staff dùng mobile và không có quyền truy cập tài khoản nguồn. |
| 3–6 phút · Đoàn | Mở lịch X, thử phân lại đúng ca, rồi mở bản ghi đủ giờ vào và ra. Chỉ ra cách truy vấn công theo nhân viên và kỳ. | API trả 409 khi nhận yêu cầu trùng. Nếu giao diện đã chặn, mở bài kiểm thử HTTP. Bản ghi hợp lệ vẫn có 5 giờ. Nếu dùng chức năng nhập giờ của quản lý, nói rõ cách tạo dữ liệu này. |
| 6–9 phút · Hiệu | Tạo phiếu X, giải thích 5 × 40.000 = 200.000 đ. Xác nhận, chi REST rồi gửi lại nguyên request bằng công cụ gọi API hoặc mở kết quả test. | Xác nhận chưa trừ tiền. Lần đầu trả 201, lần lặp trả 200, cùng ID lệnh. Số dư còn 800.000 đ sau cả hai lần. |
| 9–12 phút · Tiến | Mở WSDL, minh họa Fault khi thiếu ID phiếu. Dùng phiếu Y đã xác nhận, chưa chi để gửi XML hợp lệ 150.000 đ. Gửi lại cùng XML. | Nhận `PayoutResponse`. Số dư cuối là **650.000 đ**. Đạt kết luận cả REST và SOAP dùng chung xử lý chi tại Payroll. |

**Trước khi tập lại** — Hiệu và Tiến dùng hai phiếu khác nhau vì phiếu đã thanh toán không thể đem chi mới. Muốn thử gửi lặp phải giữ nguyên khóa và nội dung. Mở lại hộp thoại chi REST có thể sinh khóa mới. Khi tập một lượt mới, dùng bộ dữ liệu thử mới hoặc chạy bài test cô lập ở cuối tài liệu.

### Sơ đồ dùng chung khi chuyển từ Hiệu sang Tiến

Hai đường vào cùng hội tụ tại Payroll. Trên sơ đồ, mỗi nhánh minh họa một cách gửi lệnh cho một phiếu đã xác nhận.

```mermaid
sequenceDiagram
    actor Web as Admin trên web
    participant G as Gateway
    participant I as Integration
    participant P as Payroll
    participant DB as DB Payroll
    alt Hiệu trình bày REST với phiếu X
        Web->>G: POST /api/payroll/payouts (JSON)
        G->>P: Chuyển lệnh và danh tính
    else Tiến trình bày SOAP với phiếu Y
        Web->>G: POST /soap/payroll (XML)
        G->>I: PayoutRequest
        I->>P: POST /api/payroll/payouts (JSON, giữ nguyên khóa)
    end
    P->>DB: Tra idempotencyKey
    alt Đã có cùng lệnh
        DB-->>P: Trả giao dịch cũ
    else Lệnh mới hợp lệ và đủ số dư
        P->>DB: Tạo lệnh, đánh dấu đã chi và trừ số dư trong một giao dịch
        DB-->>P: Trả giao dịch mới
    end
    alt Đường REST
        P-->>G: JSON
        G-->>Web: JSON
    else Đường SOAP
        P-->>I: JSON
        I-->>G: PayoutResponse (XML)
        G-->>Web: XML
    end
```

## 3. Từng người học gì và mở mã ở đâu?

### Đạt · Từ hồ sơ đến quyền truy cập

**Câu mở đầu** — “Hồ sơ cho biết nhân viên thuộc chi nhánh nào. Tài khoản cho biết người đó được phép làm gì. Mình sẽ chỉ cách hai phần này liên kết.”

- Vẽ web Next.js và mobile Flutter đi qua Gateway 4000. Identity 4001, Organization 4002, Work 4003, Payroll 4004 và Integration 4005 mỗi dịch vụ sở hữu một PostgreSQL riêng. Gateway không có DB. [Docker Compose](../backend/docker-compose.yml) dựng năm DB. Khi các dịch vụ cần dữ liệu của nhau, chúng gọi HTTP nội bộ.
- Theo dấu `POST /api/employees` → Organization lưu hồ sơ → gọi nội bộ `POST /api/auth/sync-employee` → Identity đồng bộ tài khoản. Phân biệt chức danh ở Organization với quyền hệ thống ở Identity. Nắm thêm chi nhánh, phòng ban, vị trí và trạng thái nghỉ việc.
- Theo dấu `POST /api/auth/login` và `GET /api/auth/me`. Giải thích JWT, phiên web dùng cookie HttpOnly và mobile dùng Bearer. Gateway kiểm tra danh tính và quyền theo tuyến. Dịch vụ nghiệp vụ còn kiểm tra dữ liệu cụ thể, ví dụ chi nhánh của quản lý.
- **Đọc theo thứ tự** — [OrgService.createEmployee](../backend/organization-service/src/services/OrgService.js) → [IdentityClient](../backend/organization-service/src/clients/IdentityClient.js) → [AuthService](../backend/identity-service/src/services/AuthService.js) → [xác thực](../backend/api-gateway/src/middlewares/auth.js) và [phân quyền](../backend/api-gateway/src/middlewares/authorize.js). Đối chiếu [phiên web](../frontend/src/context/AuthContext.tsx) và [đăng nhập mobile](../mobile/lib/src/features/auth/auth_repository.dart).

**Vấn đáp**

- *401 và 403 khác nhau thế nào?* Thiếu phiên hợp lệ thì trả 401. Staff đã đăng nhập mobile nhưng đọc danh sách tài khoản nguồn thì bị chặn 403.
- *Nếu đồng bộ tài khoản lỗi, hồ sơ có tự mất không?* Organization đã lưu trước khi gọi Identity. Client có thể trả `ok: false` và ghi cảnh báo. Cần kiểm tra lại liên kết, vì hai DB không cùng một giao dịch.

**Chuyển sang Đoàn** — “Đã biết X là ai và thuộc chi nhánh nào. Đoàn sẽ cho thấy 5 giờ công của X được ghi nhận thế nào.”

### Đoàn · Phân ca và chấm công

- Vẽ quan hệ giữa mẫu ca `ShiftTemplate`, ca đã phân `Shift` và bản ghi `Attendance`. Khi tạo ca, Work tra hồ sơ ở Organization, kiểm tra chi nhánh, trùng ca và chồng giờ. Hai ca nối đuôi nhau có thể hợp lệ.
- Theo dấu `POST /api/shifts` với `branchId`, `employeeId`, `templateId`, `workDate`. Phân biệt nhân viên tự chấm qua `POST /api/attendance/checkin`, `/api/attendance/checkout` với quản lý nhập giờ qua `PUT /api/attendance/:shiftId`.
- Nếu bật `requireWifi`, Work đối chiếu Wi-Fi với cấu hình do Integration cung cấp. Khi tắt, Work bỏ bước này. Giải thích phạt đi muộn/về sớm theo phần trăm và vì sao ca thiếu giờ ra chưa được cộng lương. Đọc thêm chấm công kép, đăng ký ca, đổi ca và công việc chung/riêng.
- **Đọc theo thứ tự** — [Màn hình lịch web](../frontend/src/app/dashboard/shifts/page.tsx) hoặc [chấm công mobile](../mobile/lib/src/features/attendance/attendance_repository.dart) → [tuyến Work](../backend/work-service/src/routes/workRoutes.js) → [WorkService](../backend/work-service/src/services/WorkService.js). Tìm `createShift`, `attendanceAccess`, `attendanceEvaluation`, `doubleAttendance` và [test đổi ca](../backend/work-service/tests/unit/shift-swap.test.js).

**Vấn đáp**

- *Vì sao kiểm tra Wi-Fi ở backend khi mobile đã kiểm tra?* Mobile giúp báo lỗi sớm. Work kiểm tra lại khi ghi công để áp dụng cùng quy tắc cho yêu cầu gửi trực tiếp.
- *Chấm công kép có tạo hai lần vào một ca?* Có hai ca liền nhau. Work ghi giờ ra ca trước và giờ vào ca sau tại mốc nối trong cùng giao dịch. Mỗi ca vẫn có một cặp vào–ra.

**Chuyển sang Hiệu** — “X có một ca đủ 5 giờ. Hiệu sẽ dùng mã nhân viên và kỳ lương để lấy công từ Work và đơn giá từ Organization.”

### Hiệu · Lương tích lũy, xác nhận và chi REST

- Vẽ Payroll gọi [OrgClient](../backend/payroll-service/src/clients/OrgClient.js) lấy thỏa thuận lương và [WorkClient](../backend/payroll-service/src/clients/WorkClient.js) lấy công. Đây là ví dụ tổng hợp dữ liệu qua API. Nêu đánh đổi khi dịch vụ nguồn chậm hoặc lỗi.
- Lương giờ = đơn giá × tổng giờ hợp lệ. Lương tháng tích lũy = lương thỏa thuận × số ca hoàn thành / số công chuẩn. Thực lĩnh = lương tích lũy + thưởng − tổng phạt. Khi xác nhận, Payroll tính lại và lưu kết quả. Khi chỉ xem phiếu, Payroll đọc dữ liệu đã lưu.
- Theo dấu `POST /api/payroll/payslips/generate` → `POST /api/payroll/payslips/:id/confirm` → `POST /api/payroll/payouts`. Admin chi bằng `payslipIds`, `debitAccountId`, `idempotencyKey`, `content`. Trong nhánh PostgreSQL, tạo lệnh, đánh dấu phiếu đã chi và trừ số dư nằm trong một giao dịch cục bộ ở Payroll.
- **Đọc theo thứ tự** — [Phiếu lương web](../frontend/src/app/dashboard/payslips/page.tsx), [lương mobile](../mobile/lib/src/features/salary/salary_repository.dart) và [tạo lệnh REST](../frontend/src/features/bank/PayoutCreate.tsx) → [PayrollService](../backend/payroll-service/src/services/PayrollService.js). Tìm `computed`, `calculateSalary`, `confirmPayslip`, `duplicateResult`, `createPayoutUseCase`.

**Vấn đáp**

- *Gửi lại sau khi bị mất phản hồi có bị trừ nữa không?* Cùng khóa và cùng lệnh trả bản ghi cũ với `deduped: true`. Dùng lại khóa cho nội dung khác bị từ chối. Dùng khóa mới cho phiếu đã chi cũng bị chặn bởi trạng thái phiếu.
- *Thiếu tiền thì sao?* REST trả 422 với `INSUFFICIENT_FUNDS`. Nếu giao dịch PostgreSQL thất bại, thay đổi trong giao dịch được hoàn tác. Xác nhận phiếu riêng lẻ chưa làm giảm số dư.

**Chuyển sang Tiến** — “Nếu bên tích hợp chỉ gửi XML, chúng ta có phải viết lại phần kiểm tra số dư và chống chi trùng không?”

### Tiến · Tích hợp SOAP, đơn và thông báo

- Mở `GET /soap/payroll?wsdl`, chỉ thao tác `CreatePayout`. Vẽ web → Gateway → Integration nhận `POST /soap/payroll` → Payroll nhận REST → Integration trả XML. Phân biệt kiểm tra kết nối WSDL với nút **Gửi lệnh SOAP** có thể tạo lệnh chi mô phỏng.
- Trong XML, thay khóa, số tài khoản nguồn `debitAccount`, nội dung, tổng tiền, số người hưởng và `payslipId` bằng dữ liệu thử phù hợp. Một hoặc nhiều thẻ `payslipId` được đổi thành mảng `payslipIds`. Tìm `transactionId`, `bankReference` và `status` trong phản hồi thành công, hoặc `faultstring` khi lỗi.
- Tình huống dự phòng với Đoàn — Duyệt đơn bổ sung công chỉ ghi kết quả và thử gửi thông báo. Quản lý nhập giờ riêng tại Work. Riêng đổi ca, Integration gọi Work đổi lịch trước khi cập nhật trạng thái đơn. Work từ chối thì đơn còn chờ. Nắm thêm phạm vi thông báo, tin tức, nội quy, Wi-Fi, tệp và nhật ký.
- **Đọc theo thứ tự** — [Gửi XML trên web](../frontend/src/features/bank/SoapTest.tsx) → [SoapController](../backend/integration-service/src/controllers/SoapController.js) → [SoapService](../backend/integration-service/src/services/SoapService.js) → [ServiceClient](../backend/integration-service/src/clients/ServiceClient.js). Với đơn, xem [reviewRequest](../backend/integration-service/src/services/IntegrationService.js) và [phê duyệt trên mobile](../mobile/lib/src/features/approvals/approval_repository.dart).

**Vấn đáp**

- *Dùng SOAP có hai nơi trừ tiền không?* Integration chuyển đổi hợp đồng, giữ khóa chống trùng và chuyển lệnh cho Payroll. Chỉ Payroll cập nhật số dư mô phỏng.
- *Nếu Work đã đổi lịch mà Integration lỗi khi lưu đơn thì sao?* Hai thao tác nằm ở hai DB. Có rủi ro lệch lịch và trạng thái đơn. Phải đối chiếu lại khi gặp lỗi. Chưa có căn cứ để khẳng định hệ thống tự bù trừ bằng Saga.

## 4. Cả nhóm cùng ôn

1. **Phân biệt khái niệm.** REST là kiểu kiến trúc, SOAP là giao thức thông điệp XML, microservices là cách tổ chức hệ thống thành dịch vụ. Nêu ví dụ từ HRM cho cả ba. So sánh REST/JSON gọn cho ứng dụng với SOAP/WSDL có hợp đồng XML rõ nhưng cần bước chuyển đổi.
2. **Chỉ ra điểm giao tiếp.** Mỗi người tự vẽ đường đi của một request, ghi dịch vụ nào đọc, dịch vụ nào ghi và nếu bên kia lỗi thì sao. Giải thích lợi ích của DB riêng và chi phí đồng bộ qua mạng.
3. **Bám mã nguồn.** Có thể minh họa API Gateway, tổng hợp dữ liệu tại Payroll, giao dịch cục bộ và chống chi trùng. Ôn Saga, CQRS, Event Sourcing và BFF để so sánh nếu được hỏi. Tránh coi GET/POST là đủ chứng minh CQRS, nhật ký là Event Sourcing hay hoàn tác một DB là Saga.
4. **Kiểm tra cách ghi ngày.** Hợp đồng công khai có ngày dạng `DD/MM/YYYY` và kỳ phiếu lương `MM-YYYY`. Luồng nội bộ dùng `YYYY-MM-DD` và `YYYY-MM`. Khi chụp ví dụ, giữ đúng định dạng của API đang mở.

## 5. Lịch học đề xuất và cách tự kiểm tra

- **Buổi 1, học riêng** — Đọc mục của mình, chạy hoặc đọc test, tự vẽ sơ đồ và tập giải thích không nhìn tài liệu.
- **Buổi 2, ghép cặp** — Đạt hỏi Đoàn về dữ liệu nhân viên và ca. Hiệu hỏi Tiến về XML và gửi lặp. Sau đó Đoàn với Tiến kiểm tra đổi ca, Đạt với Hiệu kiểm tra quyền xác nhận và quyền chi.
- **Buổi 3, chạy cả nhóm** — Mỗi người gửi Đạt phần viết, slide và ảnh kết quả. Tập liền mạch Đạt → Đoàn → Hiệu → Tiến. Đổi người đặt câu hỏi và thử một ngoại lệ. Che thông tin cá nhân và token trên ảnh.

Trong thư mục `backend/`, dùng các lệnh sau để xem lại kịch bản mà không phải sửa dữ liệu đang demo.

```sh
npm run test:flow
npm run test:contracts
node --test payroll-service/tests/integration/soap-payout.test.js
```

[Bài test liên dịch vụ](../backend/tests/service-flow.test.cjs) chạy sáu tiến trình HTTP với dữ liệu trong bộ nhớ. Tìm các mốc `200000`, `800000`, `650000` để đối chiếu phần Hiệu và Tiến. [Bài test hợp đồng](../backend/tests/public-contract.test.cjs) kiểm tra định dạng và trường dữ liệu. [Bài test SOAP](../backend/payroll-service/tests/integration/soap-payout.test.js) dùng bộ dữ liệu riêng, thử phiếu chưa xác nhận rồi chi 300.000 đ và gửi lại cùng lệnh. Số dư cuối của bài này là 700.000 đ. Các bài này chưa xác nhận hoạt động trên PostgreSQL thật hoặc thao tác trực tiếp trên web và điện thoại.
