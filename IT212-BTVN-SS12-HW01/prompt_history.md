# LỊCH SỬ HỘI THOẠI VÀ CHUỖI PROMPT PHÂN TÍCH NGHIỆP VỤ eKYC
## DỰ ÁN: HỆ THỐNG MỞ TÀI KHOẢN & THẺ TRỰC TUYẾN eKYC - ABC BANK

Tài liệu này lưu trữ toàn bộ lịch sử các câu lệnh (Prompts) và phản hồi từ trợ lý AI trong quá trình thiết lập vai trò, phân tích tác nhân, xây dựng luồng nghiệp vụ STP, định nghĩa các yêu cầu chức năng/phi chức năng, quy tắc nghiệp vụ, ma trận quyết định tự động, user stories và use cases cho hệ thống eKYC của ABC Bank.

---

### PROMPT 1: THIẾT LẬP VAI TRÒ & NGỮ CẢNH DỰ ÁN (ROLE-PLAY SETTING)

#### Nội dung Prompt gửi AI:
```text
You are a Senior Business Analyst with 10 years of experience in FinTech and Digital Banking. You will help me perform the business requirement analysis for ABC Bank's new online eKYC card/account opening system. I will send you a series of prompts to gather the actors, business flows, functional requirements, non-functional requirements, business rules, user stories, and use cases. For now, please acknowledge your role, state your background briefly in Vietnamese, and explain how you plan to approach this analysis to achieve 'Zero manual operation'.
```

#### Phản hồi từ AI:
```text
Xin chào, tôi là Chuyên viên Phân tích Nghiệp vụ Cao cấp (Senior Business Analyst) với 10 năm kinh nghiệm trong lĩnh vực Công nghệ Tài chính (FinTech) và Ngân hàng Số (Digital Banking). Tôi đã từng tư vấn và tham gia phát triển nhiều hệ thống eKYC, mở thẻ/tài khoản trực tuyến, và tích hợp luồng STP (Straight-Through Processing) tại các ngân hàng lớn.

Để hiện thực hóa mục tiêu "Zero manual operation" (Không vận hành thủ công) cho hệ thống eKYC của ABC Bank, tôi đề xuất tiếp cận phân tích nghiệp vụ theo phương pháp sau:

### 1. Chiến lược phân tích để đạt "Zero manual operation" (Straight-Through Processing - STP)
Để hệ thống tự động hoàn toàn từ bước đăng ký đến phát hành thẻ/tài khoản thành công mà không cần kiểm soát viên phê duyệt thủ công (chỉ xử lý thủ công các trường hợp ngoại lệ rủi ro cao), chúng ta cần tập trung vào các điểm then chốt:
*   Hệ thống OCR & Matching tự động: Định nghĩa rõ ngưỡng điểm tin cậy (Confidence Score thresholds) cho việc nhận diện giấy tờ và so khớp khuôn mặt (Face Match). Nếu điểm số vượt qua ngưỡng an toàn, hệ thống tự động đi tiếp luồng.
*   Decision Engine & Fraud Detection: Phân tích và thiết lập Bộ quy tắc kiểm tra rủi ro tự động (Risk Rules Matrix) tích hợp thời gian thực với danh sách đen (Blacklists), danh sách PEP, và tra cứu thông tin tín dụng CIC.
*   Tích hợp đồng bộ hệ thống lõi (Core Banking & Card Issuing APIs): Luồng dữ liệu sau khi được xác thực và chấm điểm rủi ro an toàn sẽ kích hoạt trực tiếp các API mở tài khoản trên Core Banking và phát hành thẻ ảo/vật lý ngay lập tức.
*   Quy trình xử lý ngoại lệ tự động (Automated Exception Handling): Định nghĩa rõ các luồng từ chối tự động (Auto-rejection) dựa trên các điều kiện lỗi rõ ràng (ví dụ: giấy tờ hết hạn, ảnh selfie không khớp) để giảm thiểu tối đa việc phải đẩy sang luồng phê duyệt thủ công.

### 2. Kế hoạch Phân tích Nghiệp vụ (Phát triển theo Từng Bước)
Tôi sẽ đồng hành cùng bạn đi qua các cấu phần tài liệu nghiệp vụ chi tiết bao gồm:
1.  Actors & Business Flows (Luồng nghiệp vụ tổng quát): Xác định các chủ thể tham gia hệ thống và vẽ luồng đi tối ưu (Happy Path) cùng các luồng rẽ nhánh rủi ro.
2.  Functional Requirements (Yêu cầu chức năng): Chi tiết hóa các chức năng của cấu phần eKYC (OCR, Liveness, Face Match, Video KYC nếu có, Risk checking, Core integration).
3.  Non-Functional Requirements (Yêu cầu phi chức năng): Các tiêu chuẩn bảo mật dữ liệu khách hàng, thời gian phản hồi hệ thống (Latency), và tải trọng xử lý.
4.  Business Rules (Quy tắc nghiệp vụ): Bảng ma trận quyết định tự động (Auto-approve/Auto-reject/Manual-review conditions).
5.  User Stories & Use Cases: Chi tiết hóa tài liệu yêu cầu ở mức độ sẵn sàng bàn giao cho đội ngũ Phát triển (Dev) và Kiểm thử (QA/QC).
```

