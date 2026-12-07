# Gesture Python đi kèm firmware

Các script ở đây chạy trên máy tính. Firmware ESP32 nằm ở `../src/`; upload firmware không khởi chạy Python.

## Trạng thái các file

| File | Trạng thái khi đọc source |
|---|---|
| `offline_test.py` | Demo camera độc lập, có đủ hai hàm phân loại bằng khoảng cách |
| `main.py` | Bị lỗi import `import utils.py`; `utils.py` rỗng; chưa có hai hàm nhận dạng trong file |
| `utils.py` | File rỗng, không cung cấp hàm |
| `hand_reg.json` | Export rule chain nhận `cmd`, đổi originator và tạo RPC/attributes |
| `fan_control.json` | Export rule chain xử lý RPC/attributes; có chỗ truy cập `msg.msg.method` |

`import utils.py` là cú pháp Python có thể parse nhưng mang nghĩa import submodule `py` của `utils`, không phải import file `utils.py`. Chỉ đổi thành `import utils` vẫn chưa đủ vì hai hàm chưa được định nghĩa và cách gọi không có namespace. Dùng [bản gesture ở gốc repo](../../hand_gesture_reg/README.md) cho demo standalone, hoặc sửa và test module utility trước.

## Cloud rule chain: phần nào còn thiếu?

Luồng `main.py` publish `{"method":"setValue","cmd":"FAN_ON"}` hoặc `FAN_OFF` lên telemetry, nhưng firmware nghe RPC `setFanStatus` với params boolean. Rule `hand_reg.json` lọc `msg.cmd`, đổi originator tới `board_esp32`, tạo payload RPC và chuyển qua rule chain khác.

Các export chứa tên thiết bị và `ruleChainId` của hệ thống cũ, không thể suy ra rằng import là chạy ngay. Kiểm tra ID đích, thứ tự các node, shape message giữa các node và connection tới node gửi RPC. `fan_control.json` đọc `msg.msg.method/params` trong khi node trước có thể truyền trực tiếp `method/params`: cần xem debug message thực tế để kết luận, chưa gọi đây là lỗi đã tái hiện.

Nhánh shared attributes chưa đủ để điều khiển: firmware đăng ký `ledState`, callback xử lý attributes còn rỗng. Cần đi qua RPC hoặc triển khai handler tương ứng. Xác nhận từ dashboard và mức GPIO cuối cùng, không chỉ log MQTT thành công.

Token đang hard-code trong script là cấu hình cũ; thay bằng credential riêng và không chia sẻ giá trị. Requirements chưa khóa phiên bản; xem [lưu ý dependency](../../hand_gesture_reg/README.md) và [migration Paho](https://eclipse.dev/paho/files/paho.mqtt.python/html/migrations.html).

## `gesture_server.py`: đường chạy cho camera trên dashboard Lab2

Server Flask mở camera trên máy tính, stream MJPEG, đọc gesture rồi gửi WebSocket trực tiếp tới ESP32, đồng thời gửi telemetry cloud để ghi nhận.

Từ gốc repository:

```bash
cd YoloUNO_DHT20_Lab2/hand_gesture_reg
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python offline_test.py
```

Sửa `ESP32_IP` trong `gesture_server.py` thành IP STA thực tế của board, sửa MQTT host/port/token nếu cần. Các giá trị này hiện là hằng trong source, chưa đọc biến môi trường. Sau đó:

```bash
python gesture_server.py
```

Mở `http://<IP-máy-tính>:5000/` hoặc nhập địa chỉ máy tính kèm port 5000 vào phần camera trên dashboard ESP32. Máy tính, board và trình duyệt cần truy cập mạng lẫn nhau; camera là camera của máy tính chạy Python. Flask bind `0.0.0.0:5000` và bật CORS rộng trong code.

| Route Flask | Method | Vai trò |
|---|---|---|
| `/` | GET | Trang xem stream và nút Start/Stop |
| `/video_feed` | GET | MJPEG; generator này thực hiện đọc frame và nhận dạng |
| `/status` | GET | `gesture`, `is_running`, `mqtt_connected` |
| `/start` | POST | Mở camera nếu chưa chạy |
| `/stop` | POST | Dừng và release camera |

Không có người đọc `/video_feed` thì không có vòng xử lý frame hoạt động, dù `/status` có thể báo `is_running=true`.

`send_command()` thực hiện hai việc:

1. Mở `ws://<ESP32_IP>/ws`, gửi `{"page":"fan_control","value":{"enabled":true}}` hoặc false, rồi đóng kết nối; timeout 2 giây. Chưa chờ ACK để xác nhận board đã thực thi.
2. Nếu MQTT đã kết nối, publish `{"gesture":"FAN_ON","fanEnabled":true}` lên telemetry. **Payload này không có `cmd`, nên không khớp bộ lọc `msg.cmd` trong rule export hiện có.** Đường WebSocket mới là đường điều khiển trực tiếp của server này.

Classifier ở server dùng vị trí tip so với PIP theo trục y và một điều kiện ngón cái theo x, khác standalone dùng khoảng cách cổ tay. Cách này phụ thuộc chiều tay/hướng xoay. Vẫn dùng cooldown 15 frame.

### Hạn chế cần biết khi thử

- Camera, `hands`, trạng thái và counter là biến global dùng chung trong Flask threaded; nhiều tab stream có thể tranh camera/model và gửi lệnh không như mong muốn.
- `except:` đang che lỗi kết nối; log `WS Failed` thiếu nguyên nhân.
- Tạo WebSocket mới cho mỗi lệnh, thực hiện network I/O ngay trong vòng frame nên có thể làm giật hình khi mạng chậm.
- `/stop` có thể release camera khi generator đang dùng; `last_command` chưa reset khi Start lại.
- Nếu bật thêm rule cloud để gửi RPC song song WebSocket, cần xử lý lệnh trùng và thứ tự lệnh.

Nên thiết kế một worker sở hữu camera/model, một hàng đợi lệnh gửi mạng và các client chỉ đọc frame mới nhất. Thêm xác thực, giới hạn CORS và cleanup khi tắt server trước khi dùng ngoài lab. Chưa chạy kiểm thử Flask/camera/phần cứng trong lần rà soát này.
