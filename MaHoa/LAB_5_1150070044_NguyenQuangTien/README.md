# LAB 5 - HÀM BĂM, CHỨNG CHỈ SỐ VÀ BCRYPT

**Họ tên:** Nguyễn Quang Tiến  
**MSSV:** 1150070044  
**Môn học:** An toàn và bảo mật hệ thống thông tin
**lớp :** 11_TTMT

## Nội dung thực hành
- Bài 5.1: Hàm băm MD5.
- Bài 5.2: SHA-1, SHA-256, SHA-512.
- Bài 5.3: Kiểm tra tính toàn vẹn tệp tin.
- Bài 5.4: Tạo chứng chỉ số X.509.
- Bài 5.5: Băm và xác minh mật khẩu BCrypt.
- Kết nối Microsoft SQL Server, lưu lịch sử thực hành.

## Công nghệ
Java Swing, Maven, SQL Server, JDBC, Bouncy Castle và jBCrypt.

## Hướng dẫn chạy
Mở Terminal tại thư mục chứa pom.xml và chạy:

```powershell
mvn compile exec:java "-Dexec.mainClass=week_05.frm_Menu"
```

Database: `LAB5_HamBam`. Cần chạy các script trong `03_SQL_SERVER` và cấu hình kết nối SQL phù hợp với máy.

## Kết quả
Các chức năng MD5, SHA, File Hash, X.509, BCrypt và SQL Server đã được kiểm thử trong môi trường thực hành.
