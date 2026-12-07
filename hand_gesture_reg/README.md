# Nhận dạng cử chỉ bàn tay trên máy tính

Đây là chương trình Python dùng camera, OpenCV, MediaPipe và NumPy để nhận dạng bàn tay, sau đó gửi MQTT telemetry tới CoreIoT. Nó chạy trên máy tính có camera; ESP32 không chạy MediaPipe.

## File và luồng xử lý

| File | Vai trò |
|---|---|
| `offline_test.py` | Chỉ mở camera và hiển thị kết quả nhận dạng, không kết nối MQTT |
| `main.py` | Nhận dạng và gửi telemetry khi lệnh thay đổi |
| `requirements.txt` | OpenCV, MediaPipe, NumPy, Paho MQTT; chưa khóa đầy đủ phiên bản |

`VideoCapture(0)` → frame BGR → RGB → `hands.process()` → 21 landmarks → hàm heuristic → lệnh → vẽ bàn tay và hiển thị cửa sổ.

MediaPipe cung cấp landmark; phân loại `FIST`/`OPEN PALM` ở đây là quy tắc do code viết, không phải một model gesture riêng đã huấn luyện trong repo:

- `is_fist`: khoảng cách Euclid 2D trung bình từ các điểm `[4,8,12,16,20]` tới cổ tay điểm `0` nhỏ hơn `0.12` → `FAN_OFF`.
- `is_open_palm`: trung bình khoảng cách từ `[8,12,16,20]` tới cổ tay lớn hơn `0.25` → `FAN_ON`.
- Không thỏa điều kiện → `NONE`, không gửi lệnh.

Khoảng cách dùng tọa độ normalized của ảnh nên phụ thuộc kích thước bàn tay trong khung hình. Di chuyển gần/xa, xoay tay, nền hoặc ánh sáng khác có thể làm đổi kết quả. Không có số đo accuracy trong repo.

## Chạy từng bước

Từ thư mục gốc repository:

```bash
cd hand_gesture_reg
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python offline_test.py
```

ESC thoát cửa sổ. Cấp quyền camera cho terminal/IDE; nếu không có frame, kiểm tra camera index, quyền truy cập và phần mềm khác đang chiếm camera. Nhãn trong offline test ghi LED ON/OFF nhưng bản MQTT dùng lệnh FAN ON/OFF; đó là khác biệt nhãn demo.

Sau khi offline chạy được, chỉnh `BROKER_ADDRESS`, `PORT`, `ACCESS_TOKEN` trong `main.py` bằng cấu hình của bạn rồi chạy:

```bash
python main.py
```

Code hiện đọc trực tiếp hằng trong source, **chưa hỗ trợ tự lấy token từ biến môi trường**. Nên chuyển sang cấu hình môi trường trước khi chia sẻ repo. Không dùng token đang nằm sẵn trong code làm credential của bạn.

### Tương thích dependency

Source dùng `mp.solutions.hands` và callback MQTT kiểu cũ. `mediapipe>=0.10.0` không bảo đảm mọi bản cài mới đều có API phù hợp; cần chọn bản có API này hoặc migrate code sau khi kiểm tra wheel cho Python/OS của bạn. Không có môi trường khóa phiên bản đã được xác nhận trong repo.

Paho 2.x version hóa callback. Khi dùng 2.x, cần chọn API callback phù hợp hoặc chuyển callbacks sang VERSION2; không giả định `mqtt.Client("PythonSubscriber")` của các demo khác còn mang nghĩa cũ. Xem [hướng dẫn migration chính thức](https://eclipse.dev/paho/files/paho.mqtt.python/html/migrations.html). Các lệnh cài ở trên là quy trình khởi đầu, không phải cam kết chạy được trên mọi Python.

## Dữ liệu MQTT và điều kiện để quạt bật

`main.py` dùng MQTT port 1883, token làm username và publish QoS 1 tới `v1/devices/me/telemetry`:

```json
{"method":"setValue","cmd":"FAN_ON"}
```

`method=setValue` ở đây chỉ là field telemetry. Firmware active nhận RPC `setFanStatus`, không có RPC `setValue`. Cần cấu hình rule chain trên cloud: lọc `cmd` → đổi originator tới ESP32 đích → chuyển thành `{"method":"setFanStatus","params":true}` hoặc `false` → gọi RPC.

Các file export rule nằm trong hai thư mục gesture lồng trong project firmware, không ở thư mục này. Chúng tham chiếu tên thiết bị `board_esp32` và ID rule chain riêng của môi trường cũ; phải ánh xạ lại, kiểm tra connection và payload thực tế. Đọc [README gesture Lab2](../YoloUNO_DHT20_Lab2/hand_gesture_reg/README.md).

Client Python subscribe `v1/devices/me/rpc/request/+` nhưng callback chỉ in message nhận được; không điều khiển GPIO hoặc chuyển tiếp RPC cho ESP32.

## Chống gửi lặp hiện tại và hạn chế

Chỉ gửi khi lệnh khác `last_cmd` và `cooldown<=0`, rồi chờ 15 frame. Vì cooldown tính theo frame, 15 frame ở 15 FPS mất khoảng 1 giây, ở 30 FPS khoảng 0.5 giây. Đây chưa phải xác nhận cử chỉ ổn định liên tiếp. `last_cmd` không reset khi mất tay và không chờ thiết bị ACK; nếu lệnh lỗi hoặc thiết bị đổi trạng thái từ đường khác, giữ nguyên cử chỉ có thể không gửi lại.

Cải tiến nên làm: tách classifier để unit test bằng landmark giả; chuẩn hóa theo kích thước lòng bàn tay; dùng đồng hồ monotonic và khoảng ổn định; kiểm tra kết quả publish; retry hữu hạn; thêm request ID và xác nhận state từ ESP32; cleanup camera/MQTT trong `try/finally`.

## Phân biệt các bản sao

- Bản thư mục gốc này có định nghĩa đủ `is_fist` và `is_open_palm`.
- Hai bản `*/hand_gesture_reg/main.py` trong project firmware dùng `import utils.py`; đây là import sai module, trong khi `utils.py` rỗng và hai hàm còn thiếu. Chúng parse được cú pháp nhưng không chạy được nguyên trạng.
- Chỉ Lab2 có `gesture_server.py` Flask, hỗ trợ stream và điều khiển WebSocket trực tiếp.

Chưa thực hiện test camera hay gửi MQTT trong lần viết tài liệu. [Phân tích cải tiến](../docs/PHAN_TICH_VA_CAI_TIEN.md) ghi các vấn đề và tiêu chí sửa cụ thể.
