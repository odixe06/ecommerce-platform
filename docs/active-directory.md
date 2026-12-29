# Active Directory và LDAP

Hướng dẫn đưa nhân sự nền tảng từ Windows Server AD vào Keycloak. Khi chưa dựng AD, dùng tài khoản `admin1` để thử Admin Portal.

Ví dụ trong tài liệu dùng:

| | Giá trị |
| --- | --- |
| Domain / NetBIOS | `ecommerce.local` / `ECOMMERCE` |
| Domain Controller | `DC01`, IP `192.168.1.50` |
| Gateway | `192.168.1.1` |
| Máy trạm | Windows 10, cài trong VMware |

Hãy đổi IP theo mạng của bạn.

## 1. Mạng VMware

Đặt card mạng của cả hai máy ảo ở chế độ **Bridged** để chúng cùng dải mạng với máy thật. Nếu máy ảo không có mạng, mở **Virtual Network Editor** và trỏ VMnet0 vào đúng card Wi-Fi hoặc LAN đang dùng. Không cần chọn "Replicate physical network connection state".

## 2. Dựng Domain Controller

Các lệnh trong mục 2 và 3 chạy trên Windows Server 2016 trở lên, bằng PowerShell quyền Administrator.

Đặt tên máy và IP tĩnh:

```powershell
Rename-Computer -NewName "DC01"
$nic = Get-NetAdapter | Where-Object Status -eq "Up" | Select-Object -First 1
New-NetIPAddress -InterfaceIndex $nic.InterfaceIndex -IPAddress "192.168.1.50" -PrefixLength 24 -DefaultGateway "192.168.1.1"
Set-DnsClientServerAddress -InterfaceIndex $nic.InterfaceIndex -ServerAddresses "127.0.0.1"
Restart-Computer
```

Cài AD DS và tạo forest. Lệnh sẽ hỏi mật khẩu khôi phục (DSRM), sau đó máy tự khởi động lại:

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "ecommerce.local" -DomainNetbiosName "ECOMMERCE" `
  -DomainMode "Win2012R2" -ForestMode "Win2012R2" -InstallDns -Force
```

Kiểm tra và mở port LDAP:

```powershell
Get-ADDomain
New-NetFirewallRule -DisplayName "LDAP 389" -Direction Inbound -Protocol TCP -LocalPort 389 -Action Allow
```

## 3. Tạo OU, group và user

| AD group | Realm role |
| --- | --- |
| `Platform-Admins` | `admin` |
| `Ecommerce-Admins` | `ecommerce_admin` |
| `Food-Admins` | `food_admin` |
| `Pay-Admins` | `pay_admin` |

```powershell
$domain  = "DC=ecommerce,DC=local"
$svcPass = Read-Host "Mật khẩu keycloak-svc" -AsSecureString
$usrPass = Read-Host "Mật khẩu các user admin" -AsSecureString

"Admins", "Groups", "ServiceAccounts" | ForEach-Object {
  New-ADOrganizationalUnit -Name $_ -Path $domain
}

# Tài khoản để Keycloak đọc AD
New-ADUser -Name "keycloak-svc" -SamAccountName "keycloak-svc" `
  -UserPrincipalName "keycloak-svc@ecommerce.local" -Path "OU=ServiceAccounts,$domain" `
  -AccountPassword $svcPass -Enabled $true -PasswordNeverExpires $true

# Group và user mẫu cho từng role
@{
  "ad-admin"     = "Platform-Admins"
  "ad-ecommerce" = "Ecommerce-Admins"
  "ad-food"      = "Food-Admins"
  "ad-pay"       = "Pay-Admins"
}.GetEnumerator() | ForEach-Object {
  New-ADGroup -Name $_.Value -GroupScope Global -Path "OU=Groups,$domain"
  New-ADUser -Name $_.Key -SamAccountName $_.Key -UserPrincipalName "$($_.Key)@ecommerce.local" `
    -EmailAddress "$($_.Key)@ecommerce.local" -Path "OU=Admins,$domain" `
    -AccountPassword $usrPass -Enabled $true
  Add-ADGroupMember -Identity $_.Value -Members $_.Key
}

Get-ADUser -Filter * -SearchBase "OU=Admins,$domain" -Properties MemberOf | Select-Object Name, MemberOf
```

## 4. Đưa máy Windows 10 vào domain

