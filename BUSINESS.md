# Nghiệp vụ quản lý nhân sự HRM

Hệ thống phục vụ một doanh nghiệp có nhiều chi nhánh. Tài liệu mô tả hành vi hiện có của các dịch vụ, kể cả khi giao diện chỉ cung cấp một phần thao tác. Xem [TECHS.md](TECHS.md) để tra kiến trúc và [RULES.md](RULES.md) để tra quy tắc triển khai.

## 1. Phạm vi và vai trò

| Vai trò | Nền tảng | Quyền chính |
|---|---|---|
| Nhân viên (`staff`) | Mobile | Hồ sơ cá nhân, đăng ký và xem ca, chấm công, công việc, đơn từ, thông báo, xem và xác nhận phiếu của mình. |
| Quản lý (`manager`) | Web và Mobile | Quản lý nhân sự, lịch, công, đơn, nội dung và xác nhận phiếu trong chi nhánh. Có thêm quyền với danh mục chung ở mục 3 và 4. |
| Quản trị viên (`admin`) | Web và Mobile | Quản lý toàn hệ thống, gồm tài khoản, vai trò, vị trí, danh mục Wi-Fi, cấu hình SOAP, lập và điều chỉnh phiếu, tài khoản nguồn, chi lương và xem nhật ký. |

Identity từ chối đăng nhập Web của nhân viên. Gateway yêu cầu nhân viên dùng Bearer token của phiên Mobile. Từng dịch vụ tiếp tục kiểm tra quyền và phạm vi dữ liệu. Chức danh `Position` và vai trò `User.systemRole` độc lập với nhau.

## 2. Ranh giới dịch vụ và dữ liệu

- [Identity](../backend/identity-service/src/services/AuthService.js) quản lý tài khoản và phiên. [Organization](../backend/organization-service/src/services/OrgService.js) quản lý cơ cấu, nhân sự và mức lương thỏa thuận.
- [Work](../backend/work-service/src/services/WorkService.js) quản lý lịch, chấm công và công việc. [Payroll](../backend/payroll-service/src/services/PayrollService.js) lấy hồ sơ từ Organization và công từ Work để tính phiếu, quản lý tài khoản nguồn và ghi lệnh chi.
- [Integration](../backend/integration-service/src/services/IntegrationService.js) quản lý đơn, thông báo, nội dung, mạng Wi-Fi, tệp và nhật ký. Dịch vụ gọi Work để đổi lịch và chuyển yêu cầu SOAP đến Payroll.

Web và Mobile đi qua Gateway. Các dịch vụ trao đổi qua HTTP bằng ID. Mỗi dịch vụ tự ghi dữ liệu của mình. Ví dụ, đổi lịch và cập nhật đơn là hai lần ghi ở hai dịch vụ.

## 3. Tài khoản và hồ sơ nhân sự

### 3.1. Tài khoản, phiên và thiết bị

Email đăng nhập được chuẩn hóa chữ thường. Tài khoản có thể chưa gắn `employeeId`. Identity nhận thông tin chi nhánh từ Organization để phân quyền. Phiên thiết bị lưu thông tin thiết bị, hệ điều hành, địa chỉ IP, vị trí và lần hoạt động gần nhất. Vị trí đăng nhập không dùng để xác minh chấm công.

Access token và refresh token mặc định cùng hạn 7 ngày. Làm mới phiên thay refresh token cũ và giữ nền tảng đăng nhập. Khi đăng xuất hoặc thu hồi phiên, refresh token bị thu hồi. **Access token đã cấp có thể tiếp tục dùng đến khi hết hạn** vì Gateway xác thực token mà không tra lại trạng thái phiên.

### 3.2. Tổ chức và hồ sơ

