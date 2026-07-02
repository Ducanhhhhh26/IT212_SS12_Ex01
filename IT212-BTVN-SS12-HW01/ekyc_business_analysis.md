# TÀI LIỆU PHÂN TÍCH YÊU CẦU NGHIỆP VỤ (BRD)
## HỆ THỐNG MỞ TÀI KHOẢN & THẺ TRỰC TUYẾN eKYC - ABC BANK

| Thuộc tính | Chi tiết |
| :--- | :--- |
| **Dự án** | Định danh điện tử & Mở tài khoản/Thẻ trực tuyến (eKYC & Card Opening System) |
| **Tổ chức** | Ngân hàng Thương mại Cổ phần ABC (ABC Bank) |
| **Tác giả** | Chuyên viên Phân tích Nghiệp vụ Cao cấp (Senior Business Analyst) |
| **Phiên bản** | v1.0 |
| **Trạng thái** | Hoàn thành Phân tích Yêu cầu |
| **Mục tiêu chính** | Đạt quy trình tự động hóa hoàn toàn (**Zero Manual Operation - STP**) |

---

## 1. GIỚI THIỆU DỰ ÁN & CHIẾN LƯỢC 'ZERO MANUAL OPERATION'

Dự án phát triển Hệ thống Mở tài khoản và Thẻ trực tuyến eKYC của ABC Bank hướng tới mục tiêu tối ưu hóa trải nghiệm khách hàng, giảm thiểu thời gian chờ đợi xuống dưới 10 giây và loại bỏ hoàn toàn các tác vụ xử lý thủ công của con người trong các giao dịch thông thường (**Straight-Through Processing - STP**). 

Hệ thống chỉ định tuyến các giao dịch nghi vấn rủi ro trung bình sang kiểm soát viên hậu kiểm trực quan (Manual Review), các hồ sơ không đạt chuẩn an toàn sinh trắc học hoặc có rủi ro pháp lý sẽ bị từ chối tự động (Auto-Reject).

> [!IMPORTANT]
> **Nguyên tắc thiết kế cốt lõi:**
> * **Tự động hóa hoàn toàn (End-to-End STP):** Từ bước nhập thông tin, xác thực CCCD gắn chip qua NFC, quét thực thể sống khuôn mặt (Liveness Detection), chạy bộ quy tắc kiểm tra rủi ro (Decision Engine) đến tạo tài khoản trên Core Banking và kích hoạt thẻ ảo trên CMS.
> * **Xác thực gốc qua NFC:** Tận dụng tối đa công nghệ đọc NFC trên chip CCCD và kiểm tra chữ ký số trực tiếp với Cơ sở dữ liệu quốc gia về dân cư của Bộ Công An, đảm bảo loại bỏ hoàn toàn tài liệu giả mạo.

---

## 2. CÁC TÁC NHÂN THAM GIA HỆ THỐNG (ACTORS)

Hệ thống định danh eKYC tích hợp sâu với các dịch vụ nội bộ ngân hàng và các đối tác liên kết bên ngoài. Dưới đây là phân loại chi tiết các tác nhân:

### 2.1. Tác nhân Con người
1. **Khách hàng (Customer / Applicant):** Thực hiện quy trình đăng ký mở tài khoản/thẻ trực tuyến trên thiết bị di động (Mobile App), cung cấp ảnh chụp giấy tờ, quét NFC và xác thực sinh trắc học khuôn mặt.
2. **Kiểm soát viên Rủi ro / Vận hành (Risk / Operations Officer):** *Chỉ xử lý ngoại lệ*. Nhận và đánh giá các hồ sơ được đẩy từ Decision Engine rơi vào nhóm "Vùng xám" (ví dụ: Face Match Score từ 75% - 84%).

### 2.2. Tác nhân Hệ thống Nội bộ
1. **eKYC Frontend (Mobile App SDK):** Giao diện tương tác trực tiếp, tích hợp SDK quét thông tin CCCD gắn chip (NFC), chụp ảnh tự động (Auto-capture) và quay camera sinh trắc học (Liveness Detection).
2. **eKYC Engine:** Cấu phần xử lý logic định danh gồm:
   * *OCR Module:* Nhận diện và trích xuất dữ liệu chữ từ ảnh chụp CCCD.
   * *NFC Reader Module:* Giải mã dữ liệu và kiểm tra chữ ký số gốc trong chip CCCD.
   * *Face Match Module:* Đối khớp khuôn mặt selfie và khuôn mặt gốc trong chip.
   * *Liveness Detection Module:* Kiểm tra thực thể sống, chống deepfake và phát lại hình ảnh.
