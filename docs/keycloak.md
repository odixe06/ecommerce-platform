# Keycloak

Hướng dẫn xem, sửa và lưu cấu hình realm `ecommerce-realm`.

## Đăng nhập Admin Console

Mở <http://localhost:8080>, đăng nhập bằng `KEYCLOAK_ADMIN` và `KEYCLOAK_ADMIN_PASSWORD` trong `.env` gốc:

```bash
grep '^KEYCLOAK_ADMIN' .env
```

Sau đó đổi realm từ `master` sang **`ecommerce-realm`** ở góc trên bên trái. Mọi cấu hình của dự án nằm trong realm này.

## Nội dung realm

| Mục | Nội dung |
| --- | --- |
| Clients | 5 client ứng dụng và `backend-admin-client` (service account cho Admin Portal và ShopPay) |
| Realm roles | Xem [bảng role](architecture.md#role) |
| Groups | `store-demo-1`, `store-demo-2`, mỗi group có thuộc tính `storeId` |
| Authentication > Flows | `browser` cho các ứng dụng, `browser-shoppay` bắt buộc OTP cho ShopPay |
| Authentication > Policies | Mật khẩu tối thiểu 8 ký tự, đủ chữ hoa, chữ thường, chữ số, ký tự đặc biệt |
| Identity providers | `google` |
| Realm settings > Tokens | Access token 5 phút, refresh token xoay vòng, ES256 |
| Realm settings > Email | Gmail SMTP, theme `ecommerce` |

## Lưu và áp dụng cấu hình

[`keycloak/ecommerce-realm.json`](../keycloak/ecommerce-realm.json) là nguồn cấu hình. Keycloak chỉ import file này khi realm chưa tồn tại, nên sửa file xong phải chạy lại:

```bash
bash scripts/reset.sh   # xoá toàn bộ database rồi import lại
```

Nếu chỉnh trong Console và muốn lưu vào repo:

```bash
docker compose exec keycloak /opt/keycloak/bin/kc.sh export \
  --dir /tmp/kc-export --realm ecommerce-realm --users realm_file
docker compose cp keycloak:/tmp/kc-export/ecommerce-realm-realm.json ./keycloak/ecommerce-realm.json
```

> **Trước khi commit:** file export chứa secret thật. Thay chúng lại bằng placeholder `${VAR}` theo danh sách `VARS_TO_RESOLVE` trong `keycloak/entrypoint.sh`. Nếu đã cấu hình LDAP, mật khẩu bind cũng nằm trong file này.

Cách thêm secret cho client mới nằm ở [architecture.md](architecture.md#secret).

## Google và email SMTP

Chỉ dùng ở [chế độ localhost](development.md#hai-chế-độ-chạy), vì Google không chấp nhận redirect URI có đuôi `.local`.

### 1. Google Cloud Console

1. Tạo OAuth client loại **Web application**.
2. Thêm Authorized redirect URI:

   ```text
   http://localhost:8080/realms/ecommerce-realm/broker/google/endpoint
   ```

3. Nếu consent screen đang ở trạng thái Testing, thêm các tài khoản Gmail dùng để thử vào **Test users**.

### 2. Gmail SMTP

Realm gửi thư qua `smtp.gmail.com:465`. Tài khoản gửi nằm ở `smtpServer.user` và `smtpServer.from` trong `keycloak/ecommerce-realm.json`; đổi sang Gmail của bạn trước khi chạy `reset.sh`, hoặc sửa trong **Realm settings > Email**. Tạo [app password](https://support.google.com/accounts/answer/185833) 16 ký tự cho tài khoản đó, không dùng mật khẩu Gmail thường.

### 3. Điền `.env` gốc

```dotenv
GOOGLE_IDP_CLIENT_ID=...
GOOGLE_IDP_CLIENT_SECRET=...
SMTP_PASSWORD=...
```

### 4. Áp dụng

Google đọc lại từ `.env` khi chạy script dưới đây. Mật khẩu SMTP chỉ được nạp lúc import realm, nên nếu realm đã có sẵn thì nhập thêm trong **Realm settings > Email**, hoặc chạy `reset.sh`.

```bash
bash scripts/apply-keycloak-localhost-demo.sh
```

Sau bước này:

- Người tự đăng ký phải xác thực email mới đăng nhập được.
- Người đăng nhập bằng Google không phải xác thực email.
- Link trong email trỏ tới `localhost:8080`, nên chỉ mở được trên máy đang chạy hệ thống.

### Mẫu email

Mẫu nằm trong `keycloak/themes/ecommerce/email/`: `email-verification.ftl` và `password-reset.ftl`, mỗi mẫu có bản HTML và text; tiêu đề nằm trong `messages/`. Sửa xong thì tạo lại container:

```bash
docker compose up -d --force-recreate keycloak
```

## Kiểm tra bằng API

```bash
set -a; source .env; set +a
KC=http://localhost:8080

TOKEN=$(curl -s "$KC/realms/master/protocol/openid-connect/token" \
  -d grant_type=password -d client_id=admin-cli \
  -d "username=$KEYCLOAK_ADMIN" -d "password=$KEYCLOAK_ADMIN_PASSWORD" \
  | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')

curl -s "$KC/admin/realms/ecommerce-realm/users?max=20" \
  -H "Authorization: Bearer $TOKEN" | grep -oE '"username":"[^"]*"'

docker compose logs keycloak | grep -iE 'entrypoint|imported'
```

Các lỗi thường gặp nằm ở [development.md](development.md#xử-lý-sự-cố).
