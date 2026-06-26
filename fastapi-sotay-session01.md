# Sổ tay học FastAPI — Session 01: Course Orientation

> Cập nhật: Session 1 | Trạng thái: Hoàn thành
> Cách dùng: Mở bằng VS Code, cài extension **Markdown Preview Enhanced** để đọc đẹp hơn

---

## Bức tranh toàn cảnh

Môn học này đi từ **nền tảng → database → bảo mật**, kết thúc bằng một hệ thống quản lý sinh viên thực tế chạy được hoàn toàn.

```
Giai đoạn 1             Giai đoạn 2           Giai đoạn 3
FastAPI + Pydantic    → Database + ORM      → Bảo mật & Auth
Routing, Validation     SQLAlchemy, Index     JWT, RBAC, Rate limit
Type hint, DI           Migration, Pool       Phân quyền endpoint
```

---

## Khái niệm cốt lõi Session 1

### 1. Monolithic vs Microservice

| | Monolithic | Microservice |
|---|---|---|
| Cấu trúc | Một khối duy nhất | Nhiều service độc lập |
| Triển khai | Deploy toàn bộ | Deploy từng service |
| Scale | Scale cả ứng dụng | Scale từng phần |
| Độ phức tạp | Đơn giản ban đầu | Phức tạp hơn khi bắt đầu |
| Phù hợp | Project nhỏ, team nhỏ | Project lớn, cần linh hoạt |

**Tại sao chuyển từ Monolithic → Microservice?**
- Khi ứng dụng lớn, một phần thay đổi phải deploy lại toàn bộ → rủi ro cao
- Microservice cho phép mỗi team phụ trách một service riêng
- Scale chỉ phần cần thiết (ví dụ: chỉ scale service thanh toán vào cuối tháng)

### 2. Đồng bộ (Sync) vs Bất đồng bộ (Async)

```python
# Đồng bộ — chờ từng bước
def lay_du_lieu():
    ket_qua = query_database()   # dừng ở đây chờ DB xong
    return ket_qua               # rồi mới chạy tiếp

# Bất đồng bộ — không chờ, làm việc khác trong khi chờ
async def lay_du_lieu():
    ket_qua = await query_database()  # nhường luồng cho task khác
    return ket_qua
```

**Tại sao Async quan trọng trong Microservice?**
- Nhiều service gọi nhau qua mạng → mỗi lần gọi có độ trễ
- Async cho phép xử lý hàng nghìn request đồng thời mà không cần nhiều thread
- FastAPI được xây dựng trên nền `asyncio` — hỗ trợ async sẵn có

---

## Lộ trình học chi tiết

### Giai đoạn 1 — Nền tảng FastAPI & Pydantic
- **Routing**: Định nghĩa URL → hàm xử lý (`@app.get("/students")`)
- **Validation**: Kiểm tra dữ liệu đầu vào tự động bằng Pydantic
- **Serialization**: Chuyển đổi Python object ↔ JSON
- **Dependency Injection (DI)**: Tái sử dụng logic (auth, DB session) không lặp code
- **Type hint**: Khai báo kiểu dữ liệu để code an toàn và có autocomplete

### Giai đoạn 2 — Database
- **SQLAlchemy**: ORM — viết Python thay vì SQL thuần
- **Connection pool**: Quản lý kết nối DB hiệu quả
- **Migration**: Thay đổi schema DB có kiểm soát (dùng Alembic)
- **Indexing**: Tăng tốc truy vấn trên cột hay tìm kiếm

### Giai đoạn 3 — Bảo mật
- **JWT (JSON Web Token)**: Xác thực người dùng không cần session
- **RBAC**: Phân quyền theo vai trò (Giảng viên / Sinh viên)
- **Rate limiting**: Giới hạn số request để chống spam/tấn công

---

## Yêu cầu tiên quyết

