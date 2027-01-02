# Kiến trúc và vận hành HRM

## 1. Toàn cảnh

HRM phục vụ một doanh nghiệp trên hạ tầng nội bộ. Web và ứng dụng di động gọi chung API Gateway. Gateway chuyển tiếp yêu cầu theo đường dẫn. Năm dịch vụ nghiệp vụ giao tiếp qua HTTP và mỗi dịch vụ quản lý một cơ sở dữ liệu PostgreSQL riêng.

```mermaid
flowchart LR
    Web["Web Next.js"] --> G["API Gateway"]
    App["Mobile Flutter"] --> G
    G --> I["Identity"] --> IDB[("hrm_identity")]
    G --> O["Organization"] --> ODB[("hrm_organization")]
    G --> W["Work"] --> WDB[("hrm_work")]
    G --> P["Payroll"] --> PDB[("hrm_payroll")]
    G --> T["Integration"] --> TDB[("hrm_integration")]
```

Sơ đồ thể hiện điểm vào và DB của từng dịch vụ. Mục 3.2 mô tả các lời gọi HTTP nội bộ khi một nghiệp vụ cần dữ liệu từ nhiều nơi.

Xem [Nghiệp vụ](BUSINESS.md) để tra điều kiện xử lý và [Quy tắc chung](RULES.md) khi thay đổi hợp đồng giữa các thành phần.

## 2. Gateway và năm dịch vụ nghiệp vụ

Cổng HTTP và cổng PostgreSQL trên máy chủ là hai cấu hình riêng. Các nhóm đường dẫn dưới đây lấy từ `backend/api-gateway/src/app.js`. Tên trong cột cuối có tiền tố `/api/`, trừ đường dẫn ghi đầy đủ.

| Thư mục | HTTP | PostgreSQL trên máy chủ | Trách nhiệm và nhóm đường dẫn |
|---|---:|---|---|
| `api-gateway` | 4000 | Không có | CORS, giới hạn tần suất, xác thực JWT, kiểm tra quyền, chuyển tiếp REST và SOAP |
| `identity-service` | 4001 | `hrm_identity` · 5433 | Tài khoản, đăng nhập, mật khẩu, phiên thiết bị và làm mới phiên qua `auth` |
| `organization-service` | 4002 | `hrm_organization` · 5434 | Chi nhánh, phòng ban, vị trí và hồ sơ nhân viên gồm mức lương thỏa thuận qua `branches`, `departments`, `positions`, `employees` |
| `work-service` | 4003 | `hrm_work` · 5435 | Ca mẫu, đăng ký và phân ca, chấm công, cấu hình chấm công, nhiệm vụ qua `shift-templates`, `shifts`, `attendance`, `tasks` |
| `payroll-service` | 4004 | `hrm_payroll` · 5436 | Tính và xác nhận phiếu lương, tài khoản nguồn, lệnh chi qua `payroll/payslips`, `payroll/bank-accounts`, `payroll/payouts` |
| `integration-service` | 4005 | `hrm_integration` · 5437 | Đơn và thông báo (`requests`, `notifications`), tin và nội quy (`news`, `regulations`), Wi-Fi (`wifi-configs`), tệp (`upload`, `files`), nhật ký (`backlog`), cấu hình và giao diện SOAP (`soap-config`, `/soap/payroll`) |

## 3. Backend và giao tiếp

### 3.1. Cấu trúc một dịch vụ

Mỗi thư mục có `package.json` riêng. `server.js` khởi động tiến trình Node.js, `src/app.js` lắp middleware và tuyến Express 4. Luồng thông thường đi từ `src/routes/` qua `src/controllers/` đến `src/services/`. Tầng nghiệp vụ gọi Prisma 5 hoặc dùng `src/clients/` để gọi dịch vụ khác. Integration đăng ký nhiều tuyến REST ngay trong `src/app.js`. Gateway dùng middleware và proxy, không dùng Prisma.

### 3.2. Các luồng liên dịch vụ

