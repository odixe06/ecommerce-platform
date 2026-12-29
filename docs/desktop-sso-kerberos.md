# Desktop SSO với Kerberos

Mục tiêu: đăng nhập Windows 10 bằng tài khoản domain, mở web là vào thẳng, không thấy form đăng nhập Keycloak.

Cần hoàn thành [active-directory.md](active-directory.md) trước, gồm cả bước đưa Windows 10 vào domain.

| | Giá trị |
| --- | --- |
| Hostname web | `app.ecommerce.local` |
| Kerberos realm | `ECOMMERCE.LOCAL` |
| Service principal | `HTTP/app.ecommerce.local@ECOMMERCE.LOCAL` |
| Keytab trong container | `/opt/keycloak/conf/keytabs/keycloak_app.keytab` |

Không dùng `localhost`: trên máy Windows 10, `localhost` là chính máy đó, và vé Kerberos được cấp theo hostname.

## 1. DNS

Lấy IP LAN của máy chạy hệ thống, rồi tạo bản ghi trên DC01:

```powershell
$hostIp = "192.168.1.100"   # đổi thành IP LAN của máy chạy hệ thống
Add-DnsServerResourceRecordA -ZoneName "ecommerce.local" -Name "app" -IPv4Address $hostIp
```

Nếu IP đổi, xoá bản ghi cũ rồi tạo lại:

```powershell
Remove-DnsServerResourceRecord -ZoneName "ecommerce.local" -Name "app" -RRType A -Force
```

Trên máy chạy hệ thống, thêm vào `/etc/hosts`:

```bash
echo '127.0.0.1 app.ecommerce.local' | sudo tee -a /etc/hosts
```

## 2. SPN và keytab

Trên DC01, tạo tài khoản dịch vụ bằng PowerShell:

```powershell
$pass = Read-Host "Mật khẩu keycloak-krb" -AsSecureString
New-ADUser -Name "keycloak-krb" -SamAccountName "keycloak-krb" `
  -UserPrincipalName "keycloak-krb@ecommerce.local" `
  -Path "OU=ServiceAccounts,DC=ecommerce,DC=local" `
  -AccountPassword $pass -Enabled $true -PasswordNeverExpires $true
```

Xuất keytab bằng Command Prompt quyền Administrator. `/pass *` sẽ hỏi mật khẩu; hãy nhập đúng mật khẩu vừa đặt:

```bat
setspn -S HTTP/app.ecommerce.local keycloak-krb
ktpass /out C:\keycloak_app.keytab /princ HTTP/app.ecommerce.local@ECOMMERCE.LOCAL /mapuser keycloak-krb@ecommerce.local /pass * /crypto All /ptype KRB5_NT_PRINCIPAL /kvno 0
setspn -L keycloak-krb
```

Chép file từ máy ảo DC01 vào `keycloak/keytabs/keycloak_app.keytab` trong repo. Thư mục này đã được git bỏ qua; không commit keytab.

Nếu IP của DC khác `192.168.1.50`, sửa `kdc` và `admin_server` trong `keycloak/krb5.conf`. Sau đó tạo lại container:

```bash
docker compose up -d --force-recreate keycloak
```

## 3. Bật Kerberos trong LDAP provider

Trong Admin Console, mở realm `ecommerce-realm` > **User federation** > LDAP provider > **Kerberos integration**:

- Allow Kerberos authentication: **On**
- Kerberos realm: `ECOMMERCE.LOCAL`
- Server principal: `HTTP/app.ecommerce.local@ECOMMERCE.LOCAL`
- Key tab: `/opt/keycloak/conf/keytabs/keycloak_app.keytab`

## 4. Chuyển ứng dụng sang hostname nội bộ

```bash
bash scripts/stop-local-next.sh
rm -rf shop-*/.next admin-portal/.next
bash scripts/use-local-domain.sh app.ecommerce.local
bash scripts/apply-keycloak-local-domain.sh app.ecommerce.local
npm run dev:docker
```

Script thứ hai thêm redirect URI, bật SPNEGO trong hai flow đăng nhập và tắt xác thực email. Script không xoá dữ liệu.

## 5. Mở port cho máy Windows 10

**Hệ thống chạy trên Linux:** Docker mở port sẵn trên mọi card mạng. Chỉ cần firewall cho phép các port 3000–3400, 8000 và 8080.

**Hệ thống chạy trên WSL:** mở PowerShell quyền Administrator trên Windows thật, đổi đường dẫn theo máy bạn:

```powershell
powershell -ExecutionPolicy Bypass -File "\\wsl$\Ubuntu\home\<user>\ecommerce-platform\scripts\windows-host-portproxy.ps1"
```

Chạy lại script mỗi khi WSL khởi động lại hoặc đổi mạng, vì IP của WSL thay đổi. Các tuỳ chọn:

| Tuỳ chọn | Khi nào dùng |
| --- | --- |
| `-UpdateHostsFile` | Windows thật không phân giải được `app.ecommerce.local` |
| `-AllowAllWslInbound` | Mục kiểm tra HTTP trực tiếp tới WSL báo lỗi |

Kết quả kiểm tra HTTP mới là điều kiện quyết định; TCP thông chưa đủ.

## 6. Cho trình duyệt gửi vé Kerberos

Trên Windows 10, mở **Internet Options** > **Security** > **Local intranet** > **Sites** > **Advanced** và thêm `http://app.ecommerce.local`.

Nếu Chrome hoặc Edge vẫn không gửi vé, thêm policy rồi mở lại trình duyệt:

```powershell
reg add "HKCU\Software\Policies\Google\Chrome" /v AuthServerAllowlist /t REG_SZ /d "app.ecommerce.local" /f
reg add "HKCU\Software\Policies\Microsoft\Edge" /v AuthServerAllowlist /t REG_SZ /d "app.ecommerce.local" /f
```

## 7. Đăng nhập

Đăng nhập Windows 10 bằng `ECOMMERCE\ad-admin`, mở `http://app.ecommerce.local:3400/users`. Kỳ vọng: vào thẳng Admin Portal.

## 8. Kiểm tra

Trên Windows 10:

```powershell
whoami
nslookup app.ecommerce.local
Test-NetConnection app.ecommerce.local -Port 8080
Test-NetConnection app.ecommerce.local -Port 3400
klist   # phải có vé HTTP/app.ecommerce.local sau khi mở web
```

Trên máy chạy hệ thống:

```bash
docker compose logs -f keycloak | grep -iE 'spnego|kerberos|gss|keytab'
```

| Hiện tượng | Nguyên nhân thường gặp |
| --- | --- |
| Hộp thoại đăng nhập của trình duyệt hiện ra | Trình duyệt không lấy được vé: máy chưa vào domain, hoặc chưa làm mục 6. Bấm Cancel để dùng form Keycloak |
| Vẫn thấy form Keycloak | Sai SPN, keytab cũ sau khi đổi mật khẩu, chưa bật mục 3, hoặc giờ các máy lệch quá 5 phút |
| Không mở được trang | Bản ghi DNS trỏ IP cũ, hoặc port chưa mở (mục 5) |
| Vào được nhưng bị `/denied` | Group AD chưa được gán role, xem [active-directory.md](active-directory.md#6-gán-role-theo-group) |
