# IOT_Project — Hiểu hệ thống nhúng qua một dự án thực tế

Dự án gồm firmware **C++ chạy trên ESP32-S3 với Arduino/FreeRTOS**, dashboard web lưu trên thiết bị, kết nối MQTT tới CoreIoT và chương trình Python nhận dạng cử chỉ bàn tay. Mục tiêu ứng dụng là giám sát môi trường, cảnh báo bất thường và điều khiển quạt, NeoPixel, bơm tưới.

Tài liệu được đối chiếu với mã nguồn ngày **18/11/2026**. Các chức năng dưới đây là những luồng được triển khai trong code; chưa có xác nhận chạy thành công trên phần cứng trong lần rà soát này. Các đề xuất cải tiến chưa được áp dụng vào firmware.

## 1. Nên đọc gì trước?

| Bạn muốn hiểu | Tài liệu |
|---|---|
| Hệ thống làm gì và chạy thế nào | README này |
| Firmware DHT20, chân nối, task, giao thức và cách nạp | [YoloUNO_DHT20_Lab2](YoloUNO_DHT20_Lab2/README.md) |
| Bản firmware dùng DHT11 khác gì | [YoloUNO_PlatformIO-RTOS_Project](YoloUNO_PlatformIO-RTOS_Project/README.md) |
| Camera gửi lệnh lên cloud | [hand_gesture_reg](hand_gesture_reg/README.md) |
| Camera qua web và điều khiển ESP32 trực tiếp | [Gesture server của Lab2](YoloUNO_DHT20_Lab2/hand_gesture_reg/README.md) |
| MQTT mẫu, dữ liệu và huấn luyện TinyML | [TinyML_ESP32-main](TinyML_ESP32-main/README.md) |
| Lỗi, giới hạn, phương án tối ưu và viết lại | [Phân tích mã nguồn](docs/PHAN_TICH_VA_CAI_TIEN.md) |
| Học để ứng tuyển Junior C/C++ Linux tại Endava | [Lộ trình 12 tuần](docs/LO_TRINH_HOC_C_CPP_LINUX.md) |

## 2. Bức tranh toàn hệ thống

```mermaid
flowchart LR
    Sensors["DHT20 hoặc DHT11 / ánh sáng / độ ẩm đất / lửa"] --> Tasks["Các task FreeRTOS trên ESP32-S3"]
    Tasks --> Snapshot["SensorData_t trong queue dài 1"]
    Snapshot --> Outputs["OLED / LED / NeoPixel / bơm / TinyML"]
    Snapshot --> Log["CSV trong LittleFS"]
    Snapshot --> MQTT["MQTT / CoreIoT"]
    Browser["Trình duyệt"] <-->|"HTTP + WebSocket"| Tasks
    Camera["Python + camera + MediaPipe"] -->|"telemetry: cmd"| MQTT
    MQTT --> Rules["Rule chain cấu hình trên cloud"]
    Rules -->|"RPC: setFanStatus"| Tasks
    Camera -->|"gesture_server.py riêng của Lab2: WebSocket"| Tasks
```

**Ví dụ một vòng hoạt động:** DHT20 đọc nhiệt độ và độ ẩm → cập nhật dữ liệu chung → đánh giá trạng thái → OLED hiển thị, LED/NeoPixel phản ánh điều kiện môi trường → trình duyệt nhận JSON qua WebSocket. Task MQTT gửi telemetry khoảng 10 giây/lần, task CSV ghi khoảng 5 phút/lần. Bơm có vòng điều khiển riêng theo độ ẩm đất.

**Ví dụ điều khiển bằng tay:** Python phát hiện bàn tay mở → tạo `FAN_ON`. Bản Python ở thư mục gốc chỉ gửi telemetry MQTT. Muốn quạt thực sự bật cần rule chain chuyển `cmd` thành RPC `setFanStatus(true)` đúng thiết bị. Bản `gesture_server.py` trong Lab2 còn gửi thẳng `{"page":"fan_control","value":{"enabled":true}}` tới WebSocket ESP32.

## 3. Các thư mục không phải các dịch vụ bắt buộc chạy cùng lúc

| Thư mục | Vai trò thực tế | Lưu ý |
|---|---|---|
| `YoloUNO_DHT20_Lab2/` | Một project PlatformIO độc lập; task OLED đọc DHT20 qua I2C | Bản phù hợp để bắt đầu đọc hệ thống; không có nghĩa đã ổn định nhất |
| `YoloUNO_PlatformIO-RTOS_Project/` | Một project PlatformIO độc lập; task OLED đọc DHT11 chân 6 | Phần lớn mã ứng dụng giống Lab2; có lỗi tên hằng SSD1306 |
| `hand_gesture_reg/` | Python chạy trên máy tính, không chạy trên ESP32 | `main.py` có đủ hàm phân loại bằng khoảng cách landmark |
| `TinyML_ESP32-main/` | MQTT demo và pipeline train 4 đầu vào | Không tự kết nối thành gateway chuyển tiếp dữ liệu thật |
| Các thư mục Python nằm trong hai project firmware | Các bản sao khác phiên bản | Hai `main.py` lồng bên trong bị lỗi import; chỉ Lab2 có Flask gesture server |
| `export.csv` | Ví dụ CSV ngắn | Có dòng `...`, không dùng nguyên file làm tập train |