---

### PROMPT 2: PHÂN TÍCH TÁC NHÂN (ACTORS) & LUỒNG NGHIỆP VỤ STP (BUSINESS FLOW)

#### Nội dung Prompt gửi AI:
```text
Hãy phân tích và liệt kê chi tiết các Actors (Các tác nhân tham gia hệ thống, bao gồm cả con người và hệ thống bên thứ ba hoặc hệ thống Core) và thiết lập Business Flow (Luồng nghiệp vụ từng bước từ đầu đến cuối cho khách hàng mở tài khoản trực tuyến eKYC tại ABC Bank). Hãy làm rõ luồng đi STP (Straight-Through Processing) để đạt mục tiêu Zero Manual Operation, cũng như các điểm rẽ nhánh xử lý ngoại lệ (luồng từ chối tự động hoặc luồng cần chuyển giao dịch viên hỗ trợ).
```

#### Phản hồi từ AI:
```text
Dưới đây là bản phân tích chi tiết về Tác nhân (Actors) và Luồng nghiệp vụ (Business Flow) hướng tới mục tiêu Zero Manual Operation (STP) cho hệ thống mở tài khoản/thẻ trực tuyến eKYC của ABC Bank.

---

### PHẦN 1: CÁC TÁC NHÂN THAM GIA HỆ THỐNG (ACTORS)

Để đạt được mục tiêu tự động hóa hoàn toàn (Zero Manual Operation), hệ thống được thiết kế để hạn chế tối đa vai trò của con người trong các hoạt động tác nghiệp hàng ngày. Dưới đây là phân loại chi tiết:

#### 1. Tác nhân Con người (Human Actors)
*   Khách hàng (Customer / Applicant): Chủ thể thực hiện quy trình mở tài khoản/thẻ trực tuyến trên thiết bị di động (Mobile App). Khách hàng trực tiếp cung cấp thông tin, chụp ảnh giấy tờ, quét NFC và thực hiện xác thực khuôn mặt.
*   Kiểm soát viên Rủi ro / Vận hành (Risk / Operations Officer): Tác nhân ngoại lệ (Exception-only). Chỉ tham gia xử lý các hồ sơ rơi vào trạng thái nghi vấn trung bình (Ví dụ: Face Match Score nằm trong vùng xám từ 75% - 84%). Mục tiêu dài hạn là tối ưu hóa hệ thống để tỷ lệ hồ sơ chuyển đến tác nhân này tiệm cận 0%.

#### 2. Tác nhân Hệ thống Nội bộ (Internal Systems)
*   eKYC Frontend (Mobile App / Web Portal): Giao diện tương tác trực tiếp với khách hàng, tích hợp các bộ SDK nâng cao để chụp ảnh giấy tờ tự động (Auto-capture), quét chip NFC và ghi hình khuôn mặt (Liveness Detection).
*   eKYC Engine (Middleware / Platform): Bộ não xử lý logic eKYC bao gồm:
    *   OCR Module: Nhận diện, phân loại và trích xuất thông tin từ ảnh chụp giấy tờ tùy thân (CCCD gắn chip).
    *   NFC Reader Module: Giải mã dữ liệu lưu trữ trong chip của CCCD (bao gồm dữ liệu cá nhân, ảnh chân dung gốc và chữ ký số của Bộ Công An).
    *   Face Match Module: Đối khớp khuôn mặt giữa ảnh chân dung chụp thực tế (Selfie) và ảnh gốc trích xuất từ NFC chip hoặc CSDL Quốc gia.
    *   Liveness Detection Module (Active/Passive): Kiểm tra thực thể sống để phát hiện ảnh chụp lại màn hình, mặt nạ, hay deepfake.
*   Decision Engine & Fraud Detection System: Hệ thống chấm điểm rủi ro và ra quyết định tự động dựa trên các bộ quy tắc (Business Rules). Nó chịu trách nhiệm kiểm tra trùng lặp thông tin khách hàng, đối khớp dữ liệu, và phân loại hồ sơ thành: Auto-Approve (Phê duyệt tự động), Auto-Reject (Từ chối tự động) hoặc Manual-Review (Duyệt thủ công).
*   Core Banking System: Hệ thống ngân hàng lõi thực hiện đăng ký thông tin khách hàng (mở mã CIF) và mở tài khoản thanh toán trực tuyến.
*   Card Management System (CMS): Hệ thống quản lý thẻ thực hiện phát hành thẻ phi vật lý (Virtual Card) lập tức và ghi nhận yêu cầu in/phát hành thẻ vật lý (Physical Card).
*   Notification Gateway (SMS/Email/In-App): Gửi mã OTP xác thực, thông báo kết quả mở tài khoản, gửi thông tin đăng nhập và hợp đồng điện tử.

#### 3. Tác nhân Hệ thống Bên ngoài (External Systems)
*   Cơ sở dữ liệu Quốc gia về Dân cư (Hệ thống VNeID / Bộ Công An): Xác thực thông tin thẻ CCCD gắn chip và thông tin sinh trắc học của khách hàng thông qua kết nối API trực tiếp.
*   Hệ thống Trung tâm Thông tin Tín dụng (CIC): Tra cứu tự động lịch sử nợ xấu của khách hàng.

---

### PHẦN 2: LUỒNG NGHIỆP VỤ TỔNG THỂ (BUSINESS FLOW) - HAPPY PATH (STP 100%)

Dưới đây là luồng xử lý thẳng suốt (Straight-Through Processing - STP) mà không cần bất kỳ sự can thiệp thủ công nào từ phía nhân viên ngân hàng:

(Sơ đồ Mermaid Sequence Diagram mô tả tuần tự luồng kết nối giữa KH -> eKYC Engine -> Decision Engine -> API BCA -> Core Banking -> CMS)

Chi tiết các bước thực hiện trong luồng STP:
1. Xác thực thông tin liên lạc: Khách hàng nhập số điện thoại và email, hệ thống gửi OTP để xác thực quyền sở hữu thiết bị và kênh liên lạc.
2. Đọc thông tin CCCD gắn chip: Tận dụng công nghệ NFC để đọc dữ liệu gốc lưu trong chip CCCD. Đây là bước quan trọng nhất để đạt STP vì thông tin lấy từ chip đã được ký số bởi Bộ Công An, giúp loại bỏ hoàn toàn rủi ro làm giả giấy tờ tùy thân.
3. Xác thực thực thể sống (Liveness): Hệ thống yêu cầu khách hàng quay mặt trước camera. Thuật toán Liveness đảm bảo đây là người thật đang thực hiện giao dịch trong thời gian thực.
4. So khớp khuôn mặt (Face Match): Đối chiếu khuôn mặt selfie vừa quét với ảnh chân dung số hóa lấy từ chip NFC (độ chính xác tuyệt đối từ cơ sở dữ liệu gốc).
5. Chạy Công cụ Quyết định tự động (Decision Engine): Kiểm tra tức thì trùng CIF, Blacklist, PEP, AML và CIC.
6. Kích hoạt tài khoản/thẻ tự động: Sau khi vượt qua tất cả các chốt chặn, Core Banking và CMS sẽ khởi tạo tài khoản/thẻ ảo và kích hoạt trạng thái hoạt động trực tuyến ngay lập tức trong vòng 5 giây.

---

### PHẦN 3: LUỒNG XỬ LÝ NGOẠI LỆ (EXCEPTION HANDLING & BRANCHING)

Để đạt mục tiêu "Zero Manual Operation", mọi điểm rẽ nhánh ngoại lệ phải được phân loại rõ ràng thành Luồng Từ chối Tự động hoặc Luồng Chuyển tiếp Xử lý có kiểm soát.

(Bảng quản lý rẽ nhánh ngoại lệ: lỗi NFC chip, lỗi ảnh OCR, điểm Face Match trung bình, phát hiện sinh trắc học giả mạo, trùng CIF, nợ xấu nhóm 3-5, lỗi kết nối API bên thứ 3)
```

