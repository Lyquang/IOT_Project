# Phân tích mã nguồn và phương án phát triển

Rà soát ngày **18/11/2026** nhằm giúp học dự án và chuẩn bị ứng tuyển Junior Software Engineer C/C++ Linux theo JD người dùng cung cấp. Đây là phân tích tĩnh và kiểm tra cấu trúc dữ liệu; chưa compile firmware, chạy camera, train model, gửi MQTT hay thử board. Tài liệu này đề xuất thay đổi; mã thực thi chưa được sửa trong đợt viết README.

## 1. Phạm vi đọc và căn cứ

Đã đọc mã ứng dụng `src/*.cpp`, các header giao diện, cấu hình PlatformIO/board của hai firmware; đối chiếu các khác biệt giữa hai bản; đọc JS dashboard và luồng HTTP/WebSocket; các entry point Python gesture/MQTT/train; kiểm CSV và model nhúng. Các driver/thư viện local được đọc ở phần liên quan như `DHT20::begin()` và wrapper mạng. Không coi ví dụ/test của thư viện bên thứ ba là test của ứng dụng, không rà từng dòng toàn bộ thư viện upstream.

Các kết quả có thể kiểm lại trực tiếp:

- Hai thư mục `src/` chỉ khác `temp_humi_oled.cpp` và `temp_humi_monitor.cpp`; header OLED khác loại cảm biến.
- Hai bản `test/` chỉ có README, không có test source.
- Các script gesture parse được bằng `ast.parse`; điều đó không bắt được import sai `import utils.py` hoặc hàm chưa định nghĩa khi chạy.
- Model nhúng: mảng 2380 byte, FlatBuffer mô tả input float32 `[1,4]`, output float32 `[1,1]`; metadata length lại là 4. Đọc shape không tương đương chạy inference hoặc kiểm định đầy đủ FlatBuffer.
- CSV train ở gốc có 361 dòng dữ liệu: 348 Normal, 6 Fire Detected, 7 Dry Soil; 121 dòng Normal có H>80.
- Script train/CSV trong hai bộ TinyML lồng có BOM UTF-16; script train gốc là UTF-8 và dùng 4 feature.

## 2. Vấn đề ưu tiên cao

P0 ở đây nghĩa là xử lý trước khi dùng tải thật hoặc mở quyền điều khiển rộng; P1 là tính đúng/độ tin cậy; P2 là khả năng bảo trì/hiệu năng. Đây là ưu tiên kỹ thuật cho repo, không phải thang chấm lỗ hổng chính thức.

| Mức | File / bằng chứng | Ảnh hưởng | Hướng sửa và cách chứng minh |
|---|---|---|---|
| P0 | `global.cpp` khởi tạo snapshot 0; `sensor_water_pump.cpp` bật khi moisture<30 | Task bơm có thể coi mẫu chưa đo là đất khô; khi sensor lỗi không có cơ chế phát hiện mẫu cũ | Thêm validity và timestamp riêng từng sensor; mẫu chưa hợp lệ/cũ thì áp dụng trạng thái an toàn được chọn; test boot và rút sensor |
| P0 | `task_handler.cpp`: `page=device` lấy GPIO bất kỳ; không có auth cho web/WS/OTA trong ứng dụng | Client truy cập được mạng có thể đổi output, cấu hình hoặc firmware | Whitelist thiết bị, xác thực/ủy quyền, giới hạn cấu hình và OTA; test lệnh ngoài danh sách bị từ chối |
| P0 | `task_webserver.cpp`: `String((char*)data)` trước `.substring(0,len)` | Buffer WebSocket không bảo đảm kết thúc NUL; có thể đọc vượt payload trước khi cắt chuỗi | Parse theo chiều dài, giới hạn kích thước và xử lý frame fragment đầy đủ; test buffer không NUL, quá dài, fragment |
| P1 | `sendSensorData()` cập nhật T và H bằng hai helper khóa riêng | Snapshot có thể trộn T mới/H cũ khi consumer đọc xen giữa | Cập nhật cặp T/H trong một transaction hoặc một message sample; test nhiều producer/consumer |
| P1 | `task_core_iot.cpp` có `fanEnabled`, `neoledEnabled`, `waterPumpEnabled` riêng | RPC getter trả cache cũ sau lệnh web hoặc AUTO; UI/cloud không cùng sự thật | Một state store/controller sở hữu trạng thái, getter đọc state thực; test web→RPC và AUTO→RPC |
| P1 | `setWaterPumpManual()` trả void, có thể không lấy được mutex; handler vẫn báo ok | ACK có thể báo thành công dù lệnh không được nhận | Trả kết quả Accepted/Busy/Invalid; ACK sau khi controller nhận, xác nhận Applied tách biệt |
| P1 | `/clear` xóa CSV; header chỉ tạo lúc task start | Lần append tiếp tạo file không header; có thao tác filesystem đồng thời | Một owner storage; clear/recreate header qua queue; test clear giữa hai vòng ghi và download |
| P1 | TinyML script/schema/feature/symbol không nhất quán | Train lại không tự tạo đúng artifact; bản 2 feature có thể bị ghi quá tensor nếu thay trực tiếp | Kiểm manifest, type/shape/bytes trước truy cập; golden vectors và script export một nguồn |
| P1 | Gesture lồng: `import utils.py`, `utils.py` rỗng | Hai `main.py` lồng không chạy được nguyên trạng | Gom classifier dùng chung, import đúng và unit test; giữ một entry point rõ ràng |

