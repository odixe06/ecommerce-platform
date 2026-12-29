# Ecommerce Platform

Hệ sinh thái thương mại điện tử gồm 5 ứng dụng, dùng chung Keycloak để đăng nhập một lần (SSO), xác thực nhiều lớp (MFA), phân quyền theo role (RBAC) và đăng xuất đồng loạt. Tài khoản khách hàng nằm trong Keycloak, tài khoản quản trị lấy từ Windows Server Active Directory.

| Ứng dụng | Địa chỉ | Chức năng |
| --- | --- | --- |
| ShopEcommerce | <http://localhost:3000> | Mua hàng |
| ShopSell | <http://localhost:3100> | Quản lý sản phẩm, đơn hàng, nhân viên shop |
| ShopPay | <http://localhost:3200> | Ví điện tử, KYC, bắt buộc OTP |
| ShopFood | <http://localhost:3300> | Đặt món ăn |
| Admin Portal | <http://localhost:3400> | Quản trị người dùng, role, KYC |
| Keycloak | <http://localhost:8080> | Quản lý danh tính |

**Công nghệ:** Next.js 16, React 19, TypeScript, NextAuth, Drizzle ORM, PostgreSQL, Keycloak, Nginx, Docker Compose.

```mermaid
flowchart LR
    User[Trình duyệt] --> Apps

    subgraph Apps[5 ứng dụng Next.js]
        Web[ShopEcommerce]
        Sell[ShopSell]
        Pay[ShopPay]
        Food[ShopFood]
        Admin[Admin Portal]
    end

    Apps -- OIDC --> KC[Keycloak]
    KC -- LDAP / Kerberos --> AD[Windows Server AD]
    KC -- OAuth --> Google
    Sell -- "sản phẩm (HMAC)" --> Web
    Web -- "thanh toán (HMAC)" --> Pay
    Apps --> DB[(PostgreSQL)]
```

## Cài đặt lần đầu

Cần có Docker kèm Compose, Node.js 22 trở lên, Bash và `curl`. Trên Windows, chạy trong WSL2.

```bash
git clone https://github.com/odixe06/ecommerce-platform.git
cd ecommerce-platform

# 1. Cài thư viện cho thư mục gốc và 5 ứng dụng
npm install
for app in shop-ecommerce shop-sell shop-pay shop-food admin-portal; do
  npm --prefix "$app" install
done

# 2. Sinh secret và tạo các file .env
bash scripts/bootstrap.sh
echo 'COMPOSE_PROJECT_NAME=ecommerce-platform' >> .env

# 3. Bật hạ tầng, import realm, tạo database
bash scripts/reset.sh
```

> `reset.sh` xoá toàn bộ database của dự án. Chỉ chạy khi cài lần đầu, khi muốn làm lại từ đầu, hoặc sau khi sửa realm JSON.

## Chạy

### Cách 1: localhost (khuyến nghị)

Lần đầu, dừng các container ứng dụng mà `reset.sh` vừa bật để nhường port:

```bash
npm run dev:docker:stop
rm -rf shop-*/.next admin-portal/.next
npm run dev
```

Những lần sau:

```bash
docker compose up -d keycloak postgres-app postgres-keycloak
npm run dev
```

Đợi log `[warmup] ✓ done` rồi mở <http://localhost:3000>.

### Cách 2: Docker với hostname nội bộ

Dùng khi demo Active Directory, Kerberos hoặc truy cập từ máy khác. Thêm `127.0.0.1 app.ecommerce.local` vào file hosts, sau đó:

```bash
npm run dev:docker
```

Mở `http://app.ecommerce.local:3000`, không dùng `localhost`.

Cách đổi qua lại giữa hai chế độ và xử lý lỗi nằm trong [docs/development.md](docs/development.md).

### Dữ liệu mẫu

Đăng nhập `seller1` tại ShopSell một lần, sau đó chạy khi các ứng dụng đang bật:

```bash
npm --prefix shop-sell run db:seed
npm --prefix shop-sell run catalog:backfill
npm --prefix shop-food run db:seed
```

### Google và email

Đăng nhập Google, xác thực email và quên mật khẩu cần khoá riêng của bạn trong `.env`. Xem [docs/keycloak.md](docs/keycloak.md#google-và-email-smtp). Các tài khoản demo dùng được ngay, không cần bước này.

## Tài khoản demo

| Tài khoản | Mật khẩu | Role | Dùng cho |
| --- | --- | --- | --- |
| `buyer1`, `buyer2`, `buyer3` | `Buyer1@2024`, `Buyer2@2024`, `Buyer3@2024` | `buyer` | Mua hàng, đặt món |
| `seller1`, `seller2` | `Seller1@2024`, `Seller2@2024` | `seller` | Chủ shop 1, shop 2 |
| `staff1`, `staff2` | `Staff1@2024`, `Staff2@2024` | `staff` | Nhân viên shop 1, shop 2 |
| `food-seller1` | `Foodseller1@2024` | `food-seller` | Chủ nhà hàng |
| `wallet1` | `Wallet1@2024` | `wallet-user` | Ví, thiết lập OTP lần đầu |
| `kyc1` | `Kyc1@2024` | `kyc-verified` | Ví đã xác minh |
| `admin1` | `Admin1@2024` | `admin` | Admin Portal khi chưa có AD |

Đây là tài khoản cho môi trường local. Đổi hoặc xoá chúng trước khi đưa hệ thống ra ngoài.

## Tài liệu đồ án

| File | Nội dung |
| --- | --- |
| [Keycloak.pdf](docs/demo/Keycloak.pdf) | Slide thuyết trình |
| [scenario4_ldap.mp4](docs/demo/scenario4_ldap.mp4) | Video thêm, xoá user trong Active Directory |

## Tài liệu kỹ thuật

| Tài liệu | Nội dung |
| --- | --- |
| [architecture.md](docs/architecture.md) | Kiến trúc, role, các luồng chính, giới hạn hiện tại |
| [apps.md](docs/apps.md) | Chức năng và route của từng ứng dụng |
| [development.md](docs/development.md) | Chế độ chạy, script, xử lý sự cố |
| [testing.md](docs/testing.md) | Kịch bản demo và kiểm thử |
| [keycloak.md](docs/keycloak.md) | Quản lý realm, Google, SMTP |
| [catalog-sync.md](docs/catalog-sync.md) | Đồng bộ sản phẩm và đơn hàng |
| [active-directory.md](docs/active-directory.md) | Dựng AD và kết nối LDAP |
| [desktop-sso-kerberos.md](docs/desktop-sso-kerberos.md) | Tự đăng nhập từ máy Windows trong domain |
