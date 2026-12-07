# YoloUNO_DHT20_Lab2 — Firmware DHT20, FreeRTOS và dashboard

Đây là project PlatformIO độc lập dùng ESP32-S3, cảm biến DHT20 I2C, OLED SSD1306, các sensor ADC và thiết bị điều khiển. Hệ thống phục vụ web trực tiếp từ LittleFS, phát telemetry MQTT và hỗ trợ OTA. Tài liệu mô tả source hiện tại; chưa xác nhận compile hoặc chạy phần cứng trong lần rà soát ngày 18/11/2026.

## Phần cứng theo code

| Thành phần | Chân / địa chỉ | File quyết định |
|---|---|---|
| DHT20 + OLED chung I2C | SDA **11**, SCL **12** | `src/main.cpp`: `Wire.begin(11, 12)` |
| DHT20 | I2C `0x38` | `lib/DHT20/DHT20.h` |
| OLED SSD1306 128×64 | I2C `0x3C`, reset `-1` | `include/temp_humi_oled.h` |
| Ánh sáng | GPIO 1, analog | `include/sensor_light.h` |
| Độ ẩm đất | GPIO 8, analog | `include/sensor_moisture.h` |
| Lửa | GPIO 10, analog | `include/sensor_flame.h` |
| Bơm | GPIO 38, HIGH bật trong logic | `include/sensor_water_pump.h` |
| Quạt | GPIO 2, HIGH bật trong logic | `src/task_handler.cpp`, `src/task_core_iot.cpp` |
| LED nhiệt độ / LED cảnh báo | GPIO 48 / 47 | `include/led_blinky.h` |
| NeoPixel | GPIO 45, 1 LED | `include/neo_blinky.h` |

README cũ ghi SDA 8/SCL 9, trái với `main.cpp`; GPIO 8 hiện là sensor đất. DHT20 và OLED dùng chung nguồn phù hợp module và GND; chân tín hiệu phải tương thích mức logic ESP32. Bảng trên là pin map phần mềm, chưa phải sơ đồ điện đã kiểm chứng.

**Lưu ý khởi tạo I2C:** sau `Wire.begin(11,12)`, task OLED còn gọi `Wire.begin()` và `dht20.begin()`; thư viện DHT20 local cũng gọi `_wire->begin()`. Cần xác nhận bus thực tế theo framework và tránh tái khởi tạo với mặc định ngoài ý muốn.

Task `temp_humi_monitor` bị bọc `#if 0` để dùng `temp_humi_oled` làm nơi đọc DHT20. Bản này có thêm [gesture server Flask](hand_gesture_reg/README.md) và phần camera trên dashboard.

## Luồng khởi động và kiến trúc

Đọc theo thứ tự `src/main.cpp` → `include/global.h` → `src/global.cpp` → sensor → output → networking.

`setup()` mở Serial 115200, đợi 2 giây, tạo queue/semaphore/mutex, gọi `Wire.begin(11, 12)`, mount LittleFS và đọc `/info.dat`, mở AP và web server. Nếu có SSID đã lưu, thiết bị thử STA trước khi tạo các task ứng dụng. `startSTA()` có thể chờ khoảng 30 giây và NTP có thể chờ thêm khoảng 15 giây; trong khoảng đó các task sensor do `setup()` tạo chưa chạy.

`loop()` duy trì web/OTA, kiểm tra Wi-Fi khoảng 30 giây/lần và `delay(10)` để nhường CPU. HTTP/WebSocket là server bất đồng bộ, không có một task ứng dụng mang tên WebServer được tạo ở đây.

### Task thực sự được tạo trong `main.cpp`

