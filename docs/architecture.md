# Kiến trúc hệ thống

Hệ sinh thái thương mại điện tử gồm 5 ứng dụng dùng chung Keycloak làm Identity Provider. Trọng tâm của đồ án là quản lý danh tính và truy cập (IAM): SSO, MFA, RBAC, liên kết Active Directory và cấp role động qua KYC.

## Thành phần

| Ứng dụng | Thư mục | Port | OIDC client | Database | Cookie phiên |
| --- | --- | --- | --- | --- | --- |
| ShopEcommerce | `shop-ecommerce` | 3000 | `nextjs-app` | `ecommerce` | `ecommerce.session-token` |
| ShopSell | `shop-sell` | 3100 | `seller-workspace` | `seller_workspace` | `seller-workspace.session-token` |
| ShopPay | `shop-pay` | 3200 | `shoppay-app` | `shoppay` | `shoppay.session-token` |
| ShopFood | `shop-food` | 3300 | `shopfood-app` | `shopfood` | `shopfood.session-token` |
| Admin Portal | `admin-portal` | 3400 | `admin-portal` | `admin_portal` | `admin-portal.session-token` |

| Hạ tầng | Port | Vai trò |
| --- | --- | --- |
| Keycloak | 8080 | OIDC, phân quyền, MFA, liên kết LDAP và Google |
| Nginx | 8000 | Reverse proxy cho chế độ Docker |
| `postgres-app` | 5432 | Database của 5 ứng dụng |
| `postgres-keycloak` | nội bộ | Database riêng của Keycloak |
| Windows Server AD | ngoài Compose | Cấp danh tính cho nhân sự nền tảng |

Thư mục đặt theo tên sản phẩm, còn OIDC client, database và cookie giữ tên cũ (`nextjs-app`, `seller-workspace`, `shoppay-app`) để không phải đổi realm và secret.

## Mô hình danh tính

Realm `ecommerce-realm` hợp nhất hai nguồn danh tính:

- **Khách hàng, người bán, nhân viên shop** nằm trong Keycloak (PostgreSQL). Họ tự đăng ký hoặc đăng nhập bằng Google.
- **Nhân sự nền tảng** nằm trong Windows Server Active Directory và vào Keycloak qua LDAP federation. AD chỉ cấp danh tính; quyền được kiểm tra ở Keycloak và từng ứng dụng.

### Role

Role phía khách là composite role: gán role cha thì người dùng có luôn các role con.

| Role | Bao gồm | Dùng cho |
| --- | --- | --- |
| `buyer` | | Mua hàng, đặt món |
| `staff` | `buyer` | Nhân viên của đúng một shop |
| `seller` | `staff`, `buyer` | Chủ shop trên ShopSell |
| `food-seller` | `buyer` | Chủ nhà hàng trên ShopFood |
| `wallet-user` | `buyer` | Người dùng ví ShopPay |
| `kyc-verified` | `wallet-user`, `buyer` | Nạp tiền trên 5 triệu đồng mỗi lần |
| `admin` | | Toàn quyền nền tảng |
| `ecommerce_admin` | | Quản trị ShopEcommerce và ShopSell |
| `food_admin` | | Quản trị ShopFood |
| `pay_admin` | | Quản trị ví và duyệt KYC |

Shop được biểu diễn bằng Keycloak group: `/store-demo-1` (`storeId=1`) và `/store-demo-2` (`storeId=2`). ShopSell suy ra shop của người dùng từ group trong token.

## Các luồng chính

### SSO và Single Logout

1. Route cần đăng nhập chuyển người dùng tới `/auth/sso?callbackUrl=...` của chính ứng dụng đó.
2. Trang này xoá phiên cũ của ứng dụng rồi gọi `signIn("keycloak")`. Nếu Keycloak còn phiên thì người dùng vào thẳng, không phải nhập lại mật khẩu.
3. Access token sống 5 phút, refresh token xoay vòng, chữ ký ES256. Khi refresh thất bại, ứng dụng coi như người dùng đã đăng xuất.
4. Khi đăng xuất, Keycloak gọi `/api/auth/frontchannel-logout` của từng ứng dụng. `SingleLogoutWatcher` ở các tab đang mở nhận tín hiệu và đăng xuất theo.

Khi thêm route mới, hãy dẫn tới `/auth/sso`, không dẫn tới `/api/auth/signin`.

### MFA cho ShopPay

Client `shoppay-app` dùng flow riêng `browser-shoppay`, trong đó OTP là bắt buộc. Vì vậy mở ví vẫn phải nhập OTP dù đã có phiên SSO từ ứng dụng khác.

### Thanh toán ShopEcommerce → ShopPay

Đặt hàng tạo đơn ở trạng thái `pending`. Tại `/orders`, ShopEcommerce tạo link thanh toán cho đơn đó và ký `merchant`, `orderId`, `amount`, `returnUrl`, `nonce` bằng HMAC-SHA256 với `MERCHANT_HMAC_SECRET`. ShopPay kiểm tra chữ ký trước khi trừ tiền, rồi ký kết quả trả về `/payment/return`. Sửa số tiền trên URL sẽ bị từ chối.

### Đồng bộ catalog và đơn hàng ShopSell ↔ ShopEcommerce

ShopSell là nguồn dữ liệu sản phẩm, ShopEcommerce giữ bản sao để hiển thị. Hai bên gọi API nội bộ có ký HMAC bằng `CATALOG_SYNC_SECRET`. Chi tiết ở [catalog-sync.md](catalog-sync.md).

### Cấp role động qua KYC

1. Người dùng nộp hồ sơ tại ShopPay `/kyc`.
2. `admin` hoặc `pay_admin` duyệt tại Admin Portal `/kyc`.
3. Admin Portal cập nhật hồ sơ trong database `shoppay`, gán role `kyc-verified` qua Keycloak Admin API và ghi audit log.
4. Người dùng đăng xuất rồi đăng nhập lại để token có role mới.

### Thu hồi quyền qua AD

Vô hiệu hoá user trên AD thì lần refresh token kế tiếp bị từ chối, nên quyền mất trong khoảng 5 phút. Xem [active-directory.md](active-directory.md#7-thu-hồi-quyền).

## Secret

Realm không chứa client secret thật mà dùng placeholder `${VAR}`; `keycloak/entrypoint.sh` thay giá trị lúc container khởi động. Thêm client mới thì phải khai báo secret ở đủ 4 nơi, thiếu một nơi là import realm lỗi:

1. `keycloak/ecommerce-realm.json`
2. Mảng `VARS_TO_RESOLVE` trong `keycloak/entrypoint.sh`
3. `environment` của service `keycloak` trong `docker-compose.yml`
4. `scripts/bootstrap.sh`

## Giới hạn hiện tại

- Hệ thống chạy ở môi trường phát triển (`next dev`, Keycloak `start-dev`, HTTP). Chưa triển khai VPS, HTTPS hay Tailscale.
- Cấu hình LDAP nhập tay trong Keycloak Console, chưa nằm trong realm JSON, nên chạy `reset.sh` là phải cấu hình lại.
- Chưa bắt buộc MFA cho nhóm admin.
- ShopFood chưa nối thanh toán với ShopPay.
- ShopPay hỏi OTP lúc đăng nhập, chưa hỏi lại cho từng giao dịch lớn.
- `nonce` trong URL thanh toán chưa được lưu để chống gửi lại.
- Schema cập nhật bằng `drizzle-kit push`, chưa có migration theo phiên bản.
