# Kế hoạch thực hiện dự án MiniBank (Full-stack Banking System)

> [!NOTE]
> Tài liệu này được thiết kế theo phương pháp **vừa làm vừa học (Learn-by-Building)**. Mỗi giai đoạn đều có kiến thức trọng tâm, checklist tự code và tiêu chí tự kiểm tra (Definition of Done) để bạn nắm chắc bản chất thay vì chỉ copy code mẫu.

---

## 1. Tech Stack & Kiến trúc tổng quan

Hệ thống gồm 4 thành phần chạy độc lập trong Docker và giao tiếp qua mạng nội bộ của Docker Compose:

```mermaid
flowchart LR
    User["Trình duyệt (Customer / Staff)"] -->|"HTTP :3000"| Nginx["Frontend Container (React TS + Nginx)"]
    Nginx -->|"Reverse Proxy /api/*"| API["Backend Container (Spring Boot 3 / .NET 8)"]
    API -->|"JPA / EF Core + JDBC"| PG["PostgreSQL 16 (Dữ liệu & Sổ cái)"]
    API -->|"OTP TTL + Rate Limit + Idempotency"| Redis["Redis 7 (Cache & Lock tạm)"]
```

### Lựa chọn Backend: Java Spring Boot 3 (Khuyên dùng #1 cho Bank) hoặc C# .NET 8
Toàn bộ lộ trình dưới đây dùng thuật ngữ chung và ví dụ chính theo **Java 21 + Spring Boot 3** (vì đây là stack phổ biến nhất khi tuyển thực tập IT tại các ngân hàng Việt Nam). Nếu bạn chọn **C# .NET 8**, hãy dùng bảng quy đổi tương đương sau:

| Thành phần / Khái niệm | Java 21 + Spring Boot 3 | C# .NET 8 (ASP.NET Core) |
| :--- | :--- | :--- |
| ORM & Truy vấn DB | Spring Data JPA (Hibernate) | Entity Framework Core |
| Quản lý DB Migration | Flyway (`V1__*.sql`) | EF Core Migrations hoặc DbUp |
| Kiểu dữ liệu tiền tệ | `java.math.BigDecimal` | `decimal` |
| Transaction DB | `@Transactional(rollbackFor = Exception.class)` | `await dbContext.Database.BeginTransactionAsync()` |
| Pessimistic Lock | `@Lock(LockModeType.PESSIMISTIC_WRITE)` hoặc Native SQL `FOR UPDATE` | Raw SQL `SELECT ... FOR UPDATE` trong transaction |
| Tác vụ nền / Lịch chạy | `@Scheduled` + `@TransactionalEventListener(AFTER_COMMIT)` | `IHostedService` / BackgroundService hoặc Hangfire |
| Test đa luồng | JUnit 5 + `ExecutorService` + `CountDownLatch` | xUnit + `Task.WhenAll` |

* **Frontend:** React 18+ với TypeScript, Vite, Tailwind CSS, React Router, Axios.
* **Hạ tầng:** Docker & Docker Compose.

---

## 2. Cấu trúc thư mục dự án (Monorepo)

Tạo một thư mục gốc `minibank/` chứa toàn bộ dự án để dễ quản lý bằng Git và chạy chung 1 file `docker-compose.yml`:

```text
minibank/
├── backend/                  # Source code Spring Boot (hoặc .NET Web API)
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml (hoặc *.csproj)
├── frontend/                 # Source code React + TypeScript
│   ├── src/
│   ├── nginx.conf            # Cấu hình Nginx serve web + proxy /api
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml        # Chạy toàn bộ hệ thống (FE, BE, Postgres, Redis)
├── .env.example              # Mẫu biến môi trường (không commit mật khẩu thật)
└── README.md                 # Tài liệu kiến trúc & kết quả test để đưa vào CV
```

---

## 3. Thiết kế Database cốt lõi (ERD)

Trước khi viết code API, bạn cần hiểu rõ 6 bảng chính và mối quan hệ giữa chúng:

```mermaid
erDiagram
    USERS ||--o{ ACCOUNTS : "sở hữu"
    USERS ||--o{ AUDIT_LOGS : "thực hiện"
    ACCOUNTS ||--o{ TRANSACTIONS : "gửi (from_account)"
    ACCOUNTS ||--o{ TRANSACTIONS : "nhận (to_account)"
    TRANSACTIONS ||--|{ LEDGER_ENTRIES : "sinh ra 2 bút toán"
    ACCOUNTS ||--o{ LEDGER_ENTRIES : "biến động"

    USERS {
        uuid id PK
        string email UK
        string full_name
        string password_hash
        string pin_hash
        string role "CUSTOMER | STAFF"
        string status "ACTIVE | LOCKED"
        timestamp created_at
    }

    ACCOUNTS {
        uuid id PK
        uuid user_id FK
        string account_number UK
        numeric balance "NUMERIC(19,2) >= 0"
        numeric daily_limit "NUMERIC(19,2)"
        string status "ACTIVE | FROZEN"
        long version "Optimistic lock backup"
        timestamp created_at
    }

    TRANSACTIONS {
        uuid id PK
        string reference_code UK
        uuid from_account_id FK "NULL nếu nạp tiền"
        uuid to_account_id FK
        numeric amount "NUMERIC(19,2) > 0"
        string type "TOP_UP | TRANSFER | REVERSAL"
        string status "PENDING | SUCCESS | FAILED"
        string description
        timestamp created_at
    }

    LEDGER_ENTRIES {
        uuid id PK
        uuid transaction_id FK
        uuid account_id FK
        string entry_type "DEBIT | CREDIT"
        numeric amount
        numeric balance_before
        numeric balance_after
        timestamp created_at
    }

    IDEMPOTENCY_KEYS {
        string key PK
        uuid user_id
        string request_hash
        int response_status
        text response_body
        timestamp created_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid actor_id FK
        string action
        string target_type
        string target_id
        string ip_address
        text details
        timestamp created_at
    }
```

> [!IMPORTANT]
> **Nguyên tắc vàng của dữ liệu ngân hàng:**
> 1. Bảng `transactions` và `ledger_entries` là **chỉ thêm mới (Append-only)**, không bao giờ xóa hoặc sửa số tiền sau khi đã `SUCCESS`.
> 2. Mọi cột tiền tệ dùng `NUMERIC(19, 2)` trong PostgreSQL, tuyệt đối không dùng `FLOAT` hay `DOUBLE PRECISION`.

---

## 4. Lộ trình thực hiện chi tiết (5 Phase)

### Phase 0: Dựng nền tảng Docker & Công cụ (Ngày 1 – 2)
**Kiến thức cần học:** Container vs Image, Docker Compose networking, Volume để không mất dữ liệu khi tắt container, Healthcheck.