| Task / hàm | Priority | Stack cấu hình | Chu kỳ chờ chính / hành vi |
|---|---:|---:|---|
| `LED` / `led_blinky` | 1 | 2048 | 100–1000 ms tùy nhiệt độ/lửa |
| `NEO` / `neo_blinky` | 3 | 3072 | 50 ms; nháy cảnh báo 300 ms |
| `OLED` / `temp_humi_oled` | 3 | 4096 | 1000 ms bình thường, 300 ms cảnh báo; có nhánh retry 500 ms |
| `CSV` / `temp_humi_csv` | 1 | 4096 | 300000 ms = 5 phút |
| `Light` / `sensor_light_task` | 2 | 2048 | 1000 ms |
| `Moisture` / `sensor_moisture_task` | 2 | 2048 | 1000 ms |
| `Flame` / `sensor_flame_task` | 4 | 3072 | 300 ms |
| `WaterPump` / `sensor_water_pump_task` | 2 | 3072 | 500 ms; gửi trạng thái web khoảng 2 giây/lần |
| `CoreIOT` / `CORE_IOT_task` | 2 | 4096 | vòng 500 ms; telemetry khoảng 10 giây/lần |
| `TinyML` / `tiny_ml_task` | 2 | 8192 | đợi 5 giây lúc đầu; suy luận khoảng 5 giây/lần |

Đây là thời gian chờ trong mã, không phải bảo đảm deadline hoặc tần số đo chính xác. I/O, thời gian thực thi và scheduler làm chu kỳ thực tế dài hơn. ESP-IDF quy định stack task theo byte; xem [FreeRTOS của Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html), và kiểm tra phiên bản framework thực tế khi chốt build. Code dùng `xTaskCreate`, chưa cấu hình pin từng task vào một core.

### Dữ liệu chung và đồng bộ

`SensorData_t` gồm `temperature`, `humidity`, `light_level`, `moisture_level`, `flame_detected`, `fan_enabled`, `neoled_enabled`, `water_pump_enabled`.

- `xSensorDataQueue` có **1 phần tử**: giữ snapshot mới nhất, không giữ lịch sử. `xQueuePeek` đọc mà không lấy mất dữ liệu; `xQueueOverwrite` thay snapshot.
- Các hàm `updateSensorField_*` khóa `xQueueMutex` quanh chuỗi peek → sửa một field → overwrite, tránh hai producer ghi đè mất cập nhật của nhau.
- `sendSensorData` cập nhật nhiệt độ rồi độ ẩm bằng hai lần khóa riêng: người đọc có thể thấy cặp số của hai thời điểm. Thread-safe từng field chưa có nghĩa nhất quán toàn bộ mẫu đo.
- `xI2CMutex` bảo vệ thao tác bus; `xStateMutex` bảo vệ trạng thái hệ thống. `volatile` không thay được mutex.
- `xBinarySemaphoreInternet` là tín hiệu cho task cloud đi qua bước chờ ban đầu, không biểu diễn đầy đủ kết nối Internet còn sống.
- Bốn semaphore trạng thái được tạo/give/take nhưng các output hiện đọc `getSystemState()`; không có task output chờ bốn semaphore đó.

### Chính sách cảm biến và thiết bị

| Thành phần | Quy tắc trong code | Ý nghĩa / giới hạn |
|---|---|---|
| Nhiệt độ/độ ẩm | Chỉ chấp nhận `0 < T < 80`, `0 < H <= 100` | Đây là bộ lọc phần mềm; đang loại cả nhiệt độ 0°C và âm |
| Ánh sáng | ADC giới hạn 100–4000, ánh xạ hàm mũ 1–65000, EMA `alpha=0.3` | Lux ước lượng, chưa có bằng chứng hiệu chuẩn |
| Độ ẩm đất | `100 - raw/4095*100` | Phần trăm suy ra tuyến tính; cần hiệu chuẩn điểm khô/ướt |
| Lửa | `raw < 1500`, xác nhận sau 3 mẫu liên tiếp | Chu kỳ đọc 300 ms; phản ứng còn phụ thuộc pha lấy mẫu và scheduler |
| Bơm AUTO | Bật nếu `<30%`, tắt nếu `>60%`, khoảng giữa giữ trạng thái | Hysteresis giúp tránh bật/tắt liên tục; bằng đúng 30/60 giữ nguyên |
| Bơm MANUAL | Lệnh web/MQTT; hết hạn khoảng 300000 ms | Hết hạn thì quay về AUTO; chưa có lệnh web riêng trả AUTO ngay |
| Quạt | Web hoặc RPC ghi GPIO 2 | Không có tự bật theo nhiệt độ trong firmware hiện tại |
| NeoPixel | Màu theo độ ẩm; đỏ khi lửa; có thể disable | Nhánh disable chạy trước nhánh lửa nên tắt NeoPixel cũng tắt cảnh báo của nó |

