# mi50fan — điều khiển quạt GPU qua header trên mainboard (Linux + Windows)

Bộ điều khiển quạt cho card AMD Instinct **MI50 / Radeon Pro VII** có quạt tản nhiệt
được nối vào **header 4-pin trên mainboard** (kiểu mod card Trung Quốc phổ biến).

Chỉ dùng hwmon của kernel — không cần driver SuperIO của hãng. Bản Windows 10/11
(`Mi50FanWin`, C#/.NET, LibreHardwareMonitor) nằm trong [`windows/`](windows/) —
tải bản chạy ngay: [`Mi50FanWin-win-x64.zip`](https://github.com/science00000/fan_gpu_oem/releases/download/v1.1.0/Mi50FanWin-win-x64.zip).

## Chức năng

1. **Tự nhận diện chip SuperIO** (Nuvoton NCT6779D và tương tự, qua module kernel `nct6775`) cùng hwmon của GPU amdgpu theo *tên* (số hwmon đổi sau mỗi lần reboot).
2. **Nhận diện quạt GPU đang cắm ở header nào**: quét PWM từng header 20% → 100% và giữ lại các header có tach báo lại; header cho RPM cao nhất được coi là quạt của GPU. (Đã kiểm chứng trên HUANANZHI X99-BD4 bằng cách dừng quạt / theo dõi nhiệt GPU: đúng header thì nhiệt tăng +6 °C trong 90 s.)
3. **Điều khiển theo đường cong** dựa trên nhiệt GPU core + HBM + hotspot, có làm mượt và hysteresis (không bị revving):

   | Nhiệt GPU °C | Quạt % |
   |---|---|
   | 0 | 15 |
   | 40 | 20 |
   | 50 | 35 |
   | 58 | 50 |
   | 65 | 65 |
   | **70** | **75** |
   | 75 | 88 |
   | 82+ | 100 |

   Quy tắc cứng: **dưới 70 °C quạt không bao giờ vượt 75 %**; trên 70 °C được toàn quyền tới 100 %.

## Cài đặt

```bash
sudo mkdir -p /opt/mi50fan
sudo cp mi50fan.py /opt/mi50fan/mi50fan.py
echo nct6775 | sudo tee /etc/modules-load.d/mi50fan.conf   # nạp module SuperIO khi boot
sudo cp mi50fan.service /etc/systemd/system/mi50fan.service
sudo systemctl enable --now mi50fan
```

Chạy thử một lần ở foreground để xem kết quả nhận diện:

```bash
sudo python3 /opt/mi50fan/mi50fan.py
# managing header pwm1 in /sys/class/hwmon/hwmon0; headers seen: [('1', 1004, 4770)]
```

## Xem trạng thái — `fanstatus`

Bộ điều khiển chạy dưới dạng service, nên chạy tay `sudo python3 /opt/mi50fan/mi50fan.py`
sẽ in ra **`another instance running`** (khoá single-instance) — bình thường, service
đang làm việc rồi. Muốn *xem* thôi:

```bash
sudo cp fanstatus.sh /usr/local/bin/fanstatus && sudo chmod +x /usr/local/bin/fanstatus
fanstatus
# service: active
# gpu: 48C hotspot 49C 21W
# hdr1: 0%  1102 RPM      <- header quạt GPU
# hdr2: 0%  1216 RPM
```

Chi tiết hơn khi cần:

```bash
journalctl -u mi50fan --no-pager | tail -20   # log service
systemctl status mi50fan                      # còn sống?
sudo systemctl stop mi50fan && sudo python3 /opt/mi50fan/mi50fan.py   # test thủ công ở foreground
sudo systemctl start mi50fan                  # trả quyền điều khiển lại cho service
```

## Lưu ý

- `fan1_input` phía card trên các card mod này là **hằng số ảo** (~4950) khi quạt nằm trên header mainboard — bỏ qua nó; dùng tach của header.
- Ghi PWM là giá trị thô 0–255; đường cong tính theo %.
- Đã test trên Ubuntu 22.04.5 / kernel 6.8, HUANANZHI X99-BD4 (NCT6779D), MI50 16G crossflash sang VBIOS Radeon Pro VII. Kết quả khi idle: quạt 780 RPM ở 38 °C (trước đó là 4800 RPM cố định).
- Giấy phép kiểu MIT, cùng tinh thần với bản Windows mà dự án này lấy cảm hứng.