- Quản lý được tạo và xem các chi nhánh, chỉ sửa hoặc xóa chi nhánh mình. Quản lý và quản trị viên cùng quản lý danh mục phòng ban. Chỉ quản trị viên được thay đổi danh mục vị trí.
- Tạo chi nhánh hoặc phòng ban trước khi gán người phụ trách. Người phụ trách phải đang làm tại đúng đơn vị. Riêng người quản lý chi nhánh phải có vai trò `manager` hoặc `admin`. Khi chuyển người phụ trách sang đơn vị khác, cần thay người phụ trách trước.
- Chi nhánh có trạng thái `hoạt động` hoặc `vô hiệu hóa`. Phòng ban và vị trí dùng `hoạt động` hoặc `tạm dừng`. Chi nhánh và phòng ban chỉ đếm nhân viên `đang làm`. Vị trí đếm mọi hồ sơ đang liên kết, kể cả người đã nghỉ. Xóa vị trí sẽ bỏ liên kết chức danh trên các hồ sơ đó.
- Vị trí có phòng ban chỉ dùng trong phòng ban đó. Vị trí không gắn phòng ban dùng được ở mọi phòng ban. Quản lý chỉ tạo, sửa hồ sơ trong chi nhánh mình và không được đổi email đăng nhập đã có. Nhân viên tự sửa được thông tin cá nhân, liên hệ, địa chỉ, ảnh đại diện, số CCCD, ngày cấp, nơi cấp, ảnh hai mặt và tài khoản nhận lương. Nhân viên không tự sửa cơ cấu, lương hoặc trạng thái làm việc.
- Khi khai CCCD, cần đủ số 12 chữ số, ngày cấp không sau hôm nay và nơi cấp. Ảnh hai mặt là tùy chọn. Sửa trường khác không buộc bổ sung CCCD còn thiếu trên hồ sơ cũ.
- Nghỉ việc được ghi bằng trạng thái và `resignedAt`. Hồ sơ vẫn còn để đối soát. Work chặn phân ca mới, đăng ký mới và tự chấm công cho người đã nghỉ. Người có quyền vẫn xử lý được lịch sử công theo mục 5.4.

### 3.3. Thỏa thuận lương

`Employee.salary` là đơn giá một giờ khi `salaryType = hourly`, hoặc mức lương tháng khi `salaryType = monthly`. Lương tháng yêu cầu `standardWorkDays` là số công thỏa thuận nguyên dương. Lương giờ để số công là `null`. Cách quy đổi sang tiền thực lĩnh ở mục 6.

## 4. Ca mẫu, phân ca và đăng ký ca

| Dữ liệu | Quy tắc |
|---|---|
| Ca mẫu (`ShiftTemplate`) | Quản lý hoặc quản trị viên tạo mã duy nhất, tên và hai giờ khác nhau theo `HH:mm`. Có thể sửa tên và giờ. Không xóa mẫu còn được ca, đăng ký hoặc công việc tham chiếu. |
| Đăng ký (`ShiftRegistration`) | Nguyện vọng theo nhân viên, ngày và ca mẫu. Không đăng ký trùng bộ ba này. Đăng ký chưa tạo lịch làm, công hay lương. |
| Ca đã phân (`Shift`) | Quản lý hoặc quản trị viên chọn nhân viên, chi nhánh khớp hồ sơ, ngày làm và ca mẫu. Ca lưu `branchId`, `scheduledStart` và `scheduledEnd` tại lúc phân. Sửa mẫu hoặc chuyển chi nhánh nhân viên không tự viết lại lịch cũ. |

Giờ kết thúc nhỏ hơn giờ bắt đầu biểu thị ca qua đêm. Work chặn trùng nhân viên, ngày và mẫu, đồng thời chặn chồng giờ giữa các mẫu, kể cả qua ngày. Hai ca 07:00–12:00 và 12:00–17:00 được phép xếp liền nhau.

Chỉ sửa, hủy hoặc xóa ca chưa bắt đầu và chưa chấm công. Trạng thái ca là `đang làm` hoặc `đã hủy`. Ca đã hủy không chiếm lịch nên có thể phân lại đúng mẫu trong ngày. Ca đó không cho chấm công, không tính lương và không cấp quyền xem việc chung.

## 5. Chấm công và Wi-Fi

### 5.1. Kiểm tra mạng khi ghi công