- [ ] **Bước 0.1:** Khởi tạo Git repo `minibank`, tạo `.gitignore` (bỏ qua `.env`, `node_modules/`, `target/`, `bin/`, `obj/`).
- [ ] **Bước 0.2:** Tạo file `.env.example` chứa các biến: `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `REDIS_HOST`, `JWT_SECRET`.
- [ ] **Bước 0.3:** Viết `docker-compose.yml` bước đầu chỉ chạy 2 service: `postgres:16-alpine` và `redis:7-alpine` (kèm `healthcheck` và `volumes`).
- [ ] **Bước 0.4:** Dùng DBeaver / pgAdmin / CLI kết nối thử vào PostgreSQL và Redis đang chạy trong Docker.

**Tiêu chí hoàn thành:** Gõ `docker compose up -d` thấy cả Postgres và Redis ở trạng thái `healthy`, tắt đi bật lại dữ liệu test không bị mất.

---

### Phase 1: Backend Skeleton, Migration, Auth & Bảo mật cơ bản (Tuần 1)
**Kiến thức cần học:** DB Migration (Flyway), Stateless Auth với JWT, Hash mật khẩu (`BCrypt`), RBAC (Role-based Access Control), chống lỗ hổng IDOR, tách Entity và DTO, Global Exception Handling.

- [ ] **Bước 1.1:** Khởi tạo project Backend (Spring Initializr: `Web`, `Validation`, `Spring Data JPA`, `Spring Security`, `PostgreSQL Driver`, `Flyway Migration`, `Spring Data Redis`).
- [ ] **Bước 1.2:** Viết file migration đầu tiên `V1__init_users_accounts_audit.sql` tạo bảng `users`, `accounts`, `audit_logs`. Tự động chạy khi app khởi động.
- [ ] **Bước 1.3:** Xây dựng chuẩn response chung (`ApiResponse<T>`) và `GlobalExceptionHandler` trả lỗi nhất quán (`code`, `message`, `timestamp`, `path`).
- [ ] **Bước 1.4:** Code luồng **Đăng ký & Đăng nhập**:
  - `POST /api/auth/register`: Hash mật khẩu bằng BCrypt, tạo user role `CUSTOMER`, tự động mở 1 tài khoản thanh toán với số tài khoản 10 chữ số ngẫu nhiên (không trùng) và `balance = 0`.
  - `POST /api/auth/login`: Trả về `accessToken` (hết hạn 15 phút) + `refreshToken` (lưu Redis để có thể thu hồi khi Logout).
  - `POST /api/auth/pin`: Cho phép người dùng cài đặt/đổi mã PIN 6 số (cũng phải hash bằng BCrypt, không lưu plain text).
- [ ] **Bước 1.5:** Code API lấy danh sách & chi tiết tài khoản (`GET /api/accounts`, `GET /api/accounts/{id}`). **Bắt buộc kiểm tra** `account.userId == currentUser.id` (nếu không phải chủ tài khoản hoặc `STAFF` thì trả `403 Forbidden`).

**Tiêu chí hoàn thành:** Test qua Postman/curl: đăng ký 2 user A và B, lấy token của A gọi vào chi tiết tài khoản của B phải bị chặn `403`; token hết hạn hoặc sai bị `401`.

---

### Phase 2: Trái tim hệ thống — Chuyển tiền, Locking, Idempotency & Sổ cái kép (Tuần 2)
**Kiến thức cần học:** ACID Transaction, Pessimistic Lock (`SELECT ... FOR UPDATE`), tránh Deadlock bằng Lock Ordering, Idempotency Key, Double-Entry Bookkeeping, Redis TTL & Rate Limiting, `AFTER_COMMIT` event.

Đây là luồng xử lý chuẩn bạn cần tự code cho `POST /api/transfers`:

```mermaid
sequenceDiagram
    actor Client as Frontend (React)
    participant API as Backend API
    participant Redis as Redis
    participant DB as PostgreSQL

    Client->>API: POST /api/transfers (Header: Idempotency-Key, Body: toAccount, amount, pin/otp)
    API->>DB: Kiểm tra Idempotency-Key đã tồn tại chưa?
    alt Đã tồn tại và cùng request_hash
        DB-->>API: Trả kết quả đã lưu trước đó
        API-->>Client: 200 OK (Không trừ tiền lần 2)
    else Yêu cầu mới
        API->>Redis: Kiểm tra OTP/PIN & số lần nhập sai (Rate limit)
        API->>DB: BEGIN TRANSACTION
        Note over API,DB: Khóa 2 tài khoản theo thứ tự ID tăng dần (FOR UPDATE)
        API->>DB: Kiểm tra balance >= amount & daily_limit
        API->>DB: Trừ balance bên gửi, Cộng balance bên nhận
        API->>DB: INSERT transactions (SUCCESS)
        API->>DB: INSERT 2 ledger_entries (DEBIT & CREDIT)
        API->>DB: INSERT idempotency_keys
        API->>DB: COMMIT TRANSACTION
        API-->>DB: AFTER_COMMIT -> Ghi log/gửi thông báo giả lập
        API-->>Client: 200 OK (Biên lai giao dịch)
    end
