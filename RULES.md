# Quy ước bảo trì HRM

Tra cứu cấu hình và kiến trúc trong [TECHS.md](TECHS.md), điều kiện xử lý từng nghiệp vụ trong [BUSINESS.md](BUSINESS.md). Các quy ước dưới đây áp dụng khi sửa mã và rà soát thay đổi.

## 1. Phạm vi thay đổi

- HRM phục vụ một doanh nghiệp. Không thêm `tenantId`, `tenantSlug` hoặc phân vùng theo khách hàng vào dữ liệu, đường dẫn hay API.
- Khi đổi hợp đồng, đối chiếu route ở Gateway, route và controller của dịch vụ, các bên gọi và kiểm thử. Cập nhật cùng đợt các kiểu dữ liệu bị ảnh hưởng ở web và mobile. Giữ đúng tên trường, kiểu, giá trị được phép và cách xử lý trường thiếu hoặc `null`.
- Chỉ trả các trường mà người gọi được phép xem. Không xuất nguyên bản ghi Prisma làm mẫu dữ liệu cho giao diện.

## 2. Ngôn ngữ và định dạng

- Viết nhãn, hướng dẫn, thông báo và lỗi cho người dùng bằng tiếng Việt có dấu. Giữ nguyên mã lỗi, tên trường và giá trị kỹ thuật trong giao tiếp giữa các ứng dụng.
- API công khai trả các trường ngày nghiệp vụ theo `DD/MM/YYYY` và kỳ lương theo `MM-YYYY`. Lời gọi nội bộ dùng `YYYY-MM-DD` và `YYYY-MM`. Giờ vào và ra là thời điểm có múi giờ. Kiểm tra chuyển đổi bằng [bộ kiểm thử hợp đồng](../backend/tests/public-contract.test.cjs).

## 3. Git và bàn giao

- `backend/`, `frontend/`, `mobile/` và `docs/` là các kho Git riêng. Kiểm tra `git status`, nhánh và remote trong từng kho liên quan trước khi thao tác. Giữ nguyên thay đổi có sẵn của người khác.
- Không commit trực tiếp lên `main` hoặc `dev`. Khi bắt đầu việc mới, tách nhánh từ `dev`, ví dụ `feat/work-attendance` hoặc `fix/payroll-payouts`. Mở pull request về `dev` theo từng chức năng và liên kết các thay đổi phụ thuộc ở kho khác.
- Trước khi gửi duyệt, đối chiếu với `origin/dev`, xử lý xung đột và kiểm thử lại phần bị ảnh hưởng. Không tự ý xóa thay đổi cục bộ, viết lại lịch sử nhánh dùng chung hoặc đẩy cưỡng bức. Ghi rõ lệnh đã chạy, kết quả và phần chưa kiểm tra.

## 4. Bảo mật cấu hình và phiên

- Loại `.env` khỏi Git. Chỉ đưa giá trị mẫu đã loại thông tin nhạy cảm vào `.env.example`. Không ghi mật khẩu, khóa ký JWT, token nội bộ, cookie hay chuỗi kết nối thật vào mã, log hoặc thông báo lỗi.
- Web dùng cookie HttpOnly `hrm-session` và `hrm-refresh`. Khi gửi kèm cookie qua Gateway, dùng `credentials: "include"` và cấu hình CORS cho origin cụ thể. Không dùng `*` hoặc đưa token lên URL.
- Web và mobile gọi qua Gateway. Không công khai cổng dịch vụ nội bộ. Giữ bước loại bỏ header nhận dạng do client gửi, gồm `x-user-*`, `x-employee-id`, `x-branch-id` và `x-internal-token`. Gateway gắn lại danh tính theo JWT đã xác minh, tự xác định nền tảng và IP. Chỉ gửi thông tin xác thực nội bộ giữa các dịch vụ cần dùng.

## 5. Hợp đồng HTTP

### 5.1. REST thành công