3. **Decision Engine & Fraud Detection:** Hệ thống chấm điểm rủi ro và ra quyết định tự động dựa trên các bộ quy tắc nghiệp vụ (AML, PEP, Blacklist, CIC).
4. **Core Banking System:** Thực hiện tạo mã CIF và kích hoạt tài khoản thanh toán trực tuyến.
5. **Card Management System (CMS):** Phát hành thẻ ảo (Virtual Card) lập tức và ghi nhận yêu cầu phát hành thẻ vật lý.
6. **Notification Gateway:** Gửi mã xác thực OTP qua SMS, gửi hợp đồng điện tử đã ký số qua Email và thông báo trạng thái tài khoản.

### 2.3. Tác nhân Hệ thống Bên ngoài
1. **Cơ sở dữ liệu Quốc gia về Dân cư (API Bộ Công An / RAR):** Kiểm tra tính toàn vẹn của chữ ký số trên chip CCCD.
2. **Trung tâm Thông tin Tín dụng (CIC):** Cung cấp thông tin lịch sử nhóm nợ tín dụng trực tuyến thời gian thực.

---

## 3. LUỒNG NGHIỆP VỤ TỔNG THỂ (BUSINESS FLOW - HAPPY PATH)

Sơ đồ trình tự dưới đây minh họa luồng xử lý thẳng suốt STP 100% tự động khi khách hàng thực hiện mở tài khoản/thẻ trực tuyến thành công:

```mermaid
sequence diagram
    autonumber
    actor KH as Khách hàng (App)
    participant eKYC as eKYC Engine & SDK
    participant DE as Decision Engine
    participant BCA as API Bộ Công An
    participant Core as Core Banking
    participant CMS as Card System (CMS)

    Note over KH, CMS: GIAI ĐOẠN 1: KHỞI TẠO & XÁC THỰC OTP
    KH->>eKYC: Nhập Số điện thoại, Email & xác thực OTP SMS
    eKYC-->>KH: Xác thực OTP thành công

    Note over KH, CMS: GIAI ĐOẠN 2: THU THẬP THÔNG TIN CCCD (OCR & NFC)
    KH->>eKYC: Chụp mặt trước/sau CCCD gắn chip
    KH->>eKYC: Áp thẻ CCCD vào đầu đọc NFC trên điện thoại
    eKYC->>BCA: Gửi dữ liệu NFC đã ký số để xác thực tính toàn vẹn
    BCA-->>eKYC: Xác thực thành công (Thông tin gốc + Ảnh chân dung gốc)

    Note over KH, CMS: GIAI ĐOẠN 3: SINH TRẮC HỌC KHUÔN MẶT
    KH->>eKYC: Quét sinh trắc học khuôn mặt (Liveness Check)
    eKYC->>eKYC: So khớp khuôn mặt Selfie với Ảnh từ NFC chip (Score >= 85%)

    Note over KH, CMS: GIAI ĐOẠN 4: ĐÁNH GIÁ RỦI RO & PHÊ DUYỆT TỰ ĐỘNG
    eKYC->>DE: Gửi dữ liệu cá nhân & thông tin đối khớp
    DE->>DE: Kiểm tra trùng CIF, Blacklist, AML, PEP & CIC
    DE-->>eKYC: Trạng thái: PHÊ DUYỆT TỰ ĐỘNG (Auto-Approved)

    Note over KH, CMS: GIAI ĐOẠN 5: KÍCH HOẠT TÀI KHOẢN & PHÁT HÀNH THẺ
    eKYC->>Core: Gọi API mở mã CIF & Tài khoản thanh toán
    Core-->>eKYC: Trả về Số tài khoản & Số CIF mới
    eKYC->>CMS: Gọi API phát hành thẻ ảo (Virtual Debit Card)
    CMS-->>eKYC: Trả về thông tin thẻ ảo đã kích hoạt thành công
    eKYC-->>KH: Thông báo thành công, gửi hợp đồng điện tử qua Email
```

---

## 4. YÊU CẦU CHỨC NĂNG VÀ PHI CHỨC NĂNG

### 4.1. Yêu cầu Chức năng (Functional Requirements - FRs)