### Buffer WebSocket: sửa gì là đủ?

Không chỉ thêm `data[len]=0`: không biết buffer có chỗ cho byte đó không. Handler cần kiểm frame text, độ dài tổng tối đa, offset, `final` và `len`; hoặc chỉ chấp nhận một frame hoàn chỉnh có giới hạn rõ ràng, hoặc ghép fragment vào buffer riêng. Sau đó truyền parser pointer + length và kiểm kiểu schema trước khi gọi controller. Bổ sung test với JSON hợp lệ, thiếu field, field sai kiểu, payload nhị phân, fragment và quá giới hạn.

### Bơm: hợp lệ không đồng nghĩa giá trị khác 0

Độ ẩm 0% có thể là giá trị thật sau hiệu chuẩn; không dùng số 0 làm sentinel. Có thể dùng cấu trúc như sau trong thiết kế mới (chưa có trong source):

```cpp
struct MoistureSample {
    float percent;
    uint32_t sampled_at_ms;
    bool valid;
};
```

Nếu mỗi sensor có chu kỳ khác nhau, cần timestamp/validity từng sensor, không chỉ một timestamp chung cho snapshot. Chọn thời gian timeout theo chu kỳ và đo thực tế; quy tắc dừng bơm khi sensor không hợp lệ cần được chốt theo phần cứng. Có thể bổ sung giới hạn thời gian chạy liên tục, thời gian nghỉ và kiểm tra nước cạn nếu có sensor phù hợp.

## 3. Đồng thời, scheduling và trạng thái

### Điều đang làm đúng

Queue dài 1 phù hợp cho nhiều consumer chỉ cần giá trị mới nhất. `xQueueMutex` bảo vệ chuỗi read–modify–write của nhiều producer; bản thân từng thao tác queue thread-safe chưa đủ bảo vệ cả chuỗi. Bơm có hysteresis 30/60, tránh dao động ở một ngưỡng. Driver I2C và display có mutex, task có khoảng chờ thay vì bận vòng lặp liên tục.

Không thay queue bằng biến global trần chỉ để giảm vài lệnh. Chưa có profiling chứng minh queue là nút thắt.

### Những điểm nên sửa

1. **State machine phụ thuộc task display.** `temp_humi_oled` vừa đọc sensor, đánh giá state, gửi alert và vẽ màn hình. DHT lỗi thì `continue` trước cập nhật state/hiển thị; trạng thái có thể giữ cũ. `sensor_flame_task` chỉ đặt FIRE khi phát hiện, không tự tính trạng thái khi lửa tắt. Nếu DHT tiếp tục lỗi, FIRE có thể chưa được giải trừ. Tách policy khỏi display; biểu diễn SENSOR_FAULT/stale tường minh.
2. **Nhiều writer trạng thái.** Flame task và OLED task đều gọi `updateSystemState`. Flame đặt state rồi cập nhật snapshot flame; OLED có thể đọc snapshot cũ xen giữa. Mutex chỉ tuần tự hóa ghi, không giải quyết thứ tự sự kiện và quyền quyết định. Nên một controller tính state từ mẫu sensor đã chốt.
3. **Fallback `NORMAL` khi không khóa được state.** `getSystemState()` mặc định normal nếu timeout. Nên trả trạng thái cached hợp lệ kèm kết quả đọc hoặc lỗi; không biến thất bại đồng bộ thành trạng thái môi trường bình thường.
4. **Không kiểm đủ lỗi khởi tạo.** Chưa kiểm return của `xTaskCreate`, kiểm semaphore còn thiếu một số handle, và vẫn in initialized OK sau lỗi. Cần fail/degrade có chủ đích, không chạy task trên primitive NULL.
5. **Boot bị chờ Wi-Fi/NTP.** Tạo sensor/control trước bước kết nối dài; networking dùng state machine không block và backoff. Đo boot-to-first-valid-sample khi router không có mặt.
6. **Timer manual dùng `millis() > deadline`.** Có vấn đề khi counter wrap; dùng chênh lệch unsigned so với khoảng thời gian, test gần wraparound. `millis()` 32 bit wrap sau khoảng 49.7 ngày.
7. **Chu kỳ task trôi theo thời gian làm việc.** Với tác vụ cần sampling đều, cân nhắc `vTaskDelayUntil`; vẫn cần đo deadline miss. Không chuyển mọi task thành priority cao hoặc pin core khi chưa biết contention.
8. **Log mutex không bao phủ toàn bộ Serial.** Một task khóa `xSerialMutex` không bảo đảm các task còn lại cùng tuân thủ. Có thể dùng log queue hoặc logger chung; tránh giữ mutex khi xử lý chậm.

