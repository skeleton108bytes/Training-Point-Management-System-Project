# Training Point Management System (UEL Engage AI)

Hệ thống quản lý Điểm Rèn Luyện (ĐRL) thông minh dành cho sinh viên trường Đại học Kinh tế - Luật (UEL), tích hợp trí tuệ nhân tạo (AI) trong việc đề xuất hoạt động, kiểm duyệt minh chứng tự động bằng OCR và hỗ trợ cố vấn học tập theo dõi sinh viên.

Kho lưu trữ này chứa toàn bộ tài liệu thiết kế hệ thống dưới dạng các biểu đồ (Diagrams) phục vụ cho quá trình phân tích và thiết kế hệ thống hướng đối tượng.

---

## 📁 Cấu trúc thư mục

```text
Training-Point-Management-System-Project/
├── BPMN Diagrams/        # Sơ đồ quy trình nghiệp vụ (System Level & Function 1–9)
├── Class Diagrams/       # Sơ đồ lớp mô tả cấu trúc dữ liệu hệ thống (Function 1–9)
└── Use Case Diagrams/    # Sơ đồ ca sử dụng (System Level & Function 2–9)
```[cite: 10]

---

## 👥 Các tác nhân (Actors) trong hệ thống

* **Sinh viên:** Đăng nhập, theo dõi ĐRL, lập kế hoạch cá nhân, tìm kiếm/đăng ký hoạt động, điểm danh QR động, nộp minh chứng và gửi khiếu nại.
* **CLB / Đơn vị tổ chức:** Tạo/chỉnh sửa sự kiện, gửi yêu cầu phê duyệt, quản lý danh sách sinh viên tham gia, mở form điểm danh QR động và duyệt minh chứng cấp 1.
* **Đoàn Hội:** Phê duyệt/từ chối sự kiện do CLB tạo, duyệt minh chứng cấp 2 và tiếp nhận/xử lý khiếu nại.
* **Phòng TS-CTSV:** Bộ phận xét duyệt minh chứng và xử lý khiếu nại cấp cao.
* **Cố vấn học tập (CVHT):** Theo dõi Advisor Dashboard, giám sát sinh viên cần hỗ trợ và gửi SMS/Email nhắc nhở.
* **Admin:** Quản lý phân quyền (role) người dùng và xem nhật ký hệ thống (audit log).
* **Hệ thống ngoài & AI:** *Hệ thống gợi ý hoạt động (AI)*, *AI/OCR Service*, *Hệ thống thông báo*.[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 16, 19, 29]

---

## 🧩 Các phân hệ chức năng, Quy trình & Thiết kế lớp (Function 1 – 9)

Hệ thống được mô hình hóa chi tiết từ mức tổng quan (**System Level**) đến từng phân hệ (**Function Level**) thông qua **Use Case**, **BPMN** và **Class Diagram**:

### Function 1: Đăng nhập, phân quyền truy cập và hồ sơ người dùng
* **Nghiệp vụ & Quy trình:** Đăng nhập bằng tài khoản trường hoặc Email UEL; xác thực thông tin, tự động xác định vai trò (role) và nạp quyền truy cập tương ứng. Hỗ trợ cập nhật và lưu hồ sơ cá nhân nếu người dùng chưa có hồ sơ trước khi tải vào hệ thống.
* **Các lớp chính (`cd_f1.png`):** `User`, `UserProfile`, `Session`, `AuditLog`, `Role`, `UserRole`, `Permission`, `RolePermission`, `Dashboard`.[cite: 12, 21]

### Function 2: Quản lý điểm rèn luyện (ĐRL) và lập kế hoạch cá nhân
* **Nghiệp vụ & Quy trình:** Xem ví ĐRL, dashboard tiến độ theo từng tiêu chí; thiết lập/cập nhật mục tiêu ĐRL (có kiểm tra tính hợp lệ). Tích hợp AI phân tích khoảng cách (*gap analysis*) và tính toán mức độ rủi ro so với mục tiêu.
* **Các lớp chính (`cd_f2.png`):** `Student`, `Semester`, `Dashboard`, `TrainingPointGoal`, `TrainingPointWallet`, `WalletCriteria` (5 tiêu chí), `TrainingPointRecord`, `GapAnalysis`, `ProgressTracking`, `RiskAssessment`.[cite: 1, 13, 22]

### Function 3: Chợ hoạt động (Marketplace) và hệ thống đề xuất hoạt động
* **Nghiệp vụ & Quy trình:** Xem Marketplace, tìm kiếm/lọc, xem chi tiết và lưu sự kiện quan tâm. Tích hợp AI phân tích ví ĐRL và lịch sử tham gia để xếp hạng, đề xuất hoạt động phù hợp kèm lý do gợi ý.
* **Các lớp chính (`cd_f3.png`):** `Student`, `Marketplace`, `ActivityEvent`, `EventCategory`, `SavedEvent`, `ParticipationHistory`, `TrainingPointWallet`, `Notification`, `RecommendationEngine`, `Recommendation`, `RecommendationRanking`, `MatchAnalysis`.[cite: 2, 14, 23]

