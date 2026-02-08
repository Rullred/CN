# 📚 Hướng Dẫn Credentials Cho Tính Năng TKB (Thời Khóa Biểu)

## 🔑 Credentials Được Sử Dụng

Tính năng TKB (Thời Khóa Biểu) lấy **username và password từ bảng `school_credentials`** trong database.

## 📊 Cách Hoạt Động

### 1. Lưu Trữ Credentials
- **Bảng database**: `school_credentials` (trong Spring Boot)
- **Mã hóa**: Username và password được mã hóa AES-256 trước khi lưu
- **Giải mã**: Khi sử dụng, hệ thống tự động giải mã

### 2. Tìm Kiếm Credentials TVU
Hệ thống tìm credential TVU dựa trên các tiêu chí sau:

```python
# File: agent_features.py -> get_tvu_credential()

is_tvu = (
    'tvu' in service_name or 
    'tvu' in service_url or 
    'ttsv.tvu' in service_url or
    'ttsv' in service_url or
    # Hoặc là EDUCATION credential với purpose về TKB
    (category == 'EDUCATION' and 
     ('thời khóa biểu' in purpose or 'tkb' in purpose or 'lịch học' in purpose))
)
```

### 3. Các Trường Quan Trọng

| Trường | Mô Tả | Ví Dụ |
|--------|-------|-------|
| `serviceName` | Tên dịch vụ | "TVU Portal", "Trang sinh viên TVU" |
| `serviceUrl` | URL dịch vụ | "https://ttsv.tvu.edu.vn" |
| `category` | Loại credential | "EDUCATION" |
| `purpose` | Mục đích sử dụng | "Thời khóa biểu", "TKB", "Lịch học" |
| `username` | MSSV sinh viên | "2154810xxx" (mã hóa) |
| `password` | Mật khẩu | "xxxxxx" (mã hóa) |

## 🔄 Luồng Xử Lý

### Khi User Hỏi Về TKB:

```
1. User: "Hôm nay tôi học gì?"
   ↓
2. Backend nhận request với JWT token
   ↓
3. Gọi agent_features.get_schedule(token, message)
   ↓
4. Lấy credential từ database:
   - Gọi get_tvu_credential(token)
   - API: GET /api/credentials (với Authorization header)
   - Tìm credential có serviceName/serviceUrl chứa "tvu"
   - Hoặc category="EDUCATION" + purpose chứa "tkb"
   ↓
5. Giải mã credential:
   - API: GET /api/credentials/{id}?decrypt=true
   - Trả về username và password đã giải mã
   ↓
6. Đăng nhập TVU Portal:
   - TVUScraper.login(username, password)
   - URL: https://ttsv.tvu.edu.vn/api/pn-signin
   ↓
7. Lấy TKB:
   - scraper.get_schedule()
   - API TVU: /dkmh/api/sch/w-locdstkbtuanusertheohocky
   ↓
8. Trả kết quả cho user
```

## 📝 API Endpoints Liên Quan

### Spring Boot APIs:

1. **Lấy danh sách credentials**
   ```
   GET /api/credentials
   Headers: Authorization: Bearer {token}
   ```

2. **Lấy credential đã giải mã**
   ```
   GET /api/credentials/{id}?decrypt=true
   Headers: Authorization: Bearer {token}
   ```

3. **Lấy credentials theo user_id**
   ```
   GET /api/credentials/user/{userId}
   ```

4. **Giải mã credential**
   ```
   GET /api/credentials/{id}/decrypt
   ```

### Python Service APIs:

1. **Lấy TKB**
   ```
   POST /api/schedule
   Body: {
     "message": "Hôm nay tôi học gì?",
     "force_sync": false
   }
   Headers: Authorization: Bearer {token}
   ```

2. **Sync TKB từ trường**
   ```
   POST /api/sync-schedule
   Headers: Authorization: Bearer {token}
   ```

## 🔐 Mã Hóa & Bảo Mật

### Encryption Key
- **File**: `backend/PythonService/.env`
- **Key**: `ENCRYPTION_KEY=1yNQD6TQJDYJg_4uH-oZfFCM39rx-z5tCV20vVaXvSU=`
- **Algorithm**: AES-256 (Fernet)

### Cách Tạo Key Mới:
```python
from cryptography.fernet import Fernet
print(Fernet.generate_key().decode())
```

