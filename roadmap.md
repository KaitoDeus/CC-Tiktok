# Lộ trình (Roadmap) Chuỗi Nội Dung .NET — `@kaitodeus`

> [!NOTE]
> Lộ trình này nối tiếp trực tiếp **Topic 1–20** trong `context.md` (từ C# cơ bản, OOP, LINQ, Async/Await đến **Topic 20: ASP.NET Core Web API đầu tiên**), theo đúng định hướng: **từ tốn, thực chiến, dễ hiểu cho người mới, giữ chuẩn thuật ngữ tiếng Anh**.

---

## Tổng quan các giai đoạn tiếp theo

```mermaid
flowchart LR
    P1["Phase 1–4 (Đã xong)\nTopic 1–20: C# Core → Web API"] --> P5["Phase 5 (Topic 21–26)\nDatabase & API Thực Chiến"]
    P5 --> P6["Phase 6 (Topic 27–32)\nKiến Trúc, Test & Hiệu Năng"]
    P6 --> P7["Phase 7 (Topic 33–38)\nDocker, Cloud & Production"]
```

---

## Phase 5: Database & ASP.NET Core Web API Thực Chiến (Topic 21–26)

Mục tiêu: Hoàn thiện kỹ năng xây dựng một RESTful Web API có database thật, bảo mật, sạch sẽ và sẵn sàng cho dự án thực tế.

| Topic | Chủ đề | Nội dung trọng tâm | Định dạng gợi ý |
|---|---|---|---|
| **Topic 21** | **EF Core & SQL Server (CRUD)** | `DbContext`, `DbSet`, Code-First Migrations, Connection String, 5 API CRUD hoàn chỉnh | Photo Slideshow (12 slides) |
| **Topic 22** | **DTOs & Validation** | Tách Entity vs DTO, tránh lộ dữ liệu nhạy cảm, `Data Annotations` & `FluentValidation` | Photo Slideshow (12 slides) |
| **Topic 23** | **Dependency Injection & Repository/Service Pattern** | `AddScoped` / `AddTransient` / `AddSingleton`, tách Controller mỏng, dễ test | Photo Slideshow (12 slides) |
| **Topic 24** | **Middleware & Global Exception Handling** | Pipeline trong ASP.NET Core, `UseExceptionHandler` / `IExceptionHandler`, `ProblemDetails`, Logging | Photo Slideshow / Video |
| **Topic 25** | **Authentication & Authorization với JWT** | Hash password, tạo & xác thực JWT Bearer Token, `[Authorize]`, Role-based access | Photo Slideshow (12 slides) |
| **Topic 26** | **Pagination, Filtering, Sorting & Caching** | Tối ưu danh sách lớn (`Skip`/`Take`), Query Parameters, `IMemoryCache` & `Redis` cơ bản | Photo Slideshow |

---

## Phase 6: Kiến Trúc, Testing & Hiệu Năng .NET (Topic 27–32)

Mục tiêu: Nâng cấp tư duy từ "code chạy được" lên "code chuẩn kỹ sư Backend .NET".

| Topic | Chủ đề | Nội dung trọng tâm |
|---|---|---|
| **Topic 27** | **Clean Architecture trong .NET** | Chia 4 tầng (`Domain`, `Application`, `Infrastructure`, `API`), Dependency Rule |
| **Topic 28** | **Unit Test & Integration Test** | `xUnit`, `Moq` / `NSubstitute`, test Service và test Endpoint với `WebApplicationFactory` |
| **Topic 29** | **EF Core Performance Tuning** | `AsNoTracking()`, lỗi N+1 Query (`Include`), Split Query, khi nào dùng **Dapper** |
| **Topic 30** | **Minimal APIs vs Controllers** | So sánh cú pháp, hiệu năng, cách tổ chức Minimal API gọn gàng trong .NET hiện đại |
| **Topic 31** | **Real-time & Background Jobs** | `SignalR` (chat/notification real-time), `BackgroundService` (`IHostedService`) & `Hangfire` |
| **Topic 32** | **Bảo mật Web API** | CORS, Rate Limiting tích hợp sẵn trong .NET, HTTPS, User Secrets & Environment Variables |

---

## Phase 7: Docker, Cloud-Native & Production (Topic 33–38)

Mục tiêu: Đưa ứng dụng .NET từ máy cá nhân (`localhost`) lên môi trường chạy thật.

| Topic | Chủ đề | Nội dung trọng tâm |
|---|---|---|
| **Topic 33** | **Docker & Docker Compose cho .NET** | Viết `Dockerfile` multi-stage build nhẹ, chạy Web API + SQL Server bằng `docker-compose.yml` |
| **Topic 34** | **API Documentation & Versioning** | `Scalar` / `Swagger`, API Versioning (`/api/v1/...`), chuẩn hóa Response |
| **Topic 35** | **Message Queue & Event-Driven** | Giao tiếp bất đồng bộ giữa các service với `RabbitMQ` + `MassTransit` |
| **Topic 36** | **.NET Aspire (Cloud-Native)** | Quản lý nhiều service, dashboard telemetry, service discovery chỉ với vài dòng C# |
| **Topic 37** | **CI/CD với GitHub Actions** | Tự động Build → Test → Push Docker Image → Deploy khi push code |
| **Topic 38** | **Mini Capstone Project** | Tổng hợp toàn bộ lộ trình: E-Commerce / Task Manager API từ thiết kế DB đến Deploy |

---

## Gợi ý nhịp độ & định dạng sản xuất

1. **Định dạng chính:** Tiếp tục dùng **Photo Slideshow 12 slides** (như Topic 20) cho các bài lý thuyết + code + kiến trúc — người xem dễ lưu lại (save), dễ đọc code và bảng so sánh hơn video lướt nhanh.
2. **Video ngắn bổ trợ (nếu muốn tăng reach):** Có thể cắt các đoạn demo chạy code thật / debug lỗi kinh điển (30–45s) xen kẽ giữa các Topic lớn.
3. **Chuỗi liên kết (Hook cuối bài):** Cuối mỗi Topic (Slide 12) luôn nhá hàng đúng Topic kế tiếp trong Roadmap để giữ chân người học theo dõi dài hạn.
