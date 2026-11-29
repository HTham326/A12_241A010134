# LAB A12 – SQLITE: TẠO CSDL, THÊM VÀ TRUY VẤN DỮ LIỆU

## 1. Thông tin bài thực hành

| Thông tin | Nội dung |
|---|---|
| Môn học | INT4211 – Lập trình trên các thiết bị di động |
| Bài thực hành | Lab A12 – SQLite |
| Tên đề tài | Ứng dụng Quản lý sinh viên |
| Mã sinh viên | 241A010134 |
| Nền tảng | Android |
| Ngôn ngữ lập trình | Java |
| Giao diện | XML |
| Cơ sở dữ liệu | SQLite |
| IDE | Android Studio |

## 2. Giới thiệu dự án

Ứng dụng Quản lý sinh viên được xây dựng nhằm thực hành kiến thức về cơ sở dữ liệu SQLite trong lập trình Android.

Ứng dụng cho phép người dùng nhập thông tin sinh viên, lưu dữ liệu vào SQLite, hiển thị danh sách sinh viên và thực hiện các chức năng thống kê cơ bản.

Dữ liệu được lưu trữ trực tiếp trên thiết bị bằng SQLite, do đó vẫn được bảo toàn khi người dùng đóng hoàn toàn ứng dụng và mở lại.

Bên cạnh các chức năng chính, dự án còn mở rộng thêm hai chức năng nâng cao sử dụng SharedPreferences và các hàm thống kê SQL.

## 3. Chức năng chính

### 3.1. Quản lý cơ sở dữ liệu SQLite

