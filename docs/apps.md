# Các ứng dụng

Cả 5 ứng dụng dùng Next.js 16 (App Router), React 19, NextAuth v4 và Drizzle ORM. Mỗi ứng dụng có `proxy.ts` chặn route theo role, `lib/authOptions.ts` cấu hình đăng nhập và `db/schema.ts` khai báo bảng.

Chạy riêng một ứng dụng (hạ tầng đã bật, `.env` đã có):

```bash
npm --prefix shop-pay install
npm --prefix shop-pay run db:push
npm --prefix shop-pay run dev
```

## ShopEcommerce (:3000)

Trang mua hàng cho `buyer`. Sản phẩm là bản sao đọc từ ShopSell.

| Route | Chức năng |
| --- | --- |
| `/`, `/product/[id]` | Xem sản phẩm |
| `/cart`, `/account` | Giỏ hàng, tài khoản |
| `/orders` | Đơn hàng, huỷ đơn, thanh toán đơn `pending` qua ShopPay |
| `/seller/register`, `/food-seller/register` | Xin role `seller` hoặc `food-seller` |
| `/admin` | Quản trị cục bộ, chỉ `admin` |
| `/api/internal/catalog/*`, `/api/internal/orders/*` | API nội bộ cho ShopSell, xác thực bằng HMAC |

## ShopSell (:3100)

Khu làm việc của chủ shop và nhân viên. Mọi trang yêu cầu `seller`, `staff`, `ecommerce_admin` hoặc `admin`; thiếu role thì chuyển tới `/denied`.

| Route | Chức năng |
| --- | --- |
| `/dashboard` | Tổng quan shop |
| `/products` | Thêm, sửa, ẩn, xoá sản phẩm và tự đồng bộ sang ShopEcommerce |
| `/orders` | Xem đơn, chuyển trạng thái `pending` → `shipping` → `completed` |
| `/staff` | Mời và thu hồi nhân viên |
| `/audit` | Nhật ký thao tác |

| Lệnh | Tác dụng |
| --- | --- |
| `npm --prefix shop-sell run db:seed` | Tạo 6 sản phẩm mẫu cho `seller1` (user này phải đăng nhập ShopSell ít nhất một lần) |
| `npm --prefix shop-sell run catalog:backfill` | Đẩy toàn bộ sản phẩm sang ShopEcommerce |
| `npm --prefix shop-sell run catalog:flush` | Gửi lại các lần đồng bộ bị lỗi |

## ShopPay (:3200)

Ví điện tử, bắt buộc OTP khi đăng nhập.

| Route | Chức năng |
| --- | --- |
| `/wallet` | Số dư và giao dịch gần nhất |
| `/topup` | Nạp tiền giả lập, tối đa 50 triệu; trên 5 triệu cần role `kyc-verified` |
| `/kyc` | Nộp hồ sơ xác minh |
| `/pay` | Thanh toán đơn hàng từ ShopEcommerce |
| `/kyc/admin`, `/audit` | Duyệt KYC cục bộ và nhật ký; luồng chính nằm ở Admin Portal |

Lần đầu đăng nhập bằng `wallet1`, Keycloak yêu cầu quét mã QR bằng ứng dụng Authenticator. Trang `/` là trang giới thiệu công khai, nên muốn thử MFA hãy mở `/wallet`.

## ShopFood (:3300)

Đặt món ăn.

| Route | Chức năng |
| --- | --- |
| `/` | Thực đơn, xem không cần đăng nhập |
| `/cart`, `/orders` | Giỏ và đơn của `buyer`; huỷ được đơn đang `pending` |
| `/admin` | `food_admin` hoặc `admin` quản lý thực đơn và trạng thái đơn |

Tạo thực đơn mẫu: `npm --prefix shop-food run db:seed`.

## Admin Portal (:3400)

Cổng quản trị tập trung cho nhân sự nền tảng. Ứng dụng quản lý user và role qua client `backend-admin-client` của Keycloak, đồng thời đọc database `ecommerce`, `shopfood` và `shoppay`.

| Route | Chức năng | Role ngoài `admin` |
| --- | --- | --- |
| `/ecommerce` | Gian hàng, sản phẩm, đơn hàng, duyệt yêu cầu `seller` | `ecommerce_admin` |
| `/food` | Nhà hàng, thực đơn, đơn món, duyệt yêu cầu `food-seller` | `food_admin` |
| `/users` | Gán và thu hồi role, gán shop, bật/tắt tài khoản | Theo phạm vi bên dưới |
| `/kyc` | Duyệt hoặc từ chối hồ sơ KYC | `pay_admin` |
| `/audit` | Nhật ký quản trị | |

| Role quản trị | Role được phép gán và thu hồi |
| --- | --- |
| `admin` | Tất cả |
| `ecommerce_admin` | `buyer`, `seller`, `staff`, kèm gán shop |
| `food_admin` | `buyer`, `food-seller` |
| `pay_admin` | `wallet-user`, `kyc-verified` |

Chỉ `admin` được bật/tắt tài khoản. Các admin theo mảng không thể tự gán role quản trị khác. Quy tắc nằm trong `admin-portal/lib/scope.ts`.