[Mobile](../mobile/lib/src/features/attendance/attendance_repository.dart) đọc cấu hình trước khi gửi lượt vào, ra hoặc chấm công kép. Nếu `requireWifi = false`, ứng dụng bỏ qua bước đọc mạng. [Web](../frontend/src/features/shifts/AttendanceForm.tsx) có công tắc cho chế độ này.

Khi nhận yêu cầu, Work áp dụng cấu hình theo **chi nhánh lưu trên ca**. Nếu yêu cầu Wi-Fi, Work đối chiếu mạng đang hoạt động của **chi nhánh hiện tại trên hồ sơ nhân viên** qua Integration. BSSID bắt buộc và so khớp không phân biệt chữ hoa, chữ thường. Nếu gửi thêm SSID thì tên phải khớp. Sau khi nhân viên chuyển chi nhánh, hai nguồn chi nhánh này có thể khác nhau.

### 5.2. Một lần vào và một lần ra mỗi ca

Mỗi ca có tối đa một bản ghi `Attendance`. Giờ tự chấm lấy từ máy chủ. Được vào từ lúc bắt đầu ca trừ `earlyCheckinMinutes` đến **trước** lúc kết thúc ca. Phải có giờ vào mới được ghi giờ ra và giờ ra không được trước giờ vào.

| Trạng thái Work trả về | Điều kiện |
|---|---|
| `not_started` | Chưa vào và chưa qua đủ một phút từ đầu ca. |
| `missed_checkin` | Chưa vào sau ít nhất một phút. Ca bắt đầu 17:00 hiển thị quên chấm công từ 17:01. Vẫn có thể vào muộn trước khi ca kết thúc. |
| `working` | Đã vào, chưa ra và chưa hết hạn ra. |
| `missed_checkout` | Đã vào nhưng hết hạn ra. |
| `completed` | Đã có giờ ra. |

**Chấm công kép** cần bật `allowDoubleCheckin`. Hai ca cùng người phải nối nhau chính xác, chưa hủy, ca trước đang mở và ca sau chưa có lượt nào. Khi nhân viên chủ động bấm trong khoảng cho phép và ca trước còn hạn ra, Work ghi cả hai lượt trong một giao dịch.

Ví dụ, hai ca nối lúc 12:00, cho phép sớm và trễ 5 phút. Bấm từ 11:55 đến 12:05 đều ghi giờ ra ca trước và giờ vào ca sau là 12:00. Mốc này không phát sinh phạt về sớm hay đi muộn. Ca sau vẫn cần giờ ra để tính lương.

### 5.3. Hạn ra ca

Hạn ra bằng thời điểm kết thúc theo lịch cộng `checkoutWindowMinutes`. Với ca kết thúc 17:00 và khoảng cho phép 60 phút, từ đúng 18:00 Work trả `canCheckout = false`. Giờ vào được giữ lại, giờ ra vẫn trống. Hệ thống không tự chốt công và không chặn lượt vào ca mới hợp lệ. Ca qua đêm dùng ngày kết thúc hôm sau.

### 5.4. Nhập hoặc sửa giờ trên ca

Quản lý đúng phạm vi hoặc quản trị viên có thể nhập cả hai mốc trên ca chưa hủy, kể cả sau hạn ra. Thao tác này độc lập với duyệt đơn bổ sung, không yêu cầu Wi-Fi hoặc mã đơn. Cả hai mốc phải không ở tương lai. Giờ vào phải trước cuối ca, giờ ra từ đầu ca trở đi và không trước giờ vào. Khi hai mốc trùng nhau, Work giữ bản ghi ở trạng thái `needs_review` để quản lý đối soát. Khi đó `complete` là false, số giây, tiền công và phạt đều bằng 0. Web hiển thị giờ Việt Nam và tách tình trạng đủ lượt khỏi nhãn vi phạm.

Work tạo hoặc cập nhật bản ghi duy nhất, tính lại công và phạt rồi gửi nhật ký sang Integration. Lỗi ghi nhật ký không hoàn tác giờ đã lưu.

### 5.5. Cấu hình áp dụng

Work ưu tiên cấu hình chi nhánh, sau đó cấu hình chung (`branchId = null`), cuối cùng dùng giá trị trong mã dưới đây. Quản trị viên sửa được cả hai cấp. Quản lý đọc và sửa cấu hình chi nhánh mình. Nhân viên chỉ đọc.

