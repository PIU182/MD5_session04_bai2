# Bài tập 2 – Quản lý Volumes và Dependency giữa các container (StoreX)

## 1. Mục tiêu

Chạy **Backend (Spring Boot), PostgreSQL và Redis** bằng Docker Compose; đảm bảo Backend chỉ khởi động khi cả PostgreSQL và Redis đã sẵn sàng và dữ liệu PostgreSQL không mất khi xóa rồi tạo lại container.

## 2. Nguyên nhân lỗi và cách khắc phục

- `depends_on` dạng danh sách (`- postgres`, `- redis`) chỉ kiểm soát thứ tự **khởi chạy container**; không đảm bảo PostgreSQL/Redis đã nhận được kết nối. Nếu Backend kết nối ngay, ứng dụng có thể báo `Connection refused`.
- Thêm `healthcheck` cho PostgreSQL bằng `pg_isready -U admin -d storex_db`, cho Redis bằng `redis-cli ping`. Docker sẽ đánh dấu container `healthy` khi lệnh kiểm tra thành công.
- Dùng `depends_on` dạng mở rộng với `condition: service_healthy` để Docker Compose đợi **cả hai service healthy** rồi mới khởi động Backend.
- Mount named volume `postgres_data` vào `/var/lib/postgresql/data` để dữ liệu nằm ngoài vòng đời của container PostgreSQL. Lệnh `docker compose down` thông thường **không xóa volume**; không sử dụng `docker compose down -v` nếu muốn giữ dữ liệu.
- Backend dùng hostname `postgres` và `redis` (tên service trong mạng Compose), **không dùng `localhost`** để kết nối từ container này sang container khác.

## 3. Cấu hình chính

File `docker-compose.yml` chứa ba service:

| Service | Image | Kiểm tra / lưu trữ |
| --- | --- | --- |
| `backend` | `storex-backend:v2` | `depends_on` với `service_healthy` cho PostgreSQL và Redis |
| `postgres` | `postgres:13` | `pg_isready`, lưu dữ liệu trong `postgres_data` |
| `redis` | `redis:alpine` | `redis-cli ping` |

Các biến môi trường Backend đã thiết lập:

```properties
SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/storex_db
SPRING_DATASOURCE_USERNAME=admin
SPRING_DATASOURCE_PASSWORD=admin
SPRING_DATA_REDIS_HOST=redis
SPRING_DATA_REDIS_PORT=6379
```

> **Lưu ý:** Cần có image `storex-backend:v2` trên máy hoặc trên registry mà Docker truy cập được. Các biến `SPRING_DATA_REDIS_*` là cách cấu hình của các phiên bản Spring Boot hiện đại; nếu mã nguồn dự án dùng tên biến Redis khác thì điều chỉnh cho phù hợp. Bài tập dùng mật khẩu đơn giản `admin` để thử nghiệm, không nên dùng trong môi trường thật.

## 4. Hướng dẫn chạy và kiểm tra

Đặt `docker-compose.yml` cùng thư mục với tài liệu này, mở Ubuntu WSL/Terminal tại thư mục đó:

```bash
# Kiểm tra cú pháp và nội dung cấu hình
docker compose config

# Khởi chạy các service
docker compose up -d

# Kiểm tra PostgreSQL/Redis đã healthy và Backend đã chạy
docker compose ps

# Theo dõi log Backend để kiểm tra kết nối
docker compose logs --tail=100 backend
```

Dấu hiệu mong đợi: `postgres` và `redis` hiện trạng thái `(healthy)`, Backend có trạng thái `Up`, và log ứng dụng không còn lỗi kết nối. Nếu Backend sử dụng HikariCP, có thể xuất hiện `HikariPool-1 - Start completed.`.

### Kiểm tra dữ liệu PostgreSQL còn sau khi down/up

**Bước 1 – Tạo bảng và thêm dữ liệu thử:**

```bash
docker compose exec -T postgres psql -U admin -d storex_db -c \
  "CREATE TABLE IF NOT EXISTS volume_test (id INT PRIMARY KEY, note TEXT);"
docker compose exec -T postgres psql -U admin -d storex_db -c \
  "INSERT INTO volume_test (id, note) VALUES (1, 'persisted') ON CONFLICT (id) DO UPDATE SET note = EXCLUDED.note;"
```

**Bước 2 – Xóa container rồi khởi chạy lại (giữ nguyên volume):**

```bash
docker compose down
docker compose up -d
```

**Bước 3 – Truy vấn lại:**

```bash
docker compose exec -T postgres psql -U admin -d storex_db -c \
  "SELECT * FROM volume_test;"
```

**Kết quả mong đợi:** Vẫn xuất hiện dòng `1 | persisted`. Điều này cho thấy volume PostgreSQL còn nguyên dù container đã được tạo lại.

> **Cẩn thận:** `docker compose down -v` sẽ xóa cả named volume do Compose quản lý, khiến dữ liệu thử nghiệm bị mất. `service_healthy` chỉ kiểm soát lúc khởi động, **không tự động khởi động lại Backend** nếu database bị lỗi sau đó; ứng dụng thực tế vẫn cần retry/reconnect.

## 5. Cấu trúc nộp bài

```text
exercise_02/
├── docker-compose.yml
└── README.md
```

Đưa cả hai file lên Git repository. `README.md` là tài liệu giải thích cơ chế healthcheck và hướng dẫn xác minh dữ liệu còn sau khi `down`/`up`, đáp ứng yêu cầu nộp bài.