---

### PROMPT 3: PHÂN TÍCH YÊU CẦU CHỨC NĂNG (FRs) & PHI CHỨC NĂNG (NFRs)

#### Nội dung Prompt gửi AI:
```text
Tuyệt vời. Bây giờ, hãy đi sâu vào chi tiết các Yêu cầu chức năng (Functional Requirements) và Yêu cầu phi chức năng (Non-Functional Requirements) cho hệ thống eKYC của ABC Bank.
1. Về Yêu cầu chức năng (Functional Requirements): Hãy làm rõ các tính năng từ phía Client (Mobile App) và phía Server (eKYC Engine, Core Banking integration, Card integration, Notification, Decision Engine). Chi tiết các chức năng quan trọng: đọc/quét thông tin CCCD gắn chip (NFC), chụp ảnh CCCD, xác thực khuôn mặt (Liveness & Face Match), xử lý tích hợp tự động với các hệ thống backend.
2. Về Yêu cầu phi chức năng (Non-Functional Requirements): Hãy làm rõ các khía cạnh: Bảo mật dữ liệu (Mã hóa, tuân thủ PCI-DSS, quy định bảo vệ dữ liệu cá nhân Nghị định 13/2023/NĐ-CP), Hiệu năng và độ trễ (Latency) của API eKYC, Khả năng chịu tải (Concurrency), Tính sẵn sàng (Availability) và độ tin cậy của hệ thống.
Hãy trình bày dưới dạng bảng hoặc danh mục có cấu trúc rõ ràng.
```