Chọn **một firmware** phù hợp cảm biến để nạp. Không cần chạy broker MQTT local nếu đang dùng broker cloud. Không cần huấn luyện model chỉ để đọc sensor hoặc điều khiển bơm.

## 4. Những gì code đã có

- Đọc nhiệt độ/độ ẩm, ánh sáng ADC, độ ẩm đất ADC, cảm biến lửa ADC.
- Bốn trạng thái `NORMAL`, `WARNING`, `CRITICAL`, `FIRE_ALERT`; lửa được ưu tiên khi đánh giá.
- LED nháy theo nhiệt độ; NeoPixel đổi màu theo độ ẩm và cảnh báo.
- Bơm tự bật khi đất dưới 30%, tắt khi trên 60%; lệnh tay có hiệu lực khoảng 5 phút.
- Dashboard HTTP, cập nhật WebSocket; cấu hình Wi-Fi và CoreIoT lưu trong LittleFS.
- Wi-Fi AP+STA, NTP UTC+7, tải CSV, thông tin thiết bị, ElegantOTA.
- MQTT telemetry và RPC điều khiển thiết bị thông qua ThingsBoard SDK.
- Task TinyML nhận 4 số và in đầu ra suy luận ra Serial; kết quả này **chưa quyết định cảnh báo hay điều khiển thiết bị**.

RS485/Modbus, task nút BOOT và MQTT client trong `coreiot.cpp` có mã nhưng **không được khởi chạy từ `setup()` hiện tại**. Đừng đưa chúng vào danh sách chức năng đã demo nếu chưa tích hợp và thử.

## 5. Bắt đầu thực hành

1. Đọc [README Lab2](YoloUNO_DHT20_Lab2/README.md), xác định board và loại cảm biến đang có.
2. Kiểm tra chân nối theo code, đặc biệt I2C **SDA 11 / SCL 12**, không theo tài liệu cũ ghi 8/9.
3. Cài PlatformIO theo [tài liệu chính thức](https://docs.platformio.org/en/latest/platforms/espressif32.html). Build firmware trước, xử lý lỗi dependency nếu có.
4. Nạp firmware và filesystem riêng. `data/` chứa web và `info.dat`; upload filesystem có thể ghi đè cấu hình/log trên board. Kiểm tra cấu hình mẫu trước khi nạp.
5. Kết nối AP, mở `http://192.168.4.1`, xác nhận `/health` và sensor trước khi thử MQTT hoặc camera.
6. Theo dõi Serial, ghi lại điều kiện thử và kết quả. Không đánh đồng thông báo `publish` với bằng chứng quạt đã đổi trạng thái.

Hiện môi trường rà soát không có `pio` trên PATH, không có board/camera và không thực hiện truy cập tài khoản cloud. Vì vậy chưa có kết quả compile, flash hay kiểm thử end-to-end được xác nhận.

## 6. Liên hệ với công việc C/C++ Linux

Điểm có thể khai thác khi học và phỏng vấn: C++ nhiều module, giao tiếp phần cứng, task scheduling, mutex, dữ liệu dùng chung, state machine, JSON/MQTT, debug và tích hợp hardware/software. Những kỹ năng này liên quan tới trách nhiệm phát triển và xử lý lỗi trong JD bạn cung cấp.

Khoảng trống rõ nhất: firmware không phải ứng dụng Linux; chưa có POSIX socket do bạn tự viết, Autotools, bộ unit test, CI, báo cáo GDB/Valgrind hoặc xử lý tín hiệu 5G. Hãy phát triển thêm một **Linux C++ telemetry service** dùng dữ liệu sensor để tạo bằng chứng cho các kỹ năng đó. Chi tiết bài tập, đầu ra mỗi tuần và cách kể dự án trung thực nằm trong [lộ trình học](docs/LO_TRINH_HOC_C_CPP_LINUX.md).

## 7. Các vấn đề nên xử lý đầu tiên

1. Hai entry point gesture lồng bên trong bị lỗi import; môi trường build firmware chưa được ghim phiên bản.
2. Quyền điều khiển qua web/OTA chưa được bảo vệ, token đang ghi trong một số source Python và `coreiot.cpp`; không đưa giá trị thật vào CV/log công khai.
3. Dữ liệu sensor không có timestamp/validity; bơm có thể dùng giá trị khởi tạo 0 làm đất khô.
4. WebSocket đọc buffer không theo chiều dài an toàn; các đường điều khiển lưu trạng thái chưa thống nhất.
5. TinyML thiếu pipeline tái tạo nhất quán; cần đánh giá model và nhãn trước khi tuyên bố phát hiện bất thường.

Xem bằng chứng và tiêu chí sửa tại [bản phân tích](docs/PHAN_TICH_VA_CAI_TIEN.md). README của thư viện bên thứ ba trong `lib/` được giữ nguyên để bảo toàn hướng dẫn upstream.