Dùng `/api/...` theo bảng định tuyến trong `backend/api-gateway/src/app.js`. Trả JSON có trường `data`, có thể kèm `message`. Giữ mã trạng thái theo từng thao tác, thường là 200 khi đọc hoặc cập nhật và 201 khi tạo mới.

### 5.2. REST thất bại

Trả mã HTTP phù hợp với lỗi và JSON theo mẫu sau. Client xử lý theo mã HTTP và `error.code`, tránh so khớp câu thông báo. Chỉ thêm `details` khi hợp đồng cho phép và dữ liệu an toàn để hiển thị.

```json
{"error":{"code":"FORBIDDEN","message":"Không có quyền thực hiện thao tác này"}}
```

### 5.3. Mã lỗi thường gặp và ngoại lệ về định dạng

| HTTP | Mã lỗi | Trường hợp |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Đầu vào không hợp lệ |
| 401 | `UNAUTHORIZED` | Thiếu hoặc sai thông tin xác thực |
| 403 | `FORBIDDEN` | Không đủ quyền hoặc sai nền tảng được phép |
| 404 | `NOT_FOUND` | Không tìm thấy tài nguyên |
| 409 | `DUPLICATE_RESOURCE` | Trùng dữ liệu hoặc xung đột khi ghi |
| 422 | `INSUFFICIENT_FUNDS` | Tài khoản nguồn không đủ số dư |
| 429 | `RATE_LIMITED` | Vượt giới hạn tần suất tại Gateway |
| 500 | `INTERNAL_SERVER_ERROR` | Lỗi xử lý nội bộ |
| 502 | `BAD_GATEWAY` | Gateway không kết nối được dịch vụ đích |

- `GET /health` trả trực tiếp `{"status":"ok","service":"...","time":"..."}` với thời gian ISO 8601.
- Khi tải tệp thành công, giữ nội dung và kiểu dữ liệu của tệp.
- `GET /soap/payroll?wsdl` trả WSDL. `POST /soap/payroll` nhận và trả XML. Gateway chuyển tiếp nội dung, kiểu phản hồi và mã HTTP của Integration. Lỗi SOAP dùng `soap:Fault`. Với lỗi do chính Gateway tạo, dùng `soap:Client` cho 4xx và `soap:Server` cho 5xx. Không bọc XML trong JSON.

## 6. Dịch vụ và cơ sở dữ liệu

### 6.1. Phân chia trách nhiệm

- Route gắn middleware và controller. Kiểm tra tham số, truy vấn và nội dung yêu cầu trước khi sử dụng. Controller nhận đầu vào, gọi lớp nghiệp vụ và trả phản hồi. Đặt quy tắc nghiệp vụ, truy vấn Prisma và giao dịch trong `src/services/`.
- Chuyển lỗi cho middleware xử lý lỗi của dịch vụ qua `next(error)`. Giữ các lớp lỗi trong `src/utils/errors.js` độc lập với Express, Prisma và thư viện HTTP.
- Mỗi dịch vụ nghiệp vụ chỉ truy cập PostgreSQL của mình bằng `DATABASE_URL`, schema Prisma và migration riêng. Gateway không có cơ sở dữ liệu. Lưu ID do dịch vụ sở hữu cấp khi tham chiếu chéo. Không đọc, ghi, tạo khóa ngoại hay truy vấn nối bảng xuyên cơ sở dữ liệu.

### 6.2. Thay đổi lược đồ an toàn

