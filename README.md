# Câu 5 – Token Auth (JWT)

## 📌 Mô tả
Ứng dụng Node.js/Express sử dụng **JSON Web Token (JWT)** để xác thực người dùng.  
- Người dùng đăng ký (Register) → lưu vào MongoDB.  
- Người dùng đăng nhập (Login) → server trả về JWT.  
- Khi gọi route bảo vệ (Profile), client phải gửi JWT trong **Authorization header**.  
- Token có thời gian hết hạn (`expiresIn`).

---

## 🚀 Cách chạy

1. Cài dependencies:
   npm install express mongoose body-parser bcryptjs jsonwebtoken
Chạy MongoDB (nếu chưa):

bash
Sao chép mã
mongod --dbpath C:\data\db
Chạy server:

bash
Sao chép mã
node app.js
Server mặc định chạy ở:

arduino
Sao chép mã
http://localhost:3000
🗂️ Cấu trúc thư mục
pgsql
Sao chép mã
token_auth/
│
├── app.js
├── models/
│   └── User.js
└── routes/
    └── auth.js
🔑 Các endpoint
1. Đăng ký (Register)
POST /api/auth/register

Body (JSON):

json
Sao chép mã
{
  "username": "thao",
  "email": "thao@example.com",
  "password": "123456"
}
Response:

json
Sao chép mã
{ "message": "User registered successfully!" }
2. Đăng nhập (Login)
POST /api/auth/login

Body (JSON):

json
Sao chép mã
{
  "email": "thao@example.com",
  "password": "123456"
}
Response:

json
Sao chép mã
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
Token này sẽ hết hạn sau 60 giây (theo cấu hình expiresIn: '60s').

3. Profile (Protected)
GET /api/auth/profile

Header:

makefile
Sao chép mã
Authorization: Bearer <token>
Response (khi token hợp lệ):

json
Sao chép mã
{ "message": "Hello thao, you are authenticated!" }
Nếu token hết hạn:

json
Sao chép mã
{ "error": "Token expired" }
Nếu token không hợp lệ:

json
Sao chép mã
{ "error": "Invalid token" }
Nếu không gửi token:

json
Sao chép mã
{ "error": "Access denied" }
🧪 Kiểm tra bằng MongoDB
js
Sao chép mã
use tokenAuthApp
db.users.find().pretty()
📷 Quy trình test trên Postman
POST /api/auth/register → tạo user

POST /api/auth/login → nhận JWT

Copy token, thêm vào header: Authorization: Bearer <token>

GET /api/auth/profile → hiển thị username

Sau khi token hết hạn (60 giây) → gọi lại /profile → báo "Token expired"
   ```bash