- Khởi tạo cơ sở dữ liệu `quanlysv.db`.
- Tạo bảng `sinh_vien` bằng câu lệnh `CREATE TABLE`.
- Sử dụng `SQLiteOpenHelper` để quản lý cơ sở dữ liệu.
- Quản lý phiên bản cơ sở dữ liệu bằng `DB_VERSION`.
- Khai báo các ràng buộc `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `DEFAULT`.
- Tạo dữ liệu mẫu khi khởi tạo cơ sở dữ liệu lần đầu.

### 3.2. Thêm sinh viên

Cho phép nhập các thông tin:

- Mã sinh viên (MSSV).
- Họ và tên.
- Lớp.
- Điểm.

Các chức năng xử lý:

- Kiểm tra MSSV phải có đúng 10 chữ số.
- Kiểm tra họ tên không được để trống.
- Kiểm tra điểm phải là số.
- Kiểm tra điểm nằm trong khoảng từ 0 đến 10.
- Phát hiện MSSV bị trùng thông qua ràng buộc UNIQUE.
- Thông báo kết quả thêm dữ liệu cho người dùng.

### 3.3. Hiển thị danh sách sinh viên

- Truy vấn dữ liệu từ SQLite.
- Hiển thị danh sách bằng RecyclerView.
- Sắp xếp danh sách theo họ tên tăng dần.
- Tự động tải lại danh sách sau khi thêm sinh viên.

### 3.4. Thống kê sinh viên

Ứng dụng hỗ trợ các thông tin thống kê:

- Tổng số sinh viên.
- Điểm trung bình của lớp.

## 4. Chức năng nâng cao

### NC1 – Lưu tên lớp mặc định bằng SharedPreferences

- Sử dụng SharedPreferences để lưu tên lớp mặc định.
- Tự động đọc và hiển thị tên lớp đã lưu khi mở ứng dụng.
- Cập nhật tên lớp mặc định sau khi thêm sinh viên thành công.
- Dữ liệu cài đặt vẫn được giữ lại sau khi đóng ứng dụng.

### NC2 – Bổ sung thống kê sinh viên

Mở rộng chức năng thống kê bằng hai chỉ số:

- Số sinh viên đạt: Đếm sinh viên có điểm lớn hơn hoặc bằng 5 bằng SQL COUNT(*).
- Điểm cao nhất: Xác định điểm số lớn nhất bằng SQL MAX(diem).

Các chỉ số được tự động cập nhật sau khi thêm sinh viên.

## 5. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| Java | Xây dựng logic ứng dụng |
| XML | Thiết kế giao diện |
| SQLite | Lưu trữ dữ liệu sinh viên |
| SQLiteOpenHelper | Quản lý cơ sở dữ liệu |
| ContentValues | Đóng gói dữ liệu khi thêm bản ghi |
| Cursor | Đọc kết quả truy vấn |
| RecyclerView | Hiển thị danh sách sinh viên |
| SharedPreferences | Lưu tên lớp mặc định |
| Android Studio | Môi trường phát triển |

## 6. Cấu trúc dự án

```text
A12_241A010134/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── vn/edu/vhu/ltdd/a12sqlite/
│           │       ├── MainActivity.java
│           │       ├── SinhVien.java
│           │       ├── SinhVienDao.java
│           │       ├── SinhVienAdapter.java
│           │       └── DbHelper.java
│           │
│           ├── res/
│           │   ├── layout/
│           │   │   ├── activity_main.xml
│           │   │   └── item_sinh_vien.xml
│           │   │
│           │   └── values/
│           │       └── strings.xml
│           │
│           └── AndroidManifest.xml
│
├── gradle/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
├── README.md
└── .gitignore
```

## 7. Cấu trúc cơ sở dữ liệu

### Bảng sinh_vien

| Tên cột | Kiểu dữ liệu | Ràng buộc |
|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| ma_sv | TEXT | NOT NULL, UNIQUE |
| ho_ten | TEXT | NOT NULL |
| lop | TEXT | NULL |
| diem | REAL | DEFAULT 0 |

### Một số câu truy vấn sử dụng

Đếm tổng số sinh viên:

```sql
SELECT COUNT(*) FROM sinh_vien;
```

Tính điểm trung bình:

```sql
SELECT AVG(diem) FROM sinh_vien;
```

Đếm sinh viên đạt:

```sql
SELECT COUNT(*)
FROM sinh_vien
WHERE diem >= 5;
```

Tìm điểm cao nhất:

```sql
SELECT MAX(diem)
FROM sinh_vien;
```

Lọc sinh viên có điểm từ 8 trở lên:

```sql
SELECT *
FROM sinh_vien
WHERE diem >= 8;
```

## 8. Hướng dẫn cài đặt và chạy ứng dụng

### Yêu cầu môi trường

- Android Studio.
- Android SDK.
- Java Development Kit tương thích với cấu hình Gradle của dự án.
- Android Emulator hoặc thiết bị Android thật.

### Các bước thực hiện

**Bước 1:** Clone repository:

```bash
git clone https://github.com/HTham326/A12_241A010134.git
```

**Bước 2:** Mở dự án bằng Android Studio.

**Bước 3:** Chờ Gradle Sync hoàn tất.

**Bước 4:** Khởi động Android Emulator hoặc kết nối thiết bị Android.

**Bước 5:** Nhấn Run để cài đặt và chạy ứng dụng.

**Bước 6:** Thực hiện nhập thông tin sinh viên và kiểm tra kết quả lưu trữ.

## 9. Kiểm thử ứng dụng

Các trường hợp kiểm thử chính:

| STT | Kịch bản | Kết quả mong đợi |
|---|---|---|
| 1 | Mở ứng dụng lần đầu | Hiển thị 3 sinh viên mẫu |
| 2 | Thêm sinh viên hợp lệ | Thêm thành công, danh sách cập nhật |
| 3 | Đóng và mở lại ứng dụng | Dữ liệu vẫn còn |
| 4 | Thêm MSSV bị trùng | Hiển thị thông báo lỗi |
| 5 | Nhập điểm lớn hơn 10 | Không cho phép thêm |
| 6 | Nhập điểm không phải số | Hiển thị thông báo lỗi, không crash |
| 7 | Kiểm tra bằng Database Inspector | Dữ liệu trong SQLite chính xác |
| 8 | Thêm nhiều sinh viên | Thống kê được cập nhật chính xác |

## 10. Kiến thức đạt được

Sau khi hoàn thành bài thực hành, có thể:

- Hiểu cách sử dụng SQLite trong Android.
- Tạo và quản lý cơ sở dữ liệu bằng SQLiteOpenHelper.
- Thiết kế bảng với các ràng buộc dữ liệu.
- Thêm dữ liệu bằng ContentValues và insert().
- Truy vấn dữ liệu bằng query() và rawQuery().
- Sử dụng Cursor để đọc kết quả truy vấn.
- Tổ chức mã nguồn theo mô hình DAO.
- Quản lý dữ liệu cài đặt bằng SharedPreferences.
- Sử dụng các hàm tổng hợp SQL để thống kê.
- Kiểm tra dữ liệu bằng Database Inspector.

## 11. Tác giả

- Họ và tên: Nguyễn Thị Hồng Thắm
- MSSV: 241A010134
- Môn học: INT4211 – Lập trình trên các thiết bị di động

---

**LAB A12 – SQLITE: TẠO CSDL, THÊM VÀ TRUY VẤN DỮ LIỆU**  
*Android Development | Java | SQLite | SharedPreferences*