1. Xác nhận đúng môi trường và cơ sở dữ liệu đích. Đọc cả `schema.prisma` và các `migration.sql`, đặc biệt là ràng buộc `CHECK` và chỉ mục duy nhất có điều kiện. Sao lưu trước khi thay đổi dữ liệu cần giữ.
2. Không dùng `prisma migrate dev`, `prisma migrate diff` hoặc reset trên cơ sở dữ liệu đã có dữ liệu. Rà soát SQL trước khi áp dụng bằng `prisma migrate deploy`. Nếu migration `20261112230000_hrm_uuid_redesign` dừng vì bảng còn dữ liệu, cần lập phương án chuyển dữ liệu. Không bỏ chốt kiểm tra hoặc xóa dữ liệu để chạy tiếp.
3. Tại `backend/`, `npm run prisma:deploy` áp dụng migration cho **cả năm dịch vụ** rồi chạy `npm run prisma:check`. Lệnh kiểm tra cũng có thể chạy riêng để đối chiếu ràng buộc với cơ sở dữ liệu thực. Nếu có sai lệch, xác định nguyên nhân và chuẩn bị migration sửa lỗi trước khi tiếp tục.

### 6.3. Gọi liên dịch vụ

- Dùng HTTP qua `src/clients/`, lấy địa chỉ từ cấu hình, đặt thời hạn chờ tối đa 5.000 ms cho lời gọi nội bộ. Gateway dùng `PROXY_TIMEOUT_MS`, mặc định 5.000 ms. Không import mã nguồn hoặc thư viện từ thư mục của dịch vụ khác, kể cả khi kiểm thử liên dịch vụ.
- Khi hết thời gian chờ, thao tác ghi có thể đã hoàn tất. Với lệnh chi, gửi lại cùng nội dung và `idempotencyKey`. REST trả bản ghi cũ với `data.deduped: true` nếu trùng lệnh, trả 409 nếu dùng lại khóa cho lệnh khác. Kiểm thử cả hai trường hợp và xác minh số dư chỉ bị trừ một lần.

## 7. Phân quyền và phạm vi dữ liệu

- `staff` chỉ đăng nhập trên mobile. Với tuyến cần xác thực, Gateway yêu cầu Bearer token có `clientPlatform=mobile` và chỉ chấp nhận yêu cầu được nhận diện là mobile. Phiên `staff` dùng cookie web bị từ chối với 403. `admin` và `manager` có thể dùng cả web và mobile.
- `Origin` và `User-Agent` chỉ giúp phân loại nền tảng. Backend vẫn phải kiểm tra quyền theo thao tác, chi nhánh và chủ sở hữu dữ liệu. Không dựa vào việc ẩn menu, tham số URL hay ID do client gửi để cấp quyền.
- Khi sửa phân quyền, kiểm thử cả trường hợp được phép và bị từ chối, kể cả truy cập trực tiếp bằng ID ngoài phạm vi.

## 8. Web và mobile

- **Web** — Trong `frontend/src/`, khai báo trang ở `app/`, đặt mã tính năng ở `features/` và tái sử dụng `components/ui/`, `components/layout/`. Đặt `"use client"` tại điểm vào cần trạng thái hoặc sự kiện trình duyệt. Dùng màu trong `app/globals.css`, biểu tượng Font Awesome và các hàm `formatVND`, `formatDate` trong `lib/utils.ts`.
- **Phiên web** — Dùng `lib/api.ts` để gọi Gateway và làm mới phiên. `proxy.ts` kiểm tra sơ bộ phiên khi chuyển trang. Đồng bộ menu và quyền hiển thị qua `buildMenuItems`, `canAccessPath` trong `lib/permissions.tsx`. Không đưa vai trò hay `branchSlug` vào đường dẫn trang.
- **Mobile** — Trong `mobile/lib/src/`, đặt màn hình theo tính năng ở `features/`. Khai báo đường dẫn với `go_router` tại `core/router/router.dart`. Dùng `ApiClient` trong `core/network/api_client.dart` để quản lý Bearer token và làm mới phiên. Tái sử dụng model trong `core/models/` và hàm định dạng trong `core/utils/`.
- **Giao diện Flutter** — Dùng `AppColors` và `AppTypography` (Public Sans) trong `core/constants/`. Dùng `.withValues(alpha: ...)` khi cần độ trong suốt. Giữ màu chính `#8E1B2F` thống nhất với web qua cấu hình dùng chung của từng ứng dụng.
