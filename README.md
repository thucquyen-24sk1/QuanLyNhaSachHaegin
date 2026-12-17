# HỆ THỐNG QUẢN LÝ NHÀ SÁCH HAEGIN (XML & LINQ to XML)

Đồ án môn **Công nghệ XML** xây dựng bằng **C# Windows Forms (.NET 10)**, lưu trữ hoàn toàn trên tệp **XML** và truy vấn/xử lý dữ liệu bằng **LINQ to XML** (`XDocument`, `XElement`, `XAttribute`).

## 1. Tài khoản đăng nhập mẫu
| Vai trò | Tên đăng nhập | Mật khẩu | Quyền hạn |
|---|---|---|---|
| Quản trị viên (`Admin`) | `admin` | `admin123` | Toàn quyền quản lý hệ thống, tài khoản, hủy hóa đơn, sao lưu/khôi phục XML |
| Nhân viên bán hàng (`NhanVien`) | `nv01` | `123456` | Bán hàng, quản lý sách, danh mục, khách hàng, nhập kho, xem báo cáo |
| Nhân viên kho (`NhanVien`) | `nv02` | `123456` | Bán hàng, nhập kho, quản lý sách và khách hàng |

## 2. Hệ thống tệp dữ liệu XML (`HaeginBookstore/Data/`)
- `Sach.xml` — Kho đầu sách (liên kết `maTacGia` → `TacGia.xml`, `maTheLoai` → `TheLoai.xml`, `maNXB` → `NhaXuatBan.xml`).
- `TacGia.xml` — Danh sách tác giả (`maTacGia`, tên, quốc tịch, năm sinh, tiểu sử).
- `TheLoai.xml` — Danh mục thể loại sách (`maTheLoai`, tên thể loại, mô tả, trạng thái).
- `KhachHang.xml` — Khách hàng thành viên (`maKhachHang`, hạng thành viên, điểm tích lũy, tổng chi tiêu).
- `PhieuNhap.xml` — Phiếu nhập kho & chi tiết nhập (`maPhieuNhap`, `maNXB`, `ChiTietPhieuNhap/MucNhap[@maSach]`).
- `HoaDon.xml` — Hóa đơn bán hàng & chi tiết bán (`maHoaDon`, `maKhachHang`, `ChiTietHoaDon/MucBan[@maSach]`).
- `NhaXuatBan.xml` & `TaiKhoan.xml` — Nhà xuất bản và tài khoản nhân viên phân quyền.

Tất cả tệp `Data\*.xml` được cấu hình `CopyToOutputDirectory = PreserveNewest` trong `HaeginBookstore.csproj` để tự động sao chép vào thư mục chạy ứng dụng khi build, đồng thời tự động tạo mới hoặc sao lưu/khôi phục nếu tệp chưa tồn tại hoặc hỏng cú pháp XML.

## 3. Hướng dẫn chạy
1. Mở `QuanLyNhaSachHaegin.sln` bằng **Microsoft Visual Studio** và nhấn `F5` để chạy `HaeginBookstore`.
2. Hoặc chạy bằng dòng lệnh:
   ```powershell
   dotnet run --project HaeginBookstore\HaeginBookstore.csproj
   ```
3. Chạy kiểm thử tự động toàn bộ lớp Service XML & giao diện:
   ```powershell
   dotnet run --project HaeginBookstore.Tests\HaeginBookstore.Tests.csproj
   ```
