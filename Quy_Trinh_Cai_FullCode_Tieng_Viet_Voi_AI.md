# Quy trình cài Full Code Tiếng Việt (bản Việt hóa) với AI

> Tài liệu ghi lại đúng quy trình đã thực hiện thành công trên Windows 10/11 64-bit (máy thử nghiệm: Windows 10 IoT Enterprise LTSC, 6 GB RAM, không có sẵn Python/Java/ADB).
> Mục tiêu: cài **giả lập Android MuMu** → cài **Full Code Medical Simulation** → áp **gói Việt hóa** → mở app kiểm tra giao diện tiếng Việt.

---

## 0. Chuẩn bị

### 0.1. Phần cứng / hệ điều hành tối thiểu
| Hạng mục | Yêu cầu |
|---|---|
| Windows | 10/11 64-bit, đã bật **ảo hóa (VT-x/AMD-V)** trong BIOS (với máy ảo QEMU cần bật nested virtualization) |
| RAM | ≥ 6 GB (giả lập chiếm ~2 GB) |
| Ổ đĩa | ≥ 10 GB trống (MuMu ~4 GB + Full Code ~0.5 GB + tools ~0.2 GB) |
| Tài khoản | Tài khoản Windows thuộc nhóm **Administrators** (để cài giả lập và driver) |
| Mạng | Internet (tải giả lập, app, JRE, ADB) |

### 0.2. Các file cần có
- Bộ pack Việt hóa: `C:\Users\ad\Downloads\FullCode_VietHoa_Pack_Win_Mac_Linux\FullCode_VietHoa_Pack`
  - `Cai_Viet_Hoa_Windows.bat` — file chạy chính
  - `core\cai_viethoa.py` — script xử lý (kéo APK → chèn file dịch → ký lại → cài đặt)
  - `core\uber-apk-signer-1.3.0.jar`, `core\fc_release.jks` — ký APK
  - `mod\Player\viethoa.js`, `mod\Player\translations\vi_ui.json`, `vi_data.json` — gói ngôn ngữ
- Bộ cài MuMuPlayer 6.0.2 (Global): `C:\Users\ad\Downloads\MuMuPlayer_6.0.2_global_setup.exe`
  - Tải trực tiếp: `https://api.mumuplayer.com/api/dl/win?channel=gw-overseas12` (link 302 → file `.exe`, ~6 MB, online installer)
- (Phương án B) Gói Full Code 3.8.2: `C:\Users\ad\Downloads\FullCode_3.8.2_APKPure.xapk`
  - Tải trực tiếp: `https://d.apkpure.com/b/XAPK/com.minerva_medical.minerva?version=latest`

> **Quan trọng:** quy trình này **không crack, không tải APK trả phí lậu**. App gốc là bản miễn phí trên Google Play (có thể cần Subscription do hãng quản lý). Pack chỉ thay phần giao diện/dịch thuật rồi ký lại để cài đặt.

---

## 1. Cài giả lập MuMuPlayer

### Cách nhanh (AI/terminal chạy hộ)
```powershell
# Chạy installer với quyền Administrator (sẽ hiện UAC – bấm Yes)
Start-Process -FilePath "C:\Users\ad\Downloads\MuMuPlayer_6.0.2_global_setup.exe" -Verb RunAs
```
- Installer là bản online: bấm **Install** → tải ~1,23 GB → tự cài vào `C:\Program Files\Netease\MuMuPlayer`.
- Nếu installer hiện nút **Install**: dùng chuột bấm; hoặc dùng script click chuột (toạ độ) như khi chạy tự động.

### Cách thủ công
1. Chạy `MuMuPlayer_6.0.2_global_setup.exe` → **Yes** cho UAC.
2. Chờ tải xong → mở **MuMuPlayer** (MuMuNxMain).
3. Giả lập mặc định: **Android 15, 4 cores, 2 GB RAM, 960×540** — đủ dùng cho Full Code.