#### Nhóm Yêu cầu phía Client (Mobile App/Web SDK)
*   **FR-CL-001 (Xác thực OTP):** Xác thực số điện thoại thông qua SMS OTP 6 chữ số có hiệu lực trong 60 giây. Khóa tạm thời 15 phút nếu nhập sai quá 3 lần.
*   **FR-CL-002 (Chụp ảnh CCCD):** Auto-capture tự động phát hiện biên cạnh giấy tờ, kiểm tra độ mờ, độ lóa sáng trực tiếp trên camera trước khi lưu ảnh.
*   **FR-CL-003 (Đọc chip NFC):** Giao diện hướng dẫn tương tác trực quan cho từng thiết bị iOS/Android. Sử dụng sóng NFC giải mã các trường thông tin lưu trên chip CCCD.
*   **FR-CL-004 (Quét sinh trắc học):** Passive Liveness ghi hình khuôn mặt, kiểm tra chuyển động và nguồn sáng tự động mà không bắt khách hàng nháy mắt/quay đầu.
*   **FR-CL-005 (Ký hợp đồng điện tử):** Trình diễn văn bản hợp đồng PDF và lấy xác nhận ký kết bằng mã số OTP một lần.

#### Nhóm Yêu cầu phía Server (eKYC Engine & Backend)
*   **FR-SV-001 (OCR Module):** Trích xuất ký tự trên ảnh CCCD (Họ tên, ngày sinh, quê quán, ngày hết hạn...) làm dữ liệu đầu vào phụ trợ.
*   **FR-SV-002 (Xác thực NFC):** Kiểm tra chữ ký số của chip dựa trên Cơ chế Xác thực Thụ động (PA) và Chủ động (AA) liên kết với Bộ Công An.
*   **FR-SV-003 (Face Match Module):** Chạy thuật toán đối so sánh ảnh chân dung selfie với ảnh chụp độ phân giải cao trích xuất từ NFC chip. Trả về điểm số tin cậy Face Match Score.
*   **FR-SV-004 (Decision Engine):** Kiểm tra đối chiếu tự động thông tin khách hàng trên danh sách PEP, danh sách cấm vận AML, danh sách đen nội bộ (Internal Blacklist) và liên kết API tra cứu nợ xấu CIC trực tuyến.
*   **FR-SV-005 (Tích hợp Core Banking):** Tự động khởi tạo hồ sơ thông tin khách hàng (CIF) và số tài khoản thanh toán tương ứng.
*   **FR-SV-006 (Tích hợp CMS):** Phát hành thẻ ảo lập tức, kết nối thẻ ảo với tài khoản vừa tạo và đẩy yêu cầu in thẻ vật lý vào hàng chờ (nếu được yêu cầu).
*   **FR-SV-007 (Notification Service):** Giao tiếp hệ thống SMS Gateway và Mail Gateway để gửi thông tin đăng nhập và Hợp đồng PDF có chữ ký số của ngân hàng.

---

### 4.2. Yêu cầu Phi chức năng (Non-Functional Requirements - NFRs)

#### Bảo mật & Tuân thủ (Security & Compliance)
*   **Mã hóa:** Áp dụng TLS 1.3 cho dữ liệu truyền tải (Data-in-Transit) kết hợp SSL Pinning trên App. Sử dụng AES-256 mã hóa thông tin lưu trữ tĩnh (Data-at-Rest), khóa giải mã quản lý trong HSM đạt chuẩn FIPS 140-2 Level 3.
*   **Tuân thủ Nghị định 13/2023/NĐ-CP:** Thiết lập màn hình xin ý kiến đồng thuận rõ ràng (Consent Form). Dữ liệu sinh trắc học và thông tin định danh cá nhân lưu trữ trong nước. Lưu vết mọi truy cập vào thông tin khách hàng trong cơ sở dữ liệu Audit Log.
*   **Tuân thủ PCI-DSS:** Đảm bảo hệ thống quản lý phát hành thẻ (CMS) đáp ứng tiêu chuẩn PCI-DSS Level 1. Không lưu giữ mã bảo mật CVV và số thẻ định dạng thô.

#### Hiệu năng & Khả năng chịu tải (Performance & Concurrency)
*   **Độ trễ xử lý (Latency):**
    *   API OCR & NFC check: **<= 2.0 giây**.
    *   Liveness & Face Match: **<= 2.5 giây**.
    *   Decision Engine check: **<= 2.0 giây**.
    *   Tổng thời gian xử lý toàn trình STP (End-to-End): **<= 10 giây**.