```

- [ ] **Bước 2.1:** Viết migration `V2__transactions_ledger_idempotency.sql` tạo 3 bảng còn lại kèm constraint `CHECK (balance >= 0)` ở mức DB như lớp phòng thủ cuối cùng.
- [ ] **Bước 2.2:** Code API tra cứu người nhận (`GET /api/accounts/lookup?accountNumber=...`) chỉ trả về `accountNumber` và `accountHolderName` (che email, CCCD, số dư).
- [ ] **Bước 2.3:** Code API nạp tiền giả lập (`POST /api/accounts/{id}/top-up`) tạo 1 transaction `TOP_UP` và 1 bút toán `CREDIT` để có tiền test.
- [ ] **Bước 2.4:** Code luồng **OTP xác thực giao dịch qua Redis**:
  - `POST /api/transfers/otp`: Sinh 6 số ngẫu nhiên, lưu Redis key `otp:{userId}` với TTL 60 giây (in mã OTP ra console/log backend để test khi dev, hoặc dùng Mailpit trong Docker).
  - Nếu nhập sai OTP/PIN quá 5 lần trong 10 phút → lưu Redis counter để khóa chức năng chuyển tiền trong 15 phút (`429 Too Many Requests`).
- [ ] **Bước 2.5:** Code API chuyển tiền `POST /api/transfers` theo đúng thứ tự trong Sequence Diagram trên:
  - Dùng `BigDecimal`, từ chối số tiền `<= 0` hoặc chuyển cho chính mình.
  - Tính tổng tiền đã chuyển trong ngày để kiểm tra `daily_limit`.
  - **Khóa tài khoản theo thứ tự `min(fromId, toId)` trước, `max(fromId, toId)` sau** bằng `SELECT ... FOR UPDATE`.
  - Ghi đủ `transactions` + 2 dòng `ledger_entries` (`DEBIT` và `CREDIT`) với `balance_before` và `balance_after`.
  - Lưu kết quả vào `idempotency_keys` trong cùng transaction.
- [ ] **Bước 2.6:** Dùng `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` để phát sự kiện thông báo biến động số dư (chứng minh: nếu transaction rollback thì thông báo KHÔNG được gửi).
- [ ] **Bước 2.7 (Bắt buộc):** Viết **Concurrency Integration Test** (dùng Testcontainers hoặc DB test): khởi tạo tài khoản A có `1.000.000`, dùng 10 thread bắn đồng thời 10 request chuyển `200.000` sang tài khoản B. Assert: chỉ có đúng 5 giao dịch thành công, số dư A còn `0`, số dư B tăng đúng `1.000.000`, tổng `ledger_entries` khớp hoàn toàn.

**Tiêu chí hoàn thành:** Toàn bộ unit test và concurrency test 10 luồng chạy xanh 100%; gửi cùng 1 `Idempotency-Key` 3 lần chỉ bị trừ tiền 1 lần.

---

### Phase 3: Lịch sử giao dịch, Sao kê & Cổng Nhân viên / Đối soát (Tuần 3)
**Kiến thức cần học:** SQL Composite Index, Pagination, Stream xuất file CSV, Audit Logging, Scheduled Job đối soát tài chính.

- [ ] **Bước 3.1:** Viết migration `V3__add_indexes.sql` đánh index `(account_id, created_at DESC)` trên `ledger_entries`.
- [ ] **Bước 3.2:** Code API xem lịch sử biến động số dư (`GET /api/accounts/{id}/ledger`) hỗ trợ phân trang (`page`, `size`), lọc theo `fromDate`, `toDate`, `entryType` (`DEBIT`/`CREDIT`).
- [ ] **Bước 3.3:** Code API xuất sao kê CSV (`GET /api/accounts/{id}/statement/export`) trả về file `.csv` có BOM UTF-8 (để mở bằng Excel không lỗi tiếng Việt).
- [ ] **Bước 3.4:** Code nhóm API cho `ROLE_STAFF`:
  - `GET /api/admin/accounts`: Tìm kiếm tài khoản khách hàng.
  - `PATCH /api/admin/accounts/{id}/status`: Khóa (`FROZEN`) hoặc mở khóa (`ACTIVE`) tài khoản; bắt buộc ghi `audit_logs` (ai thực hiện, IP nào, lý do, trạng thái cũ → mới).
  - `GET /api/admin/reconcile`: Chạy hoặc xem kết quả job đối soát cuối ngày — quét từng tài khoản, kiểm tra `account.balance == SUM(CREDIT) - SUM(DEBIT)`, trả danh sách tài khoản khớp / lệch.

**Tiêu chí hoàn thành:** Tài khoản bị `FROZEN` không thể chuyển tiền đi; thao tác khóa tài khoản có bản ghi đầy đủ trong `audit_logs`; chạy đối soát báo `MATCHED` 100%.

---

### Phase 4: Frontend Web với React + TypeScript + Tailwind CSS (Tuần 3 – 4)
**Kiến thức cần học:** TypeScript interfaces cho API DTO, Protected Routes theo Role, Axios Interceptor (tự gắn Token, Refresh Token, sinh `Idempotency-Key`), UX chống bấm đúp khi thanh toán.

- [ ] **Bước 4.1:** Khởi tạo Vite (`react-ts`), cài Tailwind CSS, `react-router-dom`, `axios`, `lucide-react` (icon), `uuid`.
- [ ] **Bước 4.2:** Tạo tầng `api/axiosClient.ts`:
  - Request interceptor: tự gắn `Authorization: Bearer <token>`.
  - Response interceptor: gặp `401` thì tự gọi `/api/auth/refresh` 1 lần, nếu refresh thất bại mới đẩy về trang `/login`.
- [ ] **Bước 4.3:** Xây dựng **Giao diện Khách hàng** (thiết kế kiểu thẻ mobile banking gọn gàng, responsive):
  - Trang Đăng nhập / Đăng ký / Thiết lập mã PIN.
  - Trang Tổng quan: Hiển thị thẻ ATM ảo (số tài khoản, nút ẩn/hiện số dư), nút Nạp tiền nhanh, nút Chuyển tiền.
  - Luồng Chuyển tiền 3 bước:
    1. Nhập STK nhận → debounce tự gọi API lookup hiện tên người nhận; nhập số tiền & nội dung.
    2. Xác nhận thông tin → bấm lấy OTP & nhập PIN/OTP.
    3. *Lưu ý kỹ thuật:* Sinh 1 `idempotencyKey = uuidv4()` khi người dùng mở bước xác nhận, **disable nút Xác nhận** khi đang gọi API; nếu rớt mạng và bấm gửi lại cùng giao dịch đó thì gửi lại đúng `idempotencyKey` cũ.
    4. Màn hình Biên lai thành công (mã giao dịch, thời gian, số tiền).
  - Trang Lịch sử giao dịch: Bộ lọc ngày, loại thu/chi, phân trang, nút "Tải sao kê CSV".
- [ ] **Bước 4.4:** Xây dựng **Giao diện Nhân viên (`STAFF`)** (dạng Desktop Dashboard):
  - Bảng quản lý tài khoản + nút Freeze/Unfreeze (kèm modal nhập lý do).
  - Bảng Audit Logs.
  - Trang Đối soát cuối ngày (nút "Chạy đối soát ngay" + hiển thị trạng thái từng tài khoản).

**Tiêu chí hoàn thành:** Thực hiện trọn vẹn luồng từ Đăng ký → Nạp tiền → Chuyển khoản → Xem biến động số dư → Tải sao kê CSV → Đăng nhập Staff khóa tài khoản & chạy đối soát trên trình duyệt không lỗi console.

---

### Phase 5: Đóng gói Full Docker & Hoàn thiện Portfolio (Tuần 4)
**Kiến thức cần học:** Multi-stage Docker build (giảm dung lượng image), Nginx Reverse Proxy (giải quyết CORS gọn gàng), viết tài liệu kỹ thuật.

- [ ] **Bước 5.1:** Viết `backend/Dockerfile` (Stage 1 dùng Maven/Gradle hoặc .NET SDK để build; Stage 2 dùng JRE Alpine / ASP.NET Runtime để chạy).
- [ ] **Bước 5.2:** Viết `frontend/nginx.conf` (trả `index.html` cho mọi route SPA và `proxy_pass` đường dẫn `/api/` tới `http://backend:8080`) và `frontend/Dockerfile` (Stage 1 Node build `dist/`; Stage 2 `nginx:alpine`).
- [ ] **Bước 5.3:** Cập nhật `docker-compose.yml` tổng hợp cả 4 service (`postgres`, `redis`, `backend`, `frontend`).
- [ ] **Bước 5.4:** Test trên trạng thái "sạch" (`docker compose down -v && docker compose up --build`): kiểm tra toàn bộ app chạy chỉ với 1 lệnh.
- [ ] **Bước 5.5:** Viết `README.md` thật chuyên nghiệp gồm:
  - Mô tả kiến trúc + Sơ đồ ERD & Sequence Diagram (dùng Mermaid).
  - Cách chạy nhanh bằng Docker Compose.
  - Danh sách các bài toán đã xử lý (Locking + Lock ordering, Idempotency, Double-Entry Ledger, OTP Rate Limit) + ảnh chụp kết quả Concurrency Test.