### Mã Hóa Credentials:
```python
# File: school_credentials_encryption.py

def encrypt_credentials(username: str, password: str) -> tuple:
    """
    Encrypt username and password
    Returns: (encrypted_username, encrypted_password)
    """
    cipher = Fernet(ENCRYPTION_KEY.encode())
    enc_user = cipher.encrypt(username.encode()).decode()
    enc_pass = cipher.encrypt(password.encode()).decode()
    return enc_user, enc_pass
```

### Giải Mã Credentials:
```python
def decrypt_credentials(encrypted_username: str, encrypted_password: str) -> tuple:
    """
    Decrypt username and password
    Returns: (username, password)
    """
    cipher = Fernet(ENCRYPTION_KEY.encode())
    username = cipher.decrypt(encrypted_username.encode()).decode()
    password = cipher.decrypt(encrypted_password.encode()).decode()
    return username, password
```

## 🎯 Ví Dụ Thực Tế

### 1. Thêm Credential TVU Qua API:

```bash
POST http://localhost:8080/api/credentials
Authorization: Bearer {token}
Content-Type: application/json

{
  "serviceName": "TVU Portal",
  "serviceUrl": "https://ttsv.tvu.edu.vn",
  "category": "EDUCATION",
  "purpose": "Thời khóa biểu và điểm số",
  "username": "2154810xxx",  # Sẽ được mã hóa tự động
  "password": "your_password"  # Sẽ được mã hóa tự động
}
```

### 2. Kiểm Tra Credential:

```bash
GET http://localhost:8080/api/credentials
Authorization: Bearer {token}

# Response:
[
  {
    "id": 1,
    "serviceName": "TVU Portal",
    "serviceUrl": "https://ttsv.tvu.edu.vn",
    "category": "EDUCATION",
    "purpose": "Thời khóa biểu và điểm số",
    "username": "gAAAAABm...",  # Đã mã hóa
    "password": "gAAAAABm..."   # Đã mã hóa
  }
]
```

### 3. Lấy Credential Đã Giải Mã:

```bash
GET http://localhost:8080/api/credentials/1?decrypt=true
Authorization: Bearer {token}

# Response:
{
  "id": 1,
  "serviceName": "TVU Portal",
  "serviceUrl": "https://ttsv.tvu.edu.vn",
  "category": "EDUCATION",
  "purpose": "Thời khóa biểu và điểm số",
  "username": "2154810xxx",  # Đã giải mã
  "password": "your_password"  # Đã giải mã
}
```

## 🔍 Debug & Troubleshooting

### Kiểm Tra Credentials:

```python
# File: test_tvu_login.py

from tvu_scraper import TVUScraper

scraper = TVUScraper()
username = "2154810xxx"
password = "your_password"

if scraper.login(username, password):
    print("✅ Login thành công!")
    schedules = scraper.get_schedule()
    print(f"Tìm thấy {len(schedules)} lịch học")
else:
    print("❌ Login thất bại!")
```

### Log Quan Trọng:

```python
# Trong agent_features.py
logger.info(f"Using TVU credential for user: {school_username}")
logger.info(f"TVU credential - username: {school_username}, password length: {len(school_password)}")
logger.info("Attempting login to TVU portal...")
```

## ⚠️ Lưu Ý Quan Trọng

1. **Credential phải có category = "EDUCATION"** hoặc serviceName/serviceUrl chứa "tvu"
2. **Username là MSSV sinh viên** (ví dụ: 2154810xxx)
3. **Password là mật khẩu trang sinh viên TVU**
4. **Credentials được mã hóa tự động** khi lưu vào database
5. **Mỗi user chỉ nên có 1 credential TVU** để tránh nhầm lẫn

## 🚀 Quick Start

### Thêm Credential Cho User:

1. Login vào hệ thống
2. Vào Settings → Credentials
3. Thêm credential mới:
   - Service Name: "TVU Portal"
   - Service URL: "https://ttsv.tvu.edu.vn"
   - Category: "EDUCATION"
   - Purpose: "Thời khóa biểu"
   - Username: MSSV của bạn
   - Password: Mật khẩu trang sinh viên

4. Hỏi AI: "Hôm nay tôi học gì?"
5. AI sẽ tự động lấy TKB từ TVU Portal!

## 📚 Files Liên Quan

- `backend/PythonService/agent_features.py` - Logic lấy credentials và TKB
- `backend/PythonService/tvu_scraper.py` - Scraper cho TVU Portal
- `backend/PythonService/school_credentials_encryption.py` - Mã hóa/giải mã
- `backend/SpringService/.../SchoolCredentialController.java` - API credentials
- `backend/SpringService/.../SchoolCredential.java` - Entity model