*   **Chịu tải hệ thống (Throughput):** Hỗ trợ tối thiểu **500 TPS** đồng thời ở điều kiện bình thường và đáp ứng đỉnh tải đạt **1,500 TPS** thông qua cơ chế Auto-scaling trên nền tảng Kubernetes.

#### Tính sẵn sàng & Tin cậy (Availability & Reliability)
*   **Độ sẵn sàng (Uptime):** Đạt mức **99.95%** (24/7/365).
*   **Khôi phục thảm họa:** RPO (Recovery Point Objective) <= 1 phút; RTO (Recovery Time Objective) <= 30 phút đối với sự cố phần mềm thông thường, và <= 4 giờ đối với kịch bản chuyển đổi vùng (Geo-DR site).
*   **Ngăn chặn sự cố lan rộng (Circuit Breaker):** Sử dụng cơ chế ngắt mạch tự động khi các hệ thống bên thứ ba (Bộ Công An, CIC) gặp sự cố nghẽn mạng để tránh treo tài nguyên hệ thống eKYC chính.

---

## 5. GIẢ ĐỊNH & QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

### 5.1. Giả định nghiệp vụ (Assumptions)
1. Điện thoại của khách hàng hỗ trợ tính năng NFC và camera chụp ảnh sắc nét (hỗ trợ tự động lấy nét).
2. Hệ thống API kết nối với Cơ sở dữ liệu quốc gia về dân cư hoạt động ổn định với thời gian phản hồi trung bình dưới 2 giây.
3. Quy định pháp lý của Ngân hàng Nhà nước cho phép mở tài khoản bằng phương thức eKYC trực tuyến với hạn mức ban đầu tối đa 100 triệu VNĐ/tháng đối với luồng STP sạch.

### 5.2. Quy tắc nghiệp vụ chi tiết (Business Rules)
*   **Độ tuổi hợp lệ:**
    *   Mở tài khoản thanh toán và thẻ ghi nợ (Debit Card): **Từ đủ 15 tuổi trở lên** (tính chính xác đến ngày tháng năm sinh đăng ký).
    *   Mở thẻ tín dụng (Credit Card): **Từ đủ 18 tuổi trở lên**.
*   **Giấy tờ hợp lệ:** Chỉ chấp nhận Căn cước công dân gắn chip (12 số) còn hạn sử dụng. Không chấp nhận CMND cũ hoặc Hộ chiếu trên luồng tự động STP.
*   **Quy tắc trùng lặp thông tin:**
    *   Mỗi Số định danh CCCD chỉ được phép gắn với duy nhất 01 số CIF hoạt động trên hệ thống.
    *   Một số điện thoại đăng ký chỉ được dùng cho một số định dạng khách hàng (CIF) duy nhất.
*   **Quy tắc nợ xấu (CIC):** Đối với việc mở thẻ tín dụng trực tuyến, hệ thống tự động từ chối nếu phát hiện khách hàng có nợ xấu từ Nhóm 3 đến Nhóm 5 trong vòng 12 tháng gần nhất trên hệ thống CIC.
*   **Quy tắc phòng chống gian lận thiết bị:** Một Device ID không được phép thực hiện quá 3 giao dịch eKYC thành công cho các số điện thoại/hồ sơ khác nhau trong vòng 24 giờ.

---

## 6. MA TRẬN QUYẾT ĐỊNH TỰ ĐỘNG (DECISION MATRIX)

Decision Engine áp dụng các quy tắc tự động hóa dưới đây để phân loại và xử lý hồ sơ:

| NFC / OCR check | Liveness check | Face Match Score | AML / PEP / Blacklist | CIC Check (nợ xấu) | Trùng CIF trên Core | KẾT QUẢ QUYẾT ĐỊNH (DECISION) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Hợp lệ (NFC ok)** | Đạt (Passed) | **Cao (>= 85%)** | Sạch (Clean) | Không có nợ xấu | Không trùng | **Auto-Approve (STP 100%)** <br>*Hành động:* Tự động mở CIF, tài khoản thanh toán và thẻ ảo ngay lập tức. |
| **Hợp lệ (NFC ok)** | Đạt (Passed) | **Trung bình (75% - 84%)** | Sạch (Clean) | Không có nợ xấu | Không trùng | **Manual Review (Duyệt thủ công)** <br>*Hành động:* Chuyển hồ sơ sang hàng chờ Kiểm soát viên rà soát chéo hoặc Video KYC. |
| - | **Không đạt (Failed)** | - | - | - | - | **Auto-Reject (Từ chối tự động)** <br>*Hành động:* Báo lỗi bảo mật sinh trắc học và khóa thiết bị đăng ký 24h. |
| - | - | **Thấp (< 75%)** | - | - | - | **Auto-Reject (Từ chối tự động)** <br>*Hành động:* Từ chối mở tài khoản vì ảnh chụp selfie không khớp với CCCD. |
| - | - | - | **Phát hiện nghi vấn (Flagged)** | - | - | **Auto-Reject (Từ chối tự động)** <br>*Hành động:* Từ chối vì lý do tuân thủ pháp luật (AML/Sanction/Blacklist). |
| **Lỗi (NFC fail)** | Đạt (Passed) | **Cao (>= 85%)** | Sạch (Clean) | Không có nợ xấu | Không trùng | **Rẽ nhánh luồng Non-NFC eKYC** <br>*Hành động:* Chuyển khách hàng sang luồng eKYC chụp ảnh 2 mặt CCCD thông thường (hạn mức giao dịch thấp hơn). |
| - | - | - | - | **Có nợ xấu nhóm 3-5** *(chỉ áp dụng mở thẻ tín dụng)* | - | **Auto-Reject (Từ chối mở thẻ)** <br>*Hành động:* Từ chối phát hành thẻ tín dụng trực tuyến. Gợi ý mở tài khoản thanh toán thông thường. |
| - | - | - | - | - | **Đã có CIF trùng CCCD** | **Auto-Reject & Hướng dẫn** <br>*Hành động:* Báo trùng thông tin và hướng dẫn khôi phục mật khẩu hoặc kích hoạt lại app. |

---

## 7. USER STORIES KÈM TIÊU CHÍ CHẤP NHẬN BDD

### User Story 1: Đăng ký thông tin ban đầu và xác thực OTP
*   **User Story:** **As a** khách hàng mới của ABC Bank, **I want to** nhập số điện thoại và email cá nhân để nhận mã OTP SMS xác thực, **So that** tôi có thể xác minh thông tin liên lạc và bắt đầu phiên đăng ký.
*   **Acceptance Criteria (AC):**
    *   **Scenario 1: Xác thực OTP thành công (Happy Path)**
        *   **Given** khách hàng đang ở màn hình khởi tạo đăng ký eKYC trên Mobile App,
        *   **When** khách hàng nhập số điện thoại hợp lệ (chưa từng đăng ký CIF nào tại ngân hàng) và bấm "Gửi mã xác thực",
        *   **Then** hệ thống sẽ gửi một mã OTP gồm 6 chữ số qua SMS đến số điện thoại vừa nhập, đồng thời hiển thị màn hình nhập OTP kèm đồng hồ đếm ngược 60 giây.
        *   **And** khi khách hàng nhập đúng mã OTP nhận được trong thời gian hiệu lực và nhấn "Xác nhận", hệ thống sẽ chuyển sang màn hình chụp ảnh giấy tờ tùy thân.
    *   **Scenario 2: Nhập sai mã OTP quá 3 lần liên tiếp**
        *   **Given** khách hàng đang ở màn hình nhập mã OTP xác thực số điện thoại,
        *   **When** khách hàng nhập sai mã OTP quá 3 lần liên tiếp,
        *   **Then** hệ thống hiển thị thông báo lỗi: *"Mã OTP nhập sai vượt quá số lần quy định. Giao dịch bị tạm khóa trong 15 phút."*
        *   **And** hệ thống vô hiệu hóa nút bấm "Xác nhận" và nút "Gửi lại OTP".

