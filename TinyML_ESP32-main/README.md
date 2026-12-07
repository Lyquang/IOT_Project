# TinyML và các ví dụ MQTT trên máy tính

Thư mục gốc này gồm hai nhóm học độc lập: demo MQTT Python và huấn luyện model 4 feature. Chúng không được firmware tự khởi chạy. Đừng nhầm với hai thư mục `*/TinyML_ESP32-main/` lồng trong project firmware: các bản đó train model 2 feature và có script UTF-16.

## 1. Demo MQTT

| File | Làm gì | Không nên suy diễn |
|---|---|---|
| `TinyBroker.py` | HBMQTT broker bind `0.0.0.0:1883`, cho anonymous | Không phải broker cloud của firmware |
| `TinyMQTT.py` | Broker và subscriber bằng thread/event loop riêng | Không thay thế một broker production đã cấu hình |
| `TinyMQTTClientPublisher.py` | Gửi chuỗi mẫu vào `/test/topic1` mỗi 5 giây tới localhost | Không đọc ESP32 |
| `TinyMQTTClientSubscriber.py` | Subscribe `#`, in message của broker localhost | Không tự chuyển dữ liệu lên cloud |
| `TinyGateway.py` | Gửi payload gateway 3 thiết bị giả lên `v1/gateway/telemetry` | Tên gateway không có nghĩa đã có chức năng bridge |
| `allow_all_auth.py` | Plugin trả `True` cho mọi tài khoản | Có thể in username/password ra console; không dùng cho triển khai thật |

Dòng đầu `TinyMQTT.py` còn import không cần thiết từ `turtledemo`, có thể kéo theo phụ thuộc GUI. Cấu hình anonymous có comment ngược ý nghĩa (`Disable anonymous` nhưng giá trị `True`). Không dựa vào comment để đánh giá xác thực.

### Cách thử riêng publisher/subscriber

