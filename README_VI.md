# Discord Bot đa chức năng — JavaScript + PostgreSQL

Bộ source này có:
- Quản lý thành viên: `/kick`, `/ban`, `/timeout`, `/role`, `/clear`
- Welcome / Goodbye: `/setup welcome`, `/setup goodbye`
- Ticket riêng tư: `/setup ticket`, `/ticket`, `/close`
- Quản lý đơn: `/order`, `/orders`
- Admin / Staff: quyền Discord + `ADMIN_ROLE_ID` / `STAFF_ROLE_ID`
- Log: `/setup log`
- Slash commands: đăng ký bằng `npm run register`
- Nạp tiền: `/deposit`, `/deposits`, `/approve`, `/reject` (duyệt thủ công)
- Tự cấp role: `/setup autorole`
- Anti-spam: phát hiện flood và timeout
- Anti-raid: cảnh báo khi có nhiều lượt join nhanh
- Thống kê: `/stats`
- Health endpoint: `/health`

## 0. Điều cần biết trước khi triển khai

GitHub là nơi lưu mã nguồn, không phải máy chủ chạy bot.
Gói hosting miễn phí thường không bảo đảm bot online 24/7. Render Free Web Service có thể ngủ sau 15 phút không có traffic; Render không có Background Worker miễn phí. Koyeb Free Service cũng scale về 0 khi không có traffic và không dùng được Worker. Vì vậy bản miễn phí phù hợp thử nghiệm, không cam kết uptime liên tục.

Nạp tiền trong bản này là yêu cầu ghi nhận và Admin duyệt thủ công. Bot KHÔNG tự kiểm tra tài khoản ngân hàng, QR hoặc giao dịch. Muốn tự động cần tích hợp cổng thanh toán và webhook đã xác thực.

## 1. Tạo ứng dụng Discord

1. Mở https://discord.com/developers/applications
2. Chọn **New Application**, đặt tên bot.
3. Vào **Bot** → **Add Bot** nếu chưa có.
4. Sao chép Token. Không gửi Token cho ai, không đưa vào GitHub.
5. Trong **Bot > Privileged Gateway Intents**, bật:
   - Server Members Intent
   - Message Content Intent
6. Vào **OAuth2 > URL Generator**:
   - Scopes: `bot`, `applications.commands`
   - Bot Permissions: View Channels, Send Messages, Read Message History, Embed Links, Manage Channels, Manage Messages, Moderate Members, Kick Members, Ban Members, Manage Roles
7. Mở URL được tạo để mời bot vào server.
8. Trong Server Settings > Roles, kéo role bot lên cao hơn role mà bot cần cấp/gỡ hoặc quản lý.

Không cấp Administrator cho bot nếu không cần thiết. Chỉ cấp đúng quyền sử dụng.

## 2. Tạo PostgreSQL trên Neon

1. Mở https://neon.tech/ và đăng ký.
2. Tạo project PostgreSQL.
3. Chọn **Connect**.
4. Chọn database và role; bật pooled connection nếu có.
5. Sao chép connection string. Giữ nguyên `sslmode=require`.
6. Đưa chuỗi này vào biến môi trường `DATABASE_URL`.

Ứng dụng tự tạo bảng khi khởi động, không cần chạy SQL thủ công.

## 3. Đưa source lên GitHub bằng iPhone

1. Tải và giải nén file ZIP này trong ứng dụng Files.
2. Mở Safari → https://github.com/ → đăng nhập.
3. Nhấn dấu `+` → **New repository**.
4. Đặt tên `discord-multifunction-bot`, chọn **Private** rồi tạo repository.
5. Mở repository → **Add file** → **Upload files**.
6. Chọn toàn bộ nội dung thư mục dự án đã giải nén, gồm `package.json`, `.gitignore`, `README_VI.md`, thư mục `src`.
7. Commit changes.

Nếu giao diện iPhone không cho chọn nhiều file/thư mục cùng lúc, dùng GitHub Desktop trên máy tính hoặc tính năng upload từng file trên GitHub web. Không upload `.env` hoặc Token.

## 4. Tạo biến môi trường

Tạo các biến môi trường trong trang hosting (không tạo file `.env` công khai trên GitHub):

| Key | Value |
|---|---|
| `DISCORD_TOKEN` | Token bot |
| `CLIENT_ID` | Application ID |
| `GUILD_ID` | Server ID để đăng ký lệnh nhanh |
| `DATABASE_URL` | Neon connection string |
| `DATABASE_SSL` | `true` |
| `ADMIN_ROLE_ID` | Role ID Admin (có thể để trống) |
| `STAFF_ROLE_ID` | Role ID Staff (có thể để trống) |
| `SPAM_MAX_MESSAGES` | `5` |
| `SPAM_WINDOW_MS` | `7000` |
| `SPAM_TIMEOUT_MINUTES` | `5` |
| `RAID_JOIN_LIMIT` | `8` |
| `RAID_WINDOW_MS` | `15000` |
| `RAID_LOCKDOWN_MINUTES` | `5` |
| `PORT` | `3000` |