| Trường | Mặc định |
|---|---|
| `requireWifi` | Bật |
| `earlyCheckinMinutes`, `gracePeriodMinutes`, `checkoutWindowMinutes` | Vào sớm 15 phút, ân hạn đi muộn 0 phút, ra sau ca 60 phút |
| `allowDoubleCheckin`, `doubleCheckinEarlyMinutes`, `doubleCheckinLateMinutes` | Tắt, sớm 0 phút, trễ 0 phút |
| `latePenaltyPct`, `earlyLeavePenaltyPct` | 10% cho mỗi loại vi phạm |
| `shiftSwapMode`, `requireReasonSwap` | `manager_approval`, bật yêu cầu lý do. Xem cách tiếp nhận đơn ở mục 7. |

## 6. Lương tích lũy và phạt

### 6.1. Điều kiện tính công

Payroll xác định kỳ theo ngày làm `workDate`, kể cả ca qua đêm. Ví dụ, tháng 1 năm 2026 có dạng `2026-01` trong dữ liệu nội bộ và `01-2026` trong phản hồi công khai. Mỗi ca đúng nhân viên, chưa hủy và có giờ ra sau giờ vào được tính một lần. Payroll loại ca có thời lượng bằng 0 cùng khoản phạt của ca đó, kể cả với bản ghi cũ. Ca thiếu lượt không mang lại tiền công và cũng không phát sinh phạt trừ vào ca khác.

### 6.2. Lương giờ

Tiền ca bằng đơn giá giờ nhân thời lượng từ giờ vào đến giờ ra. Ví dụ, 5 giờ 30 phút với mức 30.000 đồng/giờ được 165.000 đồng trước thưởng và phạt.

### 6.3. Lương tháng

Một ca hoàn thành bằng một công. Tiền công bằng `salary / standardWorkDays`. Ví dụ, thỏa thuận 7.800.000 đồng cho 26 công thì mỗi ca được 300.000 đồng. Hoàn thành 20 ca được 6.000.000 đồng. Số 26 chỉ dùng trong ví dụ.

### 6.4. Phạt theo phần trăm

Work xét đi muộn khi giờ vào vượt đầu ca cộng ân hạn, về sớm khi giờ ra trước cuối ca. Kết quả là `present`, `late`, `early_leave` hoặc `late_early_leave`. Nhãn quên vào ca ở mục 5.2 độc lập với ân hạn.

Tiền phạt từng ca bằng tiền ca nhân tổng tỷ lệ vi phạm rồi chia 100, làm tròn đến đồng. Ví dụ, ca 300.000 đồng vừa đi muộn vừa về sớm với hai mức 10% sẽ bị phạt 60.000 đồng. Không có giới hạn số lần phạt trong tháng.

### 6.5. Tổng hợp cuối tháng

```text
baseSalary = tổng tiền công hợp lệ trước thưởng và phạt
netSalary  = baseSalary + bonus - totalPenalty
```

Payroll tính bằng số thập phân, làm tròn tiền công sau khi tổng hợp kỳ. Lương giờ dùng tổng thời lượng gốc, còn `workedHours` chỉ hiển thị hai chữ số thập phân. Phiếu lưu kiểu lương, đơn giá, số ca, chi nhánh và kết quả tính.

- Khi lập, lưu điều chỉnh hoặc xác nhận phiếu, Payroll lấy lại mức lương hiện tại và công trong kỳ. Work đánh giá lại tiền phạt theo cấu hình áp dụng. Đọc phiếu chỉ trả dữ liệu đã lưu.
- Quản trị viên có thể nhập `totalPenalty` để thay toàn bộ phạt từ chấm công trên phiếu chưa xác nhận. Giá trị này được giữ trong `penaltyOverride`. Gửi `null` để quay lại phạt theo công. Lý do `adjustmentReason` có thể trống, tối đa 2.000 ký tự.
- Phiếu đã xác nhận giữ nguyên kết quả khi hồ sơ hoặc cấu hình đổi. Chỉ chi lương thành công mới tác động số dư.

