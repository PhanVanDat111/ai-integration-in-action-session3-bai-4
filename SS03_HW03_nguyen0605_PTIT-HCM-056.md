# BÁO CÁO BÀI TẬP: BÀI 4 - SÁNG TẠO — MODULE ETL RESUME PARSER (RIKKEI ACADEMY HR)

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Bối cảnh
Bộ phận nhân sự của Rikkei Academy hàng ngày phải tiếp nhận hàng trăm CV ứng viên dưới dạng văn bản thô phi cấu trúc từ nhiều nguồn khác nhau. Để giảm tải công việc nhập liệu thủ công, hệ thống quản lý HR cần phát triển một module ETL (Extract - Transform - Load) sử dụng AI:
- **Extract**: Nhận văn bản thô từ CV ứng viên.
- **Transform**: Gọi LLM thông qua ChatModel kết hợp BeanOutputConverter để trích xuất dữ liệu thô thành một Java Record có cấu trúc.
- **Load**: Kiểm tra tính hợp lệ của dữ liệu (validation) và lưu trữ vào cơ sở dữ liệu SQL thông qua Spring Data JPA.

### 2. Yêu cầu
Đóng vai trò là một Kỹ sư giải pháp (Solution Architect) để thiết kế và triển khai module ETL này với các nội dung chính sau:
1. Định nghĩa Java Record `CandidateExtraction` để bóc tách thông tin ứng viên bao gồm: `fullName`, `phone`, `email`, `skills` (List<String>), `yearsExperience`.
2. Thiết kế thực thể JPA `@Entity Candidate` tương ứng và interface `CandidateRepository`.
3. Viết mã nguồn lớp `@Service CandidateETLService` triển khai phương thức `processResume(String resumeText)`. Bắt buộc thực hiện tối thiểu 02 bước kiểm tra dữ liệu hợp lệ (validation nghiệp vụ) trước khi lưu.
4. Vẽ sơ đồ ASCII mô tả trực quan luồng đi của dữ liệu từ khi nhận CV thô cho đến khi lưu trữ thành công.
5. Phân tích chi tiết trade-off (ưu và nhược điểm) của việc đặt lệnh gọi API LLM (qua ChatModel) bên trong so với bên ngoài phạm vi của một phương thức `@Transactional`.
6. Cung cấp minh chứng chạy thực tế dưới dạng log cuộc trò chuyện/JSON response của LLM.

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VÀ GIẢI PHÁP CHI TIẾT

> **Người dùng (Prompt):**
> Chào bạn, tôi đang xây dựng một module ETL (Extract - Transform - Load) có tên là "Resume Parser" cho phòng HR của Rikkei Academy sử dụng Spring AI kết hợp với LLM. Nhiệm vụ của hệ thống là nhận CV dạng text thô, trích xuất dữ liệu thành cấu trúc Java Record thông qua BeanOutputConverter, validate dữ liệu nghiệp vụ, và lưu trữ vào database qua Spring Data JPA.
>
> Hãy giúp tôi thiết kế hệ thống này với tư cách một Solution Architect. Tôi cần:
> 1. Sơ đồ ASCII mô tả luồng dữ liệu chi tiết của module ETL.
> 2. Phân tích sâu sắc về khía cạnh kiến trúc: Việc đặt phương thức gọi API LLM trong và ngoài `@Transactional` có ảnh hưởng như thế nào đến DB connection pool và cơ chế rollback?
> 3. Toàn bộ mã nguồn Java sạch sẽ (gồm Record, Entity, Repository, Service) áp dụng tối ưu phân tách luồng để tránh giữ connection quá lâu.
> 4. Cung cấp một bản mock log thực tế thể hiện prompt và JSON trả về từ mô hình ngôn ngữ lớn để chứng minh tính khả thi.

***

> **AI (Phản hồi):**
> Chào bạn! Đây là một bài toán thực tế vô cùng thú vị và có độ phức tạp cao về mặt thiết kế hệ thống hiệu năng cao (High-Performance Architecture). Khi tích hợp các tác vụ I/O mạng tốn thời gian như gọi API LLM vào luồng nghiệp vụ cơ sở dữ liệu, việc quản lý vòng đời Transaction là cực kỳ quan trọng.
>
> Dưới đây là giải pháp thiết kế chi tiết cùng mã nguồn triển khai tối ưu dành cho Rikkei Academy HR.

### 1. SƠ ĐỒ LUỒNG DỮ LIỆU ETL (ASCII FLOWCHART)

```text
+-------------------------------------------------------------------------+
|                         ETL PIPELINE OVERVIEW                           |
+-------------------------------------------------------------------------+

   [ CV Thô (Văn bản thô) ]
              │
              ▼
  +───────────────────────+
  |     1. EXTRACT        |  (CandidateETLService.processResume)
  +───────────────────────+
              │
              ▼  (Gửi System & User Prompt kèm Format Spec)
  +───────────────────────+
  |     2. TRANSFORM      |  (Spring AI ChatModel + BeanOutputConverter)
  |                       |  --> *Không nằm trong Transaction DB*
  +───────────────────────+
              │
              ├─────────────────────────┐ (Gọi API LLM qua HTTP/REST)
              ▼                         ▼
     [ OpenAI / LLM Provider ]  [ Chờ phản hồi (1.5s - 5s) ]
              │                         │
              ├─────────────────────────┘
              ▼  (Trả về JSON chuỗi thô)
  +───────────────────────+
  |  BeanOutputConverter  |  --> Parse JSON thành Java Record CandidateExtraction
  +───────────────────────+
              │
              ▼
  +───────────────────────+
  |  3. VALIDATE (LOAD)   |  --> Kiểm tra logic nghiệp vụ (Name, Email, Exp...)
  +───────────────────────+
              │ 
              │ (Nếu Hợp lệ - Bắt đầu gọi Transactional Method)
              ▼
  +───────────────────────+
  |     4. LOAD (DB)      |  --> Mở Connection, Bắt đầu @Transactional
  |                       |  --> Mapping từ Record sang JPA Entity
  |                       |  --> candidateRepository.save(candidate)
  +───────────────────────+
              │
              ▼ (Commit Transaction & Trả kết nối về Pool)
    [ Cơ sở dữ liệu SQL ]
```

