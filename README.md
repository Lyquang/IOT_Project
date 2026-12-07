# IOT_Project — Hệ thống giám sát môi trường và điều khiển thiết bị

**IOT_Project sử dụng ESP32-S3 để đọc cảm biến, hiển thị thông tin môi trường và điều khiển thiết bị qua web, cloud hoặc cử chỉ bàn tay.** Dự án kết hợp firmware C++/FreeRTOS trên board, dashboard web và các chương trình Python chạy trên máy tính.

Ví dụ: bạn mở dashboard để xem nhiệt độ, độ ẩm, ánh sáng và tình trạng đất; bơm tự tưới khi đất khô; LED/OLED hiển thị cảnh báo; bạn cũng có thể bật quạt bằng nút trên web hoặc mở bàn tay trước camera máy tính.

README này giới thiệu chức năng, cấu trúc và luồng chạy theo mã nguồn hiện có. Hướng dẫn đấu nối, giao thức và phân tích cải tiến được dẫn tới các tài liệu chi tiết ở cuối trang. Các chức năng mô tả theo implementation, chưa phải báo cáo kiểm thử hoàn chỉnh trên phần cứng.

## Mục lục

- [1. Các chức năng chính](#1-các-chức-năng-chính)
- [2. Các thành phần của hệ thống](#2-các-thành-phần-của-hệ-thống)
- [3. Cấu trúc dự án](#3-cấu-trúc-dự-án)
- [4. Luồng khởi động](#4-luồng-khởi-động)
- [5. Luồng đọc cảm biến và xử lý dữ liệu](#5-luồng-đọc-cảm-biến-và-xử-lý-dữ-liệu)
- [6. Luồng điều khiển thiết bị](#6-luồng-điều-khiển-thiết-bị)
- [7. Các tác vụ chạy song song](#7-các-tác-vụ-chạy-song-song)
- [8. Bắt đầu sử dụng](#8-bắt-đầu-sử-dụng)
- [9. Tài liệu chi tiết](#9-tài-liệu-chi-tiết)

## 1. Các chức năng chính

| Nhóm chức năng | Hệ thống thực hiện |
|---|---|
| **Giám sát môi trường** | Đọc nhiệt độ, độ ẩm không khí, ánh sáng, độ ẩm đất và tín hiệu cảm biến lửa. |
| **Hiển thị tại chỗ** | OLED hiển thị nhiệt độ, độ ẩm và trạng thái; LED nháy theo nhiệt độ; NeoPixel đổi màu theo độ ẩm/cảnh báo. |
| **Cảnh báo** | Phân loại trạng thái bình thường, cảnh báo, nghiêm trọng và phát hiện lửa; cập nhật giao diện và đèn theo trạng thái. |
| **Tưới tự động** | Bơm bật khi độ ẩm đất dưới 30%, tắt khi trên 60%; trong khoảng giữa giữ trạng thái trước đó. |
| **Điều khiển bằng tay** | Bật/tắt quạt, NeoPixel và bơm từ dashboard hoặc RPC cloud. Bơm nhận lệnh tay sẽ ở chế độ MANUAL khoảng 5 phút rồi trở lại AUTO. |
| **Dashboard web** | Xem dữ liệu trực tiếp, điều khiển thiết bị, cấu hình Wi-Fi/CoreIoT, xem thông tin board và tải CSV. |
| **Kết nối cloud** | Gửi dữ liệu lên CoreIoT khoảng 10 giây/lần và nhận lệnh điều khiển qua MQTT/RPC. |
| **Lưu dữ liệu** | Ghi CSV vào bộ nhớ flash qua LittleFS khoảng 5 phút/lần; có đồng bộ thời gian NTP UTC+7 khi kết nối mạng. |
| **Điều khiển bằng cử chỉ** | Python dùng camera và MediaPipe để nhận dạng bàn tay mở/nắm tay, tạo lệnh bật/tắt quạt. |
| **Cập nhật OTA** | Cung cấp giao diện ElegantOTA để cập nhật firmware/filesystem qua mạng. |
| **Thử nghiệm TinyML** | Chạy suy luận với 4 giá trị cảm biến và in kết quả ra Serial. Kết quả ML hiện chưa tham gia quyết định cảnh báo hoặc điều khiển. |

**Một số hành vi cần phân biệt:** quạt hiện được điều khiển bằng lệnh, chưa tự bật theo nhiệt độ. Ánh sáng là giá trị lux ước lượng từ ADC; phần trăm độ ẩm đất cũng cần hiệu chuẩn theo sensor thực tế. Cảnh báo môi trường hiện dựa trên ngưỡng trong firmware.

## 2. Các thành phần của hệ thống

Hệ thống có ba nơi chạy phần mềm:

| Nơi chạy | Thành phần | Vai trò |
|---|---|---|
| **Board ESP32-S3** | Firmware C++/Arduino/FreeRTOS | Đọc cảm biến, điều khiển GPIO, hiển thị OLED/LED, lưu dữ liệu, phục vụ web và kết nối cloud. |
| **Máy tính / trình duyệt** | Dashboard HTML/CSS/JavaScript và Python camera | Trình duyệt mở web do board cung cấp; Python xử lý hình ảnh từ camera máy tính. |
| **Nền tảng CoreIoT** | MQTT, dashboard cloud và rule chain | Nhận telemetry, lưu/hiển thị dữ liệu và gửi lệnh về board theo cấu hình cloud. |

```mermaid
flowchart TB
    Sensors["Cảm biến<br/>Nhiệt độ / độ ẩm / ánh sáng / đất / lửa"]
    Board["ESP32-S3<br/>Firmware C++ + FreeRTOS"]
    Local["Hiển thị tại chỗ<br/>OLED / LED / NeoPixel"]
    Devices["Thiết bị điều khiển<br/>Quạt / bơm"]
    Storage["Bộ nhớ LittleFS<br/>Web / cấu hình / CSV"]
    Browser["Trình duyệt<br/>Dashboard web"]
    Cloud["CoreIoT<br/>Dữ liệu và lệnh điều khiển"]
    Camera["Máy tính + camera<br/>Python nhận dạng cử chỉ"]

    Sensors -->|"Giá trị đo"| Board
    Board --> Local
    Board --> Devices
    Board <-->|"Đọc / ghi file"| Storage
    Browser <-->|"HTTP + WebSocket"| Board
    Board <-->|"MQTT: dữ liệu / RPC"| Cloud
    Camera -->|"WebSocket trực tiếp — server Lab2"| Board
    Camera -->|"MQTT telemetry"| Cloud
```

Các thuật ngữ thường gặp trong source:

| Thuật ngữ | Hiểu đơn giản trong dự án này |
|---|---|
| **Firmware** | Chương trình được build và nạp vào ESP32. |
| **Task FreeRTOS** | Một tác vụ như đọc sensor, điều khiển bơm hoặc gửi dữ liệu, được hệ điều hành lập lịch cùng các tác vụ khác. |
| **WebSocket** | Kết nối hai chiều để web nhận dữ liệu mới và gửi lệnh mà không cần tải lại trang. |
| **Telemetry** | Dữ liệu thiết bị gửi lên cloud, ví dụ nhiệt độ và trạng thái bơm. |
| **RPC** | Lời gọi điều khiển từ cloud về thiết bị, ví dụ `setFanStatus(true)`. |
| **LittleFS** | Filesystem trên flash của board để chứa dashboard, cấu hình và CSV. |
| **AP / STA** | AP: board phát Wi-Fi để truy cập; STA: board kết nối vào Wi-Fi của router. Code duy trì chế độ AP+STA. |

## 3. Cấu trúc dự án

```text
IOT_Project/
├── README.md                              # Tổng quan chức năng và luồng chạy
├── YoloUNO_DHT20_Lab2/                     # Firmware dùng DHT20 qua I2C
│   ├── platformio.ini                     # Cấu hình build, board, dependency
│   ├── boards/yolo_uno.json                # Định nghĩa board ESP32-S3
│   ├── src/                               # Implementation C++ của ứng dụng
│   │   ├── main.cpp                       # setup(), loop(), tạo các task
│   │   ├── global.cpp                     # Queue, mutex, dữ liệu và state
│   │   ├── temp_humi_oled.cpp              # Đọc DHT20, đánh giá state, vẽ OLED
│   │   ├── sensor_*.cpp                    # Ánh sáng, đất, lửa và điều khiển bơm
│   │   ├── led_blinky.cpp / neo_blinky.cpp # Hiển thị bằng đèn
│   │   ├── task_wifi.cpp                   # AP+STA, reconnect và NTP
│   │   ├── task_webserver.cpp              # HTTP, WebSocket và OTA
│   │   ├── task_handler.cpp                # Xử lý lệnh từ web
│   │   ├── task_check_info.cpp             # Đọc/lưu cấu hình mạng và cloud
│   │   ├── task_core_iot.cpp               # Telemetry và RPC CoreIoT
│   │   ├── temp_humi_csv.cpp               # Ghi log CSV
│   │   └── tinyml.cpp                      # Chạy suy luận TFLite Micro
│   ├── include/                           # Header, pin, threshold, model nhúng
│   ├── data/                              # Nội dung nạp lên LittleFS
│   │   ├── index.html                     # Cấu trúc dashboard
│   │   ├── styles.css                     # Giao diện
│   │   ├── script.js                      # WebSocket, cập nhật dữ liệu, gửi lệnh
│   │   ├── info.dat                       # Cấu hình Wi-Fi/CoreIoT mẫu
│   │   └── coreiot_logo.png
│   ├── lib/                               # Thư viện được lưu cùng project
│   ├── test/                              # Hiện chỉ có README hướng dẫn test
│   ├── hand_gesture_reg/                   # Python gesture, Flask stream, rule export
│   └── TinyML_ESP32-main/                  # Bộ demo MQTT/train model cũ
├── YoloUNO_PlatformIO-RTOS_Project/         # Firmware dùng DHT11, cấu trúc tương tự
├── hand_gesture_reg/                       # Python camera standalone gửi MQTT
├── TinyML_ESP32-main/                      # MQTT demo và pipeline train 4 feature
├── docs/
│   ├── PHAN_TICH_VA_CAI_TIEN.md             # Phân tích source và phương án refactor
│   └── LO_TRINH_HOC_C_CPP_LINUX.md          # Lộ trình học và chuẩn bị phỏng vấn
└── export.csv                             # Ví dụ dữ liệu xuất
```

### Chọn bản firmware nào?

| Thư mục | Cảm biến nhiệt độ/độ ẩm trong luồng active | Khác biệt đáng chú ý |
|---|---|---|
| `YoloUNO_DHT20_Lab2/` | DHT20 dùng I2C; `main.cpp` khởi tạo SDA 11/SCL 12 | Có `gesture_server.py` và phần camera trên dashboard. |
| `YoloUNO_PlatformIO-RTOS_Project/` | DHT11 tại GPIO 6 | Phần lớn logic tương tự Lab2; dashboard và bộ gesture đi kèm khác phiên bản. |

Đây là **hai project PlatformIO độc lập**. Chọn một bản theo cảm biến đang dùng để nạp vào board. Các thư mục Python là chương trình riêng chạy trên máy tính; không phải tất cả đều cần chạy cùng lúc. Có thể bắt đầu đọc code từ bản DHT20 Lab2 rồi đối chiếu bản DHT11.

## 4. Luồng khởi động

Điểm bắt đầu là [`setup()` trong `main.cpp`](YoloUNO_DHT20_Lab2/src/main.cpp). Với bản DHT20, thứ tự chính như sau:

```mermaid
flowchart TD
    Power["Cấp nguồn / reset ESP32"] --> Serial["Mở Serial 115200<br/>Chờ 2 giây"]
    Serial --> RTOS["Tạo queue dữ liệu<br/>Mutex và semaphore"]
    RTOS --> I2C["Khởi tạo I2C<br/>SDA 11 / SCL 12"]
    I2C --> Config["Mount LittleFS<br/>Đọc cấu hình /info.dat<br/>Mở Wi-Fi AP"]
    Config --> Web["Khởi động HTTP / WebSocket / OTA"]
    Web --> Check{"Có SSID đã lưu?"}
    Check -->|"Có"| STA["Thử kết nối router<br/>Đồng bộ NTP nếu kết nối được"]
    Check -->|"Không"| Tasks["Tạo 10 task ứng dụng"]
    STA --> Tasks
    Tasks --> Run["Các task được FreeRTOS lập lịch<br/>loop() duy trì web / OTA / reconnect Wi-Fi"]
```

Khi chưa cấu hình router, board vẫn mở AP để bạn truy cập web và lưu Wi-Fi. Khi đã có SSID, bước thử kết nối STA có thể chờ trước khi các task sensor được tạo; cảm biến không bắt đầu ngay từ lúc vừa cấp nguồn.

Sau khởi động, việc đọc sensor, điều khiển và gửi dữ liệu diễn ra trong các task riêng. `loop()` chủ yếu duy trì web/OTA và kiểm tra kết nối Wi-Fi định kỳ.

## 5. Luồng đọc cảm biến và xử lý dữ liệu

Các sensor không cần truyền trực tiếp tới từng màn hình hoặc từng dịch vụ. Chúng cập nhật một bản dữ liệu chung `SensorData_t`, chứa giá trị sensor và trạng thái thiết bị.

```mermaid
flowchart LR
    TH["Task DHT + OLED<br/>Nhiệt độ / độ ẩm"] --> Data["SensorData_t<br/>Snapshot mới nhất"]
    Light["Task ánh sáng"] --> Data
    Soil["Task độ ẩm đất"] --> Data
    Flame["Task cảm biến lửa"] --> Data
    Data --> LEDs["Task LED / NeoPixel"]
    Data --> Pump["Task bơm<br/>AUTO / MANUAL"]
    Data --> CSV["Task CSV<br/>Khoảng 5 phút/lần"]
    Data --> MQTT["Task CoreIoT<br/>Khoảng 10 giây/lần"]
    Data --> ML["Task TinyML<br/>In kết quả ra Serial"]
    TH -->|"Giá trị mới + cảnh báo"| WS["WebSocket"]
    Light --> WS
    Soil --> WS
    Flame --> WS
    WS --> Dashboard["Dashboard cập nhật trực tiếp"]
```

Trong code, snapshot được giữ bằng **queue có một phần tử**. Các task đọc giá trị mới nhất mà không lấy mất dữ liệu của task khác. Mutex bảo vệ những thao tác dùng chung như cập nhật dữ liệu và truy cập bus I2C. Queue này không lưu lịch sử; lịch sử được ghi riêng vào CSV/cloud.

**Ví dụ với nhiệt độ:** task DHT đọc nhiệt độ 34°C và độ ẩm 60% → đánh giá `WARNING` → cập nhật snapshot và OLED → gửi dữ liệu/cảnh báo cho web → LED/NeoPixel phản ánh điều kiện môi trường → task cloud gửi giá trị trong kỳ telemetry tiếp theo.

### Các trạng thái môi trường

Hàm `evaluateSystemState()` xét điều kiện theo thứ tự ưu tiên:

| Trạng thái | Điều kiện trong firmware |
|---|---|
| `FIRE_ALERT` | Có tín hiệu lửa đã được xác nhận. |
| `CRITICAL` | Không có lửa và nhiệt độ >40°C hoặc độ ẩm không khí <30%. |
| `WARNING` | Không thuộc hai mức trên và nhiệt độ <15°C hoặc >33°C, hoặc độ ẩm <40% hoặc >80%. |
| `NORMAL` | Không thuộc các điều kiện trên. |

Task cảm biến lửa xác nhận sau 3 mẫu liên tiếp. Task DHT/OLED đánh giá trạng thái từ nhiệt độ, độ ẩm và cờ lửa; task lửa cũng có thể đặt trực tiếp `FIRE_ALERT`. Xem tài liệu phân tích để hiểu giới hạn khi sensor lỗi và cách các task phối hợp trạng thái.

## 6. Luồng điều khiển thiết bị

### 6.1. Từ dashboard web hoặc cloud

```mermaid
flowchart LR
    User["Người dùng"] --> Web["Nút trên dashboard web"]
    User --> Cloud["Dashboard CoreIoT"]
    Web -->|"WebSocket /ws"| Handler["task_handler.cpp"]
    Cloud -->|"MQTT RPC"| RPC["task_core_iot.cpp"]
    Handler --> Fan["Quạt: ghi GPIO 2"]
    RPC --> Fan
    Handler --> Neo["NeoPixel: cập nhật cờ enable"]
    RPC --> Neo
    Handler --> Manual["Bơm: chuyển sang MANUAL"]
    RPC --> Manual
    Manual --> Pump["Điều khiển bơm GPIO 38<br/>Hết khoảng 5 phút → AUTO"]
```

Ví dụ nhấn bật quạt trên web:

1. `script.js` gửi `{"page":"fan_control","value":{"enabled":true}}` tới `/ws`.
2. WebSocket handler chuyển message cho `handleWebSocketMessage()`.
3. Firmware ghi GPIO 2 lên HIGH, cập nhật `fan_enabled` và gửi phản hồi cho web.

Với cloud, RPC tương ứng là `setFanStatus` với `params=true`. Web và RPC hiện có các handler riêng; chi tiết về đồng bộ trạng thái nằm trong tài liệu cải tiến.

### 6.2. Bơm tưới tự động

Task bơm đọc độ ẩm đất khoảng 500 ms/lần. Trong AUTO: dưới 30% thì bật, trên 60% thì tắt, từ 30% đến 60% giữ trạng thái. Hai ngưỡng khác nhau giúp tránh bật/tắt liên tục khi số đo dao động gần một ngưỡng duy nhất.

Ví dụ: **25% → bật bơm → 45% → tiếp tục bật → 65% → tắt bơm**. Khi nhận lệnh tay, bơm dùng trạng thái được yêu cầu khoảng 5 phút rồi áp dụng lại quy tắc AUTO. Giới hạn hiện có về mẫu đo chưa hợp lệ được ghi trong [phân tích source](docs/PHAN_TICH_VA_CAI_TIEN.md).

### 6.3. Từ cử chỉ bàn tay

Python xử lý camera trên máy tính. Bàn tay mở tạo `FAN_ON`; nắm tay tạo `FAN_OFF`. Có hai đường điều khiển cần phân biệt:

| Đường chạy | Luồng lệnh | Điều kiện |
|---|---|---|
| **Standalone**: `hand_gesture_reg/main.py` ở gốc | Camera → Python → MQTT telemetry chứa `cmd` → rule chain cloud → RPC → ESP32 | Cần cấu hình rule chain chuyển `cmd` thành `setFanStatus` đúng thiết bị. |
| **Flask server Lab2**: `YoloUNO_DHT20_Lab2/hand_gesture_reg/gesture_server.py` | Camera → Python → WebSocket trực tiếp → ESP32; đồng thời gửi telemetry để ghi nhận | Cần IP board đúng và kết nối mạng giữa máy tính với board. Có stream camera cho dashboard. |

**Gửi telemetry không tự đồng nghĩa quạt đã bật.** Đường standalone cần cấu hình cloud; đường Flask có lệnh WebSocket trực tiếp. Các script gesture lồng trong hai firmware khác phiên bản với script gốc, nên đọc README tương ứng trước khi chọn entry point.

## 7. Các tác vụ chạy song song

`setup()` tạo 10 task ứng dụng sau đây. Thời gian dưới đây là khoảng chờ trong code; chu kỳ thực tế còn phụ thuộc I/O và lịch chạy.

| Task | Công việc | Nhịp hoạt động chính |
|---|---|---|
| `LED` | LED nhiệt độ và LED cảnh báo lửa | 100–1000 ms tùy điều kiện |
| `NEO` | Màu/trạng thái NeoPixel | 50 ms |
| `OLED` | Đọc DHT, đánh giá trạng thái, hiển thị và gửi web | Khoảng 1 giây bình thường, 300 ms khi cảnh báo |
| `Light` | Đọc và lọc ánh sáng | 1 giây |
| `Moisture` | Đọc độ ẩm đất | 1 giây |
| `Flame` | Đọc và xác nhận tín hiệu lửa | 300 ms |
| `WaterPump` | Điều khiển bơm AUTO/MANUAL | 500 ms |
| `CSV` | Lưu bản ghi vào LittleFS | 5 phút |
| `CoreIOT` | Duy trì cloud và gửi telemetry | Vòng kiểm tra 500 ms, gửi khoảng 10 giây/lần |
| `TinyML` | Chạy suy luận trên dữ liệu cảm biến | Khoảng 5 giây |

HTTP/WebSocket được thư viện server bất đồng bộ xử lý; firmware không tạo một task ứng dụng tên `WebServer` trong danh sách trên.

Một số file có sẵn để tham khảo nhưng chưa được khởi chạy từ `setup()` hiện tại: RS485/Modbus (`task_rs485.cpp`), nút BOOT để reset cấu hình (`task_toogle_boot.cpp`) và client MQTT khác trong `coreiot.cpp`. `mainserver.cpp` là implementation cũ đang comment. Sự hiện diện của file không có nghĩa chức năng đó đang hoạt động.

## 8. Bắt đầu sử dụng

### Chuẩn bị và chọn đường chạy

- Board ESP32-S3 phù hợp cấu hình Yolo UNO, cáp USB dữ liệu và các module cảm biến/thiết bị cần thử.
- PlatformIO để build/nạp firmware và filesystem.
- Router có Internet nếu dùng CoreIoT; camera máy tính và môi trường Python nếu dùng gesture.

Để bắt đầu, chỉ cần **một firmware + board + trình duyệt**. Cloud và Python gesture có thể bổ sung sau khi đọc sensor và web local hoạt động.

### Build và nạp bản DHT20

Từ thư mục gốc repository, sau khi cài PlatformIO:

```bash
cd YoloUNO_DHT20_Lab2
pio run -e yolo_uno
pio device list
pio run -e yolo_uno -t upload
pio run -e yolo_uno -t uploadfs
pio device monitor -b 115200
```

Kiểm tra đấu nối trong [README DHT20](YoloUNO_DHT20_Lab2/README.md), đặc biệt I2C SDA 11/SCL 12 theo `main.cpp`. Nạp firmware và nạp filesystem là hai bước riêng: `uploadfs` đưa nội dung `data/` lên board, có thể thay cấu hình/log đã lưu. Xem và chỉnh `data/info.dat` trước khi nạp.

### Mở dashboard

1. Xem Serial để biết Wi-Fi AP và địa chỉ IP. Cấu hình hiện tại dùng SSID `TaiHieuTien`, password `12345678` trong `platformio.ini`.
2. Kết nối vào AP của board, mở `http://192.168.4.1/`.
3. Xem dữ liệu sensor và thử điều khiển thiết bị đã nối đúng mạch driver.
4. Lưu Wi-Fi router trong trang cấu hình; board ghi cấu hình và restart. Khi STA kết nối được, có thể mở dashboard bằng IP STA in trên Serial.
5. Cấu hình CoreIoT nếu muốn dùng cloud; sau đó chọn chương trình gesture phù hợp nếu muốn thêm camera.

Các địa chỉ hữu ích: `/health` kiểm tra HTTP trả `OK`; `/download` tải CSV; `/info` xem thông tin board; `/update` mở giao diện OTA. `/health` không kiểm tra sensor hoặc cloud có đang hoạt động đúng hay không.

Ứng dụng hiện chưa cấu hình xác thực cho các đường web/điều khiển/OTA; MQTT dùng kết nối không TLS. Xem [các giới hạn và hướng cải tiến](docs/PHAN_TICH_VA_CAI_TIEN.md) trước khi triển khai ngoài mạng lab. Chưa có xác nhận build, camera và kiểm thử end-to-end trên phần cứng trong lần biên soạn tài liệu này.

## 9. Tài liệu chi tiết

| Muốn tìm hiểu | Đọc tiếp |
|---|---|
| Pin map, cấu hình, task, HTTP/WebSocket/MQTT và cách thử DHT20 | [README YoloUNO_DHT20_Lab2](YoloUNO_DHT20_Lab2/README.md) |
| Bản DHT11 và khác biệt với DHT20 | [README YoloUNO_PlatformIO-RTOS_Project](YoloUNO_PlatformIO-RTOS_Project/README.md) |
| Camera standalone và telemetry cử chỉ | [README hand_gesture_reg](hand_gesture_reg/README.md) |
| Flask stream, điều khiển trực tiếp và rule chain Lab2 | [README gesture server Lab2](YoloUNO_DHT20_Lab2/hand_gesture_reg/README.md) |
| MQTT demo, dữ liệu và pipeline huấn luyện | [README TinyML](TinyML_ESP32-main/README.md) |
| Lỗi, giới hạn, ưu tiên sửa và kiến trúc refactor | [Phân tích mã nguồn và cải tiến](docs/PHAN_TICH_VA_CAI_TIEN.md) |
| Học C/C++ Linux, thực hành và chuẩn bị phỏng vấn | [Lộ trình học 12 tuần](docs/LO_TRINH_HOC_C_CPP_LINUX.md) |

Nếu đọc source lần đầu, đi theo thứ tự: **`main.cpp` → `global.h/global.cpp` → một sensor → task bơm hoặc OLED → web handler → MQTT**. Cách này giúp nối từng file với một chức năng có thể quan sát được trên hệ thống.