Cách lấy ID: Discord → User Settings → Advanced → bật Developer Mode. Sau đó nhấn giữ server/role → Copy ID.

## 5. Đăng ký Slash Commands

Lệnh đăng ký chỉ cần chạy một lần sau khi thêm/sửa lệnh:
```bash
npm install
npm run register
```
Nếu `GUILD_ID` được khai báo, lệnh chỉ xuất hiện trong server đó và cập nhật nhanh. Nếu bỏ trống, lệnh được đăng ký toàn cục và có thể mất thời gian để xuất hiện.

## 6. Chạy bot

```bash
npm install
npm run register
npm start
```

Khi log hiển thị `Logged in as ...` và `Database tables are ready`, bot đã kết nối Discord và PostgreSQL.

## 7. Cấu hình trong Discord

Chạy các lệnh sau với quyền Administrator:
- `/setup welcome channel:#welcome`
- `/setup goodbye channel:#goodbye`
- `/setup log channel:#bot-logs`
- `/setup ticket channel:#support`
- `/setup autorole role:@Member`

Dùng `/ticket` để mở ticket. Người tạo ticket hoặc Staff/Admin có thể `/close`.

## 8. Các lệnh có sẵn

| Lệnh | Ai dùng |
|---|---|
| `/ping` | Mọi người |
| `/setup ...` | Admin |
| `/ticket`, `/close` | Thành viên / người tạo ticket / Staff |
| `/order` | Mọi người |
| `/orders` | Staff/Admin |
| `/deposit` | Mọi người |
| `/deposits`, `/approve`, `/reject` | Staff/Admin |
| `/stats` | Mọi người |
| `/kick`, `/ban`, `/timeout` | Người có quyền Discord tương ứng |
| `/role add`, `/role remove` | Staff/Admin có Manage Roles |
| `/clear` | Người có Manage Messages |

## 9. Triển khai miễn phí — lưu ý quan trọng

### Render
Render Free chỉ hỗ trợ Web Service miễn phí, không có Background Worker miễn phí. Web Service miễn phí có thể spin down sau 15 phút không có inbound traffic. Bot Discord cần kết nối Gateway liên tục, vì vậy Render Free không phải lựa chọn đáng tin cậy cho bot 24/7. Không nên dùng dịch vụ ping bên ngoài để lách giới hạn nền tảng.

Nếu dùng Render để thử:
- New → Web Service → kết nối GitHub repository.
- Build Command: `npm install`
- Start Command: `npm start`
- Thêm toàn bộ Environment Variables ở bước 4.
- Node runtime cần đáp ứng `engines` trong `package.json`.

### Kết luận
Dùng GitHub để lưu source. Để online liên tục, cần một máy chủ/worker luôn chạy (VPS hoặc gói hosting có worker). Nếu chỉ dùng free tier, hãy xem đó là môi trường thử nghiệm và chấp nhận bot có thể offline.

## 10. An toàn

- Không gửi `DISCORD_TOKEN` hoặc `DATABASE_URL` vào chat, ảnh chụp màn hình hay GitHub.
- Nếu lộ Token: Discord Developer Portal → Bot → Reset Token; cập nhật biến môi trường.
- Nếu lộ mật khẩu Neon: Neon Console → reset password; cập nhật `DATABASE_URL`.
- Không cho bot quyền Administrator nếu không cần.
- Bật 2FA cho tài khoản quản trị server.
- Kiểm tra role hierarchy khi bot không thể kick/ban/timeout/cấp role.

## 11. Giới hạn hiện tại

- Anti-spam xử lý flood theo số tin nhắn trong khoảng thời gian cấu hình; chưa có AI lọc nội dung.
- Anti-raid cảnh báo và ghi log, không tự khóa toàn bộ server hoặc auto-ban thành viên mới để tránh khóa nhầm người thật.
- Welcome/goodbye và log cần bật Server Members Intent và cấp quyền xem/gửi tin nhắn.
- `/clear` chỉ xóa hàng loạt tin nhắn trong giới hạn Discord (không xóa tin nhắn quá 14 ngày).
- Đơn hàng chỉ lưu và liệt kê; chưa có tích hợp vận chuyển/kho.
- Nạp tiền là quy trình thủ công, không phải cổng thanh toán tự động.
