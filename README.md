1. Hướng dẫn chi tiết về mã nguồn (Code)
A. Cấu trúc tổng thể của file code (win-net-toolkit.ps1)
Một script PowerShell chạy qua irm | iex tốt nhất nên chia rõ thành 3 phần:

Phần khai báo & cấu hình đầu file:

#Requires -RunAsAdministrator: Yêu cầu chạy với quyền quản trị viên.

$ErrorActionPreference = "Continue": Khi một lệnh gặp lỗi nhỏ (ví dụ một file đang bị khóa trong thư mục Temp), script vẫn tiếp tục chạy các bước sau thay vì dừng ngang.

[Console]::OutputEncoding = [System.Text.Encoding]::UTF8: Giúp hiển thị tiếng Việt có dấu trên terminal chuẩn hơn.

Phần hàm chức năng (function ...): Tách riêng từng tác vụ (Repair-NetworkFull, Repair-WindowsSystem, Clean-WindowsJunk, Install-EssentialApps, Show-SystemQuickReport) để dễ đọc, dễ sửa và dễ thêm bớt tính năng sau này.

Phần vòng lặp Menu (while ($true)): Hiển thị giao diện chọn số và gọi đúng hàm tương ứng.

B. Cách đọc và tùy biến từng khối code
Đổi hoặc thêm DNS:
Tìm dòng:

PowerShell
Set-DnsClientServerAddress -InterfaceIndex $adapter.ifIndex -ServerAddresses ("1.1.1.1", "8.8.8.8")
Bạn có thể sửa cặp địa chỉ IP DNS theo nhu cầu (ví dụ dùng DNS khác hoặc thêm IP dự phòng).

Thêm/bớt phần mềm trong mục cài đặt (winget):
Sửa mảng $apps theo mẫu:

PowerShell
@{ Name = "Tên hiển thị"; Id = "Publisher.PackageName" }
Lưu ý: Dấu phẩy , giữa các phần tử trong mảng rất quan trọng; nếu thiếu dấu phẩy khi thêm dòng mới, PowerShell sẽ báo lỗi cú pháp.

Thêm chức năng mới vào menu:

Viết một hàm mới, ví dụ function Do-Something { ... }.

Thêm dòng hiển thị [6] ... trong while ($true).

Thêm nhánh "6" { Do-Something } vào khối switch ($opt).

C. Cách đưa code lên GitHub & chạy qua irm | iex
Tạo file mới trên GitHub (ví dụ code hoặc toolkit.ps1) trên nhánh main và dán mã vào, sau đó Commit changes.

Lấy link Raw (thay blob thành raw.githubusercontent.com):

Plaintext
https://raw.githubusercontent.com/anhduytan2000-netizen/caidat/main/code
Mở PowerShell (Admin) và chạy:

---PowerShell
-----------------------------------------------------------------------------------
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/caidat/main/code" | iex
-----------------------------------------------------------------------------------
2. Lưu ý chi tiết khi viết, sửa và chạy code
Lưu ý về cú pháp & môi trường PowerShell
Mã hóa file (UTF-8 with BOM): Khi lưu file .ps1 trên trình soạn thảo để đưa lên GitHub, nên lưu dạng UTF-8 (hoặc UTF-8 with BOM nếu dùng Windows PowerShell 5.1) để ký tự tiếng Việt trong chuỗi Write-Host không bị lỗi font.

Cẩn thận dấu ngoặc kép và ký tự đặc biệt: Trong PowerShell, chuỗi nằm trong "..." sẽ phân tích biến ($var) và ký tự thoát (`). Nếu không muốn PowerShell tự phân tích biến bên trong chuỗi, hãy dùng '...' hoặc thoát ký tự đúng cách.

Tránh dùng alias khó đọc trong code chia sẻ: Dùng tên lệnh đầy đủ hoặc rõ ràng (như Write-Host, Remove-Item, Get-NetAdapter) giúp dễ bảo trì về sau hơn là dùng quá nhiều tên viết tắt.

Lưu ý khi chạy trực tiếp qua irm | iex
Không dùng Read-Host / ReadKey nếu chạy không tương tác: Script có menu và Read-Host chỉ phù hợp khi bạn chạy trực tiếp trên cửa sổ PowerShell tương tác. Nếu sau này bạn đưa vào tác vụ tự động nền (không có người gõ phím), các lệnh chờ nhập phím sẽ làm script đứng chờ.

Độ trễ cập nhật link Raw: Sau khi sửa code trên GitHub, nếu chạy lại irm ... | iex ngay mà vẫn thấy bản cũ, hãy chờ vài giây hoặc kiểm tra xem bạn đã commit đúng nhánh và đúng tên file chưa.

Rủi ro bảo mật của iex: Invoke-Expression chạy thẳng mã tải về từ mạng. Chỉ nên dùng với link của chính bạn hoặc nguồn tin cậy tuyệt đối; nếu cần kiểm soát chặt hơn, có thể tải về file tạm rồi mới chạy sau khi kiểm tra.

Lưu ý an toàn cho từng tác vụ trong code
Reset mạng (netsh winsock reset / netsh int ip reset): Có thể làm ngắt kết nối mạng tạm thời và yêu cầu khởi động lại máy để có hiệu lực hoàn toàn.

Dọn thư mục hệ thống (Remove-Item ... -Recurse -Force): Luôn viết đường dẫn chính xác (không để trống biến đường dẫn) để tránh xóa nhầm thư mục ngoài ý muốn. Các file đang mở bởi tiến trình khác sẽ được bỏ qua nhờ -ErrorAction SilentlyContinue.

Cài đặt qua winget: Cần có mạng internet ổn định và gói winget khả dụng trên máy đích.
