# Vận hành môi trường phát triển

Phần cài đặt lần đầu nằm trong [README](../README.md#cài-đặt-lần-đầu). Tài liệu này nói về việc chạy hằng ngày, đổi chế độ và xử lý sự cố.

## Hai chế độ chạy

| | Localhost | Hostname nội bộ |
| --- | --- | --- |
| Địa chỉ | `http://localhost:<port>` | `http://app.ecommerce.local:<port>` |
| 5 ứng dụng chạy bằng | `npm run dev` trên máy | `npm run dev:docker` trong container |
| Dùng cho | Phát triển, đăng nhập Google, email SMTP | AD/LDAP, Kerberos, truy cập từ máy khác, Nginx `:8000` |
| SPNEGO | Tắt | Bật sau khi chạy script AD |

Không trộn hai chế độ. Compose đặt cứng địa chỉ `app.ecommerce.local` cho các container, nên mở bản Docker bằng `localhost` sẽ bị chuyển hướng sai. Google thì không nhận redirect URI có đuôi `.local`, nên đăng nhập Google chỉ dùng được ở chế độ localhost.

## Chạy lại sau khi khởi động máy

Compose không đặt `restart`, nên container dừng khi tắt máy. Dữ liệu vẫn còn trong volume.

```bash
# Localhost: chỉ bật hạ tầng, ứng dụng chạy trên máy
docker compose up -d keycloak postgres-app postgres-keycloak
npm run dev

# Hostname nội bộ: bật tất cả trong Docker
npm run dev:docker
```

Không chạy lại `reset.sh` cho việc này, vì script đó xoá database.

## Đổi chế độ

Luôn xoá cache `.next` khi đổi. Cache tạo trong container chứa đường dẫn `/app`, làm Turbopack lỗi và trang tải lại liên tục khi chạy trên máy.

Sang localhost:

```bash
npm run dev:docker:stop
rm -rf shop-*/.next admin-portal/.next
bash scripts/use-local-domain.sh localhost
bash scripts/apply-keycloak-localhost-demo.sh
npm run dev
```

Sang hostname nội bộ:

```bash
bash scripts/stop-local-next.sh
rm -rf shop-*/.next admin-portal/.next
bash scripts/use-local-domain.sh app.ecommerce.local
bash scripts/apply-keycloak-local-domain.sh app.ecommerce.local
npm run dev:docker
```

Hai script `apply-keycloak-*` sửa realm đang chạy và không xoá dữ liệu:

| Script | Thay đổi |
| --- | --- |
| `apply-keycloak-localhost-demo.sh` | Bật xác thực email và Google, tắt SPNEGO và LDAP |
| `apply-keycloak-local-domain.sh` | Thêm redirect URI theo hostname, bật SPNEGO và LDAP, tắt xác thực email |

## Các script

| Lệnh | Tác dụng |
| --- | --- |
| `bash scripts/bootstrap.sh` | Sinh secret và tạo `.env` còn thiếu; không ghi đè file đã có |
| `bash scripts/reset.sh` | **Xoá toàn bộ database**, import lại realm, bật mọi container và tạo schema |
| `npm run dev` / `npm run dev:docker` | Chạy 5 ứng dụng trên máy / trong Docker |
| `npm run dev:docker:logs` / `dev:docker:stop` | Xem log / dừng container của 5 ứng dụng |
| `npm run db:push` | Cập nhật schema sau khi sửa `db/schema.ts` |
| `scripts/windows-host-portproxy.ps1` | Mở port WSL cho máy khác trong LAN (chỉ dùng khi chạy trên WSL) |

`reset.sh` sao lưu database ứng dụng ra `backup-app-<thời gian>.sql` ở thư mục gốc trước khi xoá. Database Keycloak không được sao lưu.

## Xử lý sự cố

| Hiện tượng | Nguyên nhân và cách xử lý |
| --- | --- |
| Port 3000–3400 đã được dùng khi `npm run dev` | Container ứng dụng đang chạy (`reset.sh` bật tất cả). Chạy `npm run dev:docker:stop` |
| Trang tải lại liên tục, log báo Turbopack panic | Cache `.next` cũ từ chế độ kia. Dừng ứng dụng, xoá `.next`, chạy lại |
| `password authentication failed for user "admin"` | Volume cũ giữ mật khẩu cũ. Kiểm tra tên volume bằng `docker volume ls` rồi chạy lại `reset.sh` |
| `reset.sh` chạy xong mà dữ liệu cũ vẫn còn | Script xoá volume có tiền tố `ecommerce-platform_`. Thêm `COMPOSE_PROJECT_NAME=ecommerce-platform` vào `.env` gốc nếu thư mục có tên khác |
| `unresolved placeholder` trong log Keycloak | Thiếu secret trong `.env` gốc. Chạy `bash scripts/bootstrap.sh` |
| `invalid_client` khi đăng nhập | Secret trong `.env` của ứng dụng không khớp realm. Xoá `.env` của ứng dụng đó, chạy lại `bootstrap.sh`; nếu vẫn lỗi thì chạy `reset.sh` |
| Đăng ký xong báo `Failed to send email` | Chưa đặt `SMTP_PASSWORD`. Xem [keycloak.md](keycloak.md#google-và-email-smtp) |
| Đã duyệt KYC nhưng ShopPay vẫn báo cần KYC | Token cũ chưa có role mới. Đăng xuất rồi đăng nhập lại |
| Đăng xuất một ứng dụng nhưng tab khác chưa thoát ngay ở localhost | Realm JSON đặt URL frontchannel logout theo `app.ecommerce.local`. Các tab sẽ thoát khi refresh token thất bại, chậm nhất khoảng 5 phút. Muốn thử SLO tức thời hãy dùng chế độ hostname nội bộ |
| Lỗi WebSocket `/_next/webpack-hmr` | `next.config.ts` phải giữ `allowedDevOrigins: ["app.ecommerce.local"]` |
| Nginx `:8000` trả 502 | Nginx chỉ dẫn tới container ứng dụng. Dùng `npm run dev:docker` hoặc mở thẳng port của ứng dụng |