---

### 2. PHÂN TÍCH CHUYÊN SÂU TRADE-OFF: `@Transactional` VÀ CUỘC GỌI API LLM

Một trong những sai lầm kinh điển nhất khi tích hợp các dịch vụ bên thứ ba (như LLM, Cổng thanh toán, SMS Gateway) vào ứng dụng Spring Boot là đặt toàn bộ luồng xử lý bên trong một phương thức được đánh dấu `@Transactional`.

#### Phương án A: Gọi API LLM BÊN TRONG `@Transactional`
```java
@Transactional
public void processResumeAndSave(String resumeText) {
    // 1. Mở Connection & Bắt đầu DB Transaction
    // 2. Gọi API LLM (Tốn 3 - 5 giây)
    // 3. Lưu xuống Database
} // Commit & Giải phóng Connection
```
*   **Ưu điểm:**
    *   **Tính toàn vẹn dữ liệu đơn giản:** Nếu có bất kỳ lỗi nào xảy ra ở bước lưu cơ sở dữ liệu hoặc bước xử lý sau đó, toàn bộ thay đổi trước đó trong transaction sẽ được tự động Rollback hoàn hảo.
    *   **Code đơn giản:** Chỉ cần một Annotation `@Transactional` duy nhất bao bọc toàn bộ phương thức.
*   **Nhược điểm (Nghiêm trọng):**
    *   **Nghẽn Connection Pool (Database Connection Starvation):** Khi phương thức bắt đầu, Spring Hibernate sẽ lấy 1 kết nối (Connection) từ Connection Pool (ví dụ: HikariCP). Kết nối này sẽ bị giữ chặt (hold) trong suốt thời gian hệ thống đợi LLM xử lý và trả về kết quả (thường dao động từ 1.5s đến hơn 5s). 
    *   Nếu có hàng trăm ứng viên gửi CV cùng lúc, toàn bộ Connection trong Pool sẽ bị chiếm dụng nhưng thực chất chỉ đang "ngồi chơi" để chờ phản hồi từ mạng (Network I/O block). Hệ thống sẽ nhanh chóng cạn kiệt kết nối, gây ra lỗi `Connection is not available, request timed out` cho toàn bộ các chức năng khác của ứng dụng.

#### Phương án B: Gọi API LLM BÊN NGOÀI `@Transactional` (Phương án tối ưu)
```java
public void processResume(String resumeText) {
    // 1. Gọi API LLM (Không mở Transaction DB, Không chiếm dụng Connection)
    // 2. Gọi một phương thức helper có đánh dấu @Transactional để thực hiện Validate & Save
}
```
*   **Ưu điểm:**
    *   **Hiệu năng tối ưu vượt trội:** Kết nối cơ sở dữ liệu chỉ được mượn từ Pool ở bước cuối cùng khi lưu dữ liệu (mất vài mili-giây). Pool luôn trong trạng thái sẵn sàng để phục vụ hàng ngàn yêu cầu đồng thời khác.
    *   **Kháng lỗi (Resilience):** Nếu API LLM bị timeout hoặc lỗi mạng, ứng dụng không hề làm ảnh hưởng hoặc làm treo bất kỳ tiến trình hay transaction nào dưới DB.
*   **Nhược điểm:**
    *   **Tránh tự động rollback xuyên suốt:** Vì gọi API bên ngoài transaction nên chúng ta không thể dùng cơ chế rollback tự động của DB cho các tiến trình mạng. Tuy nhiên, do API LLM chỉ là hành động đọc/phân tích (Read-only / Idempotent), không ghi đè dữ liệu lên bên thứ ba nên không cần thiết phải rollback nó.

**Kết luận kiến trúc:** Luôn thực hiện việc trích xuất LLM bên ngoài Transaction, sau đó truyền kết quả đã phân tích vào một ranh giới Transaction hẹp hơn để thực hiện lưu trữ.

---

### 3. MÃ NGUỒN JAVA HOÀN CHỈNH (CLEAN CODE)

#### 3.1. Java Record: `CandidateExtraction`
```java
package com.rikkeiacademy.hr.dto;

import java.util.List;

/**
 * Record định nghĩa cấu trúc dữ liệu mong muốn trích xuất từ CV thô.
 */
public record CandidateExtraction(
    String fullName,
    String phone,
    String email,
    List<String> skills,
    Integer yearsExperience
) {}
```

#### 3.2. JPA Entity: `Candidate`
```java
package com.rikkeiacademy.hr.entity;

import jakarta.persistence.*;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = 