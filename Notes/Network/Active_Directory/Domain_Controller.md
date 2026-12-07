# Domain Controller
## Lý thuyết
Domain Controller (DC) là máy chủ trung tâm trong hệ thống mạng Windows Server, chịu trách nhiệm lưu trữ cơ sở dữ liệu thư mục (Active Directory) và quản lý việc xác thực (Authentication), phân quyền (Authorization) cho toàn bộ người dùng, máy trạm và tài nguyên trong một Domain.

### Các thành phần cốt lõi của Domain Controller
- Active Directory Database (NTDS.dit): Cơ sở dữ liệu lưu trữ toàn bộ thông tin về các đối tượng (Objects) như Users, Groups, Computers, Printers và Policy.

- LDAP / LDAPS / CLDAP : Giao thức nền tảng để truy vấn, xác thực, quản lý các đối tượng trong database AD và đóng vai trò cốt lõi trong cơ chế DC Locator. [Note](../Directory_Services/LDAP_&_CLDAP.md)

- Kerberos Key Distribution Center (KDC): Dịch vụ cấp phát vé xác thực (Ticket-Granting Service & Authentication Service), là phương thức xác thực mặc định và an toàn nhất trên Windows AD. [Note](../Authentication/Kerberos.md)

- NTLM Authentication: Giao thức xác thực cũ hơn, được sử dụng cho mục đích tương thích ngược. [Note](../Authentication/NTLM.md)

- DNS Server: Định vị máy chủ DC và các dịch vụ mạng (thông qua các bản ghi SRV như _kerberos, _ldap).

- Group Policy Engine: Áp đặt các chính sách bảo mật, cấu hình phần mềm và hạn chế quyền hạn đồng loạt xuống các máy trạm (GPO).

- SYSVOL Folder: Thư mục chia sẻ lưu trữ các kịch bản đăng nhập (scripts) và chính sách Group Policy để đồng bộ giữa các DC.

### Thành phần phụ trợ / Legacy (Tùy chọn)
- WINS Server: Dịch vụ phân giải tên NetBIOS thành địa chỉ IP qua nhiều subnet (routed network), chủ yếu phục vụ các hệ thống hoặc ứng dụng Windows đời cũ. [Note](../Name_Resolution/WINS_Server.md)

## Các kỹ thuật tấn công Domain Controller
### GPP Passwords
GPP Passwords (Group Policy Preferences Passwords) là lỗ hổng khi mật khẩu được lưu ở trường `cpassword` trong các file `.xml` tại `SYSVOL`. `cpassword` được mã hóa bằng SHA-256 cố định cho toàn bộ hệ điều hành Windows trên thế giới dẫn đến chỉ cần dùng 1 tài khoản user để có thể xem `SYSVOL` và lấy được mật khẩu. Bản vá lỗi không còn cho phép tạo và sửa mật khẩu qua GPP nhưng cũng không tự động xóa các file `cpassword` cũ.

AES private key: [link](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gppref/2c15cbf0-f086-4c74-8b70-1f2fa45dd4be?redirectedfrom=MSDN)

Sử dụng `Get-GPPPassword` từ `Powersploit` để lấy và giải mã `cpassword`
``` powershell
Get-Content .\Get-GPPPassword.ps1 -Raw | Invoke-Expression
Get-GPPPassword
```

### DCSync
Kẻ tấn công giả mạo DC và thực hiện đồng bộ dữ liệu với DC để trích xuất hash mật khẩu. Từ một tài khoản người dùng, kẻ tấn công có thể gửi yêu cầu đồng bộ tới DC khi có các quyền:
- Replicating Directory Changes
- Replicating Directory Changes All

Sử dụng `mimikatz` để thực hiện DCSync
``` bash
lsadump::dcsync /domain:[domain_name] /user:[user_name]
```

### PrinterBug
Kẻ tấn công lợi dụng Print spooler - một dịch vụ cũ được chạy mặc định, các hàm `RpcRemoteFindFirstPrinterChangeNotification` và `RpcRemoteFindFirstPrinterChangeNotificationEx` của chương trình có thể bị lợi dụng để ép server kết nối đến máy của kẻ tấn công, từ đó có thể thực hiện khai thác Unconstrained Delegation hoặc NTLM Relay

### PKI - ESC1
Kẻ tấn công nhắm đến dịch vụ cấp chứng chỉ Active Directory Certificate Services (AD CS). Việc cấu hình sai mẫu chứng chỉ dẫn đến lỗ hổng ESC1:
- Cho phép người dùng thường đăng ký
- Không cần người phê duyệt cấp chứng chỉ
- Dùng được để đăng nhập vào hệ thống
- Người cấp quyền tự điền tên chủ sở hữu

Có thể sử dụng công cụ `Certify.exe` để tìm mẫu chứng chỉ bị cấu hình sai
``` bash
.\Certify.exe find /vulnerable
.\Certify.exe request /ca:[CA_Name] /template:[Template Name] /altname:[user_name]
```
Sau khi lấy được chứng chỉ cùng với RSA thì cần chuyển định dạng `.pem` sang `.pfx` để công cụ `Rebeus.exe` xử lý được
``` bash
openssl pkcs12 -in [cert_pem] -keyex -CSP "Microsoft Enhanced Cryptographic Provider v1.0" -export -out [cert_pfx]
```
```
.\Rubeus.exe asktgt /domain:[domain_name] /user:[user_name] /certificate:[cert_pfx] /dc:[dc_name] /ptt
```