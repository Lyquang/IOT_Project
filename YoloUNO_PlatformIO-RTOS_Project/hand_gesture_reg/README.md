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

## Không có Flask server trong bản này

Không chạy `python gesture_server.py` tại đây vì file không tồn tại. Nếu muốn stream vào web, tham khảo [gesture server Lab2](../../YoloUNO_DHT20_Lab2/hand_gesture_reg/README.md) và tích hợp dashboard phù hợp. Không chỉ sao chép lệnh chạy từ Lab2 rồi giả định hai bản giống nhau.

Có thể bắt đầu bằng `python offline_test.py` sau khi tạo venv và cài `requirements.txt`; camera/MediaPipe và MQTT chưa được chạy thử trong lần rà soát.
