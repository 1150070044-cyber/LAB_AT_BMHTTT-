
# LAB 4 - DIFFIE-HELLMAN VÀ TCP SOCKET

**Sinh viên:** Nguyen Quang Tien  
**Mã sinh viên:** 1150070044  
**Lớp:** 11_TTMT

## 1. Giới thiệu

Bài thực hành LAB 4 xây dựng ứng dụng trao đổi khóa Diffie-Hellman và truyền thông tin an toàn thông qua TCP Socket bằng ngôn ngữ Java.

Ứng dụng kết hợp các thuật toán mật mã nhằm thực hiện trao đổi khóa, mã hóa, giải mã và quản lý lịch sử thao tác trên SQL Server.

## 2. Nội dung thực hiện

- Diffie-Hellman: Tạo và trao đổi khóa công khai giữa Alice và Bob.
- Key Derivation: Dẫn xuất khóa đối xứng từ Shared Secret.
- DES: Mã hóa và giải mã dữ liệu.
- AES-GCM: Bảo vệ dữ liệu truyền qua TCP Socket.
- TCP Socket: Thiết lập kết nối giữa Client và Server.
- SQL Server: Lưu trữ và truy vấn lịch sử thao tác.

## 3. Công nghệ sử dụng

- Java JDK 21.
- Apache Maven 3.9.9.
- Visual Studio Code.
- Microsoft SQL Server.
- JDBC Driver 12.8.1.
- Java Swing.
- TCP Socket.

## 4. Cấu trúc dự án

- `src/`: Mã nguồn Java.
- `docs/`: Tài liệu hướng dẫn.
- `03_SQL_SERVER/`: Các file SQL khởi tạo cơ sở dữ liệu và tài khoản.
- `pom.xml`: Cấu hình Maven và thư viện.
- `run-menu.bat`: Khởi chạy giao diện chính.
- `run-server.bat`: Khởi chạy Server.
- `run-client.bat`: Khởi chạy Client.

## 5. Cơ sở dữ liệu

- Database: `LAB4_DHSocket`
- SQL Server: `127.0.0.1`
- TCP Port: `1433`
- SQL User: `lab4_user`
- Bảng lưu lịch sử: `dbo.EventHistory`

Ứng dụng sử dụng JDBC để kết nối SQL Server, ghi nhận và truy vấn lịch sử các thao tác trong quá trình thực hiện bài thực hành.

## 6. Hướng dẫn chạy chương trình

**Bước 1:** Cài đặt JDK và Maven.

**Bước 2:** Mở thư mục dự án bằng Visual Studio Code.

**Bước 3:** Kiểm tra cấu hình kết nối SQL Server.

**Bước 4:** Mở Terminal và chạy lệnh:

```bash
mvn clean compile
```

**Bước 5:** Khởi chạy chương trình bằng file:

```text
run-menu.bat
```

**Bước 6:** Thực hiện kiểm tra các chức năng Diffie-Hellman, mã hóa DES, kết nối TCP Socket, AES-GCM và xem lịch sử SQL Server.

## 7. Kết quả thực hiện

- Biên dịch dự án Maven thành công.
- Kết nối SQL Server thành công.
- Hai bên Alice và Bob tạo được Shared Secret giống nhau.
- Mã hóa và giải mã DES thành công.
- Client và Server trao đổi dữ liệu qua TCP Socket.
- AES-GCM mã hóa và giải mã thông điệp thành công.
- Lịch sử thao tác được ghi nhận vào SQL Server.

## 8. Kết luận

Bài thực hành LAB 4 đã triển khai các kiến thức về trao đổi khóa Diffie-Hellman, mã hóa đối xứng và truyền dữ liệu an toàn qua TCP Socket. Qua đó giúp củng cố kiến thức về mật mã học và kỹ năng xây dựng ứng dụng Java kết nối cơ sở dữ liệu SQL Server.