#### Phản hồi từ AI:
```text
Dưới đây là tài liệu chi tiết về Yêu cầu Chức năng (Functional Requirements - FRs) và Yêu cầu Phi chức năng (Non-Functional Requirements - NFRs) cho hệ thống eKYC mở tài khoản/thẻ trực tuyến của ABC Bank.

---

### PHẦN 1: YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS - FRs)

Yêu cầu chức năng được chia thành hai nhóm chính: Client-side (Mobile App) và Server-side (eKYC Engine & Backend).

#### 1. Nhóm Yêu cầu Chức năng Phía Client (Mobile App SDK/UI)
- FR-CL-001: Xác thực OTP thiết bị
- FR-CL-002: Chụp ảnh CCCD tự động (Auto-capture & Quality check)
- FR-CL-003: Đọc dữ liệu chip NFC
- FR-CL-004: Quét sinh trắc học (Liveness UI)
- FR-CL-005: Xác nhận thông tin trích xuất
- FR-CL-006: Ký hợp đồng điện tử (e-Contract)

#### 2. Nhóm Yêu cầu Chức năng Phía Server (eKYC Engine & Backend Systems)
- FR-SV-001: OCR Engine (Phụ trợ)
- FR-SV-002: NFC Verification (AA/PA Check & Decryption)
- FR-SV-003: Face Match Module (So khớp chân dung)
- FR-SV-004: Decision Engine (AML, PEP, Blacklist, CIC Check)
- FR-SV-005: Core Banking Integration (Tự động mở CIF/Tài khoản)
- FR-SV-006: CMS Integration (Phát hành Virtual Debit/Credit Card)
- FR-SV-007: Notification Service (Gửi SMS OTP & Email đính kèm Hợp đồng PDF ký số)

---

### PHẦN 2: YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS - NFRs)

#### 1. Bảo mật và Tuân thủ Pháp lý (Security & Compliance)
*   Mã hóa dữ liệu (Encryption): TLS 1.3 + SSL Pinning đối với luồng truyền dữ liệu. AES-256 đối với dữ liệu tĩnh lưu trữ trong HSM.
*   Tuân thủ Nghị định 13/2023/NĐ-CP (Bảo vệ dữ liệu cá nhân): Lấy ý kiến đồng thuận (Consent Form), lưu trữ dữ liệu tại Việt Nam, ghi nhận Audit Log chi tiết.
*   Tuân thủ Tiêu chuẩn Bảo mật thẻ (PCI-DSS): CMS đạt chuẩn PCI-DSS Level 1. Không lưu giữ PAN và CVV định dạng thô.

#### 2. Hiệu năng và Độ trễ (Performance & Latency)
*   Thời gian phản hồi API eKYC:
    *   API OCR & NFC check: <= 2.0 giây.
    *   API Liveness & Face Match: <= 2.5 giây.
    *   API Decision Engine: <= 2.0 giây.
    *   Tổng thời gian E2E luồng STP: <= 10 giây.

#### 3. Khả năng chịu tải và Khả năng mở rộng (Concurrency & Scalability)
*   Khả năng chịu tải: Hỗ trợ tối thiểu 500 TPS ở điều kiện thường, tải đỉnh lên tới 1,500 TPS.
*   Khả năng mở rộng: Kiến trúc Microservices, Kubernetes auto-scaling (HPA).

#### 4. Tính sẵn sàng và Độ tin cậy (Availability & Reliability)
*   Chỉ số sẵn sàng hoạt động (Uptime SLA): >= 99.95% (24/7/365).
*   Khả năng khôi phục sau sự cố: RPO <= 1 phút; RTO <= 30 phút đối với lỗi thông thường và <= 4 giờ đối với kịch bản khôi phục thảm họa (Geo-DR).
*   Quản lý lỗi tích hợp: Thiết kế Circuit Breaker bảo vệ hệ thống trước sự cố nghẽn API bên thứ ba.
```

---

### PROMPT 4: GIẢ ĐỊNH NGHIỆP VỤ & QUY TẮC NGHIỆP VỤ (BUSINESS RULES)

#### Nội dung Prompt gửi AI:
```text
Hãy xây dựng danh sách các Giả định (Assumptions) và Quy tắc nghiệp vụ (Business Rules) chi tiết cho hệ thống eKYC của ABC Bank.
Đặc biệt, hãy thiết lập Ma trận Quyết định Tự động (Decision Matrix) để xác định rõ khi nào hồ sơ được:
1. Phê duyệt tự động (Auto-Approve - STP)
2. Từ chối tự động (Auto-Reject)
3. Chuyển sang duyệt thủ công (Manual Review)
Bên cạnh đó, hãy nêu rõ các quy tắc nghiệp vụ về độ tuổi, loại giấy tờ hợp lệ, kiểm tra trùng lặp thông tin khách hàng, chống gian lận, và kiểm tra lịch sử tín dụng (CIC). Trình bày rõ ràng và chuyên nghiệp.
```

#### Phản hồi từ AI:
```text
Dưới đây là danh sách chi tiết các Giả định nghiệp vụ (Assumptions), Quy tắc nghiệp vụ (Business Rules) và Ma trận Quyết định Tự động (Decision Matrix) thiết lập cho hệ thống eKYC của ABC Bank.

---

### PHẦN 1: CÁC GIẢ ĐỊNH NGHIỆP VỤ (ASSUMPTIONS)
1. Thiết bị người dùng hỗ trợ NFC và camera tối thiểu 8MP.
2. API Bộ Công An kết nối ổn định với SLA >= 99.9%.
3. Quy định NHNN cho phép mở thẻ/tài khoản eKYC với hạn mức ban đầu 100 triệu VNĐ/tháng đối với luồng tự động STP.
4. Hạ tầng viễn thông đảm bảo SMS OTP gửi dưới 10 giây.

---

### PHẦN 2: CÁC QUY TẮC NGHIỆP VỤ CHI TIẾT (BUSINESS RULES)
*   Độ tuổi hợp lệ: Tài khoản/Thẻ ghi nợ từ đủ 15 tuổi; Thẻ tín dụng từ đủ 18 tuổi.
*   Giấy tờ hợp lệ: Chỉ nhận diện CCCD gắn chip (12 số) còn hạn.
*   Quy tắc trùng lặp: Mỗi CCCD gắn với duy nhất 01 số CIF. Mỗi số điện thoại chỉ sở hữu 01 CIF.
*   Quy tắc nợ xấu (CIC): Không chặn mở tài khoản thanh toán thông thường, chặn mở thẻ tín dụng đối với khách hàng nợ xấu nhóm 3-5 trong 12 tháng gần nhất.
*   Phòng chống gian lận thiết bị: Tối đa 3 tài khoản eKYC thành công trên 1 thiết bị trong 24 giờ.

---

### PHẦN 3: MA TRẬN QUYẾT ĐỊNH TỰ ĐỘNG (DECISION MATRIX)

(Bảng ma trận mô tả chi tiết đầu vào của OCR/NFC check, Liveness check, Face Match Score, AML/PEP/Blacklist, CIC Check, và Core CIF Check để đưa ra quyết định: Auto-Approve, Auto-Reject, Rẽ nhánh Non-NFC, hoặc chuyển Manual Review).
```