IDF FreeRTOS có đặc điểm SMP và đơn vị stack khác FreeRTOS vanilla. Cần đối chiếu bản framework dùng để build; tài liệu tham khảo: [Espressif FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html).

## 4. Networking, cấu hình và lưu trữ

- **Retry cloud thiếu backoff có kiểm soát.** Task active thử reconnect mỗi vòng khoảng 500 ms; chưa có lịch backoff/jitter. Khi subscribe RPC/attributes fail sau connect, lần sau `tb.connected()` có thể vẫn true và chỉ gọi loop; nên có state `CONNECTED/SUBSCRIBED/READY`, retry phần chưa hoàn tất và kiểm Wi-Fi status.
- **Task cloud bị xóa khi token rỗng.** Hiện lưu cấu hình luôn restart nên đường thường vẫn khởi tạo lại. Nếu sau này muốn cập nhật runtime, phải khởi tạo task/connection lại, không chỉ sửa biến token.
- **Semaphore Internet chỉ gate lúc đầu.** Nên EventGroup/notification thể hiện trạng thái Wi-Fi/cloud và error; không cho nhiều task cùng tranh một binary semaphore để chờ một sự kiện broadcast.
- **MQTT/HTTP không mã hóa và credential nằm trong source.** Active firmware dùng `WiFiClient` qua 1883; Python và `coreiot.cpp` có token hard-code, `data/info.dat` có Wi-Fi mẫu. Chuyển secret ra cấu hình không theo dõi Git, xoay credential thật đã công khai, TLS có xác minh chứng thư khi endpoint hỗ trợ. Không log token/password; plugin demo hiện còn in password.
- **`LittleFS.begin(true)` có thể format khi mount lỗi.** Việc đó có thể làm mất config/log. Trước khi dùng dữ liệu quan trọng, phân biệt lỗi mount với yêu cầu factory reset và có quy trình khôi phục.
- **Lưu config chưa atomic.** Ghi file trực tiếp rồi restart, chưa kiểm parse/giá trị port/độ dài hay kết quả ghi đủ. Nên validate → ghi temp → kiểm → đổi tên theo hành vi filesystem được xác nhận → báo trạng thái → restart bằng sự kiện. Handler hiện gửi ACK sau lời gọi save có restart, nên client có thể không nhận được ACK.
- **CSV không rotation.** Đặt budget flash, dung lượng tối đa và cơ chế xoay file/đẩy log. `/csv-info` quét toàn file mỗi request, dashboard gọi định kỳ 10 giây; chi phí tăng theo log. Có thể giữ counter/metadata rồi kiểm tra lại khi boot.
- **GET `/clear` làm đổi dữ liệu.** Chuyển thành hành động có xác thực với method phù hợp, và đưa storage job vào queue. Chưa sửa route thì README phải ghi đúng GET hiện có.
- **JSON nối chuỗi thủ công ở một số route.** SSID chứa quote/backslash có thể làm JSON sai. Dùng serializer có giới hạn buffer, kiểm overflow và ghi error rõ ràng.
- **`/info` uptime không phải boot uptime.** Đang tính từ `websocket_connect_time`, lại dùng chung cho nhiều client. Dùng `millis()/1000` hoặc tên field đúng nghĩa và giữ thống nhất dashboard.
- **Đếm alarm bằng polling 10 giây.** Đếm tại thời điểm transition trong controller, gắn event ID/timestamp, sau đó publish/buffer. Quyết định cần lưu bền hay chỉ từ lần boot; không đánh đồng số alarm quan sát qua MQTT với tổng sự kiện.