### Kiểm tra đã cài
```powershell
Get-ChildItem "C:\Program Files\Netease\MuMuPlayer"
# Kỳ vọng có: nx_main, nx_device, vms, uninstall.exe ...
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -in 5555,7555,16384 }
# Kỳ vọng: 127.0.0.1:5555, 127.0.0.1:7555, 127.0.0.1:16384 (do MuMuNxDevice.exe lắng nghe)
```

> **Lưu ý:** Không dùng LDPlayer 9.5.48 trên máy ảo này — cài được nhưng kẹt ở màn hình khởi động 59%/98%, không vào được Android. Nguyên nhân thường do xung đột ảo hóa/nested virtualization. MuMu chạy ổn định hơn.

---

## 2. Kết nối ADB & chờ giả lập boot xong

```powershell
$adb = "C:\Program Files\Netease\MuMuPlayer\nx_main\adb.exe"

# Kết nối cổng ADB đầu tiên của MuMu
& $adb start-server
& $adb connect 127.0.0.1:7555
& $adb devices -l
# Kỳ vọng:
# 127.0.0.1:7555   device product:a52sxq model:SM_A528B ...
# emulator-5554    device ... (cùng một giả lập, xuất hiện thêm tuỳ lúc)

# Chờ boot xong (trả về 1)
& $adb -s 127.0.0.1:7555 shell getprop sys.boot_completed
```

- Nếu `failed to connect` → chờ thêm 10–20 giây rồi `adb connect` lại (giả lập đang boot).
- Trong lúc chờ, có thể chụp màn hình kiểm tra:
```powershell
& $adb -s 127.0.0.1:7555 shell screencap -p /sdcard/s.png
& $adb -s 127.0.0.1:7555 pull /sdcard/s.png "C:\Users\ad\AppData\Local\Temp\screen.png"
```

---

## 3. Cài app Full Code (bản gốc) vào giả lập

Chỉ cần **một trong hai cách** dưới đây. Cách A là khuyến nghị của nhà phát triển; Cách B dùng khi không có tài khoản Google.

### Cách A — Qua Google Play (chuẩn, cần tài khoản Google)
1. Mở Google Play trên giả lập (đã có sẵn `com.android.vending`, GMS).
2. Đăng nhập tài khoản Google (bạn tự nhập mật khẩu/2FA trên màn hình giả lập — AI không giữ mật khẩu).
3. Tìm **Full Code Medical Simulation** → **Cài đặt** → mở app 1 lần → đóng app.
4. Chuyển sang **Bước 4**.

### Cách B — Không đăng nhập Google (dùng gói XAPK APKPure)
Gói XAPK 3.8.2 gồm: base (`com.minerva_medical.minerva.apk`) + 4 split (`config.en`, `config.fr`, `config.mdpi`, `config.armeabi_v7a`).

1. Giải nén XAPK (đổi đuôi `.zip` hoặc dùng `ZipFile::ExtractToDirectory`):
```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$dest = "C:\Users\ad\AppData\Local\Temp\opencode\fc_xapk"
[System.IO.Compression.ZipFile]::ExtractToDirectory("C:\Users\ad\Downloads\FullCode_3.8.2_APKPure.xapk", $dest)
```
2. **Lỗi ABI trên MuMu Android 15 (64-bit)**
   - MuMu Android 15 có `abilist = x86_64, arm64-v8a, x86` → **không có `armeabi-v7a`**.
   - Split `config.armeabi_v7a.apk` chỉ chứa `lib/armeabi-v7a/libdatastore_shared_counter.so` (4 KB) nên cài cả bộ sẽ lỗi:
     - `INSTALL_FAILED_NO_MATCHING_ABIS` nếu cài kèm split này.
     - `INSTALL_FAILED_MISSING_SPLIT` nếu bỏ hẳn split này.
   - **Cách xử lý đã kiểm chứng:** tạo lại `config.armeabi_v7a.apk` **không chứa thư mục `lib/`** (giữ manifest) rồi ký lại toàn bộ 5 APK bằng keystore của pack; sau đó cài `install-multiple`.
3. Dùng sẵn JRE + ADB của pack (xem Bước 4.1 để chuẩn bị `tools\`) rồi chạy:
```powershell
$pack = "C:\Users\ad\Downloads\FullCode_VietHoa_Pack_Win_Mac_Linux\FullCode_VietHoa_Pack"
$java = "$pack\tools\jre_windows\jdk-17.0.21.1+2-jre\bin\java.exe"

# 3a. Chuẩn bị thư mục unsigned: copy base + 3 split, tạo lại split ABI không có lib/
#     (chi tiết trong script đính kèm ở mục 7)
# 3b. Ký cả 5 APK bằng keystore của pack
& $java -jar "$pack\core\uber-apk-signer-1.3.0.jar" -a "$work\unsigned" -o "$work\signed" `
  --allowResign --ks "$pack\core\fc_release.jks" --ksAlias fcviethoa `
  --ksPass fcviethoa2026 --ksKeyPass fcviethoa2026

# 3c. Cài lên giả lập
$adb = "$pack\tools\windows\platform-tools\adb.exe"
& $adb connect 127.0.0.1:7555
& $adb -s 127.0.0.1:7555 install-multiple -r `
  "$work\signed\com.minerva_medical.minerva-aligned-signed.apk" `
  "$work\signed\config.armeabi_v7a-aligned-signed.apk" `
  "$work\signed\config.en-aligned-signed.apk" `
  "$work\signed\config.fr-aligned-signed.apk" `
  "$work\signed\config.mdpi-aligned-signed.apk"

# 3d. Kiểm tra đã cài
& $adb -s 127.0.0.1:7555 shell "pm path com.minerva_medical.minerva"
# Kỳ vọng: 5 dòng package:/data/app/.../base.apk + split_config.*.apk
```

> Ghi chú: có thể thử bản "APK gộp" của APKPure (`...b/APK/com.minerva_medical.minerva?versionCode=441`) nhưng bản này vẫn báo `INSTALL_FAILED_MISSING_SPLIT` trên Android 15 → không dùng.

---

## 4. Chạy công cụ Việt hóa của pack

### 4.1. Chuẩn bị môi trường (chỉ lần đầu)
Tool cần **Python 3.8+**, **Java 17**, **ADB**. Nếu máy chưa có, script tự tải; trong trường hợp mạng chặn chứng chỉ SSL của Python, tải thủ công:

```powershell
$pack  = "C:\Users\ad\Downloads\FullCode_VietHoa_Pack_Win_Mac_Linux\FullCode_VietHoa_Pack"
$tools = "$pack\tools"
New-Item -ItemType Directory -Path "$tools\jre_windows","$tools\windows" -Force | Out-Null

# JRE Temurin 17 (~44 MB)
curl.exe -sL -o "$tools\jre_windows\jre.zip" `
  "https://api.adoptium.net/v3/binary/latest/17/ga/windows/x64/jre/hotspot/normal/eclipse"
Expand-Archive "$tools\jre_windows\jre.zip" "$tools\jre_windows" -Force
Remove-Item "$tools\jre_windows\jre.zip"

# Android platform-tools (~8 MB)
curl.exe -sL -o "$tools\windows\platform-tools.zip" `
  "https://dl.google.com/android/repository/platform-tools-latest-windows.zip"
Expand-Archive "$tools\windows\platform-tools.zip" "$tools\windows" -Force
Remove-Item "$tools\windows\platform-tools.zip"
```
- Python portable: chạy `Cai_Viet_Hoa_Windows.bat` lần đầu, script tự tải `tools\python_win` (~11 MB).

### 4.2. Chạy cài Việt hóa
```powershell
$pack = "C:\Users\ad\Downloads\FullCode_VietHoa_Pack_Win_Mac_Linux\FullCode_VietHoa_Pack"
$env:PYTHONUTF8 = "1"
$env:PYTHONIOENCODING = "utf-8"
cmd.exe /c "chcp 65001 >nul & cd /d `"$pack`" && (echo 1) | Cai_Viet_Hoa_Windows.bat"
```
- `PYTHONUTF8=1`: bắt buộc khi chạy qua pipe/terminal không phải console thật, tránh lỗi `UnicodeEncodeError: 'charmap' codec can't encode...`.
- `echo 1`: nếu script thấy 2 thiết bị ADB (`127.0.0.1:7555` và `emulator-5554`), nó hỏi chọn thiết bị → nhập `1` (cả hai đều là giả lập MuMu).
- Quá trình (~1–2 phút):
  - `[1/5]` tìm giả lập, chọn thiết bị
  - `[2/5]` `pm path com.minerva_medical.minerva` → `adb pull` toàn bộ APK gốc về thư mục tạm
  - `[3/5]` chèn `assets/webapp/Player/viethoa.js`, `Player/translations/vi_ui.json`, `vi_data.json`, sửa `Player.html`/`index.html` để nạp `viethoa.js`, sửa timestamp `manifest.json`
  - `[4/5]` ký lại bằng `uber-apk-signer` + `fc_release.jks`
  - `[5/5]` `adb uninstall` bản cũ rồi `adb install-multiple --no-incremental`
- Kết thúc phải thấy:
```
  [HOÀN TẤT] Đã cài đặt xong Full Code Tiếng Việt!
  Mở ứng dụng và đăng nhập lại tài khoản để sử dụng.
```

---

## 5. Kiểm tra sau khi cài

```powershell
$adb = "$pack\tools\windows\platform-tools\adb.exe"
& $adb connect 127.0.0.1:7555
& $adb -s 127.0.0.1:7555 shell monkey -p com.minerva_medical.minerva -c android.intent.category.LAUNCHER 1
Start-Sleep -Seconds 20
& $adb -s 127.0.0.1:7555 shell screencap -p /sdcard/check.png
& $adb -s 127.0.0.1:7555 pull /sdcard/check.png "C:\Users\ad\Downloads\check_fullcode.png"
```
- Ảnh kiểm tra phải hiện giao diện tiếng Việt, ví dụ:
  - “Quyết định lâm sàng thực tế, không lo hậu quả”
  - Nút “Bắt đầu”, dòng “Đã có tài khoản? Đăng nhập”
  - Tab dưới: “Trang chủ”, “Hồ sơ”, “Thư viện ca bệnh”...
- Mở app trên giả lập → đăng nhập tài khoản Full Code của bạn để dùng.

---

## 6. Xử lý sự cố thường gặp

| Lỗi | Nguyên nhân | Cách xử lý |
|---|---|---|
| LDPlayer kẹt 59%/98%, không vào Android | Xung đột ảo hóa / image lỗi | Gỡ LDPlayer, dùng MuMuPlayer 6.0.2 |
| `no connection could be made ... 10061` khi `adb connect` | Giả lập chưa boot xong / ADB chưa bật | Chờ thêm, kiểm tra tiến trình `MuMuNxDevice`, thử cổng `7555`, `16384`, `5555` |
| `adb` báo daemon khởi động lại liên tục | Tiến trình con bị dọn giữa các lệnh shell rời rạc | Chạy các lệnh `adb` trong **cùng một** lệnh/script, hoặc dùng `adb -P 5039 start-server` |
| `UnicodeEncodeError: 'charmap' codec...` | Python in tiếng Việt ra pipe với codepage cp1252 | Đặt `PYTHONUTF8=1`, `PYTHONIOENCODING=utf-8` (hoặc chạy trực tiếp bằng cửa sổ cmd) |
| `SSL: CERTIFICATE_VERIFY_FAILED` khi script tự tải JRE/ADB | Python portable không xác thực được chứng chỉ | Tải thủ công JRE + platform-tools như mục 4.1 |
| `INSTALL_FAILED_NO_MATCHING_ABIS` | Split `armeabi_v7a` (32-bit) trên giả lập chỉ 64-bit | Bỏ `lib/` khỏi split ABI, ký lại bộ 5 APK (mục 3 Cách B) |
| `INSTALL_FAILED_MISSING_SPLIT` | Không cài split ABI/density bắt buộc | Cài đủ 5 split; dùng bản XAPK gốc, không dùng APK gộp APKPure |
| `Phiên bản ứng dụng hiện tại không tương thích` | `Player.html` không chứa thẻ `<script src="/Player/Player.js"></script>` | Dùng đúng phiên bản app mà pack hỗ trợ (đã test tốt với 3.8.2) |
| Play Store đòi đăng nhập | Giả lập mới chưa có tài khoản Google | Đăng nhập Google, hoặc dùng Cách B (XAPK) như trên |
| Script hỏi “Nhập số (1-2)” | Có 2 entry ADB cho cùng giả lập | Nhập `1` (hoặc `2`), cả hai đều trỏ về MuMu |

---

## 7. Script PowerShell tham khảo (mục 3 Cách B – tạo split ABI & ký)

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$src  = "C:\Users\ad\AppData\Local\Temp\opencode\fc_xapk"
$work = "C:\Users\ad\AppData\Local\Temp\opencode\fc_build"
Remove-Item $work -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Path "$work\unsigned","$work\signed" -Force | Out-Null
Copy-Item "$src\com.minerva_medical.minerva.apk","$src\config.en.apk","$src\config.fr.apk","$src\config.mdpi.apk" "$work\unsigned\"

# Tạo lại config.armeabi_v7a.apk không chứa lib/
$orig = [System.IO.Compression.ZipFile]::OpenRead("$src\config.armeabi_v7a.apk")
$fs = [System.IO.File]::Create("$work\unsigned\config.armeabi_v7a.apk")
$outZip = New-Object System.IO.Compression.ZipArchive($fs, [System.IO.Compression.ZipArchiveMode]::Create)
foreach ($e in $orig.Entries) {
    if ($e.FullName -like 'lib/*') { continue }
    $ne = $outZip.CreateEntry($e.FullName, [System.IO.Compression.CompressionLevel]::Optimal)
    $i = $e.Open(); $o = $ne.Open(); $i.CopyTo($o); $o.Close(); $i.Close()
}
$outZip.Dispose(); $fs.Close(); $orig.Dispose()

# Ký bằng keystore của pack
$pack = "C:\Users\ad\Downloads\FullCode_VietHoa_Pack_Win_Mac_Linux\FullCode_VietHoa_Pack"
$java = (Get-ChildItem "$pack\tools\jre_windows" -Recurse -Filter java.exe | Select-Object -First 1).FullName
& $java -jar "$pack\core\uber-apk-signer-1.3.0.jar" -a "$work\unsigned" -o "$work\signed" `
  --allowResign --ks "$pack\core\fc_release.jks" --ksAlias fcviethoa `
  --ksPass fcviethoa2026 --ksKeyPass fcviethoa2026
```

---

## 8. Ghi chú pháp lý & an toàn

- Đây là **bản vá giao diện/ngôn ngữ cộng đồng**, không phải bản phát hành chính thức của Minerva Medical, Inc.
- Tài khoản, dữ liệu tiến độ và gói Subscription vẫn do hệ thống Full Code quản lý; bản vá không mở khóa tính năng trả phí.
- Khi app gốc có bản cập nhật mới: vào Google Play tải bản mới (hoặc tải lại XAPK), mở app 1 lần, rồi **chạy lại Bước 4** với bản pack tương thích.
- Khi cần quay lại bản gốc tiếng Anh: gỡ app trong giả lập rồi cài lại từ Google Play.