### User Story 2: Chụp ảnh CCCD và quét thông tin từ chip NFC
*   **User Story:** **As a** khách hàng đang định danh trực tuyến, **I want to** dùng điện thoại chụp ảnh CCCD và quét chip NFC gắn trên thẻ, **So that** hệ thống tự động trích xuất thông tin cá nhân của tôi đã được Bộ Công An xác thực mà tôi không cần nhập tay thủ công.
*   **Acceptance Criteria (AC):**
    *   **Scenario 1: Quét NFC thành công và đối soát khớp với CSDL Bộ Công An (Happy Path)**
        *   **Given** khách hàng đã chụp thành công ảnh 2 mặt CCCD gắn chip đạt yêu cầu chất lượng,
        *   **When** khách hàng áp thẻ CCCD vào vùng đọc NFC của thiết bị di động theo hướng dẫn hiển thị và giữ nguyên vị trí,
        *   **Then** ứng dụng hiển thị thanh trạng thái quét dữ liệu, giải mã thông tin và gửi chữ ký số lên API Bộ Công An để xác thực.
        *   **And** khi API Bộ Công An phản hồi kết quả hợp lệ, ứng dụng tự động chuyển sang màn hình hiển thị đầy đủ thông tin trích xuất kèm ảnh chân dung gốc lấy từ chip để khách hàng xác nhận.
    *   **Scenario 2: Quét NFC thất bại quá 3 lần**
        *   **Given** khách hàng đang thực hiện quét NFC nhưng quét thất bại quá 3 lần liên tiếp,
        *   **When** hệ thống ghi nhận lỗi quét NFC,
        *   **Then** hệ thống sẽ hiển thị thông báo: *"Kết nối NFC thất bại. Hệ thống chuyển Quý khách sang luồng eKYC thông thường (giới hạn hạn mức giao dịch thấp hơn)."*
        *   **And** hệ thống tự động chuyển khách hàng sang luồng eKYC chụp ảnh truyền thống (Non-NFC).

### User Story 3: Xác thực sinh trắc học khuôn mặt (Liveness & Face Match)
*   **User Story:** **As a** khách hàng đăng ký trực tuyến, **I want to** quét khuôn mặt của mình bằng camera trước, **So that** hệ thống xác minh tôi là người thật đang thực hiện giao dịch và trùng khớp với ảnh chân dung trên thẻ CCCD.
*   **Acceptance Criteria (AC):**
    *   **Scenario 1: Xác thực khuôn mặt thành công (Happy Path)**
        *   **Given** khách hàng đã xác nhận thông tin cá nhân trích xuất từ NFC chip ở bước trước,
        *   **When** khách hàng quét khuôn mặt trước camera theo khung tiêu cự hướng dẫn,
        *   **Then** hệ thống eKYC Engine xác nhận Liveness đạt chuẩn (độ tin cậy > 95%) và điểm số Face Match đạt >= 85% so với ảnh chân dung trong NFC chip.
        *   **And** hệ thống xác nhận định danh sinh trắc học thành công và tự động chuyển sang màn hình ký Hợp đồng điện tử.
    *   **Scenario 2: Phát hiện gian lận sinh trắc học**
        *   **Given** khách hàng đang thực hiện quét khuôn mặt trước camera,
        *   **When** hệ thống phát hiện khuôn mặt là ảnh chụp lại màn hình, ảnh in giấy hoặc giả mạo deepfake,
        *   **Then** hệ thống tự động từ chối giao dịch, hiển thị thông báo: *"Phát hiện dấu hiệu không an toàn. Giao dịch định danh trực tuyến bị từ chối."*
        *   **And** hệ thống lưu vết Device ID và số điện thoại vào danh sách giám sát gian lận (Fraud Watchlist).

### User Story 4: Phê duyệt tự động phát hành thẻ/tài khoản (STP)
*   **User Story:** **As a** khách hàng đã hoàn thành đầy đủ các bước eKYC hợp lệ, **I want to** tài khoản thanh toán và thẻ ảo của tôi được phê duyệt và kích hoạt tự động ngay lập tức, **So that** tôi có thể bắt đầu sử dụng dịch vụ thanh toán mà không cần chờ phê duyệt thủ công.
*   **Acceptance Criteria (AC):**
    *   **Scenario 1: Phê duyệt tự động hoàn toàn (STP thành công)**
        *   **Given** hồ sơ khách hàng có Face Match >= 85%, Liveness đạt chuẩn, và không trùng CIF cũ,
        *   **When** Decision Engine xác nhận khách hàng không có nợ xấu trên CIC và không nằm trong danh sách đen (Blacklist/PEP/AML),
        *   **Then** hệ thống tự động gọi API mở tài khoản trên Core Banking và kích hoạt thẻ ảo trên CMS.
        *   **And** hiển thị màn hình chúc mừng mở tài khoản/thẻ thành công kèm thông tin Số tài khoản và số thẻ ảo kích hoạt trực tuyến ngay lập tức (Thời gian phản hồi <= 10 giây).
    *   **Scenario 2: Chuyển sang hàng chờ duyệt thủ công do điểm khuôn mặt ở vùng xám**
        *   **Given** hồ sơ khách hàng sạch (không nợ xấu, không trùng CIF, không blacklist),
        *   **When** điểm số Face Match Score nằm trong khoảng từ 75% đến dưới 84%,
        *   **Then** hệ thống tự động chuyển hồ sơ sang hàng chờ duyệt thủ công (Manual Review queue) của Kiểm soát viên.
        *   **And** hiển thị thông báo cho khách hàng: *"Hồ sơ của bạn đang được kiểm tra thêm. Kết quả sẽ được gửi qua SMS/Email trong vòng 15 phút."*