### Function 4: Tạo, duyệt sự kiện và giao tiếp thông minh
* **Nghiệp vụ & Quy trình:** CLB điền form tạo sự kiện, mapping tiêu chí ĐRL và thiết lập định dạng minh chứng. Đoàn Hội phê duyệt (có cảnh báo nhắc nhở nếu quá hạn duyệt) hoặc từ chối kèm lý do; sự kiện hợp lệ được ghi nhận vào Marketplace. Tự động phân tích nhóm sinh viên có *criteria gap* phù hợp để gửi thông báo gợi ý và cập nhật thay đổi sự kiện.
* **Các lớp chính (`cd_f4.png`):** `Organizer`, `Approver`, `Event`, `EventApproval`, `EventUpdateHistory`, `Announcement`, `Student`, `Notification`, `NotificationTemplate`, `RecipientSegment`, `NotificationLog`.[cite: 3, 15, 24]

### Function 5: Quản lý hoạt động đăng ký
* **Nghiệp vụ & Quy trình:** Sinh viên đăng ký/hủy đăng ký hoạt động; hệ thống tự động kiểm tra điều kiện và quota. Tự động thêm vào danh sách chờ (*waitlist*) khi đầy nếu có mở hàng đợi, hoặc thông báo hết slot. CLB xem và xuất danh sách sinh viên tham gia.
* **Các lớp chính (`cd_f5.png`):** `Event`, `Student`, `Registration`, `RegistrationEligibility`, `WaitlistEntry`, `ParticipantList`, `AttendanceSession`, `ExportReport`, `Notification`.[cite: 4, 16, 25]

### Function 6: Điểm danh thông minh
* **Nghiệp vụ & Quy trình:** CLB mở/đóng form điểm danh và theo dõi danh sách tham gia. Hệ thống tạo **mã QR động** tự động làm mới sau mỗi **15–30 giây**. Xác thực sinh viên có kết nối **Wifi UEL**, kiểm tra tính hợp lệ của mã QR khi Check-in và đối chiếu thời gian tham gia khi Check-out.
* **Các lớp chính (`cd_f6.png`):** `Event`, `Student`, `AttendanceSession`, `DynamicQRCode`, `AttendanceRecord`, `AttendanceAnomaly`, `Notification`.[cite: 5, 17, 26]

### Function 7: Quản lý minh chứng bằng AI OCR
* **Nghiệp vụ & Quy trình:** Sinh viên tải lên/bổ sung minh chứng; hệ thống kiểm tra định dạng tệp, kiểm tra trùng lặp và ghi nhận Audit Log. Gửi minh chứng sang **AI/OCR Service** để trích xuất thông tin, so sánh với dữ liệu đăng ký và đánh giá điểm tin cậy. Tự động thông báo lỗi nếu độ chính xác không đạt hoặc chuyển vào danh sách chờ xét duyệt nếu hợp lệ.
* **Các lớp chính (`cd_f7.png`):** `Student`, `Event`, `EvidenceSubmission`, `OCRResult`, `EvidenceAnalysis`, `EvidenceReview`, `Notification`, `AuditLog`.[cite: 6, 18, 27]

### Function 8: Duyệt điểm rèn luyện đa cấp và xử lý khiếu nại
* **Nghiệp vụ & Quy trình:** Quy trình xét duyệt 3 cấp kèm SLA nhắc nhở tự động khi quá hạn: **CLB (14 ngày)** → **Đoàn Hội (3 ngày)** → **P.TS&CTSV (7 ngày)**. Nếu bị từ chối ở bất kỳ cấp nào (kèm lý do), sinh viên có thể gửi đơn khiếu nại để Đoàn Hội và P.TS&CTSV xem xét lại. Tự động cập nhật ví ĐRL, ghi nhận **Audit Log** và gửi thông báo kết quả đến sinh viên.
* **Các lớp chính (`cd_f8.png`):** `Student`, `ApprovalRequest`, `ApprovalStep`, `Reviewer`, `Appeal`, `TrainingPointWallet`, `Notification`, `AuditLog`.[cite: 7, 19, 28]

### Function 9: Dashboard tư vấn (CVHT)
* **Nghiệp vụ & Quy trình:** Hệ thống tổng hợp danh sách sinh viên và điểm ĐRL lên Advisor Dashboard. CVHT theo dõi sinh viên cần hỗ trợ, lọc danh sách, lựa chọn sinh viên và soạn nội dung gửi SMS/Email nhắc nhở trực tiếp qua hệ thống.
* **Các lớp chính (`cd_f9.png`):** `AdvisorDashboard`, `Advisor`, `Student`, `StudentAlert`, `ConsultationLog`, `NotificationService`.[cite: 8, 20, 29]