## 7. Đơn từ và đổi ca

### 7.1. Lập và xử lý đơn

Đơn cần tiêu đề và nội dung, chỉ nhận các trường nghiệp vụ phù hợp với loại đơn. Integration lấy chi nhánh từ hồ sơ người gửi. `requireReasonSwap` có trong cấu hình nhưng API không kiểm tra lý do riêng theo cờ này. Nội dung đơn vẫn bắt buộc ở cả hai chế độ.

| Loại | Thông tin cần có |
|---|---|
| Nghỉ phép (`leave`) | Ngày bắt đầu và kết thúc theo thứ tự. |
| Tạm ứng (`advance`) | Số tiền nguyên dương tối đa 15 chữ số. |
| Bổ sung công (`work_supplement`) | Ca của người gửi và ít nhất một giờ đề nghị. Nếu có cả hai, giờ ra không trước giờ vào. |
| Đổi ca (`shift_swap`) | Ca nguồn và người được nhờ. Có thêm ca đích khi hoán đổi hai chiều. |

Nhân viên xem đơn mình gửi hoặc được nhờ trong phạm vi chi nhánh. Quản lý xem theo chi nhánh lưu trên đơn. Quản trị viên xem toàn bộ. Quản lý đúng phạm vi hoặc quản trị viên được xóa đơn còn `pending`. Riêng yêu cầu nghỉ ca, nhờ làm thay và đổi ca, người gửi có thể hủy ngay từ ca của mình. Người nhận cũng có thể hủy từ ca đích khi đổi ca hai chiều. Khi duyệt hoặc từ chối, đơn lưu `approved` hoặc `rejected` cùng người xử lý, thời điểm và ghi chú nếu có.

### 7.2. Nghỉ phép, tạm ứng và bổ sung công

Duyệt ba loại này chỉ ghi kết quả. Lịch không tự hủy, tạm ứng không tạo lệnh chi hoặc khấu trừ lương, bổ sung công không tự điền giờ. Để sửa công, người có quyền thực hiện mục 5.4.

### 7.3. Đổi ca và nhờ làm thay

Ca có yêu cầu nghỉ, nhờ làm thay hoặc đổi ca đang chờ chỉ hiện thao tác hủy. Với đổi ca hai chiều, quy tắc này áp dụng cho cả ca nguồn và ca đích.

Đơn đang chờ áp dụng chế độ duyệt hiện tại của chi nhánh. Khi xử lý xong, đơn lưu chế độ đã áp dụng lúc xử lý.

| Chế độ | Người quyết định |
|---|---|
| `manager_approval` | Quản lý đúng chi nhánh hoặc quản trị viên. |
| `mutual_acceptance` | Người được nhờ phản hồi. Quản trị viên cũng có quyền duyệt hoặc từ chối qua luồng quản trị. |

1. Ca nguồn phải thuộc người gửi. Người được nhờ là người khác cùng chi nhánh, chưa nghỉ việc và không có ca trùng hoặc chồng giờ với ca nguồn. Nếu có ca đích, ca đó phải thuộc người được nhờ.
2. Integration kiểm tra khi gửi và kiểm tra lại trước khi chấp thuận. Work chỉ chuyển các ca chưa hủy, chưa đến giờ bắt đầu và chưa chấm công. Work kiểm tra lịch sau khi đổi cho từng người nhận ca.
3. Khi chấp thuận, Integration gọi nội bộ `POST /api/shifts/swap`. Nếu chỉ nhờ làm thay, Work chuyển ca nguồn cho người được nhờ. Nếu đổi hai chiều, Work hoán đổi người trên hai ca trong một giao dịch.
4. Integration lưu ý định duyệt vào `swapIntent` trước khi gửi lệnh. Trong lúc đối soát, `swapProcessing` là true và hệ thống chặn hủy hoặc từ chối đơn. Work lưu biên nhận cùng giao dịch đổi lịch. Integration chốt `approved` khi nhận được kết quả thành công. Nếu mất phản hồi, lần duyệt lại hoặc tác vụ nền sẽ tra biên nhận theo mã đơn trước khi phát lại cùng mã lượt thử. Nếu Work từ chối, đơn vẫn chờ và chưa gửi thông báo kết quả. Từ chối đơn không đổi lịch. Đổi ca không tạo công hay lệnh chi.

