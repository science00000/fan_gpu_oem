# Mi50FanWin — bản Windows 10/11

Hoạt động giống `mi50fan` trên Linux: điều khiển **header 4-pin trên mainboard**
nơi quạt tản của card mod MI50 / Radeon Pro VII đang cắm, cùng cơ chế tự nhận diện
(quét PWM → tach phản hồi → RPM cao nhất = quạt GPU) và cùng đường cong —
**chặn cứng 75 % khi dưới 70 °C**, trên 70 °C được tới 100 %.

Xây trên [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)
(Nuvoton/IT87xx SuperIO + cảm biến GPU AMD/NVIDIA). C# / .NET 8, exe single-file
self-contained — không cần cài runtime.

## Sử dụng

1. `Mi50FanWin.exe --detect` — liệt kê các header quạt của mainboard và chỉ ra header nào phản hồi PWM (an toàn: mỗi quạt chỉ quay thử ~6 s).
2. `Mi50FanWin.exe --temp` — in nhiệt GPU 5 lần (kiểm tra cảm biến).
3. `Mi50FanWin.exe` — chạy bộ điều khiển (in `gpu=..C -> ..% fan=..RPM` mỗi 2 s).
3b. `Mi50FanWin.exe --gui` — cửa sổ monitor nhỏ luôn trên cùng: nhiệt GPU, % quạt, RPM và đường cong với điểm đánh dấu tại mức hiện tại. Nút minimize ẩn xuống **khay hệ thống** (double-click icon khay để mở lại; chuột phải để Open/Exit). Trên Windows 11 icon có thể nằm trong khay phụ (`^`) — kéo ra hoặc bật trong Settings > Tray icons.
4. `install_task.bat` — cài thành scheduled task chạy khi đăng nhập với quyền administrator (cần driver Ring0 để truy cập SuperIO).

**Bắt buộc chạy với quyền Administrator**, không thì không truy cập được chip SuperIO.

## Build

```
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

Output: `bin/Release/net8.0/win-x64/publish/Mi50FanWin.exe` (~70 MB).

## Tải bản dựng sẵn

[`Mi50FanWin-win-x64.zip`](https://github.com/science00000/fan_gpu_oem/releases/download/v1.1.0/Mi50FanWin-win-x64.zip)
— gồm `Mi50FanWin.exe` (single-file, self-contained), driver `Mi50FanWin.sys`,
`install_task.bat` và README này. Giải nén rồi chạy `Mi50FanWin.exe --gui` hoặc
`install_task.bat` (double-click, UAC sẽ hỏi quyền).

## Lưu ý

- Đã kiểm chứng trên ASUS ProArt B650 (đọc được nhiệt GPU + liệt kê được thiết bị mainboard). Điều khiển quạt SuperIO cần hardware monitor của mainboard được LibreHardwareMonitor lộ ra — board HUANANZHI X99 (NCT6779) hỗ trợ được; một số board mới ẩn quạt cho tới khi bật "SuperIO monitoring" trong BIOS.
- Nếu quét mà không header nào phản hồi, kiểm tra lại dây 4-pin và chế độ điều khiển quạt trong BIOS (PWM, không phải DC) cho header đó.
