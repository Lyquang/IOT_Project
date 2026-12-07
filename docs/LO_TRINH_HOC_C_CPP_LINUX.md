# Lộ trình học từ IOT_Project đến Junior C/C++ Linux

Lộ trình này dựa trên **JD Endava bạn cung cấp**, không xác minh tình trạng tuyển dụng hay yêu cầu nội bộ. Mục tiêu là hiểu code, tự sửa được vấn đề, làm thêm phần Linux có thể trình diễn và giải thích kỹ thuật bằng tiếng Anh. Không có lộ trình nào bảo đảm được tuyển; tiến độ phụ thuộc nền tảng hiện tại.

Giả định học **12 tuần, khoảng 10–12 giờ/tuần**. Nếu chưa vững con trỏ và bộ nhớ, kéo dài tuần 2–3. Nếu phỏng vấn sớm, xem kế hoạch 4 tuần ở cuối; vẫn có thể ứng tuyển trong quá trình học và ghi rõ kỹ năng đang phát triển.

## 1. Định vị dự án theo JD

| JD yêu cầu | Bằng chứng hiện có trong repo | Khoảng trống cần tự làm |
|---|---|---|
| C/C++ | Firmware nhiều file `.cpp/.h`, struct, callback, driver và thư viện | Hiểu ownership/lifetime, UB, STL/RAII; tự viết logic/test |
| Embedded/RTOS | ESP32-S3, FreeRTOS, queue, mutex, sensor/actuator | Đo timing, xử lý lỗi/stale, giải thích tranh chấp và policy |
| Linux/Bash | Python chạy host, chưa có service Linux | Terminal, process/thread, file descriptor, signal, script |
| Socket programming | MQTT/WebSocket qua thư viện | POSIX TCP/UDP, framing, partial I/O, timeout, disconnect |
| Autotools | Chưa có | `configure.ac`, `Makefile.am`, `autoreconf`, `make check` |
| Git/teamwork | Có repository; không suy ra mức đóng góp từ source | Commit nhỏ, issue, PR, review và mô tả validation |
| Unit/automation test | Hai thư mục test chỉ có README | Test domain, integration network, failure cases, CI |
| Troubleshooting/GDB/Valgrind | Có Serial log; chưa có báo cáo debug Linux | Tái hiện bug, backtrace, memory analysis và regression test |
| 5G/radio | Không có xử lý radio/5G trong repo | Hiểu kiến trúc và thuật ngữ nền tảng, không tự nhận đã làm 5G |
| English/Agile | Không thể đánh giá từ repo | Trình bày dự án, status update, tradeoff, tham gia review |

**Đích portfolio đề xuất:** giữ một firmware có thể demo, tách domain policy để test trên Linux, viết một C++ telemetry service và tài liệu một bug đã sửa có bằng chứng. Phần Linux này chưa tồn tại trong repo hiện tại.

## 2. Tự kiểm tra trước khi bắt đầu

Tự làm không nhìn lời giải; nếu chưa làm được thì ghi thành nội dung học:

1. Giải thích pointer/reference, stack/heap, `const`, `static`, `extern` bằng ví dụ trong `global.h/global.cpp`.
2. Vẽ đường từ `analogRead` tới GPIO bơm và nói khi nào snapshot còn là giá trị khởi tạo.
3. Giải thích vì sao queue thread-safe mà peek→sửa→overwrite vẫn cần khóa.
4. Đọc `evaluateSystemState()` và trả lời `T=40,H=60,flame=false` cho state nào.
5. Nói sự khác nhau giữa telemetry `cmd=FAN_ON` và RPC `setFanStatus(true)`.
6. Viết chương trình C đọc file, kiểm lỗi `fopen`, đếm dòng và giải phóng tài nguyên.
7. Dùng Git tạo branch và giải thích diff của một thay đổi nhỏ.

Không cần có board ngay để học C++, policy, parser và Linux service. Phần pin/I2C/timing thiết bị cần phần cứng để xác nhận.

## 3. Nhịp học mỗi tuần

- Khoảng 3 giờ đọc tài liệu và viết ví dụ ngắn.
- Khoảng 5 giờ sửa code/làm bài tập có đầu ra.
- Khoảng 2 giờ test/debug và ghi kết quả.
- Khoảng 1 giờ nói/viết tiếng Anh và tự review commit.

Duy trì sổ học: **vấn đề → giả thuyết → cách tái hiện → bằng chứng → sửa → test lại → điều chưa biết**. Mỗi tuần có một kết quả có thể mở hoặc chạy, không chỉ danh sách video đã xem.

## 4. Tuần 1 — Hiểu dự án và dựng môi trường

**Học:** cấu trúc PlatformIO, preprocessing/compile/link, firmware khác filesystem, MCU khác Linux host, vai trò Arduino và FreeRTOS.

**Đọc code:** `main.cpp`, `global.h`, `global.cpp`, rồi `sensor_moisture.cpp` → `sensor_water_pump.cpp`. Xem [README firmware](../YoloUNO_DHT20_Lab2/README.md).

**Làm:**

- Vẽ lại sơ đồ mà không nhìn README, liệt kê 10 task active và 4 module không được khởi chạy.
- Chọn DHT11 hay DHT20 theo hardware, ghi pin map thực tế.
- Dựng Linux VM/máy Linux để học POSIX, GDB và Valgrind; nếu dùng macOS vẫn giữ môi trường Linux riêng cho bài tập theo JD. Chọn image có kiến trúc/tool phù hợp và ghi rõ kiến trúc.
- Cài compiler, Git, Make, debugger và công cụ cần cho từng giai đoạn; xác nhận bằng `--version`, không coi cài xong là biết dùng.
- Nếu có board, clean build, nạp firmware/filesystem sau khi kiểm config, ghi log boot và một mẫu sensor. Nếu chưa có, ghi rõ “chưa thử hardware”.

**Đầu ra:** sơ đồ và `baseline.md` ghi phiên bản công cụ, lệnh, kết quả, lỗi còn tồn tại. Đạt khi bạn giải thích được một mẫu đo đi qua hệ thống trong 2 phút.

## 5. Tuần 2 — C, con trỏ và bộ nhớ

**Học:** integer width/signedness, overflow, array/pointer, buffer/string, struct/padding, scope/lifetime, stack/heap, return code, undefined behavior; header khai báo khác định nghĩa.

**Liên hệ code:** struct `SensorData_t`; `memcpy` payload trong `coreiot.cpp`; `String((char*)data)` trong WebSocket; mảng response RS485 chưa khởi tạo khi nhận lỗi. Module không active vẫn là bài tập đọc code, không khẳng định bug đó đang xảy ra ở luồng active.

**Bài tập:**

- Viết parser C cho một dòng `temperature,humidity` với buffer có giới hạn; reject thiếu trường, chuỗi quá dài và số không hợp lệ.
- Viết lại bài tập bằng C++ dùng `std::string`/container phù hợp; so việc quản lý lifetime.
- Tạo một lỗi out-of-bounds trong chương trình sandbox riêng, quan sát bằng debugger/sanitizer rồi sửa. Không cố gây lỗi trên bơm thật.