---

## 5. Bộ câu hỏi phỏng vấn Bank bạn sẽ trả lời được sau dự án này

Khi nhà tuyển dụng hỏi về project trong CV, bạn đã có sẵn câu trả lời thực chiến cho các câu kinh điển sau:
1. *"Làm sao em đảm bảo 2 người chuyển tiền cùng lúc từ 1 tài khoản không bị âm số dư, và làm sao tránh Deadlock?"* → Trả lời bằng Phase 2 (Pessimistic Lock `FOR UPDATE` + khóa theo thứ tự `account_id` nhỏ trước lớn sau).
2. *"Nếu mạng lag, user bấm chuyển tiền 2 lần thì hệ thống xử lý thế nào?"* → Trả lời bằng `Idempotency-Key` + `UNIQUE` constraint.
3. *"Vì sao em không chỉ update cột `balance` mà phải làm thêm bảng `ledger_entries`?"* → Trả lời bằng tư duy hạch toán kép, tính bất biến dữ liệu tài chính và khả năng đối soát cuối ngày.
4. *"Tại sao dùng `BigDecimal` / `decimal` mà không dùng `double`?"* → Sai số dấu phẩy động trong tính toán tiền tệ.
5. *"Nếu giao dịch DB bị rollback mà hệ thống đã lỡ gửi email/SMS báo chuyển thành công thì sao?"* → Trả lời bằng `AFTER_COMMIT` event listener.
6. *"Em bảo mật API tránh user A xem được sao kê của user B bằng cách nào?"* → Trả lời bằng kiểm tra ownership từ JWT subject (chống IDOR) + phân tách Role + tách DTO.