- **Hồ sơ và tài khoản.** Organization gọi Identity qua `POST /api/auth/sync-employee` để đồng bộ tài khoản. Đây là tuyến nội bộ.
- **Chấm công và đổi ca.** Work lấy hồ sơ từ Organization và đọc cấu hình Wi-Fi từ Integration khi cần. Khi đơn `shift_swap` được duyệt hoặc chấp nhận, Integration gọi `POST /api/shifts/swap` của Work trước khi cập nhật trạng thái đơn. Nếu Work từ chối, đơn vẫn chờ xử lý. Integration giữ ý định duyệt. Work ghi lịch và ShiftSwapReceipt trong một giao dịch. Khi khởi động và sau mỗi lượt đối soát 30 giây, Integration tra GET /api/shifts/swap/:requestId nội bộ và chốt đơn hoặc phát lại cùng lượt thử.
- **Tính lương.** Payroll đọc hồ sơ từ Organization và chấm công từ Work. Tạo phiếu qua `POST /api/payroll/payslips/generate` và xác nhận qua `POST /api/payroll/payslips/:id/confirm` là hai thao tác riêng. Xác nhận chưa trừ tiền.
- **Chi lương.** Admin gọi trực tiếp `POST /api/payroll/payouts` qua Gateway hoặc gửi XML tới `POST /soap/payroll`. Integration chuyển XML thành yêu cầu REST tới cùng tuyến chi của Payroll. Payroll xử lý số dư mô phỏng, lệnh chi và trạng thái phiếu trong giao dịch cục bộ. Gửi lại cùng lệnh với cùng `idempotencyKey` trả giao dịch cũ. Dùng lại khóa cho lệnh khác bị từ chối.

## 4. Web

`frontend/` dùng Next.js 16 App Router, React 19, TypeScript và Tailwind CSS 4. `src/app/page.tsx` dẫn tới `/login`, các trang quản trị nằm dưới `/dashboard`. `src/proxy.ts` kiểm tra sơ bộ cookie để điều hướng. `src/context/AuthContext.tsx` quản lý phiên, `src/lib/api.ts` gọi Gateway.

Trong `frontend/.env.local`, đặt **`NEXT_PUBLIC_GATEWAY_URL`** nếu Gateway khác `http://localhost:4000`. Tệp `.env.example` hiện ghi `NEXT_PUBLIC_API_URL`, khác tên biến mã nguồn đọc. Chạy `npm ci` rồi `npm run dev` trong `frontend/`.

## 5. Di động

`mobile/lib/main.dart` khởi tạo thông báo cục bộ và thông tin thiết bị rồi chạy `HRMApp`. Trong `mobile/lib/src/core/`, `router/router.dart` khai báo tuyến bằng `go_router`, `network/api_client.dart` gửi Bearer token và dùng `flutter_secure_storage`, `config/company.dart` chọn địa chỉ Gateway.

Trong `mobile/`, chạy `flutter pub get` rồi `flutter run`. Mặc định Android dùng `http://10.0.2.2:4000` cho máy ảo, các nền tảng khác dùng `http://localhost:4000`. Với điện thoại thật, thay địa chỉ ví dụ bằng IP máy chủ mà thiết bị truy cập được, rồi chạy `flutter run --dart-define=API_BASE_URL=http://192.168.1.10:4000`.

## 6. Phiên, dữ liệu và Gateway

### 6.1. Phiên đăng nhập

Identity cấp JWT qua `POST /api/auth/login` và làm mới qua `POST /api/auth/refresh`. Web dùng cookie HttpOnly `hrm-session` và `hrm-refresh`. Với `staff`, Gateway chỉ chấp nhận Bearer token khi cả token và yêu cầu đều được nhận diện là mobile. Gateway kiểm tra chữ ký và hạn token tại chỗ. Thu hồi phiên thiết bị không vô hiệu hóa ngay access token đã phát hành.

### 6.2. Dữ liệu và tệp

- Mỗi dịch vụ nghiệp vụ có `DATABASE_URL`, `prisma/schema.prisma` và `prisma/migrations/` riêng. Đọc cả SQL migration để kiểm tra ràng buộc `CHECK` và chỉ mục có điều kiện. Tham chiếu chéo dùng UUID như `employeeId`, `branchId`, `shiftId`. Không nối bảng hay tạo khóa ngoại xuyên cơ sở dữ liệu.
- Integration lưu nội dung tệp trong `STORAGE_DIR` và thông tin tệp trong `FileAsset`. Sao lưu cả thư mục và cơ sở dữ liệu. Đặt `PUBLIC_BASE_URL` theo địa chỉ Gateway dùng cho tệp và WSDL. `Backlog` lưu nhật ký thao tác.

### 6.3. API Gateway

