![Mì 3AE – Đặt mì Quảng trực tuyến](docs/assets/banner.png)

# Mì 3AE

**Website đặt món mì Quảng cho đồ án môn Lập trình Web.** Khách có thể xem thực đơn, thêm món vào giỏ và theo dõi đơn hàng. Quản trị viên quản lý món ăn, danh mục và trạng thái đơn trong khu vực quản trị.

**ASP.NET Core MVC · .NET 10 · Razor · Entity Framework Core · SQLite**

[Chạy trên máy](#chạy-trên-máy) · [Chức năng](#chức-năng) · [Dùng thử](#dùng-thử) · [Cấu trúc mã nguồn](#cấu-trúc-mã-nguồn)

## Chức năng

| Phân hệ | Thao tác |
| --- | --- |
| Thực đơn | Duyệt món theo danh mục, xem hình ảnh, giá và chi tiết món. |
| Đặt món | Thêm món vào giỏ, đổi số lượng, nhập thông tin giao hàng và đặt đơn. |
| Tài khoản | Đăng ký, đăng nhập và quản lý thông tin cá nhân với ASP.NET Core Identity. |
| Đơn hàng | Xem lịch sử, chi tiết, trạng thái và thông báo đơn hàng. |
| Quản trị | Quản lý món, danh mục và cập nhật trạng thái đơn qua khu vực Admin. |
| Tích hợp | API sản phẩm, API tính phí giao hàng, VietQR và trợ lý trò chuyện. |

## Chạy trên máy

Cần **.NET 10 SDK**. Từ terminal, chạy các lệnh sau:

```bash
git clone https://github.com/trinhvietmyx/Lap-Trinh-Web.git
cd Lap-Trinh-Web
dotnet run --project GIUA_KY_WEB_3AE.csproj --launch-profile http -- --ConnectionStrings:DefaultConnection="Data Source=mi3ae-local.db" --Authentication:Google:ClientId=local-demo --Authentication:Google:ClientSecret=local-demo --Authentication:Facebook:AppId=local-demo --Authentication:Facebook:AppSecret=local-demo
```

Mở [trang chủ](http://localhost:5162) hoặc gọi [API danh sách món](http://localhost:5162/api/products). Swagger UI có trong môi trường phát triển, nhưng tài liệu OpenAPI hiện trả lỗi do tuyến `GET api/ProductApi` bị trùng.

Lệnh trên dùng tệp SQLite thử nghiệm `mi3ae-local.db`. Khi khởi động lần đầu, ứng dụng áp dụng migrations và nạp danh mục, món ăn cùng tài khoản quản trị mẫu. Tệp `mi3ae.db` là cơ sở dữ liệu mặc định đi kèm repo.

Các giá trị `local-demo` giúp ứng dụng khởi động với cấu hình OAuth hợp lệ về định dạng. Để dùng nút đăng nhập Google hoặc Facebook, cung cấp thông tin xác thực của ứng dụng OAuth và bỏ các đối số `local-demo`.

## Dùng thử

1. **Xem thực đơn.** Từ trang chủ, mở chi tiết một món và thêm vào giỏ.
2. **Đặt món.** Đăng ký tài khoản hoặc đăng nhập, rồi vào giỏ hàng để nhập thông tin giao hàng và đặt đơn.
3. **Xem lại đơn.** Mở lịch sử đơn hàng để xem món đã đặt và trạng thái.
4. **Thử khu vực quản trị.** Dùng tài khoản mẫu do [`DbInitializer`](Data/DbInitializer.cs) tạo trong cơ sở dữ liệu thử nghiệm, rồi mở [trang quản lý món](http://localhost:5162/Admin/Product) hoặc [trang quản lý đơn](http://localhost:5162/Admin/Order/Manage).

## Cấu hình tích hợp

Luồng chạy cục bộ ở trên dùng SQLite và tài khoản đăng ký trực tiếp. Cấu hình thêm các dịch vụ sau khi cần thử từng tính năng.

| Tính năng | Nhóm cấu hình |
| --- | --- |
| Đăng nhập Google hoặc Facebook | `Authentication:Google`, `Authentication:Facebook` |
| Gửi email qua Gmail | `EmailSettings` |
| Mã QR chuyển khoản | `VietQR` |
| Trợ lý trò chuyện qua Groq | `Groq:ApiKey` |

Đặt thông tin xác thực vào biến môi trường hoặc .NET User Secrets trên máy phát triển.

## Cấu trúc mã nguồn

| Đường dẫn | Nội dung |
| --- | --- |
| [`Controllers/`](Controllers/) và [`Views/`](Views/) | Luồng khách hàng, API và giao diện Razor. |
| [`Areas/Admin/`](Areas/Admin/) | Controller và giao diện quản trị món, danh mục và đơn hàng. |
| [`Models/`](Models/), [`Data/`](Data/) và [`Migrations/`](Migrations/) | Mô hình, DbContext, dữ liệu mẫu và lịch sử thay đổi schema. |
| [`Repositories/`](Repositories/) | Truy vấn món ăn và danh mục. |
| [`Services/`](Services/) | Gửi email, thông báo và dịch vụ hỗ trợ. |
| [`wwwroot/`](wwwroot/) | CSS, JavaScript, ảnh và tài nguyên tĩnh. |
| [`Program.cs`](Program.cs) | Cấu hình dịch vụ, xác thực, session và định tuyến. |