## 5. Sensor, dashboard và ML

**I2C:** pin map có một nguồn duy nhất; khởi tạo bus một lần. Kiểm thư viện DHT20/SSD1306 có gọi begin lại không, và đo thực tế trên bản Arduino core đang dùng. README cũ SDA8/SCL9 sai so với `main.cpp`; GPIO8 còn dùng ADC đất. Đây là sai tài liệu đã sửa, không phải đã đổi wiring/code.

**Thang đo:** ánh sáng là ước lượng từ ADC qua hàm mũ, chưa đủ căn cứ gọi lux chính xác. Đất cần dry/wet calibration và clamp theo điểm đo thực tế. Lửa cần kiểm chiều tín hiệu, baseline, false positive và ảnh hưởng ánh sáng ngoài. EMA ánh sáng và debounce lửa là hai kỹ thuật lọc khác nhau.

**Ngưỡng:** backend dùng `T>40`, UI dùng `T>=40`; NeoPixel và badge có các vùng độ ẩm khác nhau. Hãy định nghĩa một policy có version, test ranh giới, cho web dùng state do firmware gửi thay vì tự diễn giải khác. Sau đó mới thêm hysteresis hoặc thời gian giữ trạng thái nếu muốn tránh nhấp nháy gần ngưỡng.

**NeoPixel:** `neoled_enabled=false` được xét trước FIRE, nên tắt NeoPixel vô hiệu cảnh báo lửa trên đèn đó. Cần chọn chính sách sản phẩm rõ ràng: disable chỉ áp dụng trạng thái thường hay cả cảnh báo? Đừng tự suy ra hành vi nào đúng trước khi chốt yêu cầu.

**ML:** kiểm type/shape/bytes mỗi khi thay artifact, alignment arena, operator support và lỗi allocate/invoke. Chỉ dùng `MicroMutableOpResolver` với operator model cần sau khi xác định danh sách; so flash/RAM/latency trước–sau, không hứa mức tiết kiệm chưa đo. Xem [README TinyML](../TinyML_ESP32-main/README.md) về nhãn lệch, lớp mất cân bằng và pipeline.

Kết quả ML chỉ in Serial; state cảnh báo là rule-based. Đây là điểm phải nói đúng trong CV/phỏng vấn. Một model scalar sigmoid không tự đồng nghĩa xác suất cháy; script gốc gán lớp 1 là Normal, còn dữ liệu lửa chỉ có 6 dòng và input không chứa flame flag.

## 6. Python gesture

**Standalone:** 15 frame cooldown phụ thuộc FPS, không có temporal voting hay ACK. Khoảng cách tới cổ tay chưa chuẩn hóa theo tỷ lệ bàn tay. Tách detector/classifier/transport, test classifier bằng landmark đã lưu; dùng monotonic clock và vote liên tiếp; kiểm `publish` và kết quả thiết bị. Chỉ reset last command theo policy rõ ràng khi mất tay/reconnect.

**Flask:** mỗi request stream tạo generator cùng dùng camera/model global; threaded routes có thể chạy đồng thời. Dùng một worker camera/inference, một buffer frame mới nhất, một hàng đợi lệnh và transport có timeout/reconnect. WebSocket nên giữ kết nối nếu đo thấy chi phí đáng kể. Không cho I/O mạng chặn vòng frame. Giới hạn một chủ điều khiển hoặc giải quyết thứ tự lệnh khi nhiều client.

**Schema cloud:** standalone gửi `cmd`; Flask gửi `gesture/fanEnabled`. Export rule lọc `cmd` nên không tự xử lý payload Flask. Nếu gửi cả WebSocket và RPC, cần idempotency/request ID để tránh lệnh cũ tới muộn đảo trạng thái mới.