## 8. Phiếu lương và chi lương mô phỏng

### 8.1. Phiếu lương

Mỗi nhân viên có tối đa một phiếu mỗi tháng. Nhân viên xem và xác nhận phiếu của mình, quản lý theo chi nhánh lưu trên phiếu, quản trị viên trên toàn hệ thống.

| Trạng thái | Cách chuyển |
|---|---|
| `pending_confirmation` | Quản trị viên lập phiếu và có thể chỉnh thưởng, tổng phạt, lý do theo mục 6.5. |
| `confirmed` | Một người có quyền xác nhận là đủ. Payroll tính lại, lưu `confirmedBy` và `confirmedAt`. Xác nhận lại phiếu ở trạng thái này trả kết quả đã lưu. |
| `paid` | Lệnh chi thành công gắn `payoutId` và đóng phiếu. Không có thao tác tự đặt đã trả, trả từng phần hoặc hủy chi. |

Phiếu đủ điều kiện chi khi đã xác nhận, có thông tin người xác nhận và thời điểm xác nhận, đồng thời chưa gắn lệnh chi. Thực lĩnh âm bị từ chối. Phiếu 0 đồng vẫn đóng được qua lệnh chi mà không làm giảm số dư.

### 8.2. Tài khoản nguồn và lệnh chi

Tài khoản nguồn doanh nghiệp khác tài khoản nhận lương trên hồ sơ nhân viên. `bankBranch` là nơi mở tài khoản ngân hàng, `branchId` là chi nhánh nội bộ. Chỉ quản trị viên quản lý tài khoản nguồn và lệnh chi. Tối đa một tài khoản chính trên toàn hệ thống. Không đổi số tài khoản hoặc số dư qua thao tác sửa thông tin. Tài khoản đã phát sinh lệnh chi không được xóa.

Lệnh REST chọn nguồn bằng một trong hai trường `debitAccountId` hoặc `debitAccount`, kèm `idempotencyKey` và danh sách `payslipIds` không rỗng, không trùng. Tổng tiền và số người hưởng nếu gửi phải khớp. Hai phiếu khác tháng của cùng nhân viên chỉ tính một người hưởng.

Payroll ghi lệnh, chuyển các phiếu sang `paid` và trừ số dư trong cùng giao dịch. Thiếu tiền trả HTTP 422 với `INSUFFICIENT_FUNDS`. Lệnh thành công có ID kiểu UUID và mã giao dịch `bankReference` bắt đầu bằng `GD-`.

### 8.3. Chống chi trùng và SOAP

- Gửi lại cùng khóa và cùng lệnh, kể cả khi đổi thứ tự phiếu, Payroll trả kết quả cũ với `deduped: true`, không trừ thêm. Dùng lại khóa cho nội dung, nguồn, tập phiếu hoặc tổng hợp khác bị từ chối.
- `GET /soap/payroll?wsdl` công khai mô tả dịch vụ. `POST /soap/payroll` qua Gateway chỉ dành cho quản trị viên. Theo [WSDL](../backend/integration-service/src/services/SoapService.js), `PayoutRequest` gồm `idempotencyKey`, `debitAccount`, `content`, `totalAmount`, `beneficiaryCount` và một hoặc nhiều `payslipId` dạng UUID. Integration chuyển yêu cầu cho Payroll.
- SOAP 1.1 dùng namespace `http://hrm.company.com/payroll` cho PayoutRequest và PayoutResponse. Các trường con cục bộ theo thứ tự `idempotencyKey`, `debitAccount`, `content`, `totalAmount`, `beneficiaryCount`, một hoặc nhiều `payslipId`. Lỗi 4xx trả `soap:Client`, lỗi 5xx trả `soap:Server`.
- SOAP trả XML `PayoutResponse` hoặc `soap:Fault`. Thiếu trường bắt buộc, tổng tiền âm, mã phiếu sai định dạng, DTD hoặc khai báo thực thể bị từ chối với HTTP 400. Lỗi từ Payroll giữ mã HTTP tương ứng. Không kết nối được dịch vụ trả 502.
- Quản trị viên có thể cấu hình SOAP và kiểm tra kết nối tới WSDL. Kết quả lưu thời điểm, thời gian phản hồi và trạng thái `healthy`, `degraded` hoặc `down`. Sửa cấu hình đặt lại trạng thái `unknown`.