Bước này chỉ cần cho [Desktop SSO](desktop-sso-kerberos.md). Chạy trên Windows 10 bằng PowerShell quyền Administrator:

```powershell
$nic = Get-NetAdapter | Where-Object Status -eq "Up" | Select-Object -First 1
Set-DnsClientServerAddress -InterfaceIndex $nic.InterfaceIndex -ServerAddresses "192.168.1.50"
ipconfig /flushdns
ping ecommerce.local
Add-Computer -DomainName "ecommerce.local" -Credential "ECOMMERCE\Administrator" -Restart
```

Sau khi khởi động lại, chọn **Other user** và đăng nhập `ECOMMERCE\ad-admin`.

## 5. Kết nối Keycloak với AD

Kiểm tra container Keycloak gọi được tới DC:

```bash
docker compose exec keycloak bash -c \
  'timeout 3 bash -c "</dev/tcp/192.168.1.50/389" && echo REACHABLE || echo UNREACHABLE'
```

Trong Admin Console, chọn realm **`ecommerce-realm`** (không phải `master`) > **User federation** > **Add LDAP provider**:

| Trường | Giá trị |
| --- | --- |
| Vendor | Active Directory |
| Connection URL | `ldap://192.168.1.50:389` |
| Bind type | simple |
| Bind DN | `CN=keycloak-svc,OU=ServiceAccounts,DC=ecommerce,DC=local` |
| Bind credentials | Mật khẩu `keycloak-svc` |
| Edit mode | `READ_ONLY` |
| Users DN | `OU=Admins,DC=ecommerce,DC=local` |
| Username LDAP attribute | `sAMAccountName` |
| RDN LDAP attribute | `cn` |
| UUID LDAP attribute | `objectGUID` |
| User object classes | `person, organizationalPerson, user` |

Bấm **Test connection** và **Test authentication**, lưu lại, rồi chọn **Sync all users**. Các biến `LDAP_*` trong `.env.example` chỉ để ghi chú, Keycloak không đọc chúng.

User AD dùng email nội bộ không nhận được thư, nên cần tắt xác thực email. Script `apply-keycloak-local-domain.sh` đã làm việc này.

## 6. Gán role theo group

Mở LDAP provider > **Mappers** > **Add mapper**:

| Trường | Giá trị |
| --- | --- |
| Name | `ad-groups` |
| Mapper type | `group-ldap-mapper` |
| LDAP Groups DN | `OU=Groups,DC=ecommerce,DC=local` |
| Group Name LDAP Attribute | `cn` |
| Group Object Classes | `group` |
| Membership LDAP Attribute | `member` |
| Membership Attribute Type | `DN` |
| Mode | `READ_ONLY` |
| User Groups Retrieve Strategy | `LOAD_GROUPS_BY_MEMBER_ATTRIBUTE` |

Lưu, chọn **Sync LDAP groups to Keycloak**, rồi vào **Groups** và gán realm role cho từng group theo bảng ở mục 3.

Kiểm tra bằng cách đăng nhập Admin Portal với `ad-admin` (thấy mọi mục) và `ad-ecommerce` (chỉ thấy phần Ecommerce).

## 7. Thu hồi quyền

Vô hiệu hoá user trên AD hoặc gỡ khỏi group:

```powershell
Disable-ADAccount -Identity "ad-ecommerce"
```

Token đang dùng còn hiệu lực tối đa 5 phút. Lần refresh sau đó bị từ chối và ứng dụng đăng xuất người dùng. Muốn có hiệu lực ngay, xoá phiên của user trong Keycloak **Sessions**.

## 8. Lỗi thường gặp

| Hiện tượng | Kiểm tra |
| --- | --- |
| Test connection lỗi | IP và port, chế độ Bridged, firewall trên DC |
| Test authentication lỗi | Bind DN, mật khẩu `keycloak-svc` |
| Không đồng bộ được user nào | Users DN, user có nằm trong `OU=Admins` không |
| Đăng nhập được nhưng bị `/denied` | Đã đồng bộ group và gán role cho group chưa |
| `Failed to send email` | Tắt **Verify email** trong Realm settings > Login và gỡ required action của user |
| Đúng mật khẩu vẫn bị từ chối | Tài khoản bị khoá, hoặc giờ của DC lệch với máy chạy Keycloak |