`evaluateSystemState()` ưu tiên: lửa → `FIRE_ALERT`; `T > 40` hoặc `H < 30` → `CRITICAL`; `T < 15`, `T > 33`, `H < 40` hoặc `H > 80` → `WARNING`; còn lại → `NORMAL`. Ví dụ `T=40,H=60` là WARNING, `T=33,H=60` là NORMAL. Label trên web và tốc độ LED có chỗ dùng `>=`, nên ranh giới hiển thị chưa thống nhất.

## Build, nạp firmware và nạp dashboard

Cần PlatformIO Core/extension, board tương ứng, cáp USB dữ liệu và sensor đúng loại. `boards/yolo_uno.json` khai báo ESP32-S3, CPU 240 MHz, flash 8 MB, variant `m5stack_atoms3`; đây là cấu hình repo, cần đối chiếu board thật trước khi đổi chân.

Chạy tại thư mục project này:

```bash
pio run -e yolo_uno
pio device list
pio run -e yolo_uno -t upload
pio run -e yolo_uno -t uploadfs
pio device monitor -b 115200
```

Nếu không tự nhận cổng, thêm `--upload-port <cổng-thực-tế>` khi upload. Firmware và filesystem là hai artifact khác nhau: chỉ upload firmware không tự đưa HTML/CSS/JS lên LittleFS. Cấu hình board dùng partition `default_8MB.csv`; cần kiểm tra kích thước image và vùng OTA/filesystem khi build thực tế. Xem [PlatformIO ESP32](https://docs.platformio.org/en/latest/platforms/espressif32.html) về upload filesystem và cấu hình board.

**Trước `uploadfs`:** xem `data/info.dat` và thay thông tin Wi-Fi mẫu; không sao chép credential thật vào tài liệu. Upload filesystem có thể thay nội dung cấu hình và CSV trên board. Chưa có nhu cầu thì không nạp lại filesystem đang có dữ liệu quan trọng.

Các dependency có bản local trong `lib/` và bản khai báo ở `lib_deps`. `platform=espressif32` chưa ghim phiên bản; nhiều thư viện cũng chưa ghim. Chưa thể khẳng định build tái lập trên máy mới. Trong lần rà soát tài liệu, `pio` không có trên PATH nên chưa chạy compile/upload.

## Dùng dashboard và cấu hình

1. Sau khi nạp, xem Serial để biết AP/IP. SSID AP lấy từ `SSID_AP` trong `platformio.ini` (hiện là `TaiHieuTien`).
2. Password AP hiện là `12345678`: `PASS_AP` được định nghĩa dạng số và chuyển thành chuỗi bởi `String(PASS_AP)`. Nếu đổi sang password có chữ, cần sửa thành literal chuỗi có quote đúng trong build flag và xác nhận trên board.
3. Kết nối AP và mở `http://192.168.4.1/`. AP được giữ cùng STA trong code.
4. Lưu Wi-Fi qua trang cấu hình. Code ghi `/info.dat` rồi restart. Làm tương tự với server/token/port CoreIoT; mặc định server `app.coreiot.io`, port `1883`, token trong file mẫu đang rỗng.
5. Khi STA thành công, truy cập bằng IP STA in trên Serial. Nếu token rỗng, task CoreIoT tự xóa sau khi qua bước chờ Wi-Fi; lưu token sẽ restart để khởi tạo lại.

NTP dùng UTC+7. Nếu chưa sync, CSV ghi `UP:hh:mm:ss` và timestamp là số giây uptime. Sau sync, timestamp là Unix seconds. Cần phân biệt hai loại trước khi phân tích dữ liệu.

### HTTP và WebSocket

| Đường dẫn | Method | Hành vi |
|---|---|---|
| `/`, `/script.js`, `/styles.css`, `/coreiot_logo.png` | GET | File trong LittleFS |
| `/health` | GET | Trả `OK`, không kiểm tra sensor/cloud |
| `/info` | GET | Chip, RAM, Wi-Fi, IP; `uptime` hiện tính từ lần kết nối WebSocket |
| `/download` | GET | Tải `/sensor_data.csv`, 404 nếu chưa có |
| `/csv-info` | GET | Kích thước và số dòng CSV; hiện quét toàn file |
| `/clear` | GET | Xóa CSV; chưa tạo lại header ngay sau xóa |
| `/update` | Giao diện ElegantOTA | Cập nhật firmware/filesystem do thư viện phục vụ |
| `/ws` | WebSocket | Dữ liệu realtime và lệnh cấu hình/điều khiển |

Ví dụ gửi tới WebSocket `/ws` (không phải HTTP POST):

```json
{"page":"fan_control","value":{"enabled":true}}
```

```json
{"page":"neoled","value":{"enabled":false}}
```

```json
{"page":"pump_control","value":{"enabled":true}}
```

```json
{"page":"wifi_setting","value":{"ssid":"YOUR_SSID","password":"YOUR_PASSWORD"}}
```

```json
{"page":"coreiot_setting","value":{"token":"YOUR_DEVICE_TOKEN","server":"app.coreiot.io","port":"1883"}}
```

Nhánh `page=device` nhận `gpio` và `status=ON/OFF`, hiện cho phép chọn GPIO tùy ý. Cần whitelist và chuyển qua controller trước khi dùng ngoài môi trường lab. Các sensor broadcast JSON từng phần như `{"type":"sensor","light":123}`; không được giả định mọi gói đều có đủ tất cả field. `state_alert` được gửi từ task OLED khi trạng thái đổi.

Hiện HTTP/WebSocket và OTA không được cấu hình xác thực trong ứng dụng; MQTT dùng `WiFiClient` không TLS. Chỉ dùng thiết lập hiện tại trong mạng lab có kiểm soát; đây là vấn đề cụ thể trong code cần sửa trước khi triển khai rộng.

### MQTT/CoreIoT

Luồng active là `src/task_core_iot.cpp` dùng `ThingsBoard tb`; `coreiot.cpp` là một implementation PubSubClient khác, không được tạo task từ `main.cpp`.

Telemetry khoảng 10 giây/lần gồm: `temperature`, `humidity`, `light`, `moisture`, `flame`, `fanStatus`, `neoLedEnabled`, `waterPumpStatus`, `systemState`, `activeDevices`, `wifiSignal`, `wifiQuality`. Có bộ đếm `alarmTotalCount`, `alarmWarningCount`, `alarmCriticalCount`, `alarmFireCount` khi quan sát thấy trạng thái chuyển sang cảnh báo. Bộ đếm chỉ lấy mẫu lúc publish, có thể bỏ lỡ sự kiện ngắn hơn 10 giây và reset sau reboot.

RPC server-to-device hỗ trợ:

| Method | Params / kết quả |
|---|---|
| `setFanStatus` | Boolean; ghi GPIO 2 và snapshot |
| `setLedEnabled` | Boolean; cập nhật NeoPixel enable |
| `setWaterPumpStatus` | Boolean; đưa bơm sang MANUAL |
| `getFanStatus`, `getLedStatus`, `getWaterPumpStatus` | Trả biến cache của module MQTT, có thể lệch với web hoặc AUTO |

Payload RPC minh họa: `{"method":"setFanStatus","params":true}`. Đây là dữ liệu RPC do nền tảng gửi tới firmware, không phải chỉ cần publish vào telemetry là tự có RPC. `processSharedAttributes()` hiện rỗng: lưu shared attributes không làm thiết bị đổi trạng thái.

### CSV và TinyML

CSV firmware có header:

```text
datetime,timestamp,temperature,humidity,light_level,moisture_level,flame_detected,water_pump,system_state
```

Task có thể ghi ngay vòng đầu nếu đã có mẫu hợp lệ, sau đó chờ 5 phút. Chưa có rotation, giới hạn dung lượng hay khóa phối hợp với download/clear/OTA. `/clear` xóa file trong khi task chỉ tạo header khi khởi động, nên file được tạo lại bằng append có thể thiếu header.

TinyML đọc `[temperature, humidity, light_level, moisture_level]`, ghi vào float tensor, gọi `Invoke()` và in `output[0]`. Arena tĩnh 20 KiB. Kiểm tra cấu trúc FlatBuffer trong model nhúng cho thấy input float32 `[1,4]`, output float32 `[1,1]`; điều này chưa xác nhận chất lượng dự đoán. Comment model còn ghi placeholder và `tiny_ml_model_len` sai: khai báo 4 trong khi mảng có 2380 byte. Task hiện không sử dụng biến length nên chưa thể quy lỗi runtime chỉ cho sai số đó.

## Cách thử có ý nghĩa

| Tình huống | Quan sát cần ghi |
|---|---|
| Boot khi chưa có router | Dashboard AP hoạt động; đo lúc các task sensor bắt đầu |
| Rút DHT hoặc sai địa chỉ I2C | Có log lỗi; đánh giá việc dữ liệu cũ vẫn được hiển thị/gửi |
| ADC đất thay đổi qua 30/60 | Bơm giữ trạng thái trong dải hysteresis; không thử bằng cách cấp tải trực tiếp từ GPIO |
| MANUAL rồi chờ hết hạn | Lệnh duy trì khoảng 5 phút, sau đó AUTO áp dụng lại |
| Mất router rồi khôi phục | AP, task sensor, MQTT và dashboard hồi phục thế nào |
| Lệnh từ web rồi đọc trạng thái RPC | Kiểm tra cache cloud có lệch; hiện có nguy cơ lệch |
| Download/xóa CSV trong lúc ghi | Kiểm tra file và header sau vòng ghi tiếp theo |
| Gesture camera | Xác nhận riêng nhận dạng, gửi lệnh, phản hồi và mức GPIO |

Dùng mạch driver/relay và nguồn phù hợp cho bơm/quạt; GPIO trong code là chân điều khiển, không thể hiện mạch cấp công suất. Không coi cảnh báo lửa trong lab là hệ thống báo cháy đã chứng nhận.

## Mã có trong repo nhưng chưa nằm trong luồng chạy

- `task_rs485.cpp`: có đọc frame/điều khiển relay nhưng `tasksensor_init()` không được gọi; chưa kiểm CRC và timeout đầy đủ.
- `task_toogle_boot.cpp`: nhấn giữ BOOT để xóa cấu hình nhưng task chưa được tạo.
- `mainserver.cpp`: toàn bộ implementation cũ đang comment.
- `coreiot.cpp`: client MQTT khác, task không active; vẫn cần lưu ý file trong `src/` có thể tham gia compile dù không gọi.

Xem [phân tích cải tiến](../docs/PHAN_TICH_VA_CAI_TIEN.md) và [lộ trình C/C++ Linux](../docs/LO_TRINH_HOC_C_CPP_LINUX.md) để phát triển tiếp. Hai `test/` hiện chỉ có README, chưa có unit test tự động.