---

## 8. CHI TIẾT CÁC USE CASES CỐT LÕI (DETAILED USE CASES)

### 8.1. UC-02: Định danh CCCD và quét chip NFC
*   **Actor chính:** Khách hàng (Customer)
*   **Actor phụ:** eKYC Engine (NFC & OCR Modules), API Bộ Công An (C06/RAR)
*   **Tiền đề (Preconditions):** Khách hàng đã hoàn thành xác thực OTP số điện thoại (UC-01) và bật kết nối NFC trên điện thoại.
*   **Hậu điều kiện (Postconditions):** Thông tin cá nhân trích xuất chính xác, chữ ký số của chip được Bộ Công An xác thực thành công và xuất ảnh gốc chân dung trong chip lưu trữ tạm thời.

#### Luồng sự kiện chính (Basic Flow):
1. Ứng dụng Mobile App hướng dẫn khách hàng chụp ảnh mặt trước và mặt sau của thẻ CCCD gắn chip.
2. Khách hàng thực hiện chụp ảnh mặt trước và mặt sau thẻ.
3. Bộ phận OCR Engine phân tích ảnh chụp để xác định tính hợp lệ cơ bản của giấy tờ (còn hạn sử dụng, đúng định dạng CCCD gắn chip).
4. Ứng dụng Mobile App hiển thị màn hình hướng dẫn khách hàng vị trí đặt thẻ CCCD để quét chip NFC.
5. Khách hàng áp thẻ CCCD gắn chip vào khu vực cảm biến NFC của thiết bị di động.
6. Mô-đun NFC Reader giải mã và đọc các nhóm dữ liệu bảo mật (DG1, DG2, DG13) lưu trong chip CCCD.
7. eKYC Engine gửi thông tin chữ ký số của chip lên cổng API Bộ Công An để xác thực tính toàn vẹn (PA - Passive Authentication).
8. API Bộ Công An phản hồi trạng thái: *Xác thực chữ ký số hợp lệ (Thẻ thật)*.
9. eKYC Engine giải mã thành công thông tin cá nhân và ảnh chân dung gốc chất lượng cao từ chip, hiển thị lên màn hình điện thoại để khách hàng kiểm tra.
10. Khách hàng xác nhận thông tin chính xác và nhấn "Tiếp tục".

#### Luồng ngoại lệ & thay thế (Alternative/Exception Flows):
*   **Exception 3a (Ảnh chụp CCCD không đạt tiêu chuẩn):**
    *   *3a1.* OCR Engine phát hiện ảnh bị mờ, lóa sáng hoặc mất góc.
    *   *3a2.* Ứng dụng yêu cầu khách hàng chụp lại kèm hướng dẫn chi tiết lỗi. Giới hạn chụp lại tối đa 3 lần. Nếu vượt quá, hệ thống từ chối đăng ký online.
*   **Alternative 5a (Thiết bị không hỗ trợ NFC hoặc lỗi kết nối NFC):**
    *   *5a1.* Hệ thống phát hiện thiết bị không có phần cứng NFC hoặc quá trình quét NFC bị lỗi liên tiếp 3 lần.
    *   *5a2.* Ứng dụng thông báo và chuyển hướng khách hàng sang luồng eKYC chụp ảnh 2 mặt thông thường (hạn mức thấp hơn - Non-NFC eKYC).
*   **Exception 8a (API Bộ Công An xác định thẻ giả):**
    *   *8a1.* API Bộ Công An phản hồi chữ ký số trên chip không hợp lệ (nghi ngờ chip bị can thiệp trái phép).
    *   *8a2.* Hệ thống ghi nhận cảnh báo rủi ro cao, tự động từ chối giao dịch mở tài khoản và lưu vết thiết bị vào danh sách gian lận.

