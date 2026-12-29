# Kịch bản kiểm thử

Mỗi kịch bản nên mở trong cửa sổ ẩn danh mới. Tài khoản demo nằm trong [README](../README.md#tài-khoản-demo).

## Kịch bản demo

### 1. SSO và chặn sai role

Video: [scenario1_sso_rbac.mp4](https://drive.google.com/file/d/1RnCF1-mMzujqXqZ0IediEZXh1l8bIpHE/view) · [bản trong repo](demo/scenario1_sso_rbac.mp4)

1. Đăng nhập `seller1` tại ShopEcommerce, mở ShopSell: vào thẳng, không phải nhập lại mật khẩu.
2. Đăng nhập `buyer1` rồi mở ShopSell: bị chuyển tới `/denied`.

### 2. Chính sách xác thực và SMTP

Video: [scenario2_AuthenticationPolicies_SMTPServer.mp4](https://drive.google.com/file/d/111TLH9yIh-i6hKeOPi2kDvgrGKq_6n9T/view) · [bản trong repo](demo/scenario2_AuthenticationPolicies_SMTPServer.mp4). Cần chế độ localhost và [cấu hình SMTP](keycloak.md#google-và-email-smtp).

1. Đăng ký với mật khẩu yếu: bị từ chối. Mật khẩu cần tối thiểu 8 ký tự, có chữ hoa, chữ thường, chữ số và ký tự đặc biệt.
2. Đăng ký hợp lệ: Keycloak gửi email và chặn đăng nhập cho tới khi xác thực.
3. Chọn "Quên mật khẩu": nhận email đặt lại mật khẩu.

### 3. Google và MFA

Video: [scenario3_GoogleIdentityProvider_MFA.mp4](https://drive.google.com/file/d/1lGT_AGAaRMZxOwPNDsk0PimGgRt-qdC7/view) · [bản trong repo](demo/scenario3_GoogleIdentityProvider_MFA.mp4). Cần chế độ localhost và [cấu hình Google](keycloak.md#google-và-email-smtp).

1. Đăng nhập bằng Google tại ShopEcommerce.
2. Mở ShopFood `/cart`: vào thẳng nhờ SSO.
3. Mở ShopPay `/wallet`: Keycloak yêu cầu thiết lập hoặc nhập OTP.

### 4. Thêm và xoá user trong AD

Video: [scenario4_ldap.mp4](https://drive.google.com/file/d/1TZrVQiJnkoDadHLSkDW_KKpQCuU4qgOF/view) · [bản trong repo](demo/scenario4_ldap.mp4). Cần [Active Directory](active-directory.md).

1. Thêm user vào group trên AD, đồng bộ LDAP, đăng nhập Admin Portal: nhận đúng role.
2. Vô hiệu hoá user trên AD: sau tối đa khoảng 5 phút, lần refresh kế tiếp bị từ chối.

### 5. Cấp role động qua KYC

Video: [scenario5_roledong_kyc.mp4](https://drive.google.com/file/d/1cgP__IdG3lJZqHl3SKAco1oDJbS_wvId/view) · [bản trong repo](demo/scenario5_roledong_kyc.mp4)

1. Đăng nhập `wallet1` tại ShopPay, nạp trên 5 triệu: bị yêu cầu KYC.
2. Nộp hồ sơ tại `/kyc`.
3. Đăng nhập `admin1` tại Admin Portal, duyệt hồ sơ ở `/kyc`.
4. `wallet1` đăng xuất, đăng nhập lại và nạp trên 5 triệu thành công.

## Kiểm thử bổ sung

- **Chữ ký thanh toán:** đặt hàng, vào ShopEcommerce `/orders` mở link thanh toán ShopPay, rồi sửa `amount` trên URL `/pay` của ShopPay. ShopPay báo yêu cầu đã bị thay đổi.
- **Single Logout:** ở chế độ hostname nội bộ, đăng xuất một ứng dụng thì các tab còn lại cũng thoát.
- **Đồng bộ catalog:** xem [catalog-sync.md](catalog-sync.md#kiểm-thử).
- **Desktop SSO:** xem [desktop-sso-kerberos.md](desktop-sso-kerberos.md#8-kiểm-tra).

Kiểm tra nhanh các dịch vụ:

```bash
curl -sf http://localhost:8080/realms/ecommerce-realm/.well-known/openid-configuration > /dev/null && echo "Keycloak OK"
for p in 3000 3100 3200 3300 3400; do
  curl -s -o /dev/null -w "$p %{http_code}\n" "http://localhost:$p/api/auth/providers"
done
```

Kiểm tra kiểu TypeScript:

```bash
for app in shop-ecommerce shop-sell shop-pay shop-food admin-portal; do
  (cd "$app" && npx tsc --noEmit) || echo "Lỗi ở $app"
done
```
