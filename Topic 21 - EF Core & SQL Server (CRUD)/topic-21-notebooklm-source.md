# Topic 21: Entity Framework Core & SQL Server — Xây Dựng CRUD API Hoàn Chỉnh

Tài liệu nguồn chuẩn hóa để đưa vào NotebookLM tạo 11 slide nội dung (Slide 2 → Slide 12) theo phong cách Light-Mode sạch, tối giản, dễ đọc cho người mới học .NET.

---

## Slide 2: Entity Framework Core (EF Core) là gì?
- **Khái niệm:** Entity Framework Core (EF Core) là một ORM (Object-Relational Mapper) chính chủ từ Microsoft dành cho .NET.
- **Vai trò:** Giúp lập trình viên thao tác với cơ sở dữ liệu (như SQL Server) trực tiếp bằng code C# và LINQ thay vì phải tự viết hàng loạt câu lệnh SQL thủ công.
- **Sơ đồ minh họa (Trái → Phải):** `C# Object (Product)` → `EF Core (Dịch tự động)` → `SQL Table (Products)`.
- **Điểm nhấn:** Bạn viết code C#, EF Core tự dịch sang T-SQL tối ưu để gửi xuống SQL Server.

## Slide 3: 3 mảnh ghép cốt lõi của EF Core
1. **Entity (Model):** Là một class C# đại diện cho 1 bảng (Table) trong database; mỗi thuộc tính (property) tương ứng với 1 cột.
2. **DbContext:** Đóng vai trò "cầu nối" quản lý phiên làm việc, kết nối database và theo dõi mọi thay đổi dữ liệu.
3. **DbSet<T>:** Đại diện cho tập hợp các dòng dữ liệu của một bảng, cho phép sử dụng LINQ để truy vấn, thêm, sửa, xóa.

## Slide 4: Code-First vs Database-First — Chọn hướng nào?
| Tiêu chí | Code-First (Khuyên dùng) | Database-First |
|---|---|---|
| Cách thực hiện | Viết C# Class trước → tự sinh bảng SQL | Tạo bảng SQL trước → sinh ngược C# Class |
| Quản lý thay đổi | Dễ dàng đồng bộ qua Migrations trên Git | Khó đồng bộ hơn khi làm việc nhóm |
| Phù hợp với | Dự án mới, người mới học Web API | Hệ thống cũ đã có sẵn database phức tạp |

## Slide 5: Bước 1 — Cài đặt NuGet Packages & Connection String
- **2 NuGet Packages cần thiết:**
  - `Microsoft.EntityFrameworkCore.SqlServer`
  - `Microsoft.EntityFrameworkCore.Tools`
- **Cấu hình chuỗi kết nối trong `appsettings.json`:**
  `"ConnectionStrings": { "DefaultConnection": "Server=localhost;Database=ShopDb;Trusted_Connection=True;TrustServerCertificate=True;" }`

## Slide 6: Bước 2 — Tạo Entity, DbContext & Đăng ký DI
- **Định nghĩa Model `Product`:** gồm `Id` (int), `Name` (string), `Price` (decimal).
- **Tạo `AppDbContext` kế thừa `DbContext`:** khai báo `DbSet<Product> Products`.
- **Đăng ký trong `Program.cs`:** gọi `builder.Services.AddDbContext<AppDbContext>(options => options.UseSqlServer(...))` để hệ thống Dependency Injection tự động cấp phát `AppDbContext` cho Controller.

## Slide 7: Bước 3 — Migrations: Biến C# Class thành Bảng SQL
- **Lệnh 1 (`dotnet ef migrations add InitialCreate`):** Tạo bản thiết kế (snapshot) mô tả các thay đổi cấu trúc bảng.
- **Lệnh 2 (`dotnet ef database update`):** Thực thi bản thiết kế đó để tạo hoặc cập nhật bảng thật trong SQL Server.
- **Lưu ý quan trọng:** Mỗi lần chỉnh sửa Model (thêm cột, đổi kiểu dữ liệu), chỉ cần tạo Migration mới và Update Database mà không làm mất dữ liệu cũ.

## Slide 8: Bước 4 — Triển khai 5 API CRUD & Kiểm thử trên Swagger UI
- **Create (`POST /api/products`):** `_context.Products.Add(product); await _context.SaveChangesAsync();`
- **Read All (`GET /api/products`):** `await _context.Products.AsNoTracking().ToListAsync();`
- **Read One (`GET /api/products/{id}`):** `await _context.Products.FindAsync(id);`
- **Update (`PUT /api/products/{id}`):** Cập nhật giá trị mới và gọi `await _context.SaveChangesAsync();`
- **Delete (`DELETE /api/products/{id}`):** `_context.Products.Remove(product); await _context.SaveChangesAsync();`
- **Kiểm thử:** Chạy trực tiếp trên Swagger UI và mở SQL Server (SSMS / Azure Data Studio) để kiểm tra dữ liệu lưu thật.

## Slide 9: 3 Best Practices giúp API chạy mượt với EF Core
1. **Luôn dùng `Async` (`ToListAsync`, `FirstOrDefaultAsync`, `SaveChangesAsync`):** Tránh nghẽn luồng (thread blocking) khi có nhiều request cùng lúc.
2. **Thêm `.AsNoTracking()` cho các API chỉ đọc (`GET`):** Giảm tiêu tốn RAM và tăng tốc độ truy vấn vì EF Core không cần theo dõi thay đổi của object.
3. **Kiểm tra `null` trước khi Update/Delete:** Trả về `NotFound()` (HTTP 404) rõ ràng thay vì để ứng dụng văng lỗi `NullReferenceException`.

## Slide 10: 3 lỗi "kinh điển" người mới hay gặp
1. **Quên gọi `SaveChangesAsync()`:** Code chạy không báo lỗi nhưng mở SQL Server lên hoàn toàn không thấy dữ liệu được lưu.
2. **Lỗi SSL Certificate trên SQL Server mới:** Thiếu `TrustServerCertificate=True;` trong Connection String khi kết nối ở môi trường local.
3. **Trả thẳng `Entity` ra ngoài API:** Dễ làm lộ các cột dữ liệu nhạy cảm hoặc gây lỗi vòng lặp JSON khi bảng có quan hệ.

## Slide 11: Tổng kết quy trình Topic 21
- **Quy trình 4 bước chuẩn:**
  1. Cài EF Core & cấu hình `ConnectionString`
  2. Tạo `Entity` & `DbContext` (đăng ký vào `Program.cs`)
  3. Chạy `Migrations` (`add` → `update`)
  4. Viết CRUD Controller với `Async` & `SaveChangesAsync()`

## Slide 12: Hẹn gặp ở Topic 22 — DTOs & Validation
- **Câu hỏi mở:** API đã kết nối và lưu được dữ liệu vào SQL Server, nhưng cho người dùng gửi và nhận trực tiếp Entity Model có thực sự an toàn?
- **Chủ đề tiếp theo (Topic 22):** **DTOs & Validation trong ASP.NET Core Web API** — Tách dữ liệu vào/ra chuẩn chỉnh và chặn dữ liệu rác ngay từ cửa!
