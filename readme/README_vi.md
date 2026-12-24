# Essential Embedded System Knowledge in the Automotive Industry

![MCU: STM32F103](https://img.shields.io/badge/MCU-STM32F103-03234B?logo=stmicroelectronics&logoColor=white) ![Core: ARM Cortex-M3](https://img.shields.io/badge/Core-ARM%20Cortex--M3-0091BD?logo=arm&logoColor=white) ![Language: C](https://img.shields.io/badge/Language-C-A8B9CC?logo=c&logoColor=white) ![IDE: STM32CubeIDE](https://img.shields.io/badge/IDE-STM32CubeIDE-1D6FB8?logo=stmicroelectronics&logoColor=white) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](../LICENSE)

[English](../README.md) | **Tiếng Việt** | [中文](README_cn.md)

Tổng hợp kiến thức nền tảng về lập trình nhúng STM32F103 (dòng phổ biến trong nhúng ô tô): ngắt, Timer, các chuẩn giao tiếp (SPI/UART/I2C/CAN/LIN), ADC, DMA, bộ nhớ Flash và kiến trúc AUTOSAR. Các ví dụ code sử dụng thư viện chuẩn STM32 SPL (Standard Peripheral Library).

<img src="../.assets/readme-banner.png" alt="image alt">

## Mục lục
1. [Ngắt (Interrupt) và Timer](#1-ngắt-interrupt)
2. [Lý thuyết các chuẩn giao tiếp cơ bản](#lý-thuyết-các-chuẩn-giao-tiếp-cơ-bản)
3. [SPI Software & SPI Hardware](#spi-software--spi-hardware)
4. [I2C Software & I2C Hardware](#i2c-software--i2c-hardware)
5. [UART Software & UART Hardware](#uart-software--uart-hardware)
6. [Ngắt ngoài, ngắt Timer, ngắt truyền thông](#ngắt-ngoài-ngắt-timer-ngắt-truyền-thông-chi-tiết-cấu-hình)
7. [ADC - Analog Digital Converter](#adc---analog-digital-converter)
8. [DMA - Direct Memory Access](#dma---direct-memory-access)
9. [Bộ nhớ Flash](#bộ-nhớ-flash)
10. [CAN](#can)
11. [LIN](#lin)
12. [AUTOSAR](#autosar)

---

## 1. Ngắt (Interrupt)

### 1.1 Khái niệm
Ngắt là một sự kiện khẩn cấp xảy ra bên trong hoặc bên ngoài vi điều khiển, yêu cầu CPU tạm dừng chương trình chính để thực thi một chương trình con xử lý ngắt (Interrupt Service Routine - ISR), sau đó quay lại tiếp tục chương trình chính từ đúng vị trí đã dừng.

### 1.2 Các loại ngắt thông dụng
- **Ngắt Reset**: xảy ra khi vi điều khiển được cấp nguồn hoặc reset, đưa chương trình về địa chỉ bắt đầu (Reset_Handler).
- **Ngắt ngoài (External Interrupt - EXTI)**: xảy ra khi có thay đổi điện áp trên các chân GPIO được cấu hình làm ngõ vào ngắt. Các kiểu cạnh kích hoạt gồm: mức thấp (Low), mức cao (High), cạnh lên (Rising) và cạnh xuống (Falling).
- **Ngắt Timer**: xảy ra khi giá trị trong thanh ghi đếm (counter) của Timer bị tràn (overflow). Sau mỗi lần tràn, cờ ngắt phải được xóa để Timer có thể tạo ngắt tiếp theo.
- **Ngắt truyền thông**: xảy ra khi có sự kiện truyền/nhận dữ liệu giữa MCU và các thiết bị khác, thường gặp ở các giao thức như UART, SPI, I2C.

### 1.3 Hàm phục vụ ngắt (ISR)
Mỗi ngắt có một địa chỉ hàm phục vụ ngắt riêng trong bộ nhớ, được gọi là **vector ngắt (interrupt vector)**. Khi ngắt xảy ra, CPU tự động lưu giá trị thanh ghi PC (Program Counter) hiện tại vào Stack, nhảy tới địa chỉ vector ngắt tương ứng để thực thi ISR, rồi khôi phục lại PC sau khi ISR hoàn tất.

Khi có ngắt lồng nhau (một ngắt xảy ra trong lúc một ISR khác đang thực thi): nếu ngắt mới có độ ưu tiên cao hơn, CPU sẽ tạm dừng ISR hiện tại (lưu PC và các thanh ghi liên quan vào Stack) để nhảy sang xử lý ngắt ưu tiên cao hơn; sau khi ISR ưu tiên cao hoàn tất, PC được khôi phục để tiếp tục ISR bị ngắt trước đó, theo đúng cơ chế ngăn xếp (LIFO).

### 1.4 Độ ưu tiên ngắt
Các ngắt có độ ưu tiên khác nhau, quyết định ngắt nào được thực thi trước khi nhiều ngắt xảy ra đồng thời. Trên STM32 (bộ điều khiển ngắt NVIC), **số ưu tiên càng thấp thì mức ưu tiên càng cao** (0 là mức ưu tiên cao nhất).

## 2. Timer

### 2.1 Khái niệm
Timer là mạch logic số (digital logic) dùng để đếm các chu kỳ xung clock. Timer có thể hoạt động ở chế độ đếm nội (nhận xung clock từ bus nội bộ của MCU) hoặc đếm ngoại (nhận xung clock từ tín hiệu bên ngoài).

STM32F1 tích hợp nhiều bộ Timer (ví dụ TIM1...TIM4 trên STM32F103), có thể dùng để tạo ngắt định kỳ, đo thời gian, tạo xung PWM, đếm xung ngoài (Encoder mode), v.v.

### 2.2 Cấu hình Timer (thư viện STD - SPL)
Các thông số cấu hình Timer được tổ chức trong struct `TIM_TimeBaseInitTypeDef`, gồm:
- **TIM_Prescaler**: hệ số chia tần số clock trước khi đưa vào bộ đếm của Timer.
- **TIM_Period**: giá trị tối đa của thanh ghi đếm (Auto-Reload Register); khi bộ đếm đạt giá trị này sẽ tràn về 0 và sinh ra sự kiện update (ngắt, nếu được cho phép).
- **TIM_ClockDivision**: hệ số chia clock dùng cho các mạch lọc số (digital filter) của Timer.
- **TIM_CounterMode**: chế độ đếm lên (Up), đếm xuống (Down) hoặc đếm lên/xuống (Center-aligned).

Ví dụ cấu hình TIM2 để mỗi tick tương ứng 0.1ms (với clock cấp cho Timer là 72MHz, chia bởi Prescaler = 7200 sẽ ra tần số đếm 10kHz, tức mỗi tick mất 0.1ms):

```c
void Timer_Config(void) {
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;

    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE); // Cấp clock cho TIM2

    TIM_TimeBaseStructure.TIM_Prescaler = 7200 - 1;      // 72MHz / 7200 = 10kHz -> mỗi tick 0.1ms
    TIM_TimeBaseStructure.TIM_Period = 0xFFFF;           // Giá trị đếm tối đa (16 bit)
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;

    TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);
    TIM_Cmd(TIM2, ENABLE);                               // Cho phép TIM2 chạy
}
```

### 2.3 Ví dụ: hàm delay_ms
Dựa trên Timer đã cấu hình ở trên (mỗi tick tương ứng 0.1ms), hàm `delay_ms` tạo độ trễ chính xác bằng cách lặp lại `ms` lần: reset bộ đếm rồi chờ cho đến khi nó chạy đủ 10 tick (1ms):

```c
void delay_ms(uint16_t ms) {
    while (ms--) {                           // Chờ từng 1ms để không vượt quá bộ đếm 16 bit
        TIM_SetCounter(TIM2, 0);             // Reset giá trị đếm về 0
        while (TIM_GetCounter(TIM2) < 10);   // Mỗi 0.1ms là 1 tick -> 1ms = 10 tick
    }
}
```

## Lý thuyết các chuẩn giao tiếp cơ bản

### SPI

**SPI (Serial Peripheral Interface)** – giao diện ngoại vi nối tiếp – được phát triển bởi hãng Motorola.

Đặc điểm chính:
- **Đồng bộ (synchronous)**: mọi quá trình truyền/nhận đều được đồng bộ theo xung clock do thiết bị Master sinh ra.
- **Song công toàn phần (full-duplex)**: tại một thời điểm có thể xảy ra đồng thời quá trình truyền và nhận.
- **Tốc độ truyền cao**: SPI cho phép truyền dữ liệu ở tốc độ Mbps, thậm chí hàng chục Mbps, phù hợp cho các ứng dụng cần truyền dữ liệu nhanh như bộ nhớ ngoài, màn hình, cảm biến tốc độ cao.

#### Các đường giao tiếp
SPI sử dụng 4 đường tín hiệu, nên đôi khi còn được gọi là chuẩn "4 dây":

| Tín hiệu | Ý nghĩa | Chiều |
|---|---|---|
| **SCK** (Serial Clock) | Xung giữ nhịp cho giao tiếp SPI, do Master tạo ra và cấp cho Slave. Mỗi nhịp SCK tương ứng 1 bit dữ liệu được trao đổi. | Master → Slave |
| **MOSI** (Master Out Slave In) | Dữ liệu do Master tạo ra, Slave nhận. | Master → Slave |
| **MISO** (Master In Slave Out) | Dữ liệu do Slave tạo ra, Master nhận. | Slave → Master |
| **SS/CS** (Slave Select / Chip Select) | Chọn Slave cần giao tiếp: Master kéo đường SS của Slave tương ứng xuống mức thấp (Low) để bắt đầu giao tiếp với Slave đó. | Master → Slave |

Chân SS/CS trên Master có thể là bất kỳ chân GPIO nào được cấu hình chế độ Output. Một Master có thể giao tiếp với nhiều Slave bằng cách dùng nhiều chân SS riêng biệt (mỗi Slave chỉ cần 1 chân CS để nhận tín hiệu chọn).

#### Khung truyền SPI
- Mỗi chip Master và Slave đều có một thanh ghi dịch (Shift Register) 8 bit. Quá trình truyền và nhận xảy ra đồng thời theo từng chu kỳ clock trên chân SCK — một byte dữ liệu được trao đổi theo cả 2 hướng cùng lúc.
- Quá trình bắt đầu khi Master kéo đường SS của Slave cần giao tiếp xuống mức Low, sau đó tạo xung clock trên SCK. Mỗi xung clock, Master gửi 1 bit từ thanh ghi dịch của nó tới thanh ghi dịch của Slave qua đường MOSI; đồng thời Slave gửi lại 1 bit cho Master qua đường MISO. Sau 8 chu kỳ clock, quá trình truyền/nhận 1 byte dữ liệu hoàn tất.
- Trong một bus SPI chỉ có duy nhất 1 Master, nhưng có thể có 1 hoặc nhiều Slave. Ở trạng thái nghỉ, chân SS của các Slave giữ ở mức cao (1); muốn giao tiếp với Slave nào, Master chỉ cần kéo chân SS của Slave đó xuống mức thấp (0).

#### Chế độ hoạt động (SPI Mode)
SPI có 4 chế độ hoạt động, phụ thuộc vào 2 tham số:
- **CPOL (Clock Polarity)**: quy định mức của SCK khi ở trạng thái nghỉ (không truyền). CPOL = 0: SCK nghỉ ở mức thấp; CPOL = 1: SCK nghỉ ở mức cao.
- **CPHA (Clock Phase)**: quy định cạnh xung mà dữ liệu được lấy mẫu. CPHA = 0: dữ liệu được lấy mẫu ở cạnh xung thứ nhất (cạnh xung đầu tiên tính từ trạng thái nghỉ); CPHA = 1: dữ liệu được lấy mẫu ở cạnh xung thứ hai.

| Mode | CPOL | CPHA | Mức nghỉ của SCK | Cạnh lấy mẫu dữ liệu |
|---|---|---|---|---|
| 0 (mặc định) | 0 | 0 | Thấp | Cạnh lên (thấp → cao) |
| 1 | 0 | 1 | Thấp | Cạnh xuống (cao → thấp) |
| 2 | 1 | 0 | Cao | Cạnh xuống (cao → thấp) |
| 3 | 1 | 1 | Cao | Cạnh lên (thấp → cao) |

### UART

**UART (Universal Asynchronous Receiver-Transmitter)** – bộ truyền nhận dữ liệu không đồng bộ – là một chuẩn giao tiếp nối tiếp không đồng bộ (không dùng đường clock chung), tốc độ truyền có thể cấu hình được.

UART là một giao thức đơn giản và phổ biến, sử dụng hai đường tín hiệu độc lập: TX (truyền) và RX (nhận). Dữ liệu được truyền dưới dạng các khung (data frame) có cấu trúc chuẩn, gồm: 1 bit bắt đầu (start bit), các bit dữ liệu (data bits), 1 bit kiểm tra chẵn/lẻ tùy chọn (parity bit), và 1 hoặc nhiều bit dừng (stop bit).

Tốc độ truyền (baud rate) thường được đặt theo một số giá trị chuẩn: 9600, 19200, 38400, 57600, 115200 baud,... Baud rate cho biết số bit được truyền trong mỗi giây; hai thiết bị giao tiếp UART phải được cấu hình cùng baud rate.

UART có thể truyền dữ liệu theo 1 trong 3 chế độ:
- **Simplex**: chỉ truyền theo một chiều cố định.
- **Half-duplex**: dữ liệu đi được cả hai chiều nhưng không đồng thời — tại một thời điểm chỉ truyền hoặc chỉ nhận.
- **Full-duplex**: truyền và nhận diễn ra đồng thời trên hai đường TX/RX độc lập.

UART là giao tiếp điểm-điểm (point-to-point) giữa đúng 2 thiết bị: chân TX của thiết bị này nối trực tiếp với chân RX của thiết bị kia và ngược lại. Mức điện áp tín hiệu thường là 3.3V hoặc 5V tùy thiết bị.

Bộ UART thực hiện chuyển đổi dữ liệu song song (từ vi điều khiển) thành dữ liệu nối tiếp để truyền đi trên chân TX, và ngược lại, chuyển dữ liệu nối tiếp nhận được trên chân RX thành dữ liệu song song để vi điều khiển xử lý.

Mỗi gói dữ liệu (packet/frame) UART gồm: 1 bit bắt đầu, 5–9 bit dữ liệu (tùy cấu hình), 1 bit chẵn/lẻ tùy chọn, và 1 hoặc 2 bit dừng. Quá trình truyền diễn ra như sau: đường truyền đang ở mức nghỉ (cao) được kéo xuống thấp để báo bit bắt đầu; tiếp theo là các bit dữ liệu; sau đó là bit chẵn/lẻ (nếu có) để kiểm tra lỗi; cuối cùng là bit dừng đưa đường truyền trở lại mức cao, kết thúc gói dữ liệu.

### I2C

**I2C (Inter-Integrated Circuit)** kết hợp các ưu điểm của SPI và UART. Giống UART, I2C chỉ dùng hai dây để truyền dữ liệu giữa các thiết bị:
- **SDA (Serial Data)**: đường dữ liệu, dùng chung cho cả Master và Slave để gửi/nhận.
- **SCL (Serial Clock)**: đường mang tín hiệu xung nhịp, luôn do Master điều khiển.

I2C là giao thức truyền nối tiếp (dữ liệu truyền từng bit trên một đường SDA duy nhất) và đồng bộ giống SPI (việc lấy mẫu bit được đồng bộ theo xung clock chung SCL do Master điều khiển).

Dữ liệu I2C được truyền dưới dạng các thông điệp (message), mỗi thông điệp chia thành nhiều khung (frame): một khung địa chỉ (address frame) chứa địa chỉ của Slave cần giao tiếp, và một hoặc nhiều khung dữ liệu (data frame) chứa dữ liệu cần truyền. Thông điệp còn bao gồm điều kiện khởi động/dừng, bit đọc/ghi, và các bit ACK/NACK sau mỗi khung:

- **Điều kiện khởi động (Start condition)**: đường SDA chuyển từ mức cao xuống mức thấp, trước khi đường SCL chuyển từ mức cao xuống mức thấp.
- **Điều kiện dừng (Stop condition)**: đường SDA chuyển từ mức thấp lên mức cao, sau khi đường SCL đã chuyển từ mức thấp lên mức cao (và giữ ở mức cao).
- **Khung địa chỉ (Address frame)**: một chuỗi 7 hoặc 10 bit duy nhất cho mỗi Slave, dùng để xác định Slave mà Master muốn giao tiếp.
- **Bit Đọc/Ghi (R/W)**: một bit chỉ định Master đang gửi dữ liệu đến Slave (mức thấp = ghi) hay yêu cầu dữ liệu từ Slave (mức cao = đọc).
- **Bit ACK/NACK**: mỗi khung trong một thông điệp được theo sau bởi 1 bit xác nhận. Nếu khung địa chỉ hoặc khung dữ liệu được nhận thành công, thiết bị nhận sẽ trả lại một bit ACK cho thiết bị gửi.

#### Định địa chỉ
I2C không có đường Slave Select như SPI, nên cần một cách khác để Slave biết dữ liệu đang gửi cho mình hay cho Slave khác — đó là định địa chỉ. Khung địa chỉ luôn là khung đầu tiên sau điều kiện khởi động.

Master gửi địa chỉ của Slave muốn giao tiếp ra toàn bus (tới mọi Slave đang kết nối). Mỗi Slave so sánh địa chỉ nhận được với địa chỉ của chính mình: nếu khớp, Slave kéo SDA xuống mức thấp để trả lại bit ACK; nếu không khớp, Slave không phản hồi và SDA vẫn ở mức cao.

#### Bit đọc/ghi
Khung địa chỉ có thêm 1 bit ở cuối để báo cho Slave biết Master muốn ghi dữ liệu vào Slave hay đọc dữ liệu từ Slave: bit này ở mức thấp nếu Master muốn ghi (gửi dữ liệu đến Slave), và ở mức cao nếu Master muốn đọc (yêu cầu dữ liệu từ Slave).

#### Khung dữ liệu
Sau khi Master nhận được bit ACK từ Slave (xác nhận địa chỉ đúng), khung dữ liệu đầu tiên có thể được gửi.

Mỗi khung dữ liệu luôn dài 8 bit, được gửi với bit quan trọng nhất (MSB) trước. Ngay sau mỗi khung dữ liệu là 1 bit ACK/NACK để xác nhận khung đã được nhận thành công — bit này phải được nhận trước khi khung dữ liệu tiếp theo có thể gửi tiếp.

Sau khi tất cả khung dữ liệu đã được gửi, Master gửi điều kiện dừng để kết thúc quá trình truyền: đường SDA chuyển từ thấp lên cao sau khi đường SCL đã chuyển lên mức cao (và giữ ở mức cao trong suốt điều kiện dừng).

### Các bước truyền dữ liệu I2C
1. Master gửi điều kiện khởi động: chuyển SDA từ mức cao xuống mức thấp, trước khi chuyển SCL từ mức cao xuống mức thấp.
2. Master gửi khung địa chỉ (7 hoặc 10 bit) của Slave cần giao tiếp, kèm theo bit đọc/ghi.
3. Mỗi Slave so sánh địa chỉ nhận được với địa chỉ của mình: nếu khớp, Slave kéo SDA xuống thấp trong 1 bit để trả ACK; nếu không khớp, Slave giữ SDA ở mức cao (không phản hồi).
4. Master gửi hoặc nhận các khung dữ liệu.
5. Sau mỗi khung dữ liệu, thiết bị nhận trả lại 1 bit ACK cho thiết bị gửi để xác nhận đã nhận thành công.
6. Để kết thúc, Master gửi điều kiện dừng: chuyển SCL lên mức cao, sau đó chuyển SDA lên mức cao.

### Một Master với nhiều Slave
I2C dùng cơ chế định địa chỉ nên một Master duy nhất có thể điều khiển nhiều Slave. Với địa chỉ 7 bit, có tối đa 128 (2⁷) địa chỉ khả dụng; với địa chỉ 10 bit (ít phổ biến hơn), có tối đa 1024 (2¹⁰) địa chỉ.

### Nhiều Master với nhiều Slave
I2C cũng hỗ trợ nhiều Master trên cùng một bus. Vấn đề nảy sinh khi hai Master cùng cố gắng gửi dữ liệu qua đường SDA tại một thời điểm (tranh chấp bus). Để giải quyết, mỗi Master phải kiểm tra trạng thái đường SDA trước khi truyền: nếu SDA đang ở mức thấp, nghĩa là một Master khác đang chiếm bus và Master hiện tại phải chờ; nếu SDA ở mức cao, bus đang rỗi và có thể truyền an toàn.

## SPI Software & SPI Hardware

### SPI Software
Trên mỗi dòng vi điều khiển, module SPI được tích hợp sẵn phần cứng riêng (thanh ghi, IO,...) — gọi là **SPI cứng (hardware SPI)**. Bản chất chuẩn truyền thông SPI giống nhau trên mọi chip, nhưng cách cài đặt và sử dụng lại khác nhau giữa các dòng vi điều khiển. Điều này gây khó khăn khi tìm hiểu một dòng vi điều khiển mới: phải nhớ lại các chân MISO/SS/MOSI/SCK, các thanh ghi, chế độ hoạt động và cách cấu hình riêng của từng dòng chip.

Để khắc phục, có thể lập trình giả lập giao thức SPI bằng phần mềm, gọi là **SPI mềm (software SPI)**: mô phỏng lại giao thức SPI chỉ bằng cách điều khiển trực tiếp các chân GPIO của vi điều khiển (không dùng module SPI cứng). Ưu điểm của cách này là có thể áp dụng trên bất kỳ vi điều khiển nào mà không cần quan tâm đến thanh ghi hay chân phần cứng riêng của từng chip.

#### Cấu hình GPIO cho SPI mềm
SPI dùng 4 chân để truyền nhận: MISO, MOSI, CS và SCK.

![image alt](../.assets/spi-master-slave-wiring.png)

- **MISO** (Master In Slave Out): chân nhận của Master, nối với chân truyền của Slave → cấu hình Input ở Master, Output ở Slave.
- **MOSI** (Master Out Slave In): ngược lại với MISO → cấu hình Output ở Master, Input ở Slave.
- **SCK** (Clock): chân truyền xung đồng bộ từ Master cho Slave → cấu hình Output ở Master, Input ở Slave.
- **CS** (Chip Select): chân Master dùng để chọn Slave cần giao tiếp → cấu hình Output ở Master, Input ở Slave. Master có thể có nhiều chân CS để điều khiển nhiều Slave.

Bước đầu, định nghĩa 4 chân sử dụng cho SPI:
```c
#define SPI_SCK_Pin GPIO_Pin_0
#define SPI_MISO_Pin GPIO_Pin_1
#define SPI_MOSI_Pin GPIO_Pin_2
#define SPI_CS_Pin GPIO_Pin_3
#define SPI_GPIO GPIOA
#define SPI_RCC RCC_APB2Periph_GPIOA
```
Hàm khởi tạo cho SPI mềm:
```c
void SPI_Init(){
GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 0);
GPIO_WriteBit(SPI_GPIO, SPI_CS_Pin, 1);
GPIO_WriteBit(SPI_GPIO, SPI_MISO_Pin, 0);
GPIO_WriteBit(SPI_GPIO, SPI_MOSI_Pin, 0);
}
```
Hàm `SPI_Init` khởi tạo giá trị mặc định cho các chân khi chưa có sự kiện truyền nhận:
- **SCK = 0**: clock ở mức thấp (trạng thái nghỉ). Tùy cấu hình CPOL/CPHA mà mức nghỉ thực tế có thể khác — ở đây mô phỏng đơn giản với quy ước: clock mức 1 sẽ lấy mẫu dữ liệu, mức 0 là trạng thái nghỉ.
- **CS = 1**: khi Master chưa truyền nhận, giữ CS ở mức cao cho tất cả Slave (chưa chọn Slave nào).
- **MISO, MOSI = 0**: kéo về mức thấp ở trạng thái nghỉ.

#### SPI software code cho Master
Clock được tạo bằng hàm delay kết hợp với set/reset tín hiệu trên đường SCK:
```c
void Clock()
{
	GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 1);
	delay(1000);
	GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 0);
	delay(1000);
}
```
Mỗi khi hàm `Clock` được gọi, nó tạo ra 1 xung vuông trên SCK; dữ liệu được truyền/nhận đồng bộ theo xung clock này.

![image alt](../.assets/spi-software-clock-timing.png)

Hàm truyền ở Master:
```c
void SPI_Master_Transmit(uint8_t u8Data){
	uint8_t u8Mask = 0x80;
	uint8_t tempData;
	GPIO_WriteBit(SPI_GPIO, SPI_CS_Pin, Bit_RESET);
	delay(10);
	for(int i=0; i<8; i++){
		tempData = u8Data & u8Mask;
		if(tempData){
			GPIO_WriteBit(SPI_GPIO, SPI_MOSI_Pin, Bit_SET);
			delay(10);
		} else{
			GPIO_WriteBit(SPI_GPIO, SPI_MOSI_Pin, Bit_RESET);
			delay(10);
		}
		u8Data<<=1;
		Clock();
	}
	GPIO_WriteBit(SPI_GPIO, SPI_CS_Pin, Bit_SET);
	delay(10);
}
```
Mô phỏng quá trình truyền nhận:
```c
while(1)
{
	for(int i=0; i<7; i++){
		SPI_Master_Transmit(DataTrans[i]);
		delay(5000000);
	}
}
```
Các byte trong chuỗi `DataTrans` được truyền lần lượt bằng hàm `SPI_Master_Transmit`.

Hàm nhận ở Slave:
```c
uint8_t SPI_SlaveReceive()
{
  uint8_t i = 0;  uint8_t dataReceive=0x00;bool st=0;
  while (digitalRead(SS));
  for(i=0; i<8;i++)
  {
    while (!digitalRead(SCK));   // Chờ cạnh lên của SCK
    st = digitalRead(MOSI);      // Slave nhận dữ liệu từ Master trên chân MOSI
    dataReceive=dataReceive<<1;
    dataReceive=dataReceive|st;
    while (digitalRead(SCK));    // Chờ SCK về mức thấp trước khi đọc bit tiếp theo
  }
  return dataReceive;
}
///in main loop
void loop(){
  if(!(digitalRead(SS))){
    dat=SPI_SlaveReceive();
    Serial.println(dat,DEC);
  }
}
```
Slave dựa vào tín hiệu CS và SCK để xác định thời điểm Master đang truyền dữ liệu, cũng như thời điểm cần đọc từng bit trên MOSI.

### SPI Hardware
STM32F1 có 2 khối SPI: SPI1 nằm trên bus APB2 và SPI2 nằm trên bus APB1. Các khối này có driver và hàm điều khiển riêng, được cung cấp sẵn trong thư viện chuẩn (SPL).

#### Cấu hình GPIO cho SPI
STM32 có sẵn các chân GPIO được thiết lập cho chức năng SPI.

![image alt](../.assets/spi1-gpio-pinout.png) 

Ví dụ dưới đây sử dụng SPI1 với các chân đã được ánh xạ sẵn. Đầu tiên, định nghĩa tên riêng cho từng chân:
```c
#define SPI1_NSS 	GPIO_Pin_4
#define SPI1_SCK	GPIO_Pin_5
#define SPI1_MISO 	GPIO_Pin_6
#define SPI1_MOSI 	GPIO_Pin_7
#define SPI1_GPIO 	GPIOA
```
Hàm cấu hình GPIO cho các chân SPI:
```c
void GPIO_Cofig(){
	GPIO_InitTypeDef GPIO_InitStructure;
	
	// SCK, MOSI: do khối SPI điều khiển
	GPIO_InitStructure.GPIO_Pin = SPI1_SCK| SPI1_MOSI;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);

	// MISO: ngõ vào của Master
	GPIO_InitStructure.GPIO_Pin = SPI1_MISO;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);

	// NSS: điều khiển bằng phần mềm nên là Output thường, mức nghỉ cao
	GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_SET);
	GPIO_InitStructure.GPIO_Pin = SPI1_NSS;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);
}
```

#### Cấu hình SPI
Tương tự các ngoại vi khác, các tham số SPI được cấu hình trong struct `SPI_InitTypeDef`:
- **SPI_Mode**: chế độ hoạt động của thiết bị SPI (Master/Slave).
- **SPI_Direction**: kiểu truyền của thiết bị (full-duplex 2 dây, half-duplex, hoặc chỉ truyền/chỉ nhận 1 dây).
- **SPI_BaudRatePrescaler**: hệ số chia clock cấp cho module SPI.
- **SPI_CPOL**: cấu hình cực tính của SCK, gồm 2 chế độ:
    - `SPI_CPOL_Low`: SCK ở mức 0 khi không truyền xung (trạng thái nghỉ thấp).
    - `SPI_CPOL_High`: SCK ở mức 1 khi không truyền xung (trạng thái nghỉ cao).
- **SPI_CPHA**: cấu hình cạnh lấy mẫu dữ liệu, gồm 2 chế độ:
    - `SPI_CPHA_1Edge`: dữ liệu được lấy mẫu ở cạnh xung thứ nhất.
    - `SPI_CPHA_2Edge`: dữ liệu được lấy mẫu ở cạnh xung thứ hai.
- **SPI_DataSize**: số bit truyền mỗi lần — 8 hoặc 16 bit.
- **SPI_FirstBit**: thứ tự truyền bit — MSB hoặc LSB trước.
- **SPI_CRCPolynomial**: đa thức dùng để tính CRC (checksum) cho SPI khi bật chế độ kiểm tra CRC.
- **SPI_NSS**: chân SS được điều khiển bởi phần cứng (Hardware) hay phần mềm (Soft).

Hàm `SPI_Config()` cấu hình các tham số cho SPI:
```c
void SPI_Config(){
	SPI_InitTypeDef SPI_InitStructure;
	SPI_InitStructure.SPI_BaudRatePrescaler = SPI_BaudRatePrescaler_32;
	SPI_InitStructure.SPI_CPHA = SPI_CPHA_2Edge;
	SPI_InitStructure.SPI_CPOL = SPI_CPOL_Low;
	SPI_InitStructure.SPI_DataSize = SPI_DataSize_8b;
	SPI_InitStructure.SPI_Direction = SPI_Direction_2Lines_FullDuplex;
	SPI_InitStructure.SPI_FirstBit = SPI_FirstBit_MSB;
	SPI_InitStructure.SPI_Mode = SPI_Mode_Master;
	SPI_InitStructure.SPI_NSS = SPI_NSS_Soft;
	
	SPI_Init(SPI1, &SPI_InitStructure);
	SPI_Cmd(SPI1, ENABLE);
}
```
- **`SPI_I2S_SendData(SPI_TypeDef* SPIx, uint16_t Data)`**: gửi đi 8 hoặc 16 bit dữ liệu tùy theo cấu hình `SPI_DataSize`. Nhận 2 tham số: bộ SPI sử dụng và dữ liệu cần truyền.
- **`SPI_I2S_ReceiveData(SPI_TypeDef* SPIx)`**: trả về giá trị (8 hoặc 16 bit) đọc được từ SPIx.
- **`SPI_I2S_GetFlagStatus(SPI_TypeDef* SPIx, uint16_t SPI_I2S_FLAG)`**: trả về trạng thái của một cờ trong thanh ghi SPI. Các cờ thường dùng:
    - `SPI_I2S_FLAG_TXE`: cờ báo truyền — set lên 1 khi buffer truyền đã trống (sẵn sàng nhận byte mới để truyền).
    - `SPI_I2S_FLAG_RXNE`: cờ báo nhận — set lên 1 khi đã nhận xong dữ liệu.
    - `SPI_I2S_FLAG_BSY`: cờ báo bận — set lên 1 khi SPI đang bận truyền/nhận.

Các hàm truyền/nhận có thể viết như sau. Vì cấu hình NSS là Soft (phần mềm), khi truyền phải chủ động kéo SS xuống mức thấp bằng phần mềm:
```c
void SPI_Send1Byte(uint8_t data){
    GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_RESET);
   
    SPI_I2S_SendData(SPI1, data);
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE)==0);   // Chờ buffer truyền trống
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_BSY)==1);   // Chờ bit cuối cùng được gửi xong
   
    GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_SET);
}

uint8_t SPI_Receive1Byte(void){
    uint8_t temp;
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE)==0);  // Chờ có dữ liệu mới
    temp = (uint8_t)SPI_I2S_ReceiveData(SPI1);
    return temp;
}
```
`SPI_Send1Byte` kéo NSS xuống thấp, gửi 1 byte, đợi cờ TXE báo buffer truyền đã trống và cờ BSY về 0 (byte đã được dịch ra hết) rồi mới thả NSS lên cao. `SPI_Receive1Byte` đợi cờ RXNE báo có dữ liệu mới rồi đọc dữ liệu từ thanh ghi nhận.

> **Lưu ý**: SPI truyền và nhận đồng thời, clock chỉ được tạo khi Master gửi dữ liệu. Vì vậy sau mỗi lần `SPI_Send1Byte` nên gọi `SPI_Receive1Byte` để lấy byte vừa nhận (kể cả khi không dùng đến), nếu không cờ báo tràn OVR sẽ bật và lần đọc sau nhận phải byte cũ. Nếu chỉ muốn nhận, Master vẫn phải gửi một byte giả (ví dụ `0xFF`).

## I2C Software & I2C Hardware

### I2C Software

#### Cấu hình GPIO
I2C chỉ sử dụng hai dây để truyền dữ liệu giữa các thiết bị:
- **SDA** (Serial Data): đường dữ liệu, dùng chung cho Master và Slave để gửi/nhận.
- **SCL** (Serial Clock): đường mang tín hiệu xung nhịp.

![image alt](../.assets/i2c-bus-configuration.png) 

Vì I2C sử dụng bus dạng open-drain, mỗi chân SDA/SCL vừa có thể là ngõ vào vừa có thể là ngõ ra tùy vào việc Master hay Slave đang chủ động kéo mức tín hiệu tại thời điểm đó.
```c
#define I2C_SCL GPIO_Pin_6
#define I2C_SDA	GPIO_Pin_7
#define I2C_GPIO GPIOB

void RCC_Config(){
    // Bật đồng hồ cho GPIOB (dùng cho các chân I2C SCL và SDA)
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
    
    // Bật đồng hồ cho TIM2 (dùng cho bộ đếm thời gian, có thể dùng cho I2C hoặc các tác vụ khác)
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
}

void GPIO_Config(){
    GPIO_InitTypeDef GPIO_InitStructure;
    
    // Bật đồng hồ cho GPIOB (cổng này sẽ dùng cho SDA và SCL)
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    // Cấu hình các chân GPIO (SDA và SCL) cho giao thức I2C
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_OD; // Chế độ đầu ra Open-Drain
    GPIO_InitStructure.GPIO_Pin = I2C_SDA | I2C_SCL; // Cấu hình chân SDA và SCL
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz; // Cấu hình tốc độ của chân GPIO là 50 MHz
    
    // Khởi tạo các chân GPIOB theo cấu hình đã chỉ định
    GPIO_Init(I2C_GPIO, &GPIO_InitStructure);
}
```

#### I2C Software code
![image alt](../.assets/i2c-frame-timing.png)

Ở trạng thái không truyền (rảnh), cả hai đường SDA và SCL đều ở mức cao. Thông điệp bắt đầu bằng tín hiệu Start: SDA được kéo xuống 0 trong khi SCL vẫn ở mức cao. Các macro dưới đây giúp đơn giản hóa việc điều khiển 2 chân SDA/SCL:
```c
// Đặt SDA xuống mức thấp (0) để tạo tín hiệu dữ liệu 0
#define WRITE_SDA_0 	GPIO_ResetBits(I2C_GPIO, I2C_SDA)

// Đặt SDA lên mức cao (1) để tạo tín hiệu dữ liệu 1 hoặc giữ SDA ở trạng thái chờ
#define WRITE_SDA_1 	GPIO_SetBits(I2C_GPIO, I2C_SDA)

// Đặt SCL xuống mức thấp (0) để tạo cạnh xuống cho xung nhịp
#define WRITE_SCL_0 	GPIO_ResetBits(I2C_GPIO, I2C_SCL)

// Đặt SCL lên mức cao (1) để tạo cạnh lên cho xung nhịp hoặc giữ SCL ở trạng thái chờ
#define WRITE_SCL_1 	GPIO_SetBits(I2C_GPIO, I2C_SCL)

// Đọc trạng thái mức logic (0 hoặc 1) từ chân SDA để nhận dữ liệu từ thiết bị khác
#define READ_SDA_VAL 	GPIO_ReadInputDataBit(I2C_GPIO, I2C_SDA)
```
Một khung truyền I2C bắt đầu bằng tín hiệu **Start** (SDA kéo xuống 0 trước SCL một khoảng delay nhỏ) và kết thúc bằng tín hiệu **Stop** (SCL kéo lên 1 trước SDA một khoảng delay nhỏ):
```c
// Hàm tạo tín hiệu START cho giao thức I2C
void I2C_Start(){

	WRITE_SCL_1;  	// Đảm bảo SCL (Clock) ở mức cao để chuẩn bị gửi tín hiệu START.
	delay_us(3);	// Trễ nhỏ để tín hiệu ổn định.

	WRITE_SDA_1;    // Đảm bảo SDA (Data) ở mức cao trước khi tạo cạnh xuống để bắt đầu.
	delay_us(3);	// Trễ nhỏ để tín hiệu ổn định.

	WRITE_SDA_0;	// Kéo SDA xuống mức thấp (0) trong khi SCL vẫn ở mức cao -> tạo tín hiệu START.
	delay_us(3);	// Trễ để đảm bảo Slave nhận biết tín hiệu START.

	WRITE_SCL_0;	// Kéo SCL xuống mức thấp để tiếp tục truyền dữ liệu sau tín hiệu START.
	delay_us(3);	// Trễ nhỏ để tín hiệu ổn định.
}

// Hàm tạo tín hiệu STOP cho giao thức I2C
void I2C_Stop(){

	WRITE_SDA_0;	// Đảm bảo SDA ở mức thấp (0) trước khi tạo tín hiệu dừng.
	delay_us(3);	// Trễ nhỏ để tín hiệu ổn định.

	WRITE_SCL_1; 	// Đặt SCL lên mức cao trước khi đưa SDA lên mức cao -> tạo tín hiệu STOP.
	delay_us(3);	// Trễ nhỏ để tín hiệu ổn định.

	WRITE_SDA_1;	// Kéo SDA lên mức cao (1) khi SCL đang ở mức cao -> tạo tín hiệu STOP.
	delay_us(3);	// Trễ để đảm bảo Slave nhận biết tín hiệu STOP.
}
```

#### Hàm truyền
Hàm truyền gửi lần lượt 8 bit trong 1 byte dữ liệu, mỗi bit gồm các bước: xuất bit dữ liệu lên SDA → tạo xung clock trên SCL → dịch sang bit tiếp theo. Sau 8 bit, Master thả SDA để chờ nhận lại bit ACK từ Slave ở xung clock thứ 9.

![image alt](../.assets/i2c-write-byte-timing.png)
```c
// Hàm ghi dữ liệu 8-bit vào bus I2C
status I2C_Write(uint8_t u8Data) {	
	uint8_t i;          // Biến đếm vòng lặp.
	status stRet;       // Biến trạng thái trả về (OK hoặc NOT_OK).

	// Vòng lặp để ghi từng bit của byte dữ liệu (8 bit).
	for(int i = 0; i < 8; i++) {		
		// Kiểm tra bit cao nhất (MSB) của dữ liệu.
		if (u8Data & 0x80) {	// Nếu bit này là 1
			WRITE_SDA_1;      // Đặt SDA ở mức cao.
		} else {              // Nếu bit này là 0
			WRITE_SDA_0;      // Đặt SDA ở mức thấp.
		}

		delay_us(3);		// Trễ nhỏ để đảm bảo tín hiệu ổn định.

		WRITE_SCL_1;		// Đưa SCL lên mức cao -> Chốt dữ liệu vào Slave.
		delay_us(5);		// Giữ mức cao để Slave nhận dữ liệu.

		WRITE_SCL_0;		// Đưa SCL xuống mức thấp để chuẩn bị bit tiếp theo.
		delay_us(2);		// Trễ nhỏ để tín hiệu ổn định.

		u8Data <<= 1;		// Dịch trái dữ liệu 1 bit để chuẩn bị gửi bit tiếp theo.
	}

	// Tạo tín hiệu nhận ACK từ Slave.
	WRITE_SDA_1;			// Nhả SDA để chuyển sang chế độ đọc (Input Mode).
	delay_us(3);			// Trễ nhỏ để tín hiệu ổn định.

	WRITE_SCL_1;			// Đưa SCL lên mức cao để Slave gửi ACK.
	delay_us(3);			// Giữ mức cao để chốt trạng thái ACK.

	// Đọc ACK từ Slave.
	if (READ_SDA_VAL) {	    // Nếu SDA vẫn ở mức cao -> không có ACK (NACK).
		stRet = NOT_OK;		// Trả về trạng thái thất bại.
	} else {                // Nếu SDA được kéo xuống thấp -> có ACK.
		stRet = OK;			// Trả về trạng thái thành công.
	}

	delay_us(2);			// Trễ nhỏ để tín hiệu ổn định.
	WRITE_SCL_0;			// Đưa SCL xuống mức thấp để kết thúc quá trình ACK.
	delay_us(5);			// Trễ nhỏ để ổn định tín hiệu trước khi kết thúc.

	return stRet;			// Trả về kết quả quá trình ghi dữ liệu.
}
```
Giải thích chi tiết:
1. **Ghi dữ liệu (Write Byte)**: vòng lặp chạy 8 lần, mỗi lần xử lý 1 bit từ dữ liệu đầu vào `u8Data`; bit cao nhất (MSB) được kiểm tra và ghi vào SDA; SCL được đưa lên cao để chốt dữ liệu vào Slave.
2. **Nhận ACK (Acknowledgment)**: sau khi ghi xong 8 bit, Master nhả SDA (đặt lên mức cao) để Slave có thể phản hồi; Slave kéo SDA xuống mức thấp để xác nhận đã nhận dữ liệu (ACK). Nếu SDA vẫn ở mức cao thì tức là không có ACK (NACK), hàm trả về `NOT_OK`.
3. **Tín hiệu thời gian (Timing)**: các lệnh `delay_us()` tạo độ trễ theo yêu cầu của giao thức I2C, đảm bảo tín hiệu ổn định và đúng tốc độ truyền.

#### Hàm nhận
Hàm nhận đọc lần lượt 8 bit trong 1 byte dữ liệu: kéo SDA lên mức cao (chuyển sang chế độ đọc) → đọc dữ liệu trên SDA và ghi vào biến → dịch bit. Sau 8 bit, Master gửi lại 1 tín hiệu ACK/NACK ở xung clock thứ 9.

![image alt](../.assets/i2c-read-byte-timing.png)

```c
// Hàm đọc dữ liệu 8-bit từ bus I2C.
uint8_t I2C_Read(ACK_Bit _ACK) {	
	uint8_t i;						// Biến đếm vòng lặp.
	uint8_t u8Ret = 0x00;			// Biến để lưu dữ liệu nhận được, ban đầu là 0.

	WRITE_SDA_1;					// Nhả SDA để chuyển sang chế độ đọc (Input Mode).
	delay_us(3);					// Trễ nhỏ để tín hiệu ổn định.

	// Vòng lặp đọc từng bit của dữ liệu từ SDA.
	for (i = 0; i < 8; ++i) {		
		u8Ret <<= 1;				// Dịch trái 1 bit để chuẩn bị nhận bit tiếp theo.

		WRITE_SCL_1;				// Đưa SCL lên mức cao -> đọc dữ liệu từ SDA.
		delay_us(3);				// Giữ mức cao để dữ liệu ổn định.

		if (READ_SDA_VAL) {			// Đọc trạng thái SDA.
			u8Ret |= 0x01;			// Nếu SDA ở mức cao -> ghi 1 vào bit thấp nhất.
		}

		delay_us(2);				// Trễ nhỏ để tín hiệu ổn định.
		WRITE_SCL_0;				// Đưa SCL xuống mức thấp để kết thúc việc đọc bit.
		delay_us(5);				// Trễ nhỏ trước khi đọc bit tiếp theo.
	}

	// Gửi tín hiệu ACK hoặc NACK.
	if (_ACK) {						// Nếu _ACK là 1 -> gửi ACK (Master chấp nhận dữ liệu).
		WRITE_SDA_0;				// Đặt SDA ở mức thấp để gửi ACK.
	} else {						// Nếu _ACK là 0 -> gửi NACK (Master không chấp nhận thêm dữ liệu).
		WRITE_SDA_1;				// Đặt SDA ở mức cao để gửi NACK.
	}
	delay_us(3);					// Trễ nhỏ để tín hiệu ổn định.

	WRITE_SCL_1;					// Đưa SCL lên mức cao để chốt trạng thái ACK/NACK.
	delay_us(5);					// Giữ mức cao để Slave nhận tín hiệu.
	WRITE_SCL_0;					// Đưa SCL xuống mức thấp để kết thúc chu kỳ ACK/NACK.
	delay_us(5);					// Trễ nhỏ trước khi kết thúc quá trình đọc.

	return u8Ret;					// Trả về dữ liệu đã đọc được từ bus I2C.
}
```
Giải thích chi tiết:
1. **Chế độ đọc dữ liệu**: đặt SDA ở mức cao để chuyển sang chế độ đọc dữ liệu từ Slave; chạy vòng lặp 8 lần, mỗi lần đọc 1 bit từ SDA; SCL được đưa lên mức cao để chốt dữ liệu từ Slave, rồi xuống thấp để chuẩn bị đọc bit tiếp theo.
2. **Xử lý dữ liệu đọc được**: dịch trái dữ liệu hiện tại để mở chỗ cho bit mới; nếu SDA ở mức cao thì ghi 1 vào bit thấp nhất của dữ liệu.
3. **Gửi tín hiệu ACK/NACK**: nếu `_ACK = 1`, Master gửi ACK để báo đã nhận thành công và muốn nhận thêm dữ liệu; nếu `_ACK = 0`, Master gửi NACK để báo không cần nhận thêm.
4. **Tín hiệu thời gian (Timing)**: các lệnh `delay_us()` tạo độ trễ phù hợp với chuẩn I2C, đảm bảo tín hiệu ổn định.

### I2C Hardware

#### Cấu hình GPIO
Các chân của từng bộ I2C được cấu hình sẵn theo datasheet của chip.
```c
#define I2C_SCL GPIO_Pin_6
#define I2C_SDA	GPIO_Pin_7
#define I2C1_GPIO GPIOB
```
![image alt](../.assets/i2c1-gpio-pinout.png)

- **SCL**: Output.
- **SDA**: Input/Output (đổi chiều tùy thời điểm truyền hay nhận).
- Vì bus I2C dùng điện trở kéo lên (pull-up) bên ngoài, các chân này được cấu hình ở chế độ **Open-Drain (OD)**.

![alt](../.assets/i2c-pull-up-resistors.png)

```c
void GPIO_Config(void) {
    // Tạo một biến cấu trúc để lưu cấu hình cho GPIO
    GPIO_InitTypeDef GPIO_InitStructure;

    // Bật xung clock cho GPIO Port B để có thể sử dụng các chân của nó
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    // Chọn các chân cần cấu hình: PB6 và PB7
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6 | GPIO_Pin_7; 
    
    // Đặt chế độ chân là Alternate Function Open-Drain (AF_OD)
    // - AF (Alternate Function): Chân hoạt động với chức năng thay thế, ở đây là I2C
    // - OD (Open-Drain): Chân chỉ có thể kéo xuống mức thấp (0) và cần điện trở kéo lên để tạo mức cao (1)
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;

    // Đặt tốc độ chuyển trạng thái tối đa của chân là 50MHz
    // Tốc độ này đảm bảo giao tiếp ổn định cho I2C
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;

    // Áp dụng cấu hình đã thiết lập cho các chân PB6 và PB7 thuộc Port B
    GPIO_Init(GPIOB, &GPIO_InitStructure);
}
```

#### Cấu hình I2C
Tương tự các ngoại vi khác, các tham số I2C được cấu hình trong struct `I2C_InitTypeDef`:

- **I2C_Mode:** chọn giao thức hoạt động cho ngoại vi:
	- `I2C_Mode_I2C`: giao thức I2C chuẩn (tốc độ Standard 100kHz hoặc Fast 400kHz, chọn qua `I2C_ClockSpeed` — không phải do `I2C_Mode` quyết định).
	- `I2C_Mode_SMBusDevice` / `I2C_Mode_SMBusHost`: giao thức SMBus (System Management Bus) — một biến thể của I2C thường dùng để quản lý nguồn/hệ thống, không phải "chế độ chậm" của I2C.
- **I2C_ClockSpeed:** cấu hình tốc độ clock cho I2C — tối đa 100kHz ở chế độ Standard Mode (SM) và 400kHz ở chế độ Fast Mode (FM).
- **I2C_DutyCycle:** cấu hình chu kỳ nhiệm vụ của xung (chỉ áp dụng khi dùng Fast Mode):
	- `I2C_DutyCycle_2`: tỉ lệ thời gian mức thấp/mức cao = 2.
	- `I2C_DutyCycle_16_9`: tỉ lệ thời gian mức thấp/mức cao = 16/9.
- **I2C_OwnAddress1:** cấu hình địa chỉ riêng của thiết bị (khi hoạt động ở chế độ Slave).
- **I2C_Ack:** cho phép hoặc không cho phép gửi bit ACK.
- **I2C_AcknowledgedAddress:** cấu hình số bit địa chỉ — 7 hoặc 10 bit.

Một số hàm thường dùng:
- **`I2C_Send7bitAddress(I2C_TypeDef* I2Cx, uint8_t Address, uint8_t I2C_Direction)`**: gửi 7 bit địa chỉ để xác định Slave cần giao tiếp; `I2C_Direction` quyết định bit R/W được thêm vào (đọc hoặc ghi).
- **`I2C_SendData(I2C_TypeDef* I2Cx, uint8_t Data)`**: gửi đi 8 bit dữ liệu.
- **`I2C_ReceiveData(I2C_TypeDef* I2Cx)`**: trả về 8 bit dữ liệu đã nhận.
- **`I2C_CheckEvent(I2C_TypeDef* I2Cx, uint32_t I2C_EVENT)`**: kiểm tra xem sự kiện `I2C_EVENT` tương ứng đã xảy ra hay chưa. Các event thường dùng:
	- `I2C_EVENT_MASTER_MODE_SELECT`: đợi bus xác nhận đã tạo tín hiệu Start (chuyển sang chế độ Master thành công).
	- `I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED`: đợi Slave xác nhận (ACK) địa chỉ ứng với yêu cầu ghi của Master.
	- `I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED`: đợi Slave xác nhận (ACK) địa chỉ ứng với yêu cầu đọc của Master.
	- `I2C_EVENT_MASTER_BYTE_TRANSMITTED`: đợi truyền xong 1 byte dữ liệu từ Master.
	- `I2C_EVENT_MASTER_BYTE_RECEIVED`: đợi Master nhận đủ 1 byte dữ liệu.

Quá trình truyền/nhận bắt đầu khi bộ I2C tạo tín hiệu Start và đợi xác nhận bus đã chuyển sang chế độ Master:

![alt](../.assets/i2c-message-structure.png)

Tiếp theo, Master gửi 7 bit địa chỉ để xác định Slave và đợi Slave xác nhận:
```c
I2C_GenerateSTART(I2C1, ENABLE);
// Gửi tín hiệu Start để bắt đầu giao tiếp I2C. 
// I2C1 là I2C interface bạn đang sử dụng và ENABLE cho phép tạo tín hiệu Start.

while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));
// Chờ cho đến khi I2C chuyển sang chế độ master, tức là thiết bị đang làm chủ giao tiếp.
// I2C_EVENT_MASTER_MODE_SELECT là một sự kiện flag cho biết master đã sẵn sàng.

I2C_Send7bitAddress(I2C1, 0x44 << 1, I2C_Direction_Transmitter);
// Gửi địa chỉ của thiết bị I2C (0x44) và hướng truyền là **Transmitter** (gửi dữ liệu).
// 0x44 là địa chỉ 7-bit; hàm của SPL không tự dịch bit nên phải dịch trái 1 (0x44 << 1) để chừa bit 0 cho bit R/W.

while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED));
// Chờ cho đến khi chế độ truyền (transmitter mode) của master được chọn. 
// Đây là sự kiện cho biết rằng master đã sẵn sàng để truyền dữ liệu.
```
Sau khi địa chỉ đã được xác nhận, Master gửi hoặc đọc từng byte dữ liệu và đợi sự kiện truyền/nhận hoàn tất:
```c
void Send_I2C_Data(uint8_t data)
{
    I2C_SendData(I2C1, data);
    // Gửi dữ liệu (byte) qua I2C1. 
    // Dữ liệu cần truyền được chứa trong biến `data` và được gửi tới slave thông qua I2C1.
    
    // wait for the data transmitted flag
    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));
    // Kiểm tra xem byte đã được truyền xong chưa bằng cách kiểm tra sự kiện `I2C_EVENT_MASTER_BYTE_TRANSMITTED`.
    // Nếu dữ liệu chưa được truyền xong, chương trình sẽ đợi cho đến khi sự kiện này xảy ra.
}

uint8_t Read_I2C_Data(){
    
    uint8_t data = I2C_ReceiveData(I2C1);
    // Nhận dữ liệu (byte) từ I2C1. Dữ liệu nhận được sẽ được lưu vào biến `data`.
    
    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_RECEIVED));
    // Chờ cho đến khi byte dữ liệu được nhận hoàn toàn.
    // Kiểm tra sự kiện `I2C_EVENT_MASTER_BYTE_RECEIVED` để xác nhận rằng dữ liệu đã được nhận thành công.
    
    return data;
    // Trả về byte dữ liệu đã nhận từ I2C1.
}
```
> **Lưu ý**: nên kiểm tra sự kiện `I2C_EVENT_MASTER_BYTE_RECEIVED` **trước khi** gọi `I2C_ReceiveData` (thứ tự ngược lại với ví dụ trên) để đảm bảo dữ liệu trong thanh ghi đã sẵn sàng trước khi đọc.

Sau khi truyền/nhận xong toàn bộ dữ liệu cần thiết, Master kết thúc giao tiếp bằng tín hiệu Stop (`I2C_GenerateSTOP(I2C1, ENABLE)`).

## UART Software & UART Hardware

### UART Software

#### Cấu hình GPIO
UART chỉ sử dụng 2 chân để truyền, đó là TX và RX.
![alt](../.assets/uart-wiring.png)

Xác định các chân sử dụng cho UART là bước đầu tiên. UART mềm không yêu cầu chân cụ thể nên có thể chọn bất kỳ chân GPIO nào:
```c
#define TX_Pin GPIO_Pin_9
#define RX_Pin GPIO_Pin_10
#define UART_GPIO GPIOA
```
TX là chân truyền nên được cấu hình Output, RX là chân nhận nên được cấu hình Input:
```c
void GPIO_Config() {
    // Khai báo biến cấu trúc để cấu hình GPIO
    GPIO_InitTypeDef GPIO_InitStructure;

    // Bật xung nhịp cho Port GPIOA (UART_GPIO) để chuẩn bị sử dụng chân GPIO
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

    // --- Cấu hình chân TX ---
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;    // Chế độ Output Push-Pull (xuất dữ liệu số)
    GPIO_InitStructure.GPIO_Pin = TX_Pin;               // Chọn chân TX_Pin để cấu hình
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;   // Tốc độ chuyển mức logic tối đa 50MHz

    // Áp dụng cấu hình cho chân TX
    GPIO_Init(UART_GPIO, &GPIO_InitStructure);

    // --- Cấu hình chân RX ---
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING; // Chế độ Input Floating (nhận tín hiệu vào)
    GPIO_InitStructure.GPIO_Pin = RX_Pin;                 // Chọn chân RX_Pin để cấu hình
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;     // Tốc độ (không ảnh hưởng ở chế độ input)

    // Áp dụng cấu hình cho chân RX
    GPIO_Init(UART_GPIO, &GPIO_InitStructure);
}
```

#### UART Software code
Baud rate được xác định bởi thời gian truyền 1 bit. Ở đây dùng tốc độ phổ thông 9600 baud, tương ứng mỗi bit chiếm khoảng 104.17us (~104us):
```c
// Baudrate = 9600 bit/s => 1/9600 s ~ 104.17us cho 1 bit
// => làm tròn delay ~104us
#define BRateTime 104
```
Ở trạng thái nghỉ (không truyền), đường TX được giữ ở mức cao. Hàm `UART_Config()` thiết lập trạng thái nghỉ cho đường truyền:
```c
void UART_Config(){
	GPIO_SetBits(UART_GPIO, TX_Pin);
	delay_us(1);
}
```

#### Hàm truyền
Hàm truyền gửi lần lượt 8 bit trong 1 byte dữ liệu, sau khi tín hiệu Start được gửi đi:
- Tạo bit Start, giữ trong 1 khoảng thời gian bit (period time).
- Truyền từng bit dữ liệu, mỗi bit giữ trong 1 khoảng thời gian bit, rồi dịch sang bit tiếp theo.
- Tạo bit Stop, giữ trong khoảng thời gian tương ứng với số bit stop đã cấu hình.

![alt](../.assets/uart-frame-timing.png)
```c
void UART_Transmit(const char DataValue) {
    // Gửi Start Bit
    GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_RESET);  // Đặt mức thấp (0) để báo hiệu bắt đầu truyền dữ liệu
    delay_us(BRateTime);                         // Đợi một khoảng thời gian tương ứng với tốc độ baud (bit rate)

    // Gửi 8 bit dữ liệu
    for (unsigned char i = 0; i < 8; i++) {       // Lặp qua từng bit trong 1 byte dữ liệu
        if (((DataValue >> i) & 0x1) == 0x1) {   // Kiểm tra bit thứ i là 1 hay 0
            GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_SET);  // Nếu bit là 1, xuất mức cao (1)
        } else {
            GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_RESET); // Nếu bit là 0, xuất mức thấp (0)
        }
        delay_us(BRateTime);  // Chờ một khoảng thời gian để giữ trạng thái mức logic hiện tại
    }

    // Gửi Stop Bit
    GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_SET);   // Đặt mức cao (1) để báo hiệu kết thúc truyền dữ liệu
    delay_us(BRateTime);                         // Đợi thêm một khoảng thời gian để ổn định
}
```
> **Lưu ý**: hàm truyền phải xuất tín hiệu ra chân **TX_Pin** (đã sửa lại so với bản gốc dùng nhầm `RX_Pin`) — truyền dữ liệu ra chân RX sẽ không có tác dụng vì RX chỉ được cấu hình Input.
Tùy theo cấu hình, dữ liệu truyền đi có thể được thêm 1 bit parity (chẵn, lẻ, hoặc không dùng parity):
```c
// Định nghĩa kiểu dữ liệu enum (liệt kê) để cấu hình chế độ chẵn lẻ (Parity Mode)
typedef enum {
    Parity_Mode_NONE,  // Không sử dụng bit chẵn lẻ (No Parity)
    Parity_Mode_ODD,   // Sử dụng chế độ chẵn lẻ lẻ (Odd Parity)
    Parity_Mode_EVEN   // Sử dụng chế độ chẵn lẻ chẵn (Even Parity)
} Parity_Mode;  // Tên của kiểu dữ liệu liệt kê là Parity_Mode
```
Bit parity được tạo bằng cách đếm số bit '1' trong dữ liệu, sau đó thêm vào cuối chuỗi bit một bit 0 hoặc 1 tương ứng để tổng số bit '1' đạt tính chẵn/lẻ mong muốn:
```c
// Hàm tạo bit chẵn lẻ (Parity Bit) dựa trên chế độ chẵn lẻ được chọn
// Trả về giá trị của bit parity (0 hoặc 1), bit này được gửi ngay sau 8 bit dữ liệu
uint8_t Parity_Generate(uint8_t data, Parity_Mode Mode) {
    uint8_t count = 0;  // Biến đếm số lượng bit '1' trong dữ liệu

    // Đếm số bit '1' trong dữ liệu đầu vào (data)
    for (int i = 0; i < 8; i++) {  // Lặp qua từng bit trong 8 bit dữ liệu
        if (data & 0x01) {  // Kiểm tra nếu bit cuối cùng là '1'
            count++;  // Tăng biến đếm
        }
        data >>= 1;  // Dịch phải 1 bit để kiểm tra bit tiếp theo
    }

    // Xử lý chế độ chẵn lẻ theo yêu cầu
    switch (Mode) {
        case Parity_Mode_ODD:  // Chế độ lẻ: tổng số bit '1' (kể cả bit parity) phải là lẻ
            return (count % 2) ? 0 : 1;  // Đã lẻ thì thêm 0, đang chẵn thì thêm 1

        case Parity_Mode_EVEN:  // Chế độ chẵn: tổng số bit '1' (kể cả bit parity) phải là chẵn
            return (count % 2) ? 1 : 0;  // Đang lẻ thì thêm 1, đã chẵn thì thêm 0

        case Parity_Mode_NONE:  // Không sử dụng chẵn lẻ: không gửi bit parity
        default:  // Trường hợp không hợp lệ
            return 0;
    }
}
```
#### Hàm nhận
Hàm nhận đọc lần lượt 8 bit dữ liệu theo trình tự:
- Chờ tín hiệu Start từ thiết bị gửi.
- Delay 1.5 period time (nửa bit Start còn lại + nửa bit dữ liệu đầu, để lấy mẫu vào giữa bit).
- Với mỗi bit dữ liệu: đọc giá trị trên RX, ghi vào biến, dịch bit, rồi delay 1 period time để sang bit tiếp theo.
- Delay thêm 0.5 period time và kiểm tra bit Stop.

```c
// Hàm nhận dữ liệu UART 8 bit qua giao thức truyền thông nối tiếp
unsigned char UART_Receive(void) {
    unsigned char DataValue = 0;  // Biến lưu trữ dữ liệu nhận được

    // Chờ tín hiệu Start Bit (mức thấp - 0) từ chân RX_Pin
    while (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1);

    // Delay để đồng bộ với tốc độ baud rate
    delay_us(BRateTime);         // Chờ hết khoảng thời gian của Start Bit
    delay_us(BRateTime / 2);     // Delay thêm một nửa bit để định vị trung tâm bit đầu tiên

    // Nhận dữ liệu 8 bit
    for (unsigned char i = 0; i < 8; i++) {  // Vòng lặp xử lý từng bit dữ liệu
        // Đọc bit hiện tại từ chân RX_Pin
        if (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1) {
            DataValue += (1 << i);  // Gán bit đọc được vào vị trí tương ứng trong DataValue
        }
        delay_us(BRateTime);  // Delay để chuyển sang bit tiếp theo
    }

    // Kiểm tra Stop Bit
    if (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1) {  // Stop Bit phải ở mức cao (1)
        delay_us(BRateTime / 2);  // Delay thêm để đảm bảo đủ thời gian truyền
        return DataValue;  // Trả về dữ liệu đã nhận được
    }
}
```
> **Lưu ý**: nếu bit Stop không hợp lệ (khung truyền lỗi/frame error), hàm ở trên không có nhánh `else` nên sẽ kết thúc mà không trả về giá trị — đây là hành vi không xác định (undefined behavior) trong C. Trong thực tế nên thêm `else return LỖI;` (ví dụ trả về 0xFF hoặc một mã lỗi riêng) để xử lý trường hợp này.

Sau khi nhận đủ 1 byte dữ liệu, có thể kiểm tra tiếp bit chẵn/lẻ (nếu có dùng parity):
```c
// Hàm kiểm tra bit chẵn lẻ (Parity Bit) cho dữ liệu đầu vào
uint8_t Parity_Check(uint8_t data, Parity_Mode Mode) {
    uint8_t count = 0;  // Biến đếm số bit '1' trong dữ liệu

    // Đếm số bit '1' trong dữ liệu (data)
    for (int i = 0; i < 8; i++) {  // Lặp qua từng bit của dữ liệu (8 bit)
        if (data & 0x01) {  // Kiểm tra bit cuối cùng có bằng '1' không
            count++;  // Tăng biến đếm nếu bit cuối cùng là '1'
        }
        data >>= 1;  // Dịch phải 1 bit để kiểm tra bit tiếp theo
    }

    // Xử lý kiểm tra Parity theo từng chế độ được chọn
    switch (Mode) {
        case Parity_Mode_NONE:  // Không kiểm tra bit chẵn lẻ
            return 1;  // Luôn trả về 1 (mặc định là hợp lệ)
            break;

        case Parity_Mode_ODD:  // Chế độ lẻ (Odd Parity)
            return (count % 2);  // Trả về 1 nếu số bit '1' là lẻ, ngược lại trả về 0
            break;

        case Parity_Mode_EVEN:  // Chế độ chẵn (Even Parity)
            return (!(count % 2));  // Trả về 1 nếu số bit '1' là chẵn, ngược lại trả về 0
            break;

        default:  // Trường hợp không xác định
            return 0;  // Trả về 0 để báo lỗi
            break;
    }
}
```
### UART Hardware

#### Cấu hình GPIO
![alt](../.assets/usart1-gpio-pinout.png)

Các bộ UART trong STM32F1 đã có sẵn các chân GPIO được ánh xạ cố định (theo datasheet). Tương tự UART mềm, TX được cấu hình Output và RX được cấu hình Input — riêng với UART cứng, TX cần cấu hình ở chế độ Alternate Function (AF) để nhường quyền điều khiển chân cho khối ngoại vi USART:
```c
void GPIO_Config() {
    GPIO_InitTypeDef GPIOInitStruct;

    // Cấu hình chân GPIOA Pin 10 làm đầu vào với chế độ "floating" (không kéo lên/kéo xuống)
    GPIOInitStruct.GPIO_Pin = GPIO_Pin_10;                  // Chọn chân GPIOA Pin 10
    GPIOInitStruct.GPIO_Mode = GPIO_Mode_IN_FLOATING;       // Cấu hình chế độ đầu vào không kéo lên/kéo xuống
    GPIO_Init(GPIOA, &GPIOInitStruct);                      // Khởi tạo cấu hình cho GPIOA Pin 10

    // Cấu hình chân GPIOA Pin 9 làm đầu ra chức năng thay thế (Alternate Function Push-Pull)
    GPIOInitStruct.GPIO_Pin = GPIO_Pin_9;                   // Chọn chân GPIOA Pin 9
    GPIOInitStruct.GPIO_Speed = GPIO_Speed_50MHz;           // Đặt tốc độ chân GPIO là 50MHz
    GPIOInitStruct.GPIO_Mode = GPIO_Mode_AF_PP;             // Cấu hình chế độ Alternate Function Push-Pull
    GPIO_Init(GPIOA, &GPIOInitStruct);                      // Khởi tạo cấu hình cho GPIOA Pin 9
}
```
#### Cấu hình UART
Tương tự các ngoại vi khác, các tham số UART được cấu hình trong struct `USART_InitTypeDef`:
- **USART_Mode:** chọn chiều hoạt động cho UART:
	- `USART_Mode_Rx`: cho phép nhận (Receive).
	- `USART_Mode_Tx`: cho phép truyền (Transmit).
	- Có thể kết hợp cả hai (`USART_Mode_Rx | USART_Mode_Tx`) để dùng song công.
- **USART_BaudRate:** cấu hình tốc độ baud cho UART.
- **USART_HardwareFlowControl:** cấu hình chế độ bắt tay phần cứng (RTS/CTS) cho UART.
- **USART_WordLength:** cấu hình số bit dữ liệu mỗi lần truyền (8 hoặc 9 bit).
- **USART_StopBits:** cấu hình số lượng bit dừng (stop bit).
- **USART_Parity:** cấu hình bit kiểm tra chẵn/lẻ.
```c
void UART_Config() {
    // Khởi tạo cấu hình USART

    // Đặt tốc độ baud là 9600 bps (bit per second)
    USARTInitStruct.USART_BaudRate = 9600;                        

    // Thiết lập độ dài từ truyền là 8 bit
    USARTInitStruct.USART_WordLength = USART_WordLength_8b;       

    // Thiết lập 1 bit dừng (Stop Bit) sau mỗi dữ liệu truyền
    USARTInitStruct.USART_StopBits = USART_StopBits_1;            

    // Không sử dụng bit chẵn/lẻ (Parity Bit)
    USARTInitStruct.USART_Parity = USART_Parity_No;               

    // Không sử dụng điều khiển luồng cứng (Hardware Flow Control)
    USARTInitStruct.USART_HardwareFlowControl = USART_HardwareFlowControl_None;  

    // Bật chế độ truyền (Tx) và nhận (Rx)
    USARTInitStruct.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;   

    // Áp dụng cấu hình cho USART1
    USART_Init(USART1, &USARTInitStruct);                        

    // Kích hoạt USART1
    USART_Cmd(USART1, ENABLE);                                   
}
```
- **`USART_SendData(USART_TypeDef* USARTx, uint16_t Data)`**: truyền dữ liệu qua UARTx. Bit chẵn/lẻ (nếu có cấu hình) được phần cứng tự động thêm vào.
- **`USART_ReceiveData(USART_TypeDef* USARTx)`**: nhận dữ liệu từ UARTx.
- **`USART_GetFlagStatus(USART_TypeDef* USARTx, uint16_t USART_FLAG)`**: trả về trạng thái cờ `USART_FLAG` tương ứng:
	- `USART_FLAG_TXE`: cờ truyền — set lên 1 khi buffer truyền đã trống (sẵn sàng nhận byte mới).
	- `USART_FLAG_RXNE`: cờ nhận — set lên 1 khi đã nhận xong dữ liệu.
	- `USART_FLAG_IDLE`: báo đường truyền đang ở trạng thái rảnh (Idle).
	- `USART_FLAG_PE`: báo lỗi Parity.

Quá trình truyền/nhận có thể mô tả như sau:

- Bắt đầu truyền/nhận, UART xóa hết data trong thanh ghi DR để đảm bảo data đúng.
- Truyền: Gửi đi từng byte data. Sau đó đợi cờ TXE bật lên.
- Nhận: Chờ cờ RXNE bật lên, rồi đọc data từ bộ UART.
- Đối với mảng dữ liệu, lặp lại quá trình cho từng byte.
  
## Ngắt ngoài, ngắt Timer, ngắt truyền thông (chi tiết cấu hình)

### Ngắt ngoài (EXTI)
**External Interrupt (EXTI)** là sự kiện ngắt xảy ra khi có tín hiệu can thiệp từ bên ngoài: từ phần cứng, người dùng, hoặc ngoại vi khác.

Sơ đồ khối của bộ điều khiển ngắt ngoài:

![alt](../.assets/exti-block-diagram.png)

Chip STM32F103 có 16 line ngắt ngoài (EXTI0...EXTI15) tương ứng với 16 số thứ tự chân của các Port GPIO:

![alt](../.assets/exti-gpio-mapping.png) 

Mỗi Line ngắt được dùng chung cho tất cả các chân cùng số thứ tự trên mọi Port. Ví dụ:
- **Line0** dùng chung cho chân số 0 của tất cả các Port (PA0, PB0, PC0,...). Nếu đã chọn PA0 làm ngõ vào ngắt ngoài thì không thể đồng thời dùng PB0, PC0,... làm ngắt ngoài nữa (vì cùng chia sẻ Line0).
- **Line1** dùng chung cho chân số 1 của tất cả các Port. Nếu đã chọn PB1 làm ngắt thì các chân số 1 ở Port khác không thể dùng làm ngắt ngoài.

Mỗi Line ngắt được ánh xạ vào một vector ngắt (IRQ) tương ứng trong NVIC:

![alt](../.assets/exti-interrupt-vectors.png) 

Line0 đến Line4 mỗi line có vector ngắt riêng (EXTI0, EXTI1, EXTI2, EXTI3, EXTI4); Line5 đến Line9 dùng chung vector EXTI9_5; Line10 đến Line15 dùng chung vector EXTI15_10.

Bảng mức độ ưu tiên ngắt NVIC:

![alt](../.assets/nvic-priority-groups.png)

Trên MCU STM32F103, mỗi ngắt có 2 mức ưu tiên: **Preemption Priority** và **Sub Priority**. Vì trên NVIC số ưu tiên càng thấp thì mức ưu tiên càng cao (đã nêu ở phần 1.4), thứ tự xử lý khi nhiều ngắt xảy ra đồng thời là:
- Ngắt có **Preemption Priority** với **số nhỏ hơn** (mức ưu tiên cao hơn) được thực hiện trước.
- Nếu 2 ngắt có cùng Preemption Priority, ngắt có **Sub Priority** với số nhỏ hơn sẽ được thực hiện trước.
- Nếu 2 ngắt có cùng cả Preemption Priority và Sub Priority, ngắt nào đến trước sẽ được thực hiện trước.

#### Cấu hình ngắt ngoài

**Cấu hình GPIO**: chân dùng làm ngắt ngoài được cấu hình chế độ Input, với chế độ Pull-up hoặc Pull-down tùy theo cạnh kích hoạt ngắt mong muốn.

**Cấu hình NVIC**: bộ NVIC quản lý các vector ngắt và độ ưu tiên. Các tham số được cấu hình trong struct `NVIC_InitTypeDef`:
- **NVIC_IRQChannel**: chọn kênh/vector ngắt tương ứng để enable.
- **NVIC_IRQChannelPreemptionPriority**: cấu hình mức ưu tiên chính (Preemption Priority).
- **NVIC_IRQChannelSubPriority**: cấu hình mức ưu tiên phụ (Sub Priority).
- **NVIC_IRQChannelCmd**: cho phép (enable) ngắt.

Ngoài ra, hàm `NVIC_PriorityGroupConfig()` quy định số bit dành cho Preemption Priority và Sub Priority:
- `NVIC_PriorityGroup_0`: 0 bit cho Preemption Priority, 4 bit cho Sub Priority.
- `NVIC_PriorityGroup_1`: 1 bit cho Preemption Priority, 3 bit cho Sub Priority.
- `NVIC_PriorityGroup_2`: 2 bit cho Preemption Priority, 2 bit cho Sub Priority.
- `NVIC_PriorityGroup_3`: 3 bit cho Preemption Priority, 1 bit cho Sub Priority.
- `NVIC_PriorityGroup_4`: 4 bit cho Preemption Priority, 0 bit cho Sub Priority.

**Cấu hình EXTI**: trước tiên, để dùng GPIO làm ngắt ngoài cần cấp clock cho ngoại vi AFIO:
```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);
```
Hàm `GPIO_EXTILineConfig(uint8_t GPIO_PortSource, uint8_t GPIO_PinSource)` ánh xạ một chân GPIO vào Line ngắt tương ứng:
- **GPIO_PortSource**: chọn Port làm nguồn cho ngắt ngoài.
- **GPIO_PinSource**: chọn Pin để cấu hình.

Các tham số ngắt ngoài còn được cấu hình trong struct `EXTI_InitTypeDef`, gồm:
- **EXTI_Line**: chọn Line ngắt.
- **EXTI_Mode**: chọn chế độ là Interrupt hay Event.
- **EXTI_Trigger**: cấu hình cạnh kích hoạt ngắt (Rising/Falling/Rising_Falling).
- **EXTI_LineCmd**: cho phép ngắt ở Line đã cấu hình.

#### Hàm phục vụ ngắt ngoài
Mỗi Line (hoặc nhóm Line) có một hàm phục vụ ngắt riêng, tên cố định: **`EXTIx_IRQHandler()`** (x là số Line hoặc nhóm Line tương ứng, ví dụ `EXTI0_IRQHandler`, `EXTI9_5_IRQHandler`). Hàm này được gọi tự động khi có ngắt xảy ra trên Line tương ứng.

- **`EXTI_GetITStatus(EXTI_Linex)`**: kiểm tra cờ ngắt của Line x — chỉ khi cờ này đúng mới nên xử lý tiếp (quan trọng với các vector dùng chung nhiều Line, như EXTI9_5).
- **`EXTI_ClearITPendingBit(EXTI_Linex)`**: xóa cờ ngắt ở Line x.

Trong hàm phục vụ ngắt ngoài, quy trình xử lý thường là:
1. Kiểm tra ngắt đến từ Line nào, có đúng là Line cần xử lý không.
2. Thực hiện các lệnh/hàm xử lý tương ứng.
3. Xóa cờ ngắt ở Line đó.
### Ngắt Timer

#### Cấu hình ngắt Timer
Các tham số Timer vẫn được cấu hình bình thường trong struct `TIM_TimeBaseInitTypeDef` (xem mục [2.2](#22-cấu-hình-timer-thư-viện-std---spl)). Riêng **TIM_Period** — số chu kỳ đếm trước khi Timer tràn — cần được tính toán để tạo ra khoảng thời gian ngắt mong muốn.

- **`TIM_ITConfig(TIMx, TIM_IT_Update, ENABLE)`**: kích hoạt ngắt update (tràn bộ đếm) cho TIMx tương ứng.

**Cấu hình NVIC**: tương tự ngắt ngoài EXTI, nhưng `NVIC_IRQChannel` được đổi thành `TIMx_IRQn` để khớp với vector ngắt của Timer sử dụng.

#### Hàm phục vụ ngắt Timer
- Hàm phục vụ ngắt Timer có tên cố định: **`TIMx_IRQHandler()`** (x là số Timer tương ứng).
- Trong hàm ngắt, kiểm tra cờ update bằng **`TIM_GetITStatus(TIMx, TIM_IT_Update)`** — hàm này trả về trạng thái cho biết Timer đã tràn (sinh ra sự kiện update) hay chưa.
- Sau khi xử lý xong, gọi **`TIM_ClearITPendingBit(TIMx, TIM_IT_Update)`** để xóa cờ ngắt.

### Ngắt truyền thông (UART)

#### Cấu hình ngắt UART
Trước tiên, cấu hình UART như bình thường: cấu hình RCC → cấu hình GPIO → cấu hình tham số UART. Trước khi cho phép UART hoạt động ở chế độ ngắt, cần kích hoạt ngắt UART bằng hàm `USART_ITConfig()`, hàm này nhận 3 tham số:
- **`USART_TypeDef* USARTx`**: bộ UART cần cấu hình.
- **`uint16_t USART_IT`**: chọn nguồn ngắt UART. UART có nhiều nguồn ngắt khác nhau, thường dùng nhất là ngắt truyền (`USART_IT_TXE`) và ngắt nhận (`USART_IT_RXNE`).
- **`FunctionalState NewState`**: cho phép (ENABLE) hoặc tắt (DISABLE) ngắt.

**Cấu hình NVIC**: tương tự các ngoại vi khác, cần chọn vector ngắt tương ứng với bộ UART sử dụng — ở đây là `USARTx_IRQn` (x là số bộ UART sử dụng).

#### Hàm phục vụ ngắt UART
Hàm **`USARTx_IRQHandler()`** được gọi khi có ngắt xảy ra trên vector UART đã cấu hình. Trong hàm này, cần kiểm tra ngắt đến là ngắt nhận (RXNE) hay ngắt truyền (TXE) bằng hàm `USART_GetITStatus()`, từ đó xử lý tác vụ tương ứng. Sau khi xử lý, nên xóa cờ ngắt nếu cần (một số cờ UART như TXE/RXNE tự xóa khi đọc/ghi thanh ghi dữ liệu, nhưng vẫn nên kiểm tra theo datasheet của từng cờ cụ thể).

## ADC - Analog Digital Converter

**ADC (Analog-to-Digital Converter)** là mạch điện tử lấy điện áp tương tự ở ngõ vào và chuyển đổi nó thành dữ liệu số (một giá trị nhị phân đại diện cho mức điện áp đó).

![alt](../.assets/adc-overview.png)

Về cơ bản, ADC hoạt động bằng cách chia dải tín hiệu tương tự thành nhiều mức rời rạc, mỗi mức được biểu diễn bằng một giá trị nhị phân.

![alt](../.assets/adc-quantization.png)

Bằng cách so sánh giá trị điện áp lấy mẫu được với các mức đã định trước, ADC mã hóa tín hiệu tương tự thành giá trị nhị phân tương ứng.

### Các khái niệm cần biết
**Độ phân giải (Resolution)**: số bit cần thiết để biểu diễn hết các mức giá trị số ở ngõ ra. ADC của STM32F103C8T6 có độ phân giải mặc định 12 bit, tức có thể chuyển đổi ra 2¹² = 4096 mức giá trị số.

![alt](../.assets/adc-resolution.png) 

**Tần số lấy mẫu**: tốc độ lấy mẫu và số hóa của bộ chuyển đổi — thời gian giữa 2 lần số hóa càng ngắn, khả năng tái tạo lại tín hiệu gốc càng chính xác. Chu kỳ lấy mẫu (Sample Time) được tính bằng: thời gian lấy mẫu tín hiệu + thời gian chuyển đổi.

![alt](../.assets/adc-sampling.png)

### ADC trong STM32
Khối ADC của STM32F103. Tùy dòng chip, STM32F1 hỗ trợ tối đa 3 bộ ADC (ADC1, ADC2, ADC3 — trên các chip high-density); riêng dòng medium-density như **STM32F103C8T6 chỉ có 2 bộ: ADC1 và ADC2**.

![alt](../.assets/adc-block-diagram.png)

Điện áp tham chiếu cho bộ ADC được cấp qua chân VDDA, thường lấy cùng giá trị với nguồn cấp cho vi điều khiển VDD (+3.3V).

Mỗi bộ ADC hỗ trợ tối đa 16 kênh ngoài (channel 0–15, ánh xạ tới các chân GPIO) và 2 kênh nội (channel 16: cảm biến nhiệt độ, channel 17: điện áp tham chiếu nội Vrefint) — số chân ADC thực tế khả dụng còn tùy vào package của chip (ví dụ STM32F103C8T6 dạng LQFP48 chỉ đưa ra được khoảng 10 chân ADC ra ngoài). ADC hỗ trợ nhiều chế độ hoạt động như: Single, Continuous, Scan, hoặc Discontinuous. Kết quả chuyển đổi được lưu trong thanh ghi dữ liệu 16 bit (dữ liệu thực 12 bit, có thể căn trái hoặc căn phải).

Một số đặc điểm khác:
- Độ phân giải 12 bit, tương ứng giá trị tối đa là 4095.
- Có hỗ trợ ngắt khi chuyển đổi xong.
- Chế độ Single (chuyển đổi 1 lần) hoặc Continuous (chuyển đổi liên tục).
- Tự động hiệu chuẩn (calibration) và có thể điều khiển bằng xung Trigger từ bên ngoài (Timer, EXTI,...).
- Thời gian chuyển đổi nhanh: khoảng 1us ở tần số ADC clock tối đa 14MHz (tổng 14 chu kỳ clock ADC: tối thiểu 1.5 chu kỳ lấy mẫu + 12.5 chu kỳ chuyển đổi).
- Điện áp cấp cho bộ ADC (VDDA) trong khoảng 2.4V → 3.6V; điện áp ngõ vào cần nằm trong khoảng tham chiếu: VREF− ≤ VIN ≤ VREF+ (thường là 0V ≤ VIN ≤ VDDA, ví dụ 0V → 3.3V).
- Có thể kết hợp với DMA để tăng tốc độ xử lý, giảm tải cho CPU khi chuyển đổi nhiều kênh liên tục.

Ví dụ: cần đo điện áp trong khoảng 0V → 3.3V. STM32 chia khoảng này thành 4096 mức (0 → 4095, vì 2¹² = 4096): giá trị đo tương ứng 0V sẽ là 0, tương ứng 1.65V (giữa dải) sẽ là ~2048, và tương ứng 3.3V sẽ là 4095.

### Cấu hình ADC cho MCU STM32F103

#### Cấu hình GPIO
![alt](../.assets/adc-gpio-pinout.png)

ADC hỗ trợ nhiều kênh (ngõ vào), được ánh xạ sẵn tới các chân GPIO của các Port. Nếu sử dụng kênh ngõ vào từ GPIO, chân đó phải được cấu hình chế độ **AIN (Analog Input)**.

Đầu tiên, bộ ADC được cấp xung từ RCC APB2. Để ADC hoạt động, cần cấp xung cho cả bộ ADC (để tạo tần số lấy mẫu) và cho GPIO của Port chứa chân ngõ vào.

![alt](../.assets/stm32f103-block-diagram.png)

#### Cấu hình ADC
Các tham số cấu hình cho bộ ADC được tổ chức trong struct `ADC_InitTypeDef`, gồm:

- **ADC_Mode:** chế độ hoạt động cho ADC — độc lập (Independent) hay kết hợp 2 bộ ADC (Dual mode, ví dụ Interleaved/Alternate trigger); ngoài ra ADC còn hỗ trợ 2 loại dãy chuyển đổi: **Regular** (chuyển đổi tuần tự các kênh trong lịch trình chính) và **Injected** (chuyển đổi ưu tiên, được kích hoạt riêng bởi phần mềm hoặc trigger khác, có thể xen ngang dãy Regular).
- **ADC_NbrOfChannel:** cấu hình **số lượng kênh** sẽ được chuyển đổi trong dãy Regular (chỉ có ý nghĩa khi bật chế độ Scan). *(Lưu ý: bộ ADC của STM32F1 hỗ trợ tối đa 16 kênh ngoài + 2 kênh nội — Vref và Temperature Sensor — nhưng đó là số kênh vật lý khả dụng, không phải giá trị của tham số này.)*
- **ADC_ContinuousConvMode:** cấu hình ADC chuyển đổi liên tục hay không. `ENABLE`: ADC tự động chuyển đổi lại ngay khi xong; `DISABLE`: phải gọi lại lệnh bắt đầu chuyển đổi (Start Conversion) mỗi lần muốn đọc.
- **ADC_ExternalTrigConv:** chọn nguồn kích hoạt chuyển đổi từ tín hiệu ngoài (Timer, EXTI,...); dùng `ADC_ExternalTrigConv_None` (hoặc kích hoạt bằng phần mềm) nếu không dùng trigger ngoài.
- **ADC_ScanConvMode:** cấu hình chế độ quét lần lượt qua nhiều kênh. `ENABLE` nếu muốn quét nhiều kênh liên tiếp trong 1 lần chuyển đổi.
- **ADC_DataAlign:** cấu hình căn lề dữ liệu. Vì kết quả ADC là 12 bit nhưng được lưu trong thanh ghi 16 bit, cần chọn căn trái (`ADC_DataAlign_Left`) hoặc căn phải (`ADC_DataAlign_Right`).

Ngoài các tham số trên, cần cấu hình thêm thời gian lấy mẫu và thứ tự các kênh trong dãy quét, thông qua hàm:
```
ADC_RegularChannelConfig(ADC_TypeDef* ADCx, uint8_t ADC_Channel, uint8_t Rank, uint8_t ADC_SampleTime);
```
- **Rank:** thứ tự của kênh trong dãy chuyển đổi Regular (1, 2, 3,...).
- **ADC_SampleTime:** thời gian lấy mẫu tín hiệu (tính bằng số chu kỳ clock ADC) cho kênh đó.

ADC trên STM32F1 còn hỗ trợ **hiệu chuẩn (Calibration)** để giảm sai số do các thành phần điện dung bên trong gây ra. Theo khuyến nghị của nhà sản xuất, nên hiệu chuẩn ADC ngay sau khi cấp nguồn cho bộ ADC, theo trình tự:
1. Đặt lại giá trị thanh ghi Calibrate bằng hàm `ADC_ResetCalibration(ADC_TypeDef* ADCx)`, rồi đợi việc reset hoàn tất.
2. Bật chế độ hiệu chuẩn bằng `ADC_StartCalibration(ADC_TypeDef* ADCx)` và đợi cho đến khi hiệu chuẩn xong.
3. Sau khi hiệu chuẩn hoàn tất, có thể bắt đầu quá trình chuyển đổi ADC (`ADC_SoftwareStartConvCmd` hoặc trigger đã cấu hình).

## DMA - Direct Memory Access

**DMA (Direct Memory Access)** được dùng để truyền dữ liệu tốc độ cao giữa ngoại vi và bộ nhớ, hoặc giữa bộ nhớ với bộ nhớ, mà không cần CPU can thiệp vào từng byte dữ liệu.

DMA có thể điều khiển việc truyền dữ liệu giữa SRAM và các ngoại vi (ví dụ UART) theo cả hai chiều, không đi qua data bus của CPU. Nhờ đó, dữ liệu được truyền nhanh, giải phóng CPU để xử lý các tác vụ khác, và giảm nguy cơ mất dữ liệu khi ngoại vi nhận về liên tục mà CPU chưa kịp xử lý.

![alt](../.assets/dma-overview.png)

DMA hoạt động độc lập với luồng thực thi của CPU, nên có thể truyền nhận dữ liệu bất cứ lúc nào có tín hiệu yêu cầu, lưu dữ liệu vào vùng nhớ đã định trước. Người dùng chỉ cần truy cập vùng nhớ đó để lấy dữ liệu cần thiết.

![alt](../.assets/dma-block-diagram.png)

### Sơ đồ bộ DMA trong STM32F1
STM32F1 có 2 bộ DMA (DMA1, DMA2 — DMA2 chỉ có trên các dòng high-density), mỗi bộ gồm nhiều Channel, mỗi Channel gắn với một số ngoại vi cố định có thể dùng DMA (xem bảng ánh xạ channel-ngoại vi trong datasheet):

![alt](../.assets/dma1-channel-requests.png)

Đặc điểm chính của DMA trên STM32F1:
- Mỗi Channel được cấu hình độc lập.
- Mỗi Channel dành riêng cho tín hiệu DMA từ một số thiết bị ngoại vi cố định, hoặc để truyền memory-to-memory.
- Có 4 mức ưu tiên có thể lập trình cho mỗi Channel.
- Kích thước dữ liệu truyền mỗi lần: 1 byte, 2 byte (Half Word) hoặc 4 byte (Word).
- Hỗ trợ lặp lại liên tục việc truyền dữ liệu (Circular mode).
- Có 3 cờ báo trạng thái/ngắt cho mỗi channel: Half Transfer, Transfer Complete, Transfer Error (các dòng có FIFO có thêm 2 cờ: FIFO Error, Direct Mode Error).
- Có thể truy cập bộ nhớ Flash, SRAM và các bus ngoại vi APB1, APB2.
- Số lượng dữ liệu mỗi lần truyền có thể lập trình lên tới 65535.
- Cả DMA1 và DMA2 đều hỗ trợ chế độ truyền memory-to-memory (M2M) trên các channel của mình.

DMA có 2 chế độ hoạt động:
- **Normal mode:** DMA truyền dữ liệu cho đến khi đủ số lượng đã khai báo (`DMA_BufferSize`) rồi dừng lại; muốn tiếp tục phải khởi động lại (gọi lại `DMA_Cmd` hoặc set lại buffer size).
- **Circular mode:** khi DMA truyền đủ số lượng dữ liệu đã khai báo, nó tự động quay lại vị trí ban đầu để tiếp tục truyền (cơ chế tương tự Ring Buffer).

### Cấu hình DMA
DMA truyền dữ liệu giữa ngoại vi và bộ nhớ, nên trước hết cần cấp xung và cấu hình tham số cho ngoại vi sẽ dùng DMA.

Khác với các ngoại vi khác, DMA được cấp xung từ bus AHB — cả DMA1 và DMA2 đều dùng xung từ AHB:

![alt](../.assets/stm32f103-block-diagram-dma.png)

Các tham số cho bộ DMA được cấu hình trong struct `DMA_InitTypeDef`, gồm:

- **DMA_PeripheralBaseAddr:** địa chỉ của ngoại vi mà DMA sẽ lấy dữ liệu từ đó hoặc truyền dữ liệu tới.
- **DMA_MemoryBaseAddr:** địa chỉ vùng nhớ cần ghi/đọc dữ liệu.
- **DMA_DIR:** hướng truyền — từ ngoại vi tới vùng nhớ, hoặc từ vùng nhớ tới ngoại vi.
- **DMA_BufferSize:** kích cỡ buffer — số lượng dữ liệu cần truyền qua DMA.
- **DMA_PeripheralInc:** địa chỉ ngoại vi có tự tăng sau mỗi lần truyền hay không.
- **DMA_MemoryInc:** địa chỉ bộ nhớ có tự tăng sau mỗi lần truyền hay không.
- **DMA_PeripheralDataSize:** kích thước dữ liệu (Byte/HalfWord/Word) của phía ngoại vi.
- **DMA_MemoryDataSize:** kích thước dữ liệu (Byte/HalfWord/Word) của phía bộ nhớ.
- **DMA_Mode:** chế độ hoạt động — Normal hay Circular.
- **DMA_Priority:** độ ưu tiên cho channel DMA.
- **DMA_M2M:** cho phép truyền memory-to-memory (giữa 2 vùng nhớ) cho channel DMA.

Sau khi cấu hình xong, chỉ cần gọi hàm `DMA_Cmd()` để bật channel tương ứng. Bộ DMA sẽ tự động truyền/nhận dữ liệu và ghi vào vùng nhớ đã chỉ định mà không cần CPU can thiệp.

## Bộ nhớ Flash
Bộ nhớ (memory) là nơi lưu trữ chương trình hoặc chứa thông tin mà CPU đang xử lý. Có 2 kiểu bộ nhớ cơ bản:
- **RAM (Random Access Memory):** lưu dữ liệu mà CPU đang làm việc (biến, stack,...). Dữ liệu trong RAM bị xóa khi mất điện (bộ nhớ khả biến - volatile).
- **ROM/EPROM/EEPROM/Flash:** lưu trữ chương trình (firmware) của vi điều khiển, được ghi khi nạp chương trình. Nội dung không bị mất khi mất điện hoặc reset (bộ nhớ không khả biến - non-volatile).

So sánh nhanh:

| | RAM | FLASH | EEPROM |
|---|---|---|---|
| Tốc độ đọc/ghi | Nhanh, đọc/ghi đối xứng | Đọc nhanh, **ghi chậm** | Đọc/ghi chậm hơn Flash |
| Dữ liệu khi mất điện | **Bị mất** | Không mất | Không mất |
| Đơn vị xóa | Không cần xóa trước khi ghi | Phải xóa theo **Page** trước khi ghi lại, không xóa được từng byte | Có thể xóa/ghi theo từng byte |
| Đơn vị đọc/ghi | Byte | Khối 2/4 byte (Half word/Word) | Byte |

![alt](../.assets/flash-memory-map.png)

### Bộ nhớ chương trình
- Theo bản đồ bộ nhớ chuẩn của ARM Cortex-M, 512MB không gian địa chỉ đầu tiên (0x0000_0000 – 0x1FFF_FFFF) được dành riêng cho **vùng Code** (vùng chứa Flash chương trình) — đây là kích thước vùng địa chỉ được cấp phát, không phải dung lượng Flash thực tế của chip (STM32F103C8 chỉ có 64KB Flash thực).
- **System Memory (bộ nhớ hệ thống):** vùng ROM dành riêng cho bộ nạp khởi động (Bootloader), được nhà sản xuất lập trình sẵn trong quá trình sản xuất chip. Bootloader này cho phép nạp chương trình từ một số ngoại vi như USART, USB, CAN.
- **Option Bytes (vùng byte tùy chọn):** chứa các bit cấu hình một số tính năng của MCU, ví dụ bảo vệ đọc/ghi Flash (Read/Write Protection), cấu hình Watchdog, v.v.

### Cấu trúc bộ nhớ Flash
Địa chỉ bộ nhớ Flash trên ARM Cortex-M bắt đầu từ `0x00000000`, nhưng trên STM32, vùng Flash chương trình được ánh xạ (alias) tới `0x08000000`. Khi nạp chương trình, mặc định CPU sẽ chạy từ địa chỉ này: giá trị khởi tạo của MSP (Main Stack Pointer) được đọc từ `0x08000000`, và bảng vector ngắt (Vector Table) bắt đầu từ `0x08000004` với mục đầu tiên là địa chỉ hàm `Reset_Handler`.

![alt](../.assets/flash-program-layout.png)

Bộ nhớ Flash được tổ chức thành một khối chính (Main Block) dung lượng tối đa 128KB (hoặc 64KB tùy chip). Vì số lần ghi/xóa ảnh hưởng đến tuổi thọ của Flash, và để dễ quản lý, Flash trong STM32 được chia nhỏ thành các **Page** (mỗi Page 1KB): Flash 128KB có 128 Page, Flash 64KB có 64 Page — cộng thêm một khối thông tin riêng (Information Block, chứa System Memory và Option Bytes), có địa chỉ bắt đầu từ `0x08000000` cho vùng Main Block.

![alt](../.assets/flash-page-organization.png)

Đặc điểm khi thao tác với Flash:
- Có thể **ghi** theo từng Word (4 byte) hoặc Half Word (2 byte), nhưng chỉ có thể **xóa** theo từng Page (không xóa được từng byte/word riêng lẻ).
- Vì Flash cũng lưu chương trình chính, nếu muốn dùng Flash để lưu dữ liệu (giả lập EEPROM), nên chọn các Page ở cuối vùng nhớ (ví dụ Page 63 hoặc Page 127 tùy dung lượng chip) để tránh ghi đè lên vùng code.
- **Đọc dữ liệu** từ Flash đơn giản: chỉ cần truy cập trực tiếp đến địa chỉ cần đọc.
- **Ghi dữ liệu** phức tạp hơn: phải xóa (erase) toàn bộ Page chứa địa chỉ đó trước, sau đó mới ghi được dữ liệu mới (theo Word hoặc Half Word).

Vì Flash lưu chương trình chạy của hệ thống, để tránh việc vô tình ghi/xóa nhầm, Flash có cơ chế **LOCK/UNLOCK**: sau khi reset, Flash luôn ở trạng thái LOCK (được bảo vệ); người dùng phải gọi hàm UNLOCK trước khi thực hiện ghi/xóa, và nên LOCK lại sau khi hoàn tất để tránh ghi/xóa ngoài ý muốn. Thư viện chuẩn SPL cung cấp file `stm32f10x_flash.h` với các hàm hỗ trợ sẵn cho các thao tác trên Flash.

### Các hàm LOCK và UNLOCK Flash
- **`FLASH_Unlock(void)`:** unlock bộ điều khiển xóa/ghi Flash cho toàn bộ vùng nhớ.
- **`FLASH_UnlockBank1(void)`:** tương tự, nhưng chỉ unlock Bank 1. STM32F103C8T6 chỉ có 1 Bank Flash duy nhất, nên chức năng tương đương `FLASH_Unlock()`.
- **`FLASH_UnlockBank2(void)`:** unlock Bank 2 (chỉ có ở các chip Flash dung lượng lớn được chia nhiều Bank).
- Các hàm Unlock cần được gọi **trước** khi xóa hoặc ghi dữ liệu vào Flash.
- **`FLASH_Lock(void)`:** lock lại bộ điều khiển xóa/ghi cho toàn bộ vùng nhớ Flash.
- **`FLASH_LockBank1(void)` / `FLASH_LockBank2(void)`:** lock lại Bank 1 hoặc Bank 2 tương ứng (STM32F103C8T6 chỉ có 1 Bank).
- Các hàm Lock nên được gọi **sau** khi xóa/ghi xong, để đưa Flash về trạng thái được bảo vệ.

Ví dụ hàm xóa Flash: Flash được unlock bằng `FLASH_Unlock()`, sau khi xóa xong thì `FLASH_Lock()` đưa vùng nhớ trở lại trạng thái Lock:
```c
void Flash_Erase(uint32_t addresspage) {
    // Mở khóa bộ nhớ Flash để cho phép ghi hoặc xóa dữ liệu.
    FLASH_Unlock();

    // TODO: gọi hàm xóa Page tương ứng, ví dụ FLASH_ErasePage(addresspage);

    // Khóa lại bộ nhớ Flash để bảo vệ dữ liệu tránh bị ghi đè hoặc xóa nhầm.
    FLASH_Lock();
}
```

### Các hàm xóa Flash
Flash chỉ có thể được xóa theo từng Page (ở STM32F103 mỗi Page 1KB) hoặc xóa toàn bộ Bank (STM32F103C8T6 chỉ có 1 Bank):
- **`FLASH_Status FLASH_EraseAllBank1Pages(void)`:** xóa tất cả Page trong Bank 1.
- **`FLASH_Status FLASH_EraseAllBank2Pages(void)`:** xóa tất cả Page trong Bank 2.
- **`FLASH_Status FLASH_EraseAllPages(void)`:** xóa toàn bộ Flash.
- **`FLASH_Status FLASH_ErasePage(uint32_t Page_Address)`:** xóa 1 Page cụ thể, bắt đầu từ địa chỉ `Page_Address`.

Sơ đồ quá trình xóa Flash:

![alt](../.assets/flash-page-erase-flowchart.png)

1. Kiểm tra cờ LOCK của Flash — nếu đang Lock, cần Unlock trước khi tiếp tục.
2. Sau khi Unlock, set bit `CR_PER` (Page Erase) lên 1.
3. Ghi địa chỉ Page cần xóa vào thanh ghi FAR (Flash Address Register).
4. Set bit `CR_STRT` lên 1 để bắt đầu quá trình xóa.
5. Kiểm tra cờ BSY, đợi đến khi quá trình xóa hoàn tất.

Sau khi xóa, vùng nhớ Flash sẵn sàng để ghi dữ liệu mới. Sơ đồ quá trình ghi dữ liệu:

![alt](../.assets/flash-programming-flowchart.png)

1. Tương tự quá trình xóa, đầu tiên kiểm tra cờ LOCK.
2. Sau khi xác nhận đã Unlock, set bit `CR_PG` (Programming) lên 1.
3. Thực hiện ghi dữ liệu vào địa chỉ tương ứng.
4. Kiểm tra cờ BSY để đợi quá trình ghi hoàn tất.

**`FlagStatus FLASH_GetFlagStatus(uint32_t FLASH_FLAG)`:** trả về trạng thái của một cờ Flash — ở đây dùng để kiểm tra `FLASH_FLAG_BSY`, cờ báo Flash đang bận xóa/ghi (set = 1 khi đang bận).

Khi đó, có thể viết hàm xóa 1 Page Flash như sau:
```c
void Flash_Erase(uint32_t addresspage) {
    // Mở khóa bộ nhớ Flash để cho phép ghi hoặc xóa dữ liệu.
    FLASH_Unlock();
    
    // Xóa trang bộ nhớ Flash tại địa chỉ cụ thể (addresspage).
    FLASH_ErasePage(addresspage);
    
    // Chờ cho đến khi quá trình xóa hoàn tất (kiểm tra cờ bận - BSY).
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // Khóa lại bộ nhớ Flash để bảo vệ dữ liệu tránh bị ghi đè hoặc xóa nhầm.
    FLASH_Lock();
}
```
Tham số `addresspage` là địa chỉ bắt đầu của Page cần xóa. Với Page được đánh số bắt đầu từ 0 và mỗi Page 1KB (1024 byte): Page index 0 có địa chỉ `0x08000000`; Page index N có địa chỉ `0x08000000 + N*1024` (ví dụ Page index 63 — Page cuối cùng của Flash 64KB — có địa chỉ `0x08000000 + 63*1024`). Sau khi xóa xong, vùng nhớ Flash tương ứng đã sẵn sàng cho việc ghi dữ liệu.

### Các hàm ghi dữ liệu vào Flash
Có thể ghi dữ liệu vào Flash theo khối 2 hoặc 4 byte, tương ứng với các hàm sau:
- **`FLASH_Status FLASH_ProgramHalfWord(uint32_t Address, uint16_t Data)`:** ghi dữ liệu vào địa chỉ `Address`, kích thước 2 byte (Half Word).
- **`FLASH_Status FLASH_ProgramWord(uint32_t Address, uint32_t Data)`:** ghi dữ liệu vào địa chỉ `Address`, kích thước 4 byte (Word).

Hàm `Flash_WriteInt` ghi 1 giá trị kiểu int (16 bit) vào Flash, tương ứng 2 byte dữ liệu:
```c
void Flash_WriteInt(uint32_t address, uint16_t value) {
    // Mở khóa bộ nhớ Flash để cho phép ghi dữ liệu.
    //Nếu không mở khóa, thao tác ghi sẽ bị từ chối.
    FLASH_Unlock();
    
   //Ghi giá trị 16-bit (2 byte) vào địa chỉ cụ thể được chỉ định bởi address.
   //Địa chỉ phải được căn chỉnh (aligned) với 2 byte (0x00, 0x02, 0x04, v.v.).Nếu không, có thể xảy ra lỗi hoặc dữ liệu ghi không chính xác.
    FLASH_ProgramHalfWord(address, value);

    // Chờ cho đến khi quá trình ghi hoàn tất (kiểm tra cờ bận - BSY).
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // Khóa lại bộ nhớ Flash để bảo vệ dữ liệu tránh bị ghi đè hoặc xóa nhầm.
    FLASH_Lock();
}
```
Tương tự, hàm `Flash_WriteFloat` ghi 1 giá trị float (32 bit) vào Flash, tương ứng 4 byte dữ liệu:
```c
void Flash_WriteFloat(uint32_t address, float value) {
    // Mở khóa bộ nhớ Flash để cho phép ghi dữ liệu.
    FLASH_Unlock();

    // Khai báo mảng 4 byte (32 bit) để lưu trữ giá trị kiểu float.
    uint8_t data[4];

    // Ép kiểu con trỏ để gán giá trị float vào mảng byte.
    *(float*)data = value;

    // Ghi giá trị 32-bit (Word) vào địa chỉ cụ thể trong bộ nhớ Flash.
    FLASH_ProgramWord(address, *(uint32_t*)data);

    // Chờ cho đến khi quá trình ghi hoàn tất (kiểm tra cờ bận - BSY).
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // Khóa lại bộ nhớ Flash để bảo vệ dữ liệu tránh bị ghi đè hoặc xóa nhầm.
    FLASH_Lock();
}
```
Ở đây, giá trị float được ép kiểu qua mảng 4 byte (`uint8_t data[4]`), sau đó được truyền đi bằng hàm `FLASH_ProgramWord`.

Hàm `Flash_WriteNumByte(uint32_t address, uint8_t *data, int num)` ghi một chuỗi `num` byte từ con trỏ `data` vào Flash bắt đầu từ địa chỉ `address`:
```c
// Hàm ghi một số byte dữ liệu vào bộ nhớ Flash.
void Flash_WriteNumByte(uint32_t address, uint8_t *data, int num){	
	// Mở khóa bộ nhớ Flash để cho phép ghi dữ liệu.
	FLASH_Unlock();

	// Tạo con trỏ 16 bit để xử lý dữ liệu từng nửa từ (half-word).
	uint16_t *ptr = (uint16_t*)data;

	// Lặp qua từng cặp byte (2 byte mỗi lần) và ghi vào bộ nhớ Flash.
	for(int i=0; i<((num+1)/2); i++){
		// Ghi 16 bit (half-word) vào địa chỉ cụ thể trong Flash.
		FLASH_ProgramHalfWord(address+2*i, *ptr);
		// Tăng con trỏ để trỏ đến cặp byte tiếp theo.
		ptr++;
	}

	// Khóa lại bộ nhớ Flash sau khi hoàn thành ghi dữ liệu.
	FLASH_Lock();
}
```
Đọc dữ liệu từ Flash đơn giản hơn nhiều: chỉ cần ép kiểu con trỏ tới địa chỉ cần đọc và lấy giá trị — **không cần Unlock/Lock**, vì cơ chế LOCK chỉ khóa quyền xóa/ghi (thanh ghi CR), không ảnh hưởng tới việc đọc dữ liệu (Flash luôn đọc được trực tiếp qua bus như một vùng nhớ thông thường):
```c
// Hàm đọc một giá trị 16 bit từ bộ nhớ Flash.
uint16_t Flash_ReadInt(uint32_t address){
	// Đọc dữ liệu từ địa chỉ cụ thể và trả về giá trị dạng uint16_t.
	return *(uint16_t *) (address);
}
```
Hàm `Flash_ReadFloat` đọc 4 byte tại một địa chỉ và trả về dưới dạng giá trị float:
```c
float Flash_ReadFloat(uint32_t address){
	// Đọc dữ liệu từ địa chỉ cụ thể dưới dạng 32-bit (4 byte).
	uint32_t data = *(__IO uint32_t*)(address);

	// Ép kiểu dữ liệu 32-bit về float và trả về kết quả.
	return *(float*)(&data);
}
```
Hàm `Flash_ReadNumByte` đọc một chuỗi `num` byte bắt đầu từ địa chỉ `address`, lưu vào buffer `data`:
```c
// Hàm đọc một số byte dữ liệu từ bộ nhớ Flash.
void Flash_ReadNumByte(uint32_t address, uint8_t *data, int num) {
    for (int i = 0; i < num; i++) {
        // Đọc từng byte tại địa chỉ address + i và lưu vào buffer data.
        data[i] = *(uint8_t *)(address + i);
    }
}
```
> **Lưu ý**: bản gốc của README này lặp lại nhầm code của `Flash_WriteNumByte` cho phần "hàm đọc" (đồng thời có gọi `FLASH_Unlock()`/`FLASH_Lock()` không cần thiết, và đặt `FLASH_Lock()` sau lệnh `return` nên không bao giờ được thực thi — undefined/dead code). Đoạn code `Flash_ReadNumByte` ở trên là bản viết lại đúng chức năng đọc dữ liệu.

Tóm lại, quá trình ghi dữ liệu vào Flash gồm 2 bước: gọi `Flash_Erase` để xóa Page chứa vùng nhớ cần ghi, sau đó gọi các hàm `Flash_Write...` tương ứng để ghi dữ liệu mới. Việc đọc đơn giản hơn: chỉ cần gọi các hàm `Flash_Read...` để lấy giá trị trực tiếp từ địa chỉ Flash.

## CAN

**Controller Area Network (CAN)** là một giao thức nối tiếp hỗ trợ mạnh mẽ cho các hệ thống điều khiển thời gian thực phân tán **(Distributed Real-time Control System)**.

Giao thức này được sử dụng rộng rãi, đặc biệt trong ngành ô tô, cho phép các vi điều khiển và các thiết bị giao tiếp trực tiếp mà không cần máy tính chủ.

![](../.assets/can-bus-in-vehicle.png)

### Kiến trúc

#### 1. Bus topology

Giao thức CAN sử dụng cấu trúc **bus topology** để kết nối các thiết bị (**node**). Tất cả thiết bị được kết nối song song vào một cặp dây truyền thông chung gọi là **CAN bus**.

CAN dùng 2 dây tín hiệu chính:
- **CANH (CAN High)**: dây tín hiệu mức cao.
- **CANL (CAN Low)**: dây tín hiệu mức thấp.

Tín hiệu truyền qua bus CAN là tín hiệu **vi sai (differential signaling)**: thông tin được mã hóa dựa trên sự chênh lệch điện áp giữa 2 dây CANH và CANL, thay vì mức điện áp tuyệt đối trên một dây so với đất (ground). Điều này mang lại 2 lợi ích:
- **Chống nhiễu tốt**: nhiễu từ môi trường tác động gần như đồng đều lên cả hai dây, nên phần chênh lệch (differential) giữa chúng ít bị ảnh hưởng — bộ thu dễ dàng loại bỏ nhiễu chung (common-mode noise).
- **Truyền ổn định trên khoảng cách xa**: CAN bus có thể truyền tín hiệu ổn định ở tốc độ cao trên khoảng cách lên đến hàng trăm mét (tốc độ và khoảng cách tối đa có quan hệ nghịch với nhau — xem thêm ở phần tốc độ truyền).

#### 2. Điện trở kết thúc và trở kháng đặc trưng

Khi tín hiệu chạy qua dây cáp và gặp một sự thay đổi về trở kháng (như tại điểm cuối dây), tín hiệu sẽ bị phản xạ ngược lại. Điều này gây ra nhiễu hoặc méo tín hiệu.

Điện trở 120 ohm được đặt ở hai đầu dây để:
- Khớp với trở kháng đặc trưng của dây (120 ohm).
- Hấp thụ tín hiệu thay vì để tín hiệu phản xạ lại.

Trở kháng đặc trưng (characteristic impedance) là một thuộc tính của dây cáp, phụ thuộc vào:
- Đường kính của dây dẫn.
- Khoảng cách giữa hai dây (CANH và CANL).
- Loại vật liệu cách điện giữa hai dây.

![](../.assets/can-bus-topology-and-node.png)

Hai dây tín hiệu này thường được xoắn lại với nhau (twisted pair), giúp:
- **Giảm nhiễu từ môi trường bên ngoài**: khi dây được xoắn, mỗi đoạn của cặp dây nhận nhiễu với hướng và cường độ gần như đối xứng, làm triệt tiêu phần lớn nhiễu điện từ khi tính hiệu chênh lệch (differential).
- **Giảm nhiễu xuyên âm (crosstalk)**: việc xoắn đôi giúp phân tán nhiễu xuyên âm đều theo chiều dài cáp, tránh tích lũy tại một điểm.

#### 3. CAN Node
Mỗi node CAN cần có một MCU kết nối với một **CAN Controller**. CAN Controller được kết nối với **CAN Transceiver** thông qua một đường truyền dữ liệu nối tiếp TX và một đường nhận dữ liệu nối tiếp RX.

- **Microcontroller (MCU)**: thực thi chức năng điều khiển chính của Node — cấu hình hoạt động cho CAN Controller, đưa dữ liệu cần truyền tới CAN Controller, và lấy dữ liệu đã nhận từ CAN Controller để xử lý.
- **CAN Controller**: xử lý việc truyền/nhận dữ liệu, phát hiện lỗi, tính toán thời gian bit,... theo đúng chuẩn CAN; xuất dữ liệu số (mức logic 0/1) ra chân TX và nhận dữ liệu số qua chân RX.
- **CAN Transceiver**: chuyển đổi tín hiệu số (mức logic 0/1) trên đường TX thành tín hiệu tương tự (vi sai) trên bus CAN, và ngược lại — chuyển tín hiệu tương tự trên bus CAN (CANH, CANL) thành tín hiệu số trên đường RX.

![](../.assets/can-node-ecu.svg)

#### 4. Tín hiệu trên bus CAN
CAN Transceiver chuyển đổi qua lại giữa tín hiệu số (giao tiếp với CAN Controller) và tín hiệu tương tự vi sai (giao tiếp với bus CAN). Trong giao thức CAN:
- Mức **dominant** ("mức trội"/chiếm ưu thế) tương ứng mức logic **0**.
- Mức **recessive** ("mức lặn"/mức ẩn) tương ứng mức logic **1**.

Có 2 chuẩn tốc độ truyền CAN dựa trên mức điện áp vi sai:

**CAN High Speed** (ISO 11898-2):
- Tốc độ từ 125 kb/s đến 1 Mb/s.
- Điện áp vi sai (CANH − CANL) ở mức dominant ~2V, ở mức recessive ~0V.

![](../.assets/can-high-speed-voltage-levels.svg)

> Nguồn ảnh: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISO11898-2.svg), tác giả EE JRW, giấy phép [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

**CAN Low Speed / Fault Tolerant** (ISO 11898-3):
- Tốc độ tối đa 125 kb/s, nhưng chịu lỗi tốt hơn (vẫn hoạt động được khi một trong hai dây bị đứt hoặc chập).
- Mức dominant: CANH ~3.6V, CANL ~1.4V (điện áp vi sai ~2.2V). Mức recessive: CANH ~0V, CANL ~5V (điện áp vi sai ~−5V) — khác với CAN High Speed, nơi cả hai dây cùng ở ~2.5V khi recessive.

![](../.assets/can-low-speed-voltage-levels.svg)

> Nguồn ảnh: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISO11898-3_Waveform.svg), tác giả EE JRW, giấy phép [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Nhờ tính chất vi sai của tín hiệu trên bus CAN, khả năng miễn trừ nhiễu điện từ được đảm bảo vì cả hai dây đều bị tác động cùng lúc, cùng cường độ bởi nhiễu chung — nên khi lấy hiệu (chênh lệch) giữa 2 dây, phần nhiễu chung sẽ bị loại bỏ. Đây cũng là lý do dây CAN thường được xoắn lại để nhiễu tác động đồng đều hơn lên cả 2 dây.

#### 5. Giải quyết tranh chấp trên bus
Khi một node gửi thông điệp, thông điệp đó sẽ được phát sóng đến tất cả các node khác trên bus. Tuy nhiên, không phải tất cả các node đều xử lý thông điệp này. Mỗi node sẽ sử dụng bộ lọc để kiểm tra xem thông điệp có phù hợp với mình hay không.

Cơ chế giải quyết tranh chấp (**arbitration**) là một đặc điểm quan trọng của CAN: khi một node gửi thông điệp, thông điệp được phát tới tất cả node khác trên bus (broadcast), và mỗi node dùng bộ lọc riêng để quyết định có xử lý thông điệp đó hay không. Khi nhiều node cùng muốn gửi dữ liệu đồng thời:
- Mỗi thông điệp CAN có một ID ưu tiên. Vì bit dominant (0) luôn thắng bit recessive (1) khi 2 node cùng lúc lái tín hiệu khác nhau lên bus, node có ID **giá trị số nhỏ hơn** (nghĩa là có độ ưu tiên cao hơn) sẽ chiếm quyền truy cập bus và gửi thông điệp trước.
- Các node khác có ID lớn hơn (ưu tiên thấp hơn) phát hiện mình bị lấn (mất trọng tài) sẽ tự dừng gửi, chuyển sang chế độ nhận, và chờ lượt tiếp theo.
- Quá trình arbitration diễn ra không gây mất dữ liệu hay gián đoạn các node khác — do đó CAN được gọi là hệ thống **non-destructive arbitration** (tranh chấp không phá hủy dữ liệu).

![](../.assets/can-arbitration.png)

### Khung truyền của CAN
Chuẩn CAN định nghĩa 4 loại Frame (khung):
- **Data Frame**: dùng khi node muốn truyền dữ liệu tới các node khác.
- **Remote Frame**: dùng để yêu cầu một node khác gửi Data Frame.
- **Error Frame** và **Overload Frame**: dùng trong việc xử lý lỗi/quá tải.

#### CAN Frame
Dữ liệu CAN được truyền dưới dạng các Frame (khung). Một khung có dạng chung như sau:

![](../.assets/can-data-frame-format.png)

##### 1. Data Frame
Dùng để truyền dữ liệu, có hai dạng: **Standard Frame** (ID 11 bit) và **Extended Frame** (ID 29 bit):

![](../.assets/can-data-frame-standard-extended.png)

Một Data Frame có 7 trường:

- **Trường bắt đầu (Start of Frame - SOF):** 1 bit dominant (0), đánh dấu bắt đầu khung truyền.
- **Trường xác định quyền ưu tiên (Arbitration Field):** định dạng khác nhau giữa khung chuẩn và khung mở rộng:
	- *Khung chuẩn:* 12 bit, gồm 11 bit ID và 1 bit RTR.
	- *Khung mở rộng:* 32 bit, gồm 29 bit ID, 1 bit SRR, 1 bit IDE và 1 bit RTR.
	- **RTR (Remote Transmission Request):** phân biệt Data Frame và Remote Frame — luôn là 0 (dominant) nếu là Data Frame, luôn là 1 (recessive) nếu là Remote Frame. Nếu Data Frame và Remote Frame cùng ID được gửi đồng thời, Data Frame (RTR=0, dominant) sẽ thắng arbitration và được ưu tiên trước.
	- **SRR (Substitute Remote Request):** chỉ có ở khung mở rộng, luôn mang giá trị 1 (recessive) — thay vào vị trí bit RTR của khung chuẩn để arbitration hoạt động thống nhất giữa 2 loại khung.
- **Trường điều khiển (Control Field):** khác nhau giữa 2 loại khung:
	- Khung chuẩn: gồm IDE, r0 và DLC (Data Length Code).
	- Khung mở rộng: gồm r1, r0 và DLC.
	- Bit r0, r1 (bit dự trữ): bên gửi phải truyền ở mức dominant (0), bên nhận chấp nhận cả dominant lẫn recessive.
	- **DLC:** 4 bit, quy định số byte của trường dữ liệu — chỉ nhận giá trị từ 0 đến 8.
- **Trường dữ liệu (Data Field):** độ dài 0 đến 8 byte, theo giá trị DLC ở trường điều khiển.

![](../.assets/can-dlc-data-field.png)

- **Trường kiểm tra CRC (Cyclic Redundancy Check Field):** 16 bit, chia thành 2 phần:
	- CRC Sequence: 15 bit CRC tuần tự.
	- CRC Delimiter: 1 bit recessive, phân tách trường CRC với trường ACK.

![](../.assets/can-crc-ack-field.png)

- **Trường xác nhận (Acknowledge Field - ACK):** 2 bit, gồm:
	- ACK Slot: 1 bit — bên truyền luôn phát ở mức recessive. Nếu một hoặc nhiều node nhận được thông điệp chính xác (không lỗi, CRC khớp), node đó sẽ ghi đè bit này bằng 1 bit dominant để báo ACK cho bên truyền.
	- ACK Delimiter: 1 bit, luôn ở mức recessive. Như vậy bit ACK Slot luôn nằm giữa 2 bit recessive của CRC Delimiter và ACK Delimiter.
- **Trường kết thúc (End of Frame - EOF):** báo kết thúc 1 Data Frame hoặc Remote Frame, gồm 7 bit recessive.

##### 2. Remote Frame
- Remote Frame dùng để yêu cầu dữ liệu — yêu cầu một Data Frame từ bất kỳ node nào trên bus.
- Remote Frame có cấu trúc giống Data Frame nhưng có 2 điểm khác biệt quan trọng:
	- Được đánh dấu rõ là Remote Frame (bit RTR trong trường Arbitration ở mức recessive).
	- Không có trường dữ liệu (Data Field rỗng, dù DLC vẫn khai báo số byte dữ liệu mong muốn được phản hồi).
- Remote Frame có thể ở cả 2 định dạng: chuẩn và mở rộng.

![](../.assets/can-remote-frame-standard.png)

![](../.assets/can-remote-frame-extended.png)

##### 3. Error Frame
Error Frame là khung được tự động phát ra bởi một node CAN khi nó phát hiện lỗi trong quá trình giao tiếp. Khung này có mục đích thông báo cho các node khác trong mạng về việc phát hiện lỗi và yêu cầu quá trình truyền thông được khởi động lại. Error Frame không được người dùng gửi trực tiếp, mà phần cứng CAN sẽ tự động phát hiện và phát ra khi có lỗi.

Mỗi node CAN có 3 trạng thái lỗi, dựa trên bộ đếm lỗi nội bộ (Error Counter):
- **Error Active**: trạng thái bình thường, node có thể chủ động báo lỗi bằng cách phát 6 bit dominant (Active Error Flag), ghi đè trực tiếp lên bus.
- **Error Passive**: node đã gặp nhiều lỗi (vượt ngưỡng) nên không còn quyền chủ động chiếm bus bằng bit dominant để báo lỗi — nó chỉ phát 6 bit **recessive** (Passive Error Flag), gần như không ảnh hưởng đến node khác trừ khi bus đang rảnh.
- **Bus Off**: node rơi vào trạng thái này khi số lượng lỗi tích lũy vượt ngưỡng cao hơn nữa — node bị ngắt kết nối hoàn toàn khỏi bus.

Cấu trúc của Error Frame:
- **Error Flag**: 6 bit — dominant nếu node đang ở trạng thái Active, hoặc recessive nếu node đang ở trạng thái Passive.
- **Error Delimiter**: 8 bit recessive, để phân tách Error Frame với các khung khác.

![](../.assets/can-error-frame.png)

Error Frame xảy ra khi một node phát hiện một trong các lỗi sau trong quá trình truyền dữ liệu:
- Bit Error: Xảy ra khi một node phát hiện bit truyền ra không giống với bit nhận được.
- CRC Error: Xảy ra khi có lỗi trong quá trình kiểm tra mã CRC.
- ACK Error: Xảy ra khi node không nhận được tín hiệu ACK từ các node khác.
- Form Error: Xảy ra khi một trường trong khung không tuân theo định dạng đúng của giao thức CAN.
- Stuff Error: Xảy ra khi có nhiều hơn 5 bit giống nhau liên tiếp trong một khung (CAN sử dụng Bit stuffing để tránh điều này).
Khi bất kỳ lỗi nào được phát hiện, node phát ra Error Frame và các node khác trên mạng CAN sẽ tạm dừng quá trình giao tiếp và xử lý lại khung.

##### 4. Overload Frame
Overload Frame là khung đặc biệt dùng để trì hoãn việc truyền dữ liệu khi một node cần thêm thời gian xử lý. Khung này không chứa dữ liệu, chỉ báo hiệu rằng node đang quá tải và cần thời gian trước khi tiếp tục giao tiếp — giúp ngăn các khung khác được gửi quá nhanh, cho node quá tải kịp xử lý các khung trước đó.

Overload Frame không do người dùng chủ động phát ra, mà được phần cứng CAN tự động tạo khi cần, ví dụ khi:
- Buffer FIFO của node nhận đã đầy và cần thêm thời gian xử lý dữ liệu đã nhận.
- Node cần hoàn tất một xử lý nội bộ trước khi nhận thêm khung dữ liệu mới.

Cấu trúc của Overload Frame:
- **Overload Flag**: 6 bit dominant, báo hiệu trạng thái quá tải.
- **Overload Delimiter**: 8 bit recessive, phân tách Overload Frame với các khung khác.

![](../.assets/can-overload-frame.png)

### Tốc độ truyền và giới hạn vật lý của CAN
CAN được thiết kế để hoạt động hiệu quả trong hệ thống nhúng, với khả năng truyền dữ liệu tin cậy và độ trễ thấp. Các yếu tố ảnh hưởng chính đến hiệu suất mạng CAN: tốc độ truyền (baud rate), chiều dài bus, và điện trở kết cuối (termination resistor) — các yếu tố này liên quan chặt chẽ với nhau.

#### 1. Tốc độ baud của CAN
Tốc độ baud là tốc độ truyền dữ liệu trên bus CAN, thường được đo bằng kbps (kilobits per second) hoặc Mbps (megabits per second). Tốc độ baud quyết định tốc độ truyền thông giữa các thiết bị trên mạng và phụ thuộc vào khả năng xử lý của hệ thống cũng như chiều dài của bus.

Mạng CAN hỗ trợ dải tốc độ baud từ 10 kbps đến 1 Mbps.
- 10 kbps: Tốc độ thấp nhất, thường được sử dụng cho các hệ thống có yêu cầu truyền thông chậm, nhưng cần truyền xa.
- 1 Mbps: Tốc độ cao nhất, thường được sử dụng trong các ứng dụng yêu cầu truyền thông nhanh, chẳng hạn như trong hệ thống ô tô hoặc robot.

Ảnh hưởng của tốc độ baud:
- Chiều dài tối đa của bus: Tốc độ truyền càng cao, chiều dài tối đa của bus càng ngắn do ảnh hưởng của thời gian lan truyền tín hiệu trên bus. Điều này có nghĩa là khi cần truyền dữ liệu với tốc độ cao, hệ thống phải chấp nhận giảm chiều dài của bus để đảm bảo tín hiệu truyền chính xác và đồng bộ.
- Độ trễ: Tốc độ baud càng cao, độ trễ của việc truyền thông tin trên mạng càng giảm, giúp cải thiện khả năng đáp ứng của hệ thống.

#### 2. Chiều dài tối đa của bus trong CAN
Chiều dài của bus trong mạng CAN bị giới hạn bởi tốc độ baud và chất lượng của dây dẫn (bus). Sự kết hợp giữa tốc độ truyền và chiều dài của bus quyết định khả năng truyền tín hiệu đúng cách và độ tin cậy của mạng.
- Tốc độ truyền càng cao, chiều dài bus càng ngắn: Điều này do thời gian lan truyền tín hiệu trên dây dẫn cần phải nhỏ hơn một khoảng thời gian nhất định để đảm bảo tất cả các node trên bus có thể nhận được tín hiệu đồng bộ.
- Khi tốc độ baud tăng lên, thời gian bit ngắn lại, nghĩa là tín hiệu phải đến các node nhận nhanh hơn. Do đó, chiều dài tối đa của bus phải giảm để đảm bảo thời gian lan truyền tín hiệu phù hợp với tốc độ baud.

### Quá trình cấu hình và thiết lập CAN

#### 1. Thiết lập tốc độ baud trong CAN
Tốc độ baud (baud rate) là tốc độ truyền dữ liệu trên bus CAN, được tính bằng số bit truyền trên giây (bps - bit per second). Việc thiết lập tốc độ baud chính xác là một bước quan trọng vì nó ảnh hưởng trực tiếp đến khả năng truyền dữ liệu và chiều dài của bus.

![](../.assets/can-bit-segments.png)

**Thời gian mẫu (Sample Point)**:
- Thời gian mẫu là thời điểm mà tín hiệu trên bus CAN được đọc để xác định giá trị của một bit (dominant hoặc recessive). Mẫu thường được lấy ở vị trí cuối mỗi bit để đảm bảo tín hiệu đã ổn định.
- Vị trí của điểm mẫu (sample point) được tính toán dựa trên tỷ lệ phần trăm trong một khoảng thời gian bit. Điểm mẫu lý tưởng thường nằm ở khoảng 75% đến 90% thời gian của một bit.
**Bộ chia thời gian (Time Segment)**: là một thành phần quan trọng để đồng bộ hóa và điều chỉnh thời gian truyền thông giữa các node trên bus CAN. Một bit trong mạng CAN được chia thành các phân đoạn thời gian (time segment), bao gồm:
- **Sync Segment**: là đoạn đầu tiên của mỗi bit và có độ dài cố định là 1 time quanta (TQ). Đoạn này giúp đồng bộ hóa tất cả các node trên bus. Nó đảm bảo rằng tất cả các node đều nhận biết sự bắt đầu của một bit tại cùng một thời điểm. Node nhận sẽ phát hiện ra cạnh thay đổi (rising edge hoặc falling edge) của tín hiệu CAN tại đoạn này để điều chỉnh thời gian của chính nó, đảm bảo đồng bộ với các node khác trên bus.
- **Propagation Segment**: Đoạn này bù đắp thời gian cần thiết để tín hiệu lan truyền qua bus CAN từ node gửi đến node nhận. Tín hiệu cần thời gian để di chuyển từ một node đến một node khác, và thời gian này phụ thuộc vào chiều dài của bus và tốc độ truyền. Propagation Segment được cấu hình sao cho nó bao gồm độ trễ lan truyền và thời gian trễ xử lý của cả phần cứng CAN.
- Phase Segment 1 (PS1) và Phase Segment 2 (PS2): Hai phân đoạn này được sử dụng để đồng bộ hóa tín hiệu và bù đắp cho các sai lệch về thời gian hoặc độ trễ nhỏ trong quá trình truyền.
    - PS1 là đoạn thời gian trước điểm lấy mẫu. Đoạn này cho phép node điều chỉnh thời gian đọc tín hiệu để đồng bộ với tín hiệu thực tế trên bus.
    - PS2 là đoạn thời gian sau điểm lấy mẫu. Nó có thể được kéo dài hoặc thu ngắn để bù trừ sự sai lệch nhỏ giữa các node, giữ cho tất cả node đồng bộ với nhau. Đây là đoạn để kết thúc 1 bit.
    - Cả PS1 và PS2 đều có thể được điều chỉnh linh hoạt tùy thuộc vào sự thay đổi thời gian cần thiết để đảm bảo việc lấy mẫu tín hiệu một cách chính xác.
![](../.assets/can-bit-time-quanta.png)

#### 2. Bộ lọc CAN
Trong CAN, các node có thể nhận rất nhiều thông điệp, nhưng không phải tất cả thông điệp đều liên quan đến tất cả các node. Bộ lọc CAN cho phép các node lựa chọn và chỉ nhận những thông điệp cần thiết, dựa trên ID của thông điệp hoặc các tiêu chí khác.

Vai trò của bộ lọc CAN:
- Lựa chọn thông điệp: Bộ lọc CAN giúp các node lọc ra những thông điệp cần thiết và bỏ qua những thông điệp không liên quan. Điều này giúp giảm tải cho vi điều khiển, vì nó chỉ xử lý những dữ liệu mà nó cần.
- Giảm băng thông: Bằng cách chỉ nhận những thông điệp có ID cụ thể, node có thể giảm khối lượng dữ liệu cần xử lý, giúp mạng hoạt động hiệu quả hơn.

Bộ lọc CAN hoạt động dựa trên hai thành phần chính:
- **Mask (Mặt nạ)**: Quy định những bit nào trong ID của thông điệp cần được kiểm tra.
- **Filter (Bộ lọc)**: Được dùng để so sánh các bit của ID thông điệp với giá trị quy định trong bộ lọc. Nếu các bit này khớp với mask, thông điệp sẽ được chấp nhận và xử lý.
**Mask:** một dãy bit — bit giá trị 1 nghĩa là bit ID tương ứng cần được kiểm tra, bit giá trị 0 nghĩa là bỏ qua (không quan tâm). Mask giúp xác định phạm vi ID mà node quan tâm.

**Filter:** giá trị mà các bit ID (được Mask cho phép kiểm tra) phải khớp với. Nếu ID thông điệp khớp với Filter tại các vị trí bit mà Mask cho kiểm tra, thông điệp được chấp nhận; nếu không khớp, thông điệp bị bỏ qua.

### CAN trên STM32F103

#### 1. Cấu hình Clock cho ngoại vi
Trước tiên, cần kích hoạt clock cho CAN1 và các chân GPIO cần thiết (PA11 và PA12 trên STM32F103):
```c
void CAN_Clock_Configuration()
{
	/* Active Clock for CAN1 and GPIOA */
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_CAN1,ENABLE);
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
}
```
#### 2. Cấu hình GPIO cho CAN
Sau khi kích hoạt clock cho CAN1 và GPIOA, bước tiếp theo là cấu hình các chân GPIO (PA11 và PA12) để sử dụng cho giao tiếp CAN. Cụ thể, PA11 sẽ được sử dụng cho CAN_RX (nhận dữ liệu) và PA12 cho CAN_TX (truyền dữ liệu).
```C
void CAN_GPIO_Configuration(void) 
	{
    GPIO_InitTypeDef GPIO_InitStructure;

    // configure PA11 (CAN RX) is Input Pull-up
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_11;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    // configure PA12 (CAN TX) is Alternate Function Push-Pull
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_12;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);
}
```
- `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;` cấu hình PA11 là đầu vào với chế độ Pull-up (tức là khi không có tín hiệu CAN, chân này sẽ ở trạng thái cao).
- `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;` cấu hình PA12 là chân Alternate Function Push-Pull, cho phép truyền tín hiệu CAN từ vi điều khiển ra ngoài.

#### 3. Cấu hình CAN
```c
void CAN_Config()
{
	CAN_InitTypeDef CAN_InitStructure;
	
	CAN_InitStructure.CAN_TTCM = DISABLE; /**< Time Trigger Communication Mode */
	CAN_InitStructure.CAN_ABOM = ENABLE; /**< Automatic Bus-Off Management */
	CAN_InitStructure.CAN_AWUM = ENABLE; /**< Automatic Wake-up Mode */
	CAN_InitStructure.CAN_NART = DISABLE; /**< No Automatic Retransmisstion */
	CAN_InitStructure.CAN_RFLM = DISABLE; /**< Receive FIFO Locked Mode */
	CAN_InitStructure.CAN_TXFP = DISABLE; /**< Transmit FIFO Priority */
	CAN_InitStructure.CAN_Mode = CAN_Mode_Normal; /**< CAN mode : Normal */
	
	// Configure Bit timing
	CAN_InitStructure.CAN_SJW = CAN_SJW_1tq; /**< Synchronization Jump Width = 1 time quanta */
	CAN_InitStructure.CAN_BS1 = CAN_BS1_11tq; /**< Bit segment 1 = 11 time quanta */
	CAN_InitStructure.CAN_BS2 = CAN_BS2_3tq; /**< Bit segment 2 = 3 time quanta */
	CAN_InitStructure.CAN_Prescaler = 6;	/**< 36MHz / 6 = 6MHz -> 6MHz / (1 + 11 + 3) = 400 kbit/s */
	/***************************************
	* Bit Rate = Can_Clock / (Prescaler * (Synchronization Segment + BS1 + BS2)) (bit per second)
	*	Bit Time = (Prescaler * (Synchronization Segment + BS1 + BS2)) / CAN_Clock	(uS)
	************************************* */
	CAN_Init(CAN1,&CAN_InitStructure);
}
```
**Cấu hình các chế độ CAN**:
- `CAN_TTCM = DISABLE;`: Tắt chế độ Time Trigger Communication Mode (Chế độ truyền thông theo thời gian).
- `CAN_ABOM = ENABLE;`: Bật chế độ tự động quản lý Bus-Off. Điều này giúp tự động khôi phục trạng thái CAN khi vi điều khiển bị "bus-off" (không thể truyền dữ liệu).
- `CAN_AWUM = ENABLE;`: Bật chế độ tự động Wake-up Mode. Khi hệ thống CAN bị tắt, chế độ này sẽ tự động kích hoạt lại CAN khi có tín hiệu.
- `CAN_NART = DISABLE;`: Không tắt chế độ tự động retransmission (NART = No Automatic Retransmission), tức là tính năng truyền lại **vẫn được bật**. Nếu truyền dữ liệu không thành công, dữ liệu sẽ được truyền lại tự động.
- `CAN_RFLM = DISABLE;`: Tắt chế độ Receive FIFO Locked. Chế độ này sẽ làm khóa FIFO khi không còn không gian trong bộ đệm.
- `CAN_TXFP = DISABLE;`: Tắt chế độ ưu tiên FIFO trong việc truyền dữ liệu.
- `CAN_Mode = CAN_Mode_Normal;`: Chế độ CAN bình thường, cho phép truyền và nhận dữ liệu trong mạng CAN

**Cấu hình Bit Timing**:
- `CAN_SJW = CAN_SJW_1tq;`: Đặt độ rộng đồng bộ (Synchronization Jump Width) bằng 1 time quantum (tq). Đây là độ rộng của bước nhảy trong quá trình đồng bộ.
- `CAN_BS1 = CAN_BS1_11tq;`: Đặt độ rộng của Bit Segment 1 là 11 time quanta (tq). Segment này gồm Propagation Segment và Phase Segment 1, nằm trước điểm lấy mẫu.
- `CAN_BS2 = CAN_BS2_3tq;`: Đặt độ rộng của Bit Segment 2 là 3 time quanta (tq). Segment này là Phase Segment 2, nằm sau điểm lấy mẫu. Với cấu hình này, điểm lấy mẫu ở (1 + 11) / (1 + 11 + 3) = 80% thời gian bit.
- `CAN_Prescaler = 6;`: bộ chia tần số được đặt là 6 — baud rate của CAN được tính từ tần số clock CAN chia cho giá trị prescaler và tổng số time quanta mỗi bit (xem công thức dưới).

**Tính toán tốc độ truyền (Bit Rate):**

```
Bit Rate = Can_Clock / (Prescaler * (Sync Segment + BS1 + BS2))     (bit/s)
Bit Time = (Prescaler * (Sync Segment + BS1 + BS2)) / Can_Clock     (giây)
```
*(Sync Segment luôn bằng 1 time quantum; lưu ý dấu ngoặc — Prescaler nhân với tổng số time quanta trước khi chia Can_Clock, không tính riêng lẻ theo thứ tự trái-phải.)*

#### 4. Cấu hình bộ lọc cho CAN
```C
void CAN_FilterConfiguration(void) {
    CAN_FilterInitTypeDef CAN_FilterInitStructure;

    CAN_FilterInitStructure.CAN_FilterNumber = 0;  // Số bộ lọc (Filter Number)
    CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdMask;  // Chế độ lọc: Lọc theo ID Mask
    CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_32bit;  // Quy mô bộ lọc: 32 bit
    CAN_FilterInitStructure.CAN_FilterIdHigh = 0x321 << 5;  // ID chuẩn 0x321 (chuyển sang 11 bit)
    CAN_FilterInitStructure.CAN_FilterIdLow = 0x0000;
    CAN_FilterInitStructure.CAN_FilterMaskIdHigh = 0xFFE0;  // Mặt nạ so khớp với 11 bit của ID
    CAN_FilterInitStructure.CAN_FilterMaskIdLow = 0x0000;
    CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_FIFO0;  // Đẩy vào FIFO0
    CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;  // Bật bộ lọc

    CAN_FilterInit(&CAN_FilterInitStructure);  // Khởi tạo bộ lọc CAN
}
```
- **`CAN_FilterNumber = 0`**: bộ lọc số 0 (bộ lọc đầu tiên trong danh sách).
- **`CAN_FilterMode = CAN_FilterMode_IdMask`**: lọc theo ID kết hợp Mask (ID Mask mode).
- **`CAN_FilterScale = CAN_FilterScale_32bit`**: dùng bộ lọc 32-bit, cho phép lọc cả ID chuẩn (11 bit) và ID mở rộng (29 bit).
- **`CAN_FilterIdHigh = 0x321 << 5`**: ID chuẩn 0x321. Vì thanh ghi bộ lọc 32-bit đặt ID chuẩn ở 11 bit cao nhất (bit 31-21), ID phải được dịch trái 5 bit để nằm đúng vị trí.
- **`CAN_FilterIdLow = 0x0000`**: phần thấp của bộ lọc (không dùng khi chỉ lọc theo ID chuẩn).
- **`CAN_FilterMaskIdHigh = 0xFFE0`**: mặt nạ khớp đúng toàn bộ 11 bit ID chuẩn (0xFFE0 = 11 bit `1` liên tiếp ở vị trí bit 31-21) — nghĩa là ID nhận được phải khớp chính xác với 0x321.
- **`CAN_FilterMaskIdLow = 0x0000`**: phần thấp của mặt nạ.
- **`CAN_FilterFIFOAssignment = CAN_FIFO0`**: thông điệp khớp bộ lọc sẽ được đẩy vào FIFO0.
- **`CAN_FilterActivation = ENABLE`**: bật bộ lọc này.

#### 5. Hàm truyền CAN
```C
void CAN_TransmitData(uint8_t* data, uint8_t length) {
    CanTxMsg TxMessage;

    // Cấu hình ID chuẩn (Standard ID)
    TxMessage.StdId = 0x321;  

    // Cấu hình loại yêu cầu: Dữ liệu (Data frame)
    TxMessage.RTR = CAN_RTR_DATA;  

    // Cấu hình kiểu ID: ID chuẩn (Standard)
    TxMessage.IDE = CAN_ID_STD;  

    // Cấu hình chiều dài dữ liệu (Data Length Code)
    TxMessage.DLC = length; 

    // Gán dữ liệu vào thông điệp CAN
    for (int i = 0; i < length; i++) {
        TxMessage.Data[i] = data[i];
    }

    // Truyền thông điệp CAN
    uint8_t mailbox = CAN_Transmit(CAN1, &TxMessage); 

    // Đợi cho đến khi việc truyền hoàn tất
    while (CAN_TransmitStatus(CAN1, mailbox) != CAN_TxStatus_Ok);
}
```
Giải thích cấu hình thông điệp CAN (`CanTxMsg TxMessage`):
- **`TxMessage.StdId = 0x321`**: ID chuẩn của thông điệp gửi đi.
- **`TxMessage.RTR = CAN_RTR_DATA`**: chỉ định đây là Data Frame (khác với `CAN_RTR_REMOTE` dùng cho Remote Frame).
- **`TxMessage.IDE = CAN_ID_STD`**: dùng ID chuẩn (Standard, 11 bit) — STM32 hỗ trợ cả ID chuẩn và ID mở rộng (`CAN_ID_EXT`, 29 bit).
- **`TxMessage.DLC = length`**: chiều dài dữ liệu (Data Length Code), tối đa 8 byte.
- Dữ liệu từ mảng `data` được sao chép vào `TxMessage.Data[]` qua vòng lặp `for`.
- **`CAN_Transmit(CAN1, &TxMessage)`**: gửi thông điệp đi qua một trong các "mailbox" (ô nhớ đệm truyền của phần cứng CAN), trả về chỉ số mailbox đã dùng để có thể kiểm tra trạng thái sau đó.
- **`while (CAN_TransmitStatus(CAN1, mailbox) != CAN_TxStatus_Ok)`**: chờ đến khi mailbox báo truyền thành công.

#### 6. Hàm nhận CAN

Hàm này chờ đợi một thông điệp CAN có sẵn trong bộ đệm FIFO của CAN, sau đó nhận thông điệp đó (`CAN_Receive` tự giải phóng FIFO để nhận các thông điệp mới) và lưu trữ dữ liệu từ thông điệp vào bộ đệm.

```C
void CAN_ReceiveData(uint8_t* data)
{
    while(CAN_MessagePending(CAN1, CAN_FIFO0) < 1); 
    CanRxMsg RxMessage;
    
    CAN_Receive(CAN1, CAN_FIFO0, &RxMessage);  
    
    for(int i = 0; i < RxMessage.DLC; i++) {
        data[i] = RxMessage.Data[i];  
    }
}
```
- **`while(CAN_MessagePending(CAN1, CAN_FIFO0) < 1);`**: `CAN_MessagePending` trả về số thông điệp đang chờ trong FIFO0. Nếu chưa có thông điệp nào (< 1), vòng lặp `while` sẽ giữ chương trình chờ ở đây cho đến khi có ít nhất 1 thông điệp mới.
- **`CanRxMsg RxMessage;`**: khai báo biến `RxMessage` để chứa thông tin thông điệp nhận được (dữ liệu, độ dài, ID,...).
- **`CAN_Receive(CAN1, CAN_FIFO0, &RxMessage);`**: nhận thông điệp từ FIFO0 của CAN1, lưu toàn bộ thông tin vào `RxMessage`, rồi tự giải phóng FIFO0 để có thể nhận thông điệp mới.
- **`for (int i = 0; i < RxMessage.DLC; i++) { data[i] = RxMessage.Data[i]; }`**: sao chép `RxMessage.DLC` byte dữ liệu từ `RxMessage.Data` vào buffer `data` được truyền vào hàm.
- Không gọi thêm `CAN_FIFORelease()` sau `CAN_Receive()`: hàm này của SPL đã tự giải phóng FIFO, gọi lần nữa có thể làm mất thông điệp kế tiếp đang chờ.

## LIN
**LIN (Local Interconnect Network)** ra đời nhằm giảm độ phức tạp và chi phí truyền thông giữa các thiết bị điện tử đơn giản trong xe.

LIN thường dùng cho các chức năng không liên quan an toàn (non-safety-critical) của xe, như điều khiển cửa sổ điện, đèn, gương chỉnh điện, điều hòa không khí,...

![alt image](../.assets/lin-bus-network.webp)

Đặc điểm chính:
- Mô hình **Master - Slave**: chỉ có 1 Master trên mỗi bus LIN, có thể có nhiều Slave.
- Node Slave chỉ phản hồi khi được Master yêu cầu (không tự chủ động gửi).
- Master tuần tự "quét" (poll) yêu cầu đến từng Slave theo lịch trình (schedule table) để thu thập dữ liệu.
- Trong kiến trúc xe, Master LIN thường là một node gateway, có thể tổng hợp dữ liệu từ Slave để đưa lên bus CAN, kết nối với các mạng LIN/CAN khác.
- LIN dùng chuẩn truyền UART (không đồng bộ) làm nền tảng vật lý: khung truyền gồm 1 bit start, 8 bit data, không hoặc có bit parity, và 1 bit stop.

### Cấu trúc khung LIN
![alt image](../.assets/lin-frame-structure.png)

##### 1. Break Field (Trường Break)
Phần đầu tiên của khung truyền LIN: một chuỗi bit 0 dài hơn 1 ký tự UART thông thường (tối thiểu 13 bit thời gian bit danh định). Đây là tín hiệu báo cho các Slave biết một khung truyền mới sắp bắt đầu, giúp đồng bộ lại trạng thái nhận dữ liệu của chúng — vì LIN truyền không đồng bộ, Break Field đóng vai trò quan trọng trong việc đồng bộ hóa các node trên bus. Khi Master phát Break, mọi Slave dừng hoạt động hiện tại và chuẩn bị nhận dữ liệu mới; thời gian Break dài hơn 1 ký tự chuẩn để đảm bảo mọi Slave nhận diện được tín hiệu này.

##### 2. Sync Field (Trường đồng bộ)
Byte thứ hai của khung, luôn có giá trị cố định `0x55` (`01010101` nhị phân). Slave dùng byte này làm mẫu chuẩn để tự hiệu chỉnh (đo và điều chỉnh) tốc độ baud của mình cho khớp với Master — vì LIN dựa trên UART không đồng bộ, các node cần tự đồng bộ tốc độ truyền với nhau. Giá trị `0x55` được chọn vì có dạng bit xen kẽ 0/1 đều nhau, giúp Slave dễ đo chính xác độ rộng 1 bit và phát hiện sai lệch tốc độ.

##### 3. Identifier Field (Trường định danh - ID)
Chứa thông tin về loại khung và xác định Slave nào cần phản hồi. Gồm 6 bit ID và 2 bit parity:
- **6 bit ID** (bit 0-5): xác định loại thông điệp/hành động, cho phép tối đa 64 ID khác nhau.
- **2 bit Parity** (bit 6-7): dùng để phát hiện lỗi đơn bit khi truyền ID, tính theo công thức:
	- `P0 = ID0 ⊕ ID1 ⊕ ID2 ⊕ ID4`
	- `P1 = ¬(ID1 ⊕ ID3 ⊕ ID4 ⊕ ID5)` (lấy đảo/NOT của kết quả XOR)

##### 4. Data Field (Trường dữ liệu)
Chứa nội dung dữ liệu chính (lệnh điều khiển, trạng thái thiết bị, dữ liệu cảm biến,...), độ dài từ 2 đến 8 byte tùy loại thông điệp — LIN cho phép tối đa 8 byte/khung, nhưng khung 2 hoặc 4 byte cũng phổ biến trong các hệ thống đơn giản.

##### 5. Checksum Field (Trường kiểm tra tổng)
Byte cuối cùng của khung, dùng để phát hiện lỗi truyền dữ liệu, đảm bảo dữ liệu không bị thay đổi trong quá trình truyền. LIN có 2 loại checksum:

**Classic Checksum:**
- Dùng cho các khung LIN 1.x, tính toán chỉ dựa trên các byte trong trường Data (không tính byte ID).
- Giá trị checksum là phần bù (one's complement) của tổng các byte dữ liệu (cộng có carry vòng — end-around carry).

**Enhanced Checksum:**
- Dùng trong LIN 2.x, tính toán trên cả byte ID và các byte dữ liệu.
- Cách tính tương tự Classic Checksum (tổng rồi lấy phần bù), nhưng bao gồm cả byte ID nên phát hiện lỗi tốt hơn khi ID đóng vai trò quan trọng trong việc xác định loại thông điệp.

### Quá trình truyền thông
1. Master gửi **Header** (gồm Break + Sync + Identifier Field) tới tất cả Slave trên bus.
2. Mỗi Slave kiểm tra ID trong Header có khớp với mình không:
   - Nếu Master yêu cầu đọc dữ liệu (ID ứng với hành động gửi) và ID khớp, Slave tương ứng gửi **Response** (Data Field + Checksum) trả lời Master.
   - Nếu Master muốn ghi dữ liệu, Master tự gửi tiếp Response (Data + Checksum) ngay sau Header; Slave có ID khớp sẽ đọc và xử lý dữ liệu này, các Slave khác bỏ qua.

## AUTOSAR

**AUTOSAR (AUTomotive Open System ARchitecture)** là tiêu chuẩn quốc tế về kiến trúc phần mềm cho các hệ thống điện tử trong ô tô, ra đời nhằm chuẩn hóa kiến trúc phần mềm cho các ECU (Electronic Control Unit) nhúng trong xe — giúp phần mềm ứng dụng có thể tái sử dụng và độc lập với phần cứng/nhà cung cấp cụ thể.

![alt text](../.assets/autosar-layered-architecture.jpg)

Kiến trúc AUTOSAR Classic gồm các lớp chính, từ trên xuống:
- **Application Layer**: lớp trên cùng, chứa các khối phần mềm ứng dụng gọi là **Software Component (SWC)**, mỗi SWC ứng với một tính năng mà ECU cần hỗ trợ (ví dụ: điều khiển cửa sổ điện, đo nhiệt độ có thể là các SWC riêng biệt). Việc phân chia SWC không bị quy chuẩn cứng, mà tùy vào thiết kế của người phát triển hệ thống.
- **AUTOSAR RTE (Runtime Environment)**: lớp trung gian quan trọng, cung cấp giao tiếp giữa các SWC với nhau và giữa SWC với các ECU khác. Application Layer giao tiếp với các lớp bên dưới thông qua RTE qua các cổng (port).
- **Services Layer**: cung cấp các dịch vụ hệ thống cho lớp ứng dụng sử dụng, ví dụ: System Services, Memory Services, Crypto Services, Communication Services, Off-board Communication Services.
- **ECU Abstraction Layer**: cung cấp lớp trừu tượng hóa liên quan đến ECU, gồm các lớp con như I/O Hardware Abstraction, On-board Device Abstraction, Memory Hardware Abstraction, Crypto Hardware Abstraction,... giúp phần mềm ứng dụng độc lập với phần cứng cụ thể.
- **MCAL (Microcontroller Abstraction Layer)**: lớp thấp nhất, chứa các driver để các lớp trên giao tiếp trực tiếp với phần cứng của vi điều khiển (GPIO, ADC, PWM, Timer,...).

![alt image](../.assets/autosar-classic-platform-layers.png)

### 1. SWC (Software Component)
Là các khối phần mềm ứng dụng, đại diện cho một chức năng cụ thể trong hệ thống. Các SWC là thành phần độc lập, giao tiếp với nhau và với các thành phần khác thông qua RTE.
- Mỗi SWC thực hiện một chức năng cụ thể trong hệ thống ECU.
- Người phát triển SWC chỉ cần quan tâm đến logic xử lý, không cần quan tâm đến chi tiết phần cứng bên dưới.

### 2. RTE (Runtime Environment)
RTE là lớp trung gian, đảm nhiệm truyền thông giữa các SWC và giữa SWC với BSW. RTE đảm bảo các SWC giao tiếp với nhau một cách trong suốt (transparent), không cần biết cơ chế truyền thông thực tế bên dưới. RTE có 2 chức năng chính:
- Là lớp trung gian giúp các SWC giao tiếp với nhau và với BSW.
- Quản lý lịch trình (scheduling) và điều phối việc gọi các hàm xử lý của từng SWC.

### 3. BSW (Basic Software)
BSW là lớp phần mềm nền tảng, hỗ trợ phần mềm ứng dụng (SWC) hoạt động trên phần cứng. BSW cung cấp các dịch vụ cơ bản: quản lý phần cứng, giao tiếp, chẩn đoán, và các dịch vụ hệ thống khác — bao gồm 3 nhóm lớp chính (tương ứng với các lớp đã nêu ở kiến trúc tổng quan phía trên):
- **Services Layer**: cung cấp các dịch vụ hệ thống, tiện ích và quản lý cần thiết để hỗ trợ lớp ứng dụng và các lớp BSW khác.
- **ECU Abstraction Layer**: cung cấp giao diện trừu tượng cho các thiết bị ngoại vi và phần cứng cụ thể của ECU (ví dụ các cảm biến ECU sử dụng), tách biệt phần mềm ứng dụng khỏi chi tiết phần cứng.
- **MCAL (Microcontroller Abstraction Layer)**: cung cấp giao diện trừu tượng để tương tác trực tiếp với phần cứng vi điều khiển như GPIO, ADC, PWM,...