**Dependency:** pin bộ phiên bản đã chạy trên Python/OS mục tiêu; Paho có thay đổi callback API giữa 1.x/2.x, xem [migration](https://eclipse.dev/paho/files/paho.mqtt.python/html/migrations.html). Không ghi một yêu cầu phiên bản rộng rồi tuyên bố đã kiểm thử tất cả.

## 7. Có nên viết lại toàn bộ không?

Nên refactor tăng dần. Viết lại toàn bộ ngay sẽ làm mất baseline và trộn lỗi cũ với lỗi mới. Ưu tiên hiện tại là **tính đúng, khả năng kiểm thử và quan sát**, sau đó mới giảm CPU/RAM theo số đo.

Kiến trúc đích đề xuất, chưa triển khai:

```mermaid
flowchart TD
    Drivers["Sensor drivers / đồng hồ"] --> Samples["Sample events: giá trị + valid + timestamp"]
    Web["WebSocket adapter"] --> Commands["Command queue có giới hạn"]
    Cloud["MQTT adapter"] --> Commands
    Samples --> Controller["Controller / policy thuần C++"]
    Commands --> Controller
    Controller --> Actuators["Actuator driver: một nơi ghi output"]
    Controller --> Store["Snapshot nhất quán + transition events"]
    Store --> Display["OLED / dashboard"]
    Store --> Storage["Storage worker"]
    Store --> Telemetry["MQTT telemetry worker"]
```

Controller sở hữu state và quyền ghi output. Network callback validate input rồi enqueue command, không trực tiếp chạm GPIO hoặc restart trong callback. Output có `requested`, `applied`, `mode`, `reason`; getter trả trạng thái xác thực thay vì cache riêng. Queue phải có giới hạn và quy tắc khi đầy; không để lệnh cũ tích tụ vô hạn.

Layout có thể hướng tới:

```text
firmware/
  include/
  src/domain/        # state policy, pump policy, sample validity
  src/drivers/       # ADC, DHT, display, GPIO
  src/services/      # controller, network, storage
  test/
host/
  gesture/           # detector/classifier/transport
  telemetry_service/ # bài tập C++ Linux đề xuất
docs/
```

Gom DHT11/DHT20 bằng interface sensor và các environment build riêng. Tách logic bằng function/class nhỏ, dependency injection đủ cho fake sensor/clock. Không cần tạo nhiều tầng abstract cho mọi GPIO đơn giản.

### Các bước nhỏ và điều kiện hoàn tất

| Bước | Thay đổi | Bằng chứng cần có |
|---|---|---|
| 1 | Chốt baseline dependency, cấu hình không chứa secret thật | Clean build trên máy mới; log version và wiring |
| 2 | Sửa import gesture; bảo vệ parser/validation | Test tái hiện import/schema/frame lỗi và test sau sửa |
| 3 | Validity/timestamp, policy bơm và một controller | Unit test boot/stale/hysteresis/manual/wraparound |
| 4 | Đồng nhất state web/MQTT, ACK và lỗi | Integration hai client xen kẽ, mất kết nối và queue đầy |
| 5 | Storage owner, header, rotation/config atomic | Test clear khi ghi, mất điện mô phỏng, filesystem đầy |
| 6 | Tách sensor khỏi OLED, networking không block boot | Đo first sample, deadline miss khi router mất |
| 7 | Gộp firmware bằng environment và cleanup module cũ | Build cả DHT11/DHT20; chức năng tương đương baseline |
| 8 | ML pipeline tái tạo và profiling | Golden vectors, báo cáo recall/false negative và footprint |

### Đo tối ưu thế nào?

Ghi firmware hash, toolchain, dependency, workload và board. Thu: flash/RAM khi build, free/min heap, stack high-water mark từng task theo API/đơn vị framework, thời gian từ sensor tới GPIO, thời gian command tới ACK/Applied, deadline miss, tốc độ ghi/đầy CSV, reconnect time, FPS và latency gesture.

Báo p50/p95/max cho latency với đủ số mẫu và điều kiện mạng cố định. So cùng bài thử trước–sau. Tiêu chí như “không bật bơm khi chưa có mẫu hợp lệ” là invariant; “latency dưới 200 ms” chỉ nên là mục tiêu sau khi xét sampling period, không phải kết quả của repo hiện tại.

## 8. Bổ sung nào hữu ích nhất cho JD?

Phát triển `host/telemetry_service` bằng C++ Linux: nhận sample qua TCP hoặc UDP trong môi trường mô phỏng, validate, gọi cùng domain policy đã tách, lưu file và log. TCP/UDP là bài tập mới, firmware hiện chỉ có MQTT/WebSocket; muốn nối trực tiếp board cần adapter hoặc bridge rõ ràng.

Sau đó thêm unit/integration test, Bash automation, Autotools, CI, GDB/Valgrind và báo cáo bugfix. Kỹ năng có bằng chứng sẽ thuyết phục hơn việc thêm nhiều widget dashboard. Lộ trình từng tuần nằm trong [LO_TRINH_HOC_C_CPP_LINUX.md](LO_TRINH_HOC_C_CPP_LINUX.md).