1. Gateway áp dụng CORS với credentials theo `CORS_ORIGIN`, chuẩn hóa IP và nền tảng, giới hạn tần suất theo IP trong bộ nhớ từng tiến trình. Đặt rõ `RATE_LIMIT_MAX` vì mẫu cấu hình ghi 300 còn mã mặc định dùng 50.000 yêu cầu mỗi 60 giây.
2. `GET /health` chạy trước bước xác thực. Các tuyến công khai khác gồm `POST /api/auth/login`, `POST /api/auth/refresh`, `POST /api/auth/forgot-password`, `POST /api/auth/complete-password-reset` và `GET /soap/payroll?wsdl`. Các tuyến bảo vệ đi qua `src/middlewares/auth.js` và `authorize.js`. Dịch vụ đích kiểm tra thêm phạm vi dữ liệu.
3. Gateway loại bỏ header danh tính và `x-internal-token` do client gửi, rồi gắn danh tính đã xác thực cùng `x-correlation-id`. Chỉ mở Gateway cho client, giữ cổng 4001–4005 trong mạng nội bộ. Các dịch vụ gọi trực tiếp nhau bằng HTTP với `x-internal-token`.
4. Proxy giữ đường dẫn gốc, mặc định chờ 5.000 ms (`PROXY_TIMEOUT_MS`). REST dùng `/api/...`, trả `{data}` hoặc `{error: {code, message}}`. SOAP dùng XML và `soap:Fault`. Tải tệp và `/health` có định dạng riêng.

## 7. Chạy và kiểm tra

### Khởi động môi trường có PostgreSQL

1. Trong `backend/`, chạy `npm ci` và `npm run install:all`. Tạo `.env` riêng từ mẫu của từng dịch vụ. Dùng cùng `JWT_SECRET` cho Gateway và Identity, cùng `INTERNAL_API_TOKEN` cho năm dịch vụ nghiệp vụ. Bổ sung biến này cho Organization vì mẫu hiện thiếu. Đối chiếu các URL với `src/config/index.js` từng dịch vụ.
2. `docker compose up -d` trong `backend/` chỉ khởi chạy năm PostgreSQL 16 với volume riêng, ánh xạ từ `127.0.0.1:5433–5437` vào cổng 5432 từng container. Kiểm tra bằng `docker compose ps`.
3. **Xác minh từng DB đích trước khi ghi.** Với môi trường mới, `npm run db:setup` sinh Prisma Client, triển khai migration và kiểm tra ràng buộc. Lệnh này không tạo dữ liệu mẫu. Nếu migration yêu cầu bảng trống, dừng để lập phương án chuyển dữ liệu, không reset để vượt kiểm tra.
4. Chạy `npm run dev` trong từng thư mục ở mục 2, mỗi dịch vụ một tiến trình. Gọi `GET /health` trên từng cổng. Ví dụ `curl -fsS http://localhost:4000/health` chỉ kiểm tra Gateway. Phản hồi có `status`, `service`, `time`, chưa chứng minh kết nối tới dịch vụ khác hoặc PostgreSQL.

### Kiểm tra không cần PostgreSQL

| Thư mục | Lệnh sau khi cài phụ thuộc | Phạm vi |
|---|---|---|
| `backend/` | `npm run test:contracts` | Hợp đồng API công khai với dữ liệu trong bộ nhớ |
| `backend/` | `npm run test:flow` | Luồng HTTP qua sáu tiến trình cô lập, dùng cổng tạm |
| `frontend/` | `npx tsc --noEmit`, `npm test`, `npm run build` | Kiểu dữ liệu, Vitest và bản dựng Next.js |
| `mobile/` | `flutter analyze`, `flutter test` | Phân tích tĩnh và kiểm thử Flutter |

### Kiểm thử có thể ghi vào PostgreSQL

Trong `backend/`, `npm test` chạy từng dịch vụ và `test:flow`. Bài [kiểm thử lệnh chi](../backend/payroll-service/tests/integration/payout-idempotency.db.test.js) có thể tạo rồi dọn dữ liệu trên PostgreSQL khi kết nối được. `npm run test:database` cũng ghi thử rồi hoàn tác giao dịch trên các DB đã cấu hình. Kiểm tra đích là môi trường thử nghiệm trước khi chạy hai lệnh này. Chạy riêng `npm run test:contracts` để kiểm tra hợp đồng API.