Tạo venv riêng cho MQTT, chọn Paho có API tương thích hoặc migrate callback theo [tài liệu Paho](https://eclipse.dev/paho/files/paho.mqtt.python/html/migrations.html). Bật broker local mà bạn kiểm soát ở port 1883, rồi trong hai terminal cùng venv:

```bash
python TinyMQTTClientSubscriber.py
```

```bash
python TinyMQTTClientPublisher.py
```

Code subscriber dùng `mqtt.Client("PythonSubscriber")` và callback cũ; cần xử lý tương thích trước nếu cài Paho 2.x. Publisher có username/password mẫu, phải khớp broker. Không chạy đồng thời hai script broker trên cùng port. `requirements.txt` hiện không liệt kê `paho-mqtt` hoặc `hbmqtt`, nên cài file đó không đủ cho demo mạng.

HBMQTT và cách dùng asyncio trong demo là code cũ, chưa kiểm chứng với Python hiện tại. Nếu gặp lỗi dependency, khoanh môi trường cũ trong venv/container để tái hiện hoặc thay broker rồi giữ nguyên bài thử publish/subscribe. Không cài tất cả dependency train chỉ để gửi một MQTT message.

`TinyGateway.py` dùng token hard-code; thay cấu hình bằng tài khoản riêng trước khi chạy. Payload là **gateway telemetry** có object theo tên thiết bị và timestamp millisecond, khác device telemetry `v1/devices/me/telemetry`. Cần cấu hình gateway trên nền tảng tương ứng, không chỉ đổi topic của một device thường.

## 2. Pipeline huấn luyện 4 feature

Đọc `TinyMLModel/TFL_For_MCU.py`:

1. Đọc `sensor_data.csv` từ **working directory**.
2. Lấy `temperature`, `humidity`, `light`, `moisture` theo đúng thứ tự.
3. Gán `y=1` khi `system_state == "Normal"`, còn lại `0`.
4. Chia train/test 80/20 ngẫu nhiên, chưa đặt seed; dùng test làm validation cho EarlyStopping.
5. Mạng Dense `4 → 8(ReLU) → 4(ReLU) → 1(sigmoid)`, binary cross entropy/Adam; tối đa 50 epochs.
6. Lưu `TinyML.h5`, convert với `Optimize.DEFAULT` thành `TinyML.tflite`, xuất `TinyML.h` chứa mảng `model[]`.

`MinMaxScaler` được import nhưng bước scale đang comment. `Optimize.DEFAULT` không tự chứng minh toàn bộ tensor đều int8; phải kiểm type sau convert.

Nếu đã chuẩn bị môi trường TensorFlow tương thích, chạy từ nơi có CSV:

```bash
cd TinyMLModel
python TFL_For_MCU.py
```

Lệnh ghi đè artifact cùng tên trong working directory. Đây là hướng dẫn theo đường dẫn code, chưa có lần train mới được thực hiện. `requirements.txt` ghim TensorFlow 2.13 và cả `tensorflow-intel`; không phải lockfile dùng chung cho mọi OS/Python, đặc biệt môi trường macOS/Apple Silicon hoặc Python mới. Tách môi trường train khỏi gesture/MQTT và kiểm wheel tương thích trước.

## 3. Dữ liệu hiện có không đủ để tuyên bố accuracy

Kiểm tra CSV `TinyMLModel/sensor_data.csv` bằng parser CSV cho thấy:

| Nhãn | Số dòng |
|---|---:|
| `Normal` | 348 |
| `Fire Detected` | 6 |
| `Dry Soil` | 7 |
| Tổng | 361 |

Một classifier luôn đoán `Normal` đã đạt khoảng **96.4%** trên toàn bộ file. Accuracy cao một mình không chứng minh phát hiện bất thường tốt. Cần báo confusion matrix, recall của lớp bất thường, precision, false negative và tập test độc lập.

Có **121 dòng `Normal` với humidity >80**, trong khi firmware coi H>80 là WARNING. Nhãn `Dry Soil` cũng không tương đương state policy chỉ xét T/H/lửa. Model không nhận trực tiếp `flame_detected`, dù tập có nhãn lửa; cần xem feature có đủ thông tin để nhận ra nhãn không. Không áp đặt nhãn firmware và nhãn train là một ý nghĩa.

Với dữ liệu theo thời gian, random split có thể trộn các mẫu gần nhau giữa train/test. Nên chia theo phiên đo/ngày và giữ riêng validation/test; đặt seed để tái tạo. Nếu cần scale, fit scaler chỉ trên train và đưa cùng phép biến đổi lên MCU.

## 4. Các khoảng đứt gãy giữa training và firmware

| Hạng mục | Script ở đây | Firmware hiện tại |
|---|---|---|
| Tên cột CSV | `light`, `moisture` | Logger xuất `light_level`, `moisture_level` |
| Số đầu vào | 4 | 4 |
| Symbol mảng xuất | `model[]` | `tiny_ml_model[]` |
| Nơi dùng model | Artifact tạo tại working directory | `include/tiny_ml_model.h` |
| Ý nghĩa sigmoid | Gần 1 là lớp Normal theo nhãn script | Firmware chỉ in giá trị, chưa gắn ngưỡng |
| Tự tích hợp model | Không có bước copy hoặc validate | Không có manifest đối chiếu artifact |

Model nhúng firmware có 2380 byte, input float32 `[1,4]`, output float32 `[1,1]` khi đọc cấu trúc FlatBuffer. `tiny_ml_model_len` khai báo 4 là sai metadata; task không dùng length đó. Header có comment placeholder; không có bằng chứng đủ để kết luận model nhúng được tạo bởi pipeline nào hoặc có chất lượng ra sao.

Bản train 2 feature nằm trong project firmware **không tương thích** với việc ghi 4 float trong task hiện tại. Model `.tflite` cũ ở các thư mục đó có 3584 byte, không đồng nhất với mảng nhúng.

## 5. Pipeline nên xây lại

- Một schema dữ liệu có version, đơn vị, feature order, timestamp, validity và nhãn được định nghĩa rõ.
- Script kiểm header/NaN/range, thống kê lớp và xuất báo cáo trước train.
- Split train/validation/test theo phiên; so baseline rule hiện có trước khi thêm ML.
- Xuất manifest gồm shape, type, preprocessing, label semantics, model hash, compiler/runtime cần dùng.
- Sinh header đúng symbol và length bằng `sizeof`, chỉ định alignment nếu runtime cần; không sửa mảng hex thủ công.
- Chạy các vector vàng trên Python TFLite và MCU; đo sai lệch, thời gian inference, arena/heap và tác động lên task sensor.

Với mục tiêu Junior C/C++ Linux, nên ưu tiên logic thuần, test và network/debug trước ML. [Bản phân tích](../docs/PHAN_TICH_VA_CAI_TIEN.md) và [lộ trình](../docs/LO_TRINH_HOC_C_CPP_LINUX.md) giải thích thứ tự đầu tư.