## 9. Công việc, thông báo và nội dung nội bộ

### 9.1. Công việc

- Việc chung gắn chi nhánh, ngày và ca mẫu. Nhân viên có ca phù hợp chưa hủy cùng thấy một kết quả. Một người hoàn thành thì cả ca thấy đã xong.
- Việc riêng gán trực tiếp bằng `assignedTo`, không cần bước nhận việc. Giao riêng cho nhiều người dùng từng bản ghi độc lập.
- Trạng thái gồm `pending`, `in_progress`, `done`. Không tạo sẵn việc đã xong. Nhân viên chỉ cập nhật trạng thái và ảnh minh chứng trong phạm vi của mình, không sửa lại việc đã xong. Khi `requirePhoto` bật, nhân viên phải có ảnh để hoàn thành. Quản lý đúng phạm vi và quản trị viên có thể cho hoàn thành thiếu ảnh.

### 9.2. Thông báo và nhắc giờ

Integration tạo thông báo trong quá trình xử lý đơn. Khi có người được nhờ đổi ca, hệ thống thử gửi thông báo cho người đó. Sau khi xử lý, hệ thống thử gửi kết quả cho người lập đơn. Lỗi gửi thông báo không hoàn tác kết quả đã lưu. Mỗi người nhận có trạng thái đọc riêng và có thể mở đơn qua `requestId`. [Các tuyến công khai](../backend/integration-service/src/app.js) cho phép xem danh sách, đánh dấu đã đọc và quản lý cài đặt.

Khi ứng dụng gọi `GET /api/notifications`, Integration xét các mốc đã bật trong `NotificationSetting`. Ứng dụng Flutter còn có thể [lên lịch nhắc cục bộ](../mobile/lib/src/core/services/notification_service.dart) trên thiết bị. Nhắc vào trước ca 60, 30 hoặc 10 phút. Nhắc ra trước cuối ca 10 phút và khi còn thiếu giờ ra sau 10, 30 hoặc 60 phút. Mỗi mốc có khoảng xét một phút, bỏ qua ca hủy, trạng thái không xác định và mốc đã nhắc cho ca đó. Nhắc giờ không tự chấm hoặc gia hạn.

### 9.3. Bảng tin, quy định và Wi-Fi

Tin dùng `branchId`, quy định dùng `scopeBranchId`. Giá trị `null` áp dụng toàn công ty. Nhân viên và quản lý xem nội dung chung cùng nội dung chi nhánh mình. Quản lý chỉ ghi trong chi nhánh mình. Quản trị viên quản lý cả hai phạm vi.

Tin và quy định có thể ghim. Quy định có mã duy nhất, phiên bản, trạng thái, ngày hiệu lực và tệp đính kèm. Ngày hết hiệu lực nếu có không được trước ngày hiệu lực.

Chỉ quản trị viên quản lý danh mục mạng theo chi nhánh, gồm SSID, BSSID và trạng thái. Work chỉ dùng mạng đang hoạt động. Quyền sửa công tắc yêu cầu Wi-Fi ở mục 5.5 không cấp quyền sửa danh mục mạng.

## 10. Tệp và nhật ký

[Integration](../backend/integration-service/src/services/FileService.js) lưu tệp trên ổ đĩa và ghi `FileAsset` gồm mã tệp, đường dẫn, loại nội dung, dung lượng, người tải, chi nhánh và liên kết quy định nếu có. Hồ sơ, tài liệu và minh chứng dùng tham chiếu tệp.

Chỉ nghiệp vụ nội bộ ghi `Backlog`. Nhật ký lưu người thực hiện, vai trò, hành động, phân hệ, đối tượng và thời điểm để quản trị viên đối soát.