---

### PROMPT 5: XÂY DỰNG DANH SÁCH USER STORIES (AGILE & BDD FORMAT)

#### Nội dung Prompt gửi AI:
```text
Hãy chuyển đổi các yêu cầu phân tích nghiệp vụ trên thành danh sách các User Story theo chuẩn Agile.
Mỗi User Story cần tuân thủ cấu trúc:
'As a... I want to... So that...'
Và có kèm theo Tiêu chí chấp nhận (Acceptance Criteria - AC) rõ ràng, sử dụng định dạng BDD (Given-When-Then) để hỗ trợ Dev/QA.
Hãy tập trung viết các User Stories cốt lõi bao gồm:
1. Đăng ký thông tin ban đầu và xác thực OTP.
2. Chụp ảnh CCCD và quét thông tin từ chip NFC.
3. Xác thực sinh trắc học khuôn mặt (Liveness & Face Match).
4. Phê duyệt tự động phát hành thẻ/tài khoản thanh toán trực tuyến.
Trình bày chuyên nghiệp và khoa học.
```

#### Phản hồi từ AI:
```text
Dưới đây là danh sách các User Stories cốt lõi được xây dựng theo chuẩn Agile, kèm theo các Tiêu chí chấp nhận (Acceptance Criteria - AC) chi tiết sử dụng định dạng BDD (Given-When-Then) nhằm hỗ trợ đội ngũ Phát triển (Dev) và Kiểm thử (QA/QC) triển khai dự án eKYC của ABC Bank.

- User Story 1: Đăng ký thông tin ban đầu và xác thực OTP.
  * AC1: Xác thực OTP số điện thoại thành công (Happy Path - Given/When/Then).
  * AC2: Nhập sai OTP vượt quá 3 lần (Given/When/Then).
- User Story 2: Chụp ảnh CCCD và quét thông tin từ chip NFC.
  * AC1: Quét NFC thành công đối khớp khớp Bộ Công An (Happy Path - Given/When/Then).
  * AC2: Quét NFC thất bại 3 lần liên tiếp (Rẽ nhánh Non-NFC eKYC).
- User Story 3: Xác thực sinh trắc học khuôn mặt (Liveness & Face Match).
  * AC1: Xác thực khuôn mặt thành công (Face Match Score >= 85% - Given/When/Then).
  * AC2: Từ chối tự động do phát hiện giả mạo (Given/When/Then).
- User Story 4: Phê duyệt tự động phát hành thẻ/tài khoản (STP).
  * AC1: Phê duyệt tự động hoàn toàn (STP thành công - Given/When/Then).
  * AC2: Điểm Face Match rơi vào vùng xám (75%-84%) chuyển Manual Review (Given/When/Then).
```