Ví dụ cờ build để học trên Linux (file `exercise.cpp` là bài tập mới):

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic -g -O0 exercise.cpp -o exercise
```

**Đầu ra:** parser và các ca input lỗi, ghi lý do từng kiểm tra. Đạt khi biết tại sao “parse JSON thành công” chưa có nghĩa dữ liệu hợp lệ.

## 6. Tuần 3 — C++ và domain logic có thể test

**Học:** RAII, constructor/destructor, reference/const, enum class, container STL, `std::unique_ptr`, copy/move cơ bản, phân biệt ownership và borrowing. Chỉ dùng tính năng có lợi cho bài toán; không biến mọi struct thành hệ phân cấp class.

**Đọc:** `evaluateSystemState`, `sendSensorData`, logic hysteresis/manual trong bơm.

**Làm:** tạo một thư mục bài tập domain C++ độc lập Arduino; hàm nhận mẫu và trạng thái trước, trả state/decision. Clock được truyền vào để test timeout không cần đợi 5 phút.

Test phải bao gồm lửa ưu tiên, ranh giới 15/33/40°C, H=30/40/80%, NaN, invalid, stale, đất 29→45→61, manual hết hạn, thời gian gần wraparound. Trước hết bảo toàn policy hiện tại để có baseline; thay đổi hành vi là commit riêng với lý do.

**Đầu ra:** domain library nhỏ, chương trình test chạy trên Linux, bảng input/expected. Đạt khi thay threshold mà không phải nối sensor để kiểm mọi nhánh.

## 7. Tuần 4 — RTOS, race condition và thiết kế controller

**Học:** ready/running/blocked, preemption/priority, queue/mutex/semaphore/event group, deadlock/priority inversion, atomicity và data consistency. `volatile` không tạo mutual exclusion.

**Đọc:** mọi `updateSensorField_*`, `getSystemState`, hai nơi gọi `updateSystemState`, mutex bơm và `setWaterPumpManual`.

**Làm:**

- Vẽ một interleaving làm T mới/H cũ; vẽ hai writer ghi đè nếu không khóa cả read–modify–write.
- Đề xuất một controller sở hữu output/state, web/MQTT chỉ enqueue command.
- Sửa một vấn đề vừa sức: validity trước AUTO hoặc cập nhật cặp T/H trong một transaction. Thêm test tái hiện trước sửa.
- Nếu có board, đo boot-to-first-sample khi Wi-Fi đúng/sai; kiểm return của primitive/task creation khi refactor.

**Đầu ra:** một bugfix có diff nhỏ, test và mô tả tác động. Đạt khi giải thích vì sao tăng priority không chữa được mọi latency.

## 8. Tuần 5 — Linux system programming và Bash

**Học:** process/thread, virtual memory cơ bản, file descriptor, stdin/stdout/stderr, syscall/error/`errno`, permission, signal, exit status, environment, pipe và redirection. Dùng `man` để kiểm hợp đồng API thay vì đoán.

**Làm:**

- Viết chương trình đọc dữ liệu CSV, validate rồi log summary; xử lý không mở được file và input lỗi.
- Script build→test dừng khi lỗi, quote biến có khoảng trắng, trả exit code cho CI.
- Thử `ps`, `top`, `ss`, `lsof` hoặc công cụ tương ứng có trong Linux; phân biệt CPU cao với task đang chờ I/O.
- Xử lý SIGINT/SIGTERM qua cơ chế phù hợp để thoát sạch. Signal handler không gọi tùy tiện logging/heap API không an toàn.

**Đầu ra:** script có thể chạy từ working directory rõ ràng và log lỗi hữu ích. Đạt khi phân biệt “process chạy” với “service sẵn sàng”.

## 9. Tuần 6 — POSIX TCP/UDP socket

**Học:** TCP byte stream, UDP datagram, IP/port, byte order, connect/listen/accept, timeout, partial send/recv, EOF, reconnect, `EINTR`, tránh bận vòng lặp. Tham khảo hợp đồng API từ [Linux socket(2)](https://man7.org/linux/man-pages/man2/socket.2.html).

**Bài tập mới:** C++ Linux telemetry service và simulator client. Đây là chức năng bổ sung, firmware hiện chưa phát giao thức socket tùy biến này.

Đặc tả tối thiểu để làm và review được:

| Mục | Quyết định ban đầu đề xuất |
|---|---|
| Transport | TCP localhost trước |
| Framing | JSON một dòng kết thúc newline, giới hạn 1024 byte/message |
| Sample | `seq`, `temperature`, `humidity`, `light`, `moisture` |
| Validation | Field đúng kiểu, số hữu hạn, phạm vi và độ dài |
| Response | ACK/error có `seq` và lý do rõ ràng |
| Domain | Gọi policy tách ở tuần 3 |
| Shutdown | Đóng tài nguyên và thoát khi SIGTERM |
| Queue khi quá tải | Có giới hạn, từ chối hoặc bỏ theo policy được ghi rõ |

Giới hạn 1024 là lựa chọn của bài tập, không phải giới hạn telemetry firmware hiện tại. Client phải ghép hai message trong một write và chia một message qua nhiều write để kiểm parser stream. Thêm UDP sau khi TCP đúng, ghi rõ mất/trùng/đảo thứ tự được xử lý thế nào.

**Đầu ra:** server/client chạy được cùng test partial I/O, malformed, oversized, disconnect. Đạt khi giải thích được vì sao một `recv()` không tương đương một message.

## 10. Tuần 7 — Unit test, integration và automation

**Học:** unit/integration/hardware test khác nhau, dependency injection vừa đủ, test double, boundary/failure testing, test deterministic. Framework là phương tiện; điều cần chứng minh là hành vi.

**Làm:**

- Unit test policy và parser không cần router/camera/board.
- Integration: khởi chạy service, đợi readiness có timeout, gửi dữ liệu, kiểm ACK/file output, cleanup kể cả khi fail.
- Test sample invalid không điều khiển output; duplicate sequence xử lý theo đặc tả; client chết giữa message không làm server treo.
- Thử lệnh web rồi RPC getter trên firmware khi có cloud/board; đây là case để thấy hai cache trạng thái hiện có.
- Gắn build/test vào CI sau khi chạy local ổn; ghi rõ Linux/compiler đang dùng.

**Đầu ra:** một lệnh chạy test và trả nonzero khi cố tình làm sai một behavior. Đạt khi phân biệt test kiểm yêu cầu với test chỉ sao lại implementation.

## 11. Tuần 8 — GDB, Valgrind và báo cáo debug

**Học:** build symbols, breakpoint, step/next, stack frame, backtrace, xem biến, thread, core dump; leak, invalid access, uninitialized data và lifetime.

Với `telemetry_service` đã viết, có thể dùng:

```bash
gdb --args ./telemetry_service --port 9000
```

Trong GDB: `break main`, `run`, `next`, `print <biến>`, `bt`, `info threads`, `thread apply all bt`. Tên option `--port` là yêu cầu bài tập cần bạn triển khai, không phải CLI đang có trong repo.

Build một binary debug không bật sanitizer để thử Memcheck riêng:

```bash
valgrind --leak-check=full --track-origins=yes --error-exitcode=1 ./telemetry_service --port 9000
```

Cho client chạy workload rồi shutdown sạch để có báo cáo cuối. Không kết hợp bừa mọi instrumentation cùng một lần. Memcheck có overhead lớn, không dùng số đo latency lúc chạy Valgrind làm performance production. Xem [GDB manual](https://sourceware.org/gdb/current/onlinedocs/gdb.html/) và [Valgrind Quick Start](https://valgrind.org/docs/manual/quick-start.html).

**Đầu ra:** `debug-report.md`: bug trigger, input tái hiện, backtrace hoặc báo cáo memory, root cause, patch, regression test. Đạt khi bạn có thể kể một lỗi cụ thể đã tự tìm và sửa bằng bằng chứng.

## 12. Tuần 9 — Build system và Autotools

**Học:** dependency graph, translation unit/linking, debug/release flags, static/dynamic library, host/target/cross compile; vai trò Autoconf và Automake. JD có Autotools nên cần thực hành dù firmware đang dùng PlatformIO.

**Làm:** tạo `configure.ac`, `Makefile.am` cho Linux domain/service/test; khởi tạo bằng `autoreconf -fi`, chạy `./configure`, `make`, `make check`, thử build ngoài source và `make distcheck` nếu đã cấu hình phân phối. Các lệnh này chỉ có ý nghĩa sau khi bạn tạo file build mới.

Đặt include path/library dependency rõ ràng; đảm bảo test file đi vào distribution; không hard-code đường dẫn máy cá nhân. Viết hướng dẫn clean checkout→configure→build→test. Phân biệt build host Linux và cross compile ESP32, không đưa Arduino header vào domain Linux.

**Đầu ra:** package build từ một checkout sạch trên Linux, kèm log. Đạt khi giải thích được lỗi “undefined reference” khác lỗi “header not found” ở giai đoạn nào.

## 13. Tuần 10 — Integration và tối ưu bằng số đo

**Học:** latency/throughput, deadline/jitter, queue backpressure, resource budget, percentiles và ảnh hưởng workload.

**Làm:**

- Chốt đường kết nối thật: simulator TCP cho service; nếu muốn nối board, viết adapter MQTT/WebSocket riêng. Đừng tuyên bố firmware đã có TCP protocol của tuần 6.
- Đo latency từ nhận sample tới quyết định/ACK, CPU/memory và lỗi khi client nhanh hơn consumer.
- So một cải tiến cụ thể, chẳng hạn giới hạn queue hoặc gộp telemetry, dưới cùng workload.
- Có board: đo first-valid-sample, thời gian giữ I2C mutex, stack high-water mark, free/min heap, log growth và reconnect.
- Với gesture, đo FPS và command latency riêng; không lấy FPS camera làm bằng chứng độ trễ GPIO.

**Đầu ra:** bảng trước–sau kèm workload, số mẫu và giới hạn đo. Đạt khi nói “chưa đo” thay vì tự đặt một phần trăm tối ưu.

## 14. Tuần 11 — Nền tảng radio/5G và teamwork

**Học ở mức khái niệm:** UE, gNB, RAN/core network, control plane/user plane; bandwidth, frequency, latency; PHY/MAC/RLC/PDCP/RRC ở mức vai trò; modulation, OFDM và MIMO là gì. Mục tiêu là theo được trao đổi kỹ thuật, chưa phải tự viết PHY.

Nguồn nên ưu tiên là 3GPP, ETSI và tài liệu engineering chính thức; học một phiên bản thuật ngữ nhất quán. Tài liệu 3GPP có thể dày: đọc overview trước, rồi chọn một sơ đồ và tự giải thích đường đi dữ liệu. Không cần học thuộc hàng trăm thông số để bắt đầu ứng tuyển junior.

**Bài tập:** trình bày vì sao scheduling, memory ownership, timeout, test và hardware integration trong IoT có thể chuyển sang công việc radio; đồng thời nêu điều dự án chưa có như RF/DSP stack và protocol 5G.

**Teamwork:** tạo issue với acceptance criteria; chia một cải tiến thành 2–3 commit; viết PR problem→behavior→validation; nhờ người khác review nếu có thể, hoặc tự review sau một khoảng nghỉ. Tự review không thay bằng chứng từng làm việc trong team.

**Đầu ra:** một trang thuật ngữ và sơ đồ tự giải thích, một PR mẫu có test. Đạt khi có thể hỏi rõ requirement thay vì đoán cách xử lý conflicting commands.

## 15. Tuần 12 — Hoàn thiện hồ sơ và phỏng vấn thử

**Làm:**

- Chạy lại hướng dẫn từ checkout sạch, bỏ credential thật khỏi code/config được theo dõi.
- Chọn demo 5 phút: sensor/simulator → policy → telemetry/service → command → ACK; thêm một lỗi có chủ đích rồi chỉ cách khôi phục.
- Ghi video ngắn nếu có phần cứng; cập nhật trạng thái chức năng và test thật đã chạy.
- Viết CV bằng những việc chính bạn làm, có link code và debug report. Nếu repo ban đầu là bài lab/template hoặc có phần của người khác, ghi rõ phần kế thừa và phần đóng góp.
- Phỏng vấn thử C/C++, Linux, concurrency, networking và project; ghi câu chưa trả lời được rồi quay lại ví dụ code.

**Đầu ra:** README tái tạo được, một PR bugfix, test report, debug report, demo và CV. Đạt khi bạn giải thích được mọi dòng liên quan tới thành tích mình ghi, không cần nhớ toàn bộ thư viện.

## 16. Bộ câu hỏi bám sát mã hiện có

| Câu hỏi | Ý chính cần tự giải thích |
|---|---|
| Vì sao queue dài 1? | Latest snapshot, không phải lịch sử; nhiều consumer peek |
| Vì sao vẫn có queue mutex? | Atomic cả chuỗi read–modify–write, tránh lost update |
| Vì sao T/H vẫn có thể lệch dù có mutex? | Hai update độc lập, chưa có transaction cho một sample |
| `volatile` có làm thread-safe không? | Không cung cấp mutual exclusion hay nhất quán nhiều field |
| Lửa tắt nhưng state vẫn FIRE có thể do đâu? | Flame task không clear state trực tiếp; OLED/DHT lỗi có thể không re-evaluate |
| Tại sao bơm dùng 30/60? | Hysteresis; bằng ngưỡng giữ trạng thái theo code hiện tại |
| Mất sensor đất có bật bơm không? | Chưa có validity/stale nên có rủi ro; cần thiết kế/test |
| Web điều khiển rồi MQTT getter sai vì sao? | Cache riêng trong module MQTT khác snapshot/controller |
| Publish MQTT thành công có nghĩa quạt bật? | Không; broker ACK khác device executed/ACK |
| Chạy task priority cao có đủ realtime? | Còn blocking, contention, sampling, WCET và scheduler |
| Model đầu ra 0.9 có nghĩa gì? | Phụ thuộc nhãn/pipeline; script gốc gán Normal=1; chưa gắn với controller |
| Tại sao accuracy ML cao có thể gây hiểu nhầm? | 348/361 mẫu Normal; baseline luôn đoán Normal ~96.4% |
| `recv()` trả 0 và trả -1 khác gì? | Peer đóng có trật tự so với lỗi; xử lý errno theo contract |
| Test trên Linux chứng minh firmware chạy đúng chưa? | Chỉ kiểm logic/adapter được test; hardware cần integration test riêng |
| Tối ưu nào đã có bằng chứng? | Chỉ nêu metric trước–sau đã đo; tài liệu đề xuất không phải thành tích |

## 17. Trình bày dự án bằng tiếng Anh

Mẫu nói theo trạng thái source hiện tại, cần chỉnh theo đóng góp thật của bạn:

> This repository contains an ESP32-S3 monitoring application built with C++ and FreeRTOS. Sensor tasks update a shared snapshot, while separate tasks handle display, pump control, logging and cloud telemetry. I am studying its concurrency and failure handling. I identified inconsistent actuator state across the web and MQTT paths, and missing validity checks before automatic pump control. The current application uses threshold rules for alarms; its TinyML task only logs inference results.

Khi đã tự hoàn thành phần Linux và có evidence, bổ sung bằng hành động cụ thể: “I extracted the control policy into a testable C++ module”, “I implemented a TCP telemetry service on Linux”, “I reproduced the issue using … and verified the fix with …”. Không dùng thì quá khứ cho việc mới nằm trong roadmap.

Mẫu status update ngắn: “I reproduced … under … . The current evidence suggests … . I will verify … next.” Mẫu hỏi làm rõ requirement: “Should a manual command override automatic control, and for how long?”

### Viết CV trung thực

Một bullet chỉ nên gồm phần mình làm + hành vi/kỹ năng + bằng chứng:

- “Analyzed an ESP32-S3/FreeRTOS monitoring application and documented task synchronization, MQTT RPC and actuator control flows.” Chỉ dùng nếu bạn đã tự học và có thể trình bày lại phần phân tích.
- Sau khi sửa thật: “Added sensor validity checks and regression tests to prevent automatic pump activation before a valid sample.”
- Sau khi làm Linux thật: “Built a Linux C++ telemetry service with bounded TCP framing, automated failure tests and documented GDB/Valgrind analysis.”

Không ghi “5G developer”, “production-ready”, “optimized 50%” hoặc “developed the entire system” chỉ từ việc có repo này. Tài liệu do trợ lý viết là tài liệu học; năng lực của bạn cần thể hiện qua code, test và giải thích trực tiếp.

## 18. Nếu chỉ có 4 tuần trước phỏng vấn

| Tuần | Ưu tiên | Đầu ra tối thiểu |
|---|---|---|
| 1 | Hiểu firmware + C/pointer/ownership + terminal/Git | Sơ đồ tự vẽ, trình bày 2 phút, ví dụ memory |
| 2 | Policy C++ + RTOS/race + một bugfix | Unit test ranh giới và failure; diff tự giải thích |
| 3 | TCP Linux service + Bash + integration | Partial I/O, timeout/disconnect, một lệnh test |
| 4 | GDB/Valgrind cơ bản + Autotools nhập môn + CV/English | Debug report, build guide, mock interview |

Có thể lùi ML, nâng cấp UI và kiến thức radio chuyên sâu sau các kỹ năng cốt lõi C++/Linux/test. Nếu chưa có board, nói rõ demo dùng simulator và mô tả phần firmware mới chỉ đọc/tách logic.

## 19. Tài liệu tham khảo đã dùng để đối chiếu

- [PlatformIO ESP32](https://docs.platformio.org/en/latest/platforms/espressif32.html): cấu hình project, upload filesystem và debugging.
- [ESP-IDF FreeRTOS](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/freertos_idf.html): task, scheduling và đặc điểm SMP; đối chiếu version framework dùng thật.
- [Linux socket(2)](https://man7.org/linux/man-pages/man2/socket.2.html): bắt đầu từ API socket và các trang man liên quan tới send/recv/poll.
- [GDB manual](https://sourceware.org/gdb/current/onlinedocs/gdb.html/): breakpoint, backtrace và threads.
- [Valgrind Quick Start](https://valgrind.org/docs/manual/quick-start.html): chuẩn bị debug binary, Memcheck và đọc lỗi memory.
- [Paho MQTT migration](https://eclipse.dev/paho/files/paho.mqtt.python/html/migrations.html): sửa code callback cũ khi dùng API mới.

Với Autotools, học GNU Autoconf/Automake manual ứng với bản cài; với radio, dùng nguồn 3GPP/ETSI chính thức. Đừng coi mọi tài liệu “latest” là phiên bản thư viện mà repo đang build.