### Python core cần nắm
```python
# List
sinh_vien = ["An", "Bình", "Cường"]
sinh_vien.append("Dung")

# Dict
sv = {"ten": "An", "diem": 8.5, "lop": "CNTT01"}
print(sv["ten"])   # "An"

# Set
ma_so = {1001, 1002, 1003}

# OOP cơ bản
class SinhVien:
    def __init__(self, ten, diem):
        self.ten = ten
        self.diem = diem

    def xep_loai(self):
        return "Giỏi" if self.diem >= 8.0 else "Khá"
```

### Web cơ bản cần nắm
| HTTP Method | Dùng để làm gì |
|---|---|
| GET | Lấy dữ liệu |
| POST | Tạo mới |
| PUT / PATCH | Cập nhật |
| DELETE | Xoá |

**Status code quan trọng:**
- `200 OK` — thành công
- `201 Created` — tạo mới thành công
- `400 Bad Request` — dữ liệu gửi lên sai
- `401 Unauthorized` — chưa đăng nhập
- `403 Forbidden` — không có quyền
- `404 Not Found` — không tìm thấy
- `500 Internal Server Error` — lỗi server

### SQL cơ bản cần nắm
```sql
-- Lấy dữ liệu
SELECT * FROM sinh_vien WHERE diem > 8.0;

-- JOIN hai bảng
SELECT sv.ten, l.ten_lop
FROM sinh_vien sv
JOIN lop l ON sv.lop_id = l.id;

-- Index giúp tìm kiếm nhanh hơn
CREATE INDEX idx_ten ON sinh_vien(ten);
```

---

## Dự án cuối khoá — Hệ thống quản lý sinh viên

### Kiến trúc tổng thể
```
Client (Swagger UI / Postman)
        ↓
FastAPI (Router → Controller → Service)
        ↓
SQLAlchemy ORM
        ↓
MySQL Database
```

### Tính năng sẽ xây dựng
- [ ] CRUD Sinh viên (tạo, đọc, cập nhật, xoá)
- [ ] CRUD Lớp học
- [ ] Quản lý Điểm
- [ ] Tìm kiếm & Phân trang
- [ ] Đăng nhập / JWT token
- [ ] Phân quyền Giảng viên / Sinh viên (RBAC)
- [ ] Swagger UI tự động

---

## Phương pháp học (áp dụng từ Session 2)

```
Mỗi buổi học = Learn (20%) + Apply (60%) + Fill gaps (20%)
                  ↓               ↓               ↓
              Đọc/nghe        Code ngay       Bổ sung khi
              concept         ít nhất         gặp lỗi thực tế
                              1 endpoint
```

**Cam kết:** Mỗi session phải có ít nhất 1 đoạn code chạy được + giải thích lại bằng lời của mình.

---

## Môi trường làm việc

```bash
# Cấu trúc thư mục project
fastapi-hoc/
├── venv/              # môi trường ảo (không commit lên git)
├── main.py            # file chính
├── requirements.txt   # danh sách thư viện
└── .gitignore

# Kích hoạt môi trường (Windows)
venv\Scripts\activate

# Cài thư viện
pip install fastapi uvicorn

# Chạy server
uvicorn main:app --reload
# → http://localhost:8000/docs  (Swagger UI)
# → http://localhost:8000       (API)
```

---

## Ghi chú cá nhân

> Dùng phần này để ghi lại những điều bạn tự rút ra sau mỗi session

**Session 1:**
- Hiểu được: Monolithic vs Microservice, tầm quan trọng của async, lộ trình 3 giai đoạn
- Cần ôn lại: Python OOP, SQL JOIN
- Câu hỏi còn đó:

---

## Checklist trước khi sang Session 2

- [ ] Đã cài Python 3.11+ và VS Code
- [ ] Đã cài extension Python (Microsoft) trên VS Code
- [ ] Đã tạo virtual environment (`venv`)
- [ ] Đã cài `fastapi` và `uvicorn`
- [ ] Đã chạy được `Hello World` endpoint đầu tiên
- [ ] Đã mở được Swagger UI tại `localhost:8000/docs`