---

### PROMPT 6: THIẾT KẾ USE CASES CHI TIẾT

#### Nội dung Prompt gửi AI:
```text
Hãy xây dựng danh sách các Use Case chính cho hệ thống eKYC của ABC Bank.
Yêu cầu:
1. Liệt kê danh sách các Use Case (ví dụ: UC-01: Xác thực Số điện thoại, UC-02: Định danh CCCD và quét chip NFC, UC-03: Xác thực sinh trắc học khuôn mặt, UC-04: Phê duyệt và Mở tài khoản tự động, UC-05: Hậu kiểm duyệt thủ công).
2. Mô tả chi tiết 02 Use Case cốt lõi nhất: UC-02 (Định danh CCCD và quét chip NFC) và UC-04 (Phê duyệt và Mở tài khoản tự động - STP).
Mỗi mô tả chi tiết Use Case cần có:
- Tên Use Case, Actor chính (Primary Actor), Actor phụ (Supporting Actor).
- Tình trạng tiên quyết (Preconditions), Kết quả mong muốn (Postconditions).
- Luồng sự kiện chính (Basic Flow).
- Các luồng sự kiện thay thế hoặc ngoại lệ (Alternative / Exception Flows).
```

#### Phản hồi từ AI:
```text
Dưới đây là danh sách các Use Case chính và mô tả chi tiết cho 02 Use Case cốt lõi (UC-02 và UC-04) của hệ thống eKYC mở tài khoản/thẻ trực tuyến tại ABC Bank.

- Danh sách các Use Case chính: UC-01, UC-02, UC-03, UC-04, UC-05.
- Đặc tả chi tiết UC-02: Định danh CCCD và quét chip NFC (Actors, Preconditions, Postconditions, Basic Flow từ bước 1-10, các luồng ngoại lệ/thay thế 3a, 5a, 8a).
- Đặc tả chi tiết UC-04: Phê duyệt và Mở tài khoản tự động (STP) (Actors, Preconditions, Postconditions, Basic Flow từ bước 1-11, các luồng ngoại lệ/thay thế 5a, 5b, 5c).
```

---

### PROMPT 7: TỔNG HỢP VÀ THIẾT LẬP TÀI LIỆU BRD HOÀN CHỈNH (SYNTHESIS)

#### Nội dung Prompt gửi AI:
```text
Hãy tổng hợp toàn bộ các kết quả phân tích trên (từ vai trò, tác nhân, luồng nghiệp vụ STP, yêu cầu chức năng/phi chức năng, giả định & quy tắc nghiệp vụ, ma trận quyết định tự động, user stories và use cases) thành một tài liệu Phân tích Nghiệp vụ (Business Analysis Document) hoàn chỉnh, có cấu trúc chặt chẽ, chuyên nghiệp bằng tiếng Việt và định dạng Markdown.
Hãy đảm bảo tài liệu này có tính thẩm mỹ cao, trình bày rõ ràng, sử dụng các bảng biểu, ký hiệu để làm nổi bật các lưu ý nghiệp vụ quan trọng (sử dụng định dạng Markdown phong phú).
```

#### Phản hồi từ AI:
```text
Tài liệu BRD đã được tổng hợp đầy đủ và chi tiết dưới định dạng Markdown, lưu tại file ekyc_business_requirements_document.md. Bản tổng hợp bao gồm toàn bộ các phần nghiên cứu phân tích nghiệp vụ, được cấu trúc hóa chuyên nghiệp phục vụ việc bàn giao cho dự án.
```