### 8.2. UC-04: Phê duyệt và Mở tài khoản tự động (STP Flow)
*   **Actor chính:** Khách hàng (Customer)
*   **Actor phụ:** Decision Engine, Core Banking, CMS, Notification Gateway, API CIC.
*   **Tiền đề (Preconditions):** Khách hàng đã hoàn thành xác thực eKYC bằng NFC chip (UC-02), sinh trắc học khuôn mặt đạt điểm cao >= 85% (UC-03) và ký hợp đồng điện tử thành công.
*   **Hậu điều kiện (Postconditions):** Khách hàng được tạo CIF mới, mở tài khoản thanh toán và phát hành thẻ ảo thành công trên hệ thống. Bản hợp đồng PDF được gửi qua Email.

#### Luồng sự kiện chính (Basic Flow):
1. Sau khi khách hàng ký Hợp đồng điện tử, eKYC Engine gửi yêu cầu phê duyệt kèm toàn bộ dữ liệu hồ sơ sang Decision Engine.
2. Decision Engine gọi API tự động kết nối với cổng thông tin tín dụng CIC để kiểm tra lịch sử tín dụng của khách hàng.
3. Hệ thống CIC phản hồi kết quả: *Khách hàng không có nợ xấu nhóm 3-5 trong 12 tháng gần nhất*.
4. Decision Engine tự động đối soát thông tin trên CSDL nội bộ để kiểm tra trùng lặp CIF, đồng thời quét qua danh sách cấm vận, rửa tiền (PEP/AML/Blacklist).
5. Decision Engine đánh giá hồ sơ đạt điểm an toàn tuyệt đối và đưa ra quyết định: **Auto-Approved (Phê duyệt tự động)**.
6. eKYC Engine gửi lệnh gọi API sang Core Banking yêu cầu mở mã định danh khách hàng (CIF) và tạo tài khoản thanh toán.
7. Core Banking tạo CIF và số tài khoản mới thành công, phản hồi kết quả về eKYC Engine.
8. eKYC Engine gửi tiếp lệnh gọi API sang CMS yêu cầu phát hành thẻ ghi nợ ảo (Virtual Debit Card) liên kết với tài khoản vừa mở.
9. CMS phát hành, kích hoạt thẻ ảo thành công và phản hồi kết quả thẻ.
10. Hệ thống gọi Notification Gateway gửi SMS thông báo thông tin đăng nhập và tài khoản mới, đồng thời tự động gửi bản PDF Hợp đồng điện tử đã ký số qua Email khách hàng.
11. Ứng dụng hiển thị màn hình chúc mừng mở tài khoản/thẻ thành công cùng hướng dẫn giao dịch trực tuyến ngay lập tức.

#### Luồng ngoại lệ & thay thế (Alternative/Exception Flows):
*   **Alternative 5a (Face Match rơi vào vùng xám - Cần kiểm duyệt thủ công):**
    *   *5a1.* Decision Engine ghi nhận điểm đối khớp khuôn mặt (Face Match Score) đạt từ 75% - 84% (các chỉ số kiểm tra khác đều sạch).
    *   *5a2.* Decision Engine quyết định chuyển trạng thái hồ sơ sang "Chờ duyệt thủ công" (Pending Manual Review) và đẩy hồ sơ vào hàng chờ duyệt của Kiểm soát viên.
    *   *5a3.* Ứng dụng thông báo khách hàng: *"Thông tin đang được kiểm tra thêm. Kết quả sẽ được gửi qua SMS trong 15 phút."*
*   **Exception 5b (Tự động từ chối do phát hiện trùng CIF cũ):**
    *   *5b1.* Decision Engine phát hiện số CCCD đăng ký đã tồn tại trên Core Banking dưới một số CIF cũ khác.
    *   *5b2.* Decision Engine quyết định: **Auto-Reject (Từ chối tự động)** để tránh trùng lặp dữ liệu.
    *   *5b3.* Ứng dụng hiển thị hướng dẫn khách hàng khôi phục tài khoản cũ hoặc đăng nhập.
*   **Exception 5c (Tự động từ chối do nợ xấu hoặc dính Blacklist):**
    *   *5c1.* Decision Engine phát hiện khách hàng nằm trong danh sách đen nội bộ hoặc có nợ xấu nhóm 3-5 trên CIC.
    *   *5c2.* Decision Engine quyết định: **Auto-Reject (Từ chối tự động)**.
    *   *5c3.* Hệ thống hiển thị thông báo chung yêu cầu khách hàng ra quầy giao dịch gần nhất để được hỗ trợ trực tiếp.
