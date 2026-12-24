# Essential Embedded System Knowledge in the Automotive Industry

![MCU: STM32F103](https://img.shields.io/badge/MCU-STM32F103-03234B?logo=stmicroelectronics&logoColor=white) ![Core: ARM Cortex-M3](https://img.shields.io/badge/Core-ARM%20Cortex--M3-0091BD?logo=arm&logoColor=white) ![Language: C](https://img.shields.io/badge/Language-C-A8B9CC?logo=c&logoColor=white) ![IDE: STM32CubeIDE](https://img.shields.io/badge/IDE-STM32CubeIDE-1D6FB8?logo=stmicroelectronics&logoColor=white) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](../LICENSE)

[Tiếng Việt](../README.md) | **English** | [中文](README_cn.md)

A summary of the fundamentals of embedded programming on the STM32F103 (a popular family in automotive embedded work): interrupts, Timers, communication protocols (SPI/UART/I2C/CAN/LIN), ADC, DMA, Flash memory and the AUTOSAR architecture. The code examples use the STM32 SPL (Standard Peripheral Library).

<img src="../.assets/readme-banner.png" alt="image alt">

## Table of Contents
1. [Interrupts and Timers](#1-interrupts)
2. [Basic Communication Protocol Theory](#basic-communication-protocol-theory)
3. [SPI Software & SPI Hardware](#spi-software--spi-hardware)
4. [I2C Software & I2C Hardware](#i2c-software--i2c-hardware)
5. [UART Software & UART Hardware](#uart-software--uart-hardware)
6. [External, Timer and Communication Interrupts](#external-timer-and-communication-interrupts-configuration-details)
7. [ADC - Analog Digital Converter](#adc---analog-digital-converter)
8. [DMA - Direct Memory Access](#dma---direct-memory-access)
9. [Flash Memory](#flash-memory)
10. [CAN](#can)
11. [LIN](#lin)
12. [AUTOSAR](#autosar)

---

## 1. Interrupts

### 1.1 Concept
An interrupt is an urgent event occurring inside or outside the microcontroller that requires the CPU to pause the main program and execute an Interrupt Service Routine (ISR), then return and continue the main program from exactly where it stopped.

### 1.2 Common Interrupt Types
- **Reset interrupt**: occurs when the microcontroller is powered on or reset, sending the program to its starting address (Reset_Handler).
- **External Interrupt (EXTI)**: occurs when the voltage changes on a GPIO pin configured as an interrupt input. Trigger types include: low level (Low), high level (High), rising edge (Rising) and falling edge (Falling).
- **Timer interrupt**: occurs when the value in the Timer's counter register overflows. After each overflow, the interrupt flag must be cleared so that the Timer can generate the next interrupt.
- **Communication interrupt**: occurs on data transmit/receive events between the MCU and other devices, commonly seen with protocols such as UART, SPI and I2C.

### 1.3 Interrupt Service Routine (ISR)
Each interrupt has its own ISR address in memory, called an **interrupt vector**. When an interrupt occurs, the CPU automatically saves the current PC (Program Counter) value to the Stack, jumps to the corresponding interrupt vector address to execute the ISR, then restores the PC once the ISR completes.

With nested interrupts (an interrupt occurring while another ISR is executing): if the new interrupt has a higher priority, the CPU pauses the current ISR (saving the PC and related registers to the Stack) and jumps to the higher-priority interrupt; when the higher-priority ISR completes, the PC is restored so the previously interrupted ISR can continue, following the stack (LIFO) mechanism.

### 1.4 Interrupt Priority
Interrupts have different priorities, which determine which one is executed first when several occur at the same time. On STM32 (NVIC interrupt controller), **the lower the priority number, the higher the priority** (0 is the highest priority).

## 2. Timer

### 2.1 Concept
A Timer is a digital logic circuit used to count clock cycles. It can operate in internal counting mode (clocked from the MCU's internal bus) or external counting mode (clocked from an external signal).

The STM32F1 integrates several Timers (e.g. TIM1...TIM4 on the STM32F103), which can be used to generate periodic interrupts, measure time, generate PWM, count external pulses (Encoder mode), etc.

### 2.2 Timer Configuration (STD - SPL Library)
The Timer configuration parameters are organized in the `TIM_TimeBaseInitTypeDef` struct:
- **TIM_Prescaler**: divides the clock frequency before it is fed into the Timer's counter.
- **TIM_Period**: the maximum value of the counter (Auto-Reload Register); when the counter reaches this value it overflows back to 0 and generates an update event (an interrupt, if enabled).
- **TIM_ClockDivision**: the clock division factor used for the Timer's digital filters.
- **TIM_CounterMode**: count up (Up), count down (Down) or count up/down (Center-aligned).

Example of configuring TIM2 so that each tick equals 0.1ms (with a 72MHz Timer clock, dividing by Prescaler = 7200 gives a 10kHz counting frequency, i.e. 0.1ms per tick):

```c
void Timer_Config(void) {
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;

    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE); // Enable the clock for TIM2

    TIM_TimeBaseStructure.TIM_Prescaler = 7200 - 1;      // 72MHz / 7200 = 10kHz -> 0.1ms per tick
    TIM_TimeBaseStructure.TIM_Period = 0xFFFF;           // Maximum count value (16 bit)
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;

    TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);
    TIM_Cmd(TIM2, ENABLE);                               // Start TIM2
}
```

### 2.3 Example: the delay_ms Function
Based on the Timer configured above (0.1ms per tick), the `delay_ms` function creates an accurate delay by repeating the following `ms` times: reset the counter, then wait until it has run 10 ticks (1ms):

```c
void delay_ms(uint16_t ms) {
    while (ms--) {                           // Wait 1ms at a time so the 16-bit counter is never exceeded
        TIM_SetCounter(TIM2, 0);             // Reset the counter to 0
        while (TIM_GetCounter(TIM2) < 10);   // 0.1ms per tick -> 1ms = 10 ticks
    }
}
```

## Basic Communication Protocol Theory

### SPI

**SPI (Serial Peripheral Interface)** was developed by Motorola.

Key characteristics:
- **Synchronous**: all transmission/reception is synchronized to a clock generated by the Master device.
- **Full-duplex**: transmission and reception can take place at the same time.
- **High speed**: SPI can transfer data at Mbps rates, even tens of Mbps, making it suitable for applications that need fast data transfer such as external memory, displays and high-speed sensors.

#### Signal Lines
SPI uses 4 signal lines, so it is sometimes called the "4-wire" standard:

| Signal | Meaning | Direction |
|---|---|---|
| **SCK** (Serial Clock) | The clock that paces SPI communication, generated by the Master and supplied to the Slave. Each SCK pulse corresponds to 1 bit of data exchanged. | Master → Slave |
| **MOSI** (Master Out Slave In) | Data generated by the Master and received by the Slave. | Master → Slave |
| **MISO** (Master In Slave Out) | Data generated by the Slave and received by the Master. | Slave → Master |
| **SS/CS** (Slave Select / Chip Select) | Selects the Slave to communicate with: the Master pulls that Slave's SS line low to start communicating with it. | Master → Slave |

The SS/CS pin on the Master can be any GPIO pin configured as an Output. One Master can communicate with multiple Slaves by using multiple separate SS pins (each Slave needs only 1 CS pin to receive its select signal).

#### SPI Frame
- The Master and Slave chips each have an 8-bit Shift Register. Transmission and reception happen simultaneously on each clock cycle of the SCK pin — one byte of data is exchanged in both directions at once.
- The process begins when the Master pulls the SS line of the target Slave low, then generates clock pulses on SCK. On each clock pulse, the Master sends 1 bit from its shift register to the Slave's shift register over MOSI; at the same time the Slave sends 1 bit back to the Master over MISO. After 8 clock cycles, the transmission/reception of 1 byte is complete.
- An SPI bus has exactly 1 Master, but may have 1 or more Slaves. When idle, the SS pins of the Slaves are held high (1); to communicate with a particular Slave, the Master simply pulls that Slave's SS pin low (0).

#### Operating Modes (SPI Mode)
SPI has 4 operating modes, determined by 2 parameters:
- **CPOL (Clock Polarity)**: defines the level of SCK when idle (not transmitting). CPOL = 0: SCK idles low; CPOL = 1: SCK idles high.
- **CPHA (Clock Phase)**: defines the clock edge on which data is sampled. CPHA = 0: data is sampled on the first clock edge (the first edge after the idle state); CPHA = 1: data is sampled on the second clock edge.

| Mode | CPOL | CPHA | SCK idle level | Data sampling edge |
|---|---|---|---|---|
| 0 (default) | 0 | 0 | Low | Rising edge (low → high) |
| 1 | 0 | 1 | Low | Falling edge (high → low) |
| 2 | 1 | 0 | High | Falling edge (high → low) |
| 3 | 1 | 1 | High | Rising edge (low → high) |

### UART

**UART (Universal Asynchronous Receiver-Transmitter)** is an asynchronous serial communication standard (no shared clock line) with a configurable transmission speed.

UART is a simple and popular protocol that uses two independent signal lines: TX (transmit) and RX (receive). Data is transmitted in frames with a standard structure: 1 start bit, the data bits, 1 optional parity bit, and 1 or more stop bits.

The transmission speed (baud rate) is usually set to one of several standard values: 9600, 19200, 38400, 57600, 115200 baud, etc. The baud rate indicates the number of bits transmitted per second; two devices communicating over UART must be configured with the same baud rate.

UART can transfer data in 1 of 3 modes:
- **Simplex**: transmits in one fixed direction only.
- **Half-duplex**: data can travel in both directions but not simultaneously — at any given time a device either transmits or receives.
- **Full-duplex**: transmission and reception take place simultaneously on the two independent TX/RX lines.

UART is a point-to-point link between exactly 2 devices: the TX pin of one device connects directly to the RX pin of the other and vice versa. The signal voltage is usually 3.3V or 5V depending on the device.

The UART block converts parallel data (from the microcontroller) into serial data for transmission on the TX pin, and conversely converts serial data received on the RX pin into parallel data for the microcontroller to process.

Each UART packet/frame consists of: 1 start bit, 5–9 data bits (depending on configuration), 1 optional parity bit, and 1 or 2 stop bits. Transmission proceeds as follows: the line, idling high, is pulled low to signal the start bit; next come the data bits; then the parity bit (if any) for error checking; finally the stop bit returns the line to the high level, ending the packet.

### I2C

**I2C (Inter-Integrated Circuit)** combines the advantages of SPI and UART. Like UART, I2C uses only two wires to transfer data between devices:
- **SDA (Serial Data)**: the data line, shared by the Master and Slaves for sending/receiving.
- **SCL (Serial Clock)**: the line carrying the clock signal, always controlled by the Master.

I2C is a serial protocol (data is transmitted bit by bit on the single SDA line) and is synchronous like SPI (bit sampling is synchronized to the shared SCL clock controlled by the Master).

I2C data is transmitted in messages, each divided into frames: an address frame containing the address of the target Slave, and one or more data frames containing the data to be transferred. A message also includes start/stop conditions, a read/write bit, and ACK/NACK bits after each frame:

- **Start condition**: the SDA line switches from high to low before the SCL line switches from high to low.
- **Stop condition**: the SDA line switches from low to high after the SCL line has switched from low to high (and remains high).
- **Address frame**: a 7- or 10-bit sequence unique to each Slave, used to identify the Slave the Master wants to communicate with.
- **Read/Write bit (R/W)**: a single bit specifying whether the Master is sending data to the Slave (low = write) or requesting data from the Slave (high = read).
- **ACK/NACK bit**: each frame in a message is followed by 1 acknowledge bit. If an address frame or data frame was received successfully, the receiving device returns an ACK bit to the sender.

#### Addressing
I2C has no Slave Select line like SPI, so it needs another way for a Slave to know whether data is being sent to it or to another Slave — this is addressing. The address frame is always the first frame after the start condition.

The Master sends the address of the Slave it wants to communicate with across the whole bus (to every connected Slave). Each Slave compares the received address with its own: if they match, the Slave pulls SDA low to return an ACK bit; if not, the Slave does not respond and SDA stays high.

#### Read/Write Bit
The address frame has 1 extra bit at the end that tells the Slave whether the Master wants to write data to it or read data from it: this bit is low if the Master wants to write (send data to the Slave) and high if the Master wants to read (request data from the Slave).

#### Data Frame
After the Master receives the ACK bit from the Slave (confirming the address), the first data frame can be sent.

Each data frame is always 8 bits long and is sent with the most significant bit (MSB) first. Immediately after each data frame comes 1 ACK/NACK bit confirming that the frame was received successfully — this bit must be received before the next data frame can be sent.

After all data frames have been sent, the Master sends a stop condition to end the transfer: the SDA line switches from low to high after the SCL line has gone high (and stays high throughout the stop condition).

### I2C Data Transfer Steps
1. The Master sends the start condition: it switches SDA from high to low before switching SCL from high to low.
2. The Master sends the address frame (7 or 10 bits) of the target Slave, together with the read/write bit.
3. Each Slave compares the received address with its own: if they match, the Slave pulls SDA low for 1 bit to return an ACK; if not, the Slave leaves SDA high (no response).
4. The Master sends or receives the data frames.
5. After each data frame, the receiving device returns 1 ACK bit to the sender to confirm successful reception.
6. To finish, the Master sends the stop condition: it switches SCL high, then switches SDA high.

### Single Master with Multiple Slaves
Because I2C uses addressing, a single Master can control multiple Slaves. With 7-bit addresses, up to 128 (2⁷) addresses are available; with 10-bit addresses (less common), up to 1024 (2¹⁰).

### Multiple Masters with Multiple Slaves
I2C also supports multiple Masters on the same bus. A problem arises when two Masters try to send data over SDA at the same time (bus contention). To resolve this, each Master must check the state of the SDA line before transmitting: if SDA is low, another Master is occupying the bus and the current Master must wait; if SDA is high, the bus is idle and it is safe to transmit.

## SPI Software & SPI Hardware

### SPI Software
Every microcontroller family integrates its SPI module as dedicated hardware (registers, IO, etc.) — this is called **hardware SPI**. The SPI protocol is essentially the same on every chip, but setup and usage differ between microcontroller families. This makes learning a new family harder: you have to relearn the MISO/SS/MOSI/SCK pins, the registers, the operating modes and the configuration specific to each chip.

To overcome this, the SPI protocol can be emulated in software, known as **software SPI**: it reproduces the SPI protocol purely by driving the microcontroller's GPIO pins directly (without the hardware SPI module). The advantage is that it works on any microcontroller, with no need to care about chip-specific registers or hardware pins.

#### GPIO Configuration for Software SPI
SPI uses 4 pins for transmission and reception: MISO, MOSI, CS and SCK.

![image alt](../.assets/spi-master-slave-wiring.png)

- **MISO** (Master In Slave Out): the Master's receive pin, connected to the Slave's transmit pin → configured as Input on the Master, Output on the Slave.
- **MOSI** (Master Out Slave In): the opposite of MISO → configured as Output on the Master, Input on the Slave.
- **SCK** (Clock): carries the synchronization clock from the Master to the Slave → configured as Output on the Master, Input on the Slave.
- **CS** (Chip Select): the pin the Master uses to select the target Slave → configured as Output on the Master, Input on the Slave. A Master can have several CS pins to control several Slaves.

First, define the 4 pins used for SPI:
```c
#define SPI_SCK_Pin GPIO_Pin_0
#define SPI_MISO_Pin GPIO_Pin_1
#define SPI_MOSI_Pin GPIO_Pin_2
#define SPI_CS_Pin GPIO_Pin_3
#define SPI_GPIO GPIOA
#define SPI_RCC RCC_APB2Periph_GPIOA
```
Initialization function for software SPI:
```c
void SPI_Init(){
GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 0);
GPIO_WriteBit(SPI_GPIO, SPI_CS_Pin, 1);
GPIO_WriteBit(SPI_GPIO, SPI_MISO_Pin, 0);
GPIO_WriteBit(SPI_GPIO, SPI_MOSI_Pin, 0);
}
```
The `SPI_Init` function sets the default pin values for when no transfer is taking place:
- **SCK = 0**: the clock is low (idle state). The actual idle level may differ depending on the CPOL/CPHA configuration — this simple emulation uses the convention that data is sampled when the clock is 1, and 0 is the idle state.
- **CS = 1**: while the Master is not transferring, CS is held high for all Slaves (no Slave selected).
- **MISO, MOSI = 0**: pulled low in the idle state.

#### SPI Software Code for the Master
The clock is generated with a delay function combined with setting/resetting the SCK line:
```c
void Clock()
{
	GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 1);
	delay(1000);
	GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 0);
	delay(1000);
}
```
Each call to `Clock` generates 1 square pulse on SCK; data is transmitted/received in sync with this clock.

![image alt](../.assets/spi-software-clock-timing.png)

Transmit function on the Master:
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
Simulating the transfer process:
```c
while(1)
{
	for(int i=0; i<7; i++){
		SPI_Master_Transmit(DataTrans[i]);
		delay(5000000);
	}
}
```
The bytes in the `DataTrans` array are transmitted one by one with the `SPI_Master_Transmit` function.

Receive function on the Slave:
```c
uint8_t SPI_SlaveReceive()
{
  uint8_t i = 0;  uint8_t dataReceive=0x00;bool st=0;
  while (digitalRead(SS));
  for(i=0; i<8;i++)
  {
    while (!digitalRead(SCK));   // Wait for the rising edge of SCK
    st = digitalRead(MOSI);      // The Slave receives data from the Master on the MOSI pin
    dataReceive=dataReceive<<1;
    dataReceive=dataReceive|st;
    while (digitalRead(SCK));    // Wait for SCK to go low before reading the next bit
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
The Slave relies on the CS and SCK signals to determine when the Master is transmitting data and when each bit on MOSI should be read.

### SPI Hardware
The STM32F1 has 2 SPI blocks: SPI1 on the APB2 bus and SPI2 on the APB1 bus. These blocks have their own drivers and control functions, provided by the Standard Peripheral Library (SPL).

#### GPIO Configuration for SPI
STM32 has GPIO pins pre-assigned to the SPI function.

![image alt](../.assets/spi1-gpio-pinout.png) 

The example below uses SPI1 with its pre-mapped pins. First, define a name for each pin:
```c
#define SPI1_NSS 	GPIO_Pin_4
#define SPI1_SCK	GPIO_Pin_5
#define SPI1_MISO 	GPIO_Pin_6
#define SPI1_MOSI 	GPIO_Pin_7
#define SPI1_GPIO 	GPIOA
```
GPIO configuration function for the SPI pins:
```c
void GPIO_Cofig(){
	GPIO_InitTypeDef GPIO_InitStructure;
	
	// SCK, MOSI: driven by the SPI block
	GPIO_InitStructure.GPIO_Pin = SPI1_SCK| SPI1_MOSI;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);

	// MISO: input of the Master
	GPIO_InitStructure.GPIO_Pin = SPI1_MISO;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);

	// NSS: controlled by software, so a regular Output, idle high
	GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_SET);
	GPIO_InitStructure.GPIO_Pin = SPI1_NSS;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);
}
```

#### SPI Configuration
As with other peripherals, the SPI parameters are configured in the `SPI_InitTypeDef` struct:
- **SPI_Mode**: the operating mode of the SPI device (Master/Slave).
- **SPI_Direction**: the transfer type (2-line full-duplex, half-duplex, or 1-line transmit-only/receive-only).
- **SPI_BaudRatePrescaler**: the clock divider for the SPI module.
- **SPI_CPOL**: configures the polarity of SCK, with 2 options:
    - `SPI_CPOL_Low`: SCK is at 0 when no clock is being sent (idle low).
    - `SPI_CPOL_High`: SCK is at 1 when no clock is being sent (idle high).
- **SPI_CPHA**: configures the data sampling edge, with 2 options:
    - `SPI_CPHA_1Edge`: data is sampled on the first clock edge.
    - `SPI_CPHA_2Edge`: data is sampled on the second clock edge.
- **SPI_DataSize**: the number of bits per transfer — 8 or 16.
- **SPI_FirstBit**: the bit order — MSB or LSB first.
- **SPI_CRCPolynomial**: the polynomial used to compute the SPI CRC (checksum) when CRC checking is enabled.
- **SPI_NSS**: whether the SS pin is controlled by hardware (Hard) or software (Soft).

The `SPI_Config()` function configures the SPI parameters:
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
- **`SPI_I2S_SendData(SPI_TypeDef* SPIx, uint16_t Data)`**: sends 8 or 16 bits of data depending on the `SPI_DataSize` setting. Takes 2 parameters: the SPI block to use and the data to send.
- **`SPI_I2S_ReceiveData(SPI_TypeDef* SPIx)`**: returns the value (8 or 16 bits) read from SPIx.
- **`SPI_I2S_GetFlagStatus(SPI_TypeDef* SPIx, uint16_t SPI_I2S_FLAG)`**: returns the status of a flag in the SPI register. Commonly used flags:
    - `SPI_I2S_FLAG_TXE`: transmit flag — set to 1 when the transmit buffer is empty (ready to accept a new byte).
    - `SPI_I2S_FLAG_RXNE`: receive flag — set to 1 when data has been received.
    - `SPI_I2S_FLAG_BSY`: busy flag — set to 1 while SPI is busy transmitting/receiving.

The transmit/receive functions can be written as follows. Because NSS is configured as Soft (software), SS must be explicitly pulled low in software when transmitting:
```c
void SPI_Send1Byte(uint8_t data){
    GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_RESET);
   
    SPI_I2S_SendData(SPI1, data);
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE)==0);   // Wait until the transmit buffer is empty
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_BSY)==1);   // Wait until the last bit has been sent
   
    GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_SET);
}

uint8_t SPI_Receive1Byte(void){
    uint8_t temp;
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE)==0);  // Wait for new data
    temp = (uint8_t)SPI_I2S_ReceiveData(SPI1);
    return temp;
}
```
`SPI_Send1Byte` pulls NSS low, sends 1 byte, waits for the TXE flag to signal that the transmit buffer is empty and for the BSY flag to return to 0 (the byte has been fully shifted out), and only then releases NSS high. `SPI_Receive1Byte` waits for the RXNE flag to signal new data, then reads the data from the receive register.

> **Note**: SPI transmits and receives simultaneously, and the clock is generated only while the Master is sending data. Therefore, after each `SPI_Send1Byte` you should call `SPI_Receive1Byte` to fetch the byte just received (even if you do not use it); otherwise the OVR overrun flag will be set and the next read will return the old byte. If you only want to receive, the Master must still send a dummy byte (e.g. `0xFF`).

## I2C Software & I2C Hardware

### I2C Software

#### GPIO Configuration
I2C uses only two wires to transfer data between devices:
- **SDA** (Serial Data): the data line, shared by the Master and Slaves for sending/receiving.
- **SCL** (Serial Clock): the line carrying the clock signal.

![image alt](../.assets/i2c-bus-configuration.png) 

Because I2C uses an open-drain bus, each SDA/SCL pin can be an input or an output depending on whether the Master or the Slave is actively driving the signal at that moment.
```c
#define I2C_SCL GPIO_Pin_6
#define I2C_SDA	GPIO_Pin_7
#define I2C_GPIO GPIOB

void RCC_Config(){
    // Enable the clock for GPIOB (used for the I2C SCL and SDA pins)
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
    
    // Enable the clock for TIM2 (used as a time counter, for I2C or other tasks)
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
}

void GPIO_Config(){
    GPIO_InitTypeDef GPIO_InitStructure;
    
    // Enable the clock for GPIOB (the port used for SDA and SCL)
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    // Configure the GPIO pins (SDA and SCL) for the I2C protocol
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_OD; // Open-Drain output mode
    GPIO_InitStructure.GPIO_Pin = I2C_SDA | I2C_SCL; // Select the SDA and SCL pins
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz; // Set the GPIO pin speed to 50 MHz
    
    // Initialize the GPIOB pins with the specified configuration
    GPIO_Init(I2C_GPIO, &GPIO_InitStructure);
}
```

#### I2C Software code
![image alt](../.assets/i2c-frame-timing.png)

When not transmitting (idle), both SDA and SCL are high. A message begins with a Start signal: SDA is pulled to 0 while SCL is still high. The macros below simplify control of the SDA/SCL pins:
```c
// Set SDA low (0) to output a data 0
#define WRITE_SDA_0 	GPIO_ResetBits(I2C_GPIO, I2C_SDA)

// Set SDA high (1) to output a data 1 or keep SDA idle
#define WRITE_SDA_1 	GPIO_SetBits(I2C_GPIO, I2C_SDA)

// Set SCL low (0) to create a falling clock edge
#define WRITE_SCL_0 	GPIO_ResetBits(I2C_GPIO, I2C_SCL)

// Set SCL high (1) to create a rising clock edge or keep SCL idle
#define WRITE_SCL_1 	GPIO_SetBits(I2C_GPIO, I2C_SCL)

// Read the logic level (0 or 1) on the SDA pin to receive data from another device
#define READ_SDA_VAL 	GPIO_ReadInputDataBit(I2C_GPIO, I2C_SDA)
```
An I2C frame begins with a **Start** signal (SDA is pulled to 0 a short delay before SCL) and ends with a **Stop** signal (SCL is pulled to 1 a short delay before SDA):
```c
// Generate the START signal for the I2C protocol
void I2C_Start(){

	WRITE_SCL_1;  	// Make sure SCL (Clock) is high, ready to send the START signal.
	delay_us(3);	// Short delay to let the signal settle.

	WRITE_SDA_1;    // Make sure SDA (Data) is high before creating the falling edge.
	delay_us(3);	// Short delay to let the signal settle.

	WRITE_SDA_0;	// Pull SDA low (0) while SCL is still high -> generates the START signal.
	delay_us(3);	// Delay to make sure the Slave recognizes the START signal.

	WRITE_SCL_0;	// Pull SCL low to continue with data transfer after the START signal.
	delay_us(3);	// Short delay to let the signal settle.
}

// Generate the STOP signal for the I2C protocol
void I2C_Stop(){

	WRITE_SDA_0;	// Make sure SDA is low (0) before generating the stop signal.
	delay_us(3);	// Short delay to let the signal settle.

	WRITE_SCL_1; 	// Set SCL high before raising SDA -> prepares the STOP signal.
	delay_us(3);	// Short delay to let the signal settle.

	WRITE_SDA_1;	// Pull SDA high (1) while SCL is high -> generates the STOP signal.
	delay_us(3);	// Delay to make sure the Slave recognizes the STOP signal.
}
```

#### Transmit Function
The transmit function sends the 8 bits of a data byte one by one. For each bit: output the data bit on SDA → generate a clock pulse on SCL → shift to the next bit. After 8 bits, the Master releases SDA and waits for the ACK bit from the Slave on the 9th clock pulse.

![image alt](../.assets/i2c-write-byte-timing.png)
```c
// Write 8 bits of data to the I2C bus
status I2C_Write(uint8_t u8Data) {	
	uint8_t i;          // Loop counter.
	status stRet;       // Return status (OK or NOT_OK).

	// Loop to write each bit of the data byte (8 bits).
	for(int i = 0; i < 8; i++) {		
		// Check the most significant bit (MSB) of the data.
		if (u8Data & 0x80) {	// If this bit is 1
			WRITE_SDA_1;      // Set SDA high.
		} else {              // If this bit is 0
			WRITE_SDA_0;      // Set SDA low.
		}

		delay_us(3);		// Short delay to make sure the signal is stable.

		WRITE_SCL_1;		// Set SCL high -> the Slave latches the data.
		delay_us(5);		// Hold high so the Slave can receive the data.

		WRITE_SCL_0;		// Set SCL low to prepare for the next bit.
		delay_us(2);		// Short delay to let the signal settle.

		u8Data <<= 1;		// Shift the data left by 1 bit to prepare the next bit.
	}

	// Generate the clock to receive the ACK from the Slave.
	WRITE_SDA_1;			// Release SDA to switch to read mode (Input Mode).
	delay_us(3);			// Short delay to let the signal settle.

	WRITE_SCL_1;			// Set SCL high so the Slave can send the ACK.
	delay_us(3);			// Hold high to latch the ACK state.

	// Read the ACK from the Slave.
	if (READ_SDA_VAL) {	    // If SDA is still high -> no ACK (NACK).
		stRet = NOT_OK;		// Return failure status.
	} else {                // If SDA has been pulled low -> ACK.
		stRet = OK;			// Return success status.
	}

	delay_us(2);			// Short delay to let the signal settle.
	WRITE_SCL_0;			// Set SCL low to end the ACK phase.
	delay_us(5);			// Short delay to let the signal settle before finishing.

	return stRet;			// Return the result of the write.
}
```
Detailed explanation:
1. **Write Byte**: the loop runs 8 times, processing 1 bit of the input data `u8Data` each time; the most significant bit (MSB) is checked and written to SDA; SCL is set high so the Slave latches the data.
2. **Receive ACK (Acknowledgment)**: after writing 8 bits, the Master releases SDA (sets it high) so the Slave can respond; the Slave pulls SDA low to confirm that it received the data (ACK). If SDA is still high, there was no ACK (NACK) and the function returns `NOT_OK`.
3. **Timing**: the `delay_us()` calls create the delays required by the I2C protocol, ensuring stable signals and the correct transfer speed.

#### Receive Function
The receive function reads the 8 bits of a data byte one by one: set SDA high (switch to read mode) → read the data on SDA and store it in a variable → shift the bits. After 8 bits, the Master sends an ACK/NACK signal on the 9th clock pulse.

![image alt](../.assets/i2c-read-byte-timing.png)

```c
// Read 8 bits of data from the I2C bus.
uint8_t I2C_Read(ACK_Bit _ACK) {	
	uint8_t i;						// Loop counter.
	uint8_t u8Ret = 0x00;			// Variable holding the received data, initially 0.

	WRITE_SDA_1;					// Release SDA to switch to read mode (Input Mode).
	delay_us(3);					// Short delay to let the signal settle.

	// Loop to read each data bit from SDA.
	for (i = 0; i < 8; ++i) {		
		u8Ret <<= 1;				// Shift left by 1 bit to make room for the next bit.

		WRITE_SCL_1;				// Set SCL high -> read the data from SDA.
		delay_us(3);				// Hold high so the data is stable.

		if (READ_SDA_VAL) {			// Read the state of SDA.
			u8Ret |= 0x01;			// If SDA is high -> write 1 to the least significant bit.
		}

		delay_us(2);				// Short delay to let the signal settle.
		WRITE_SCL_0;				// Set SCL low to finish reading the bit.
		delay_us(5);				// Short delay before reading the next bit.
	}

	// Send the ACK or NACK signal.
	if (_ACK) {						// If _ACK is 1 -> send ACK (the Master accepts the data).
		WRITE_SDA_0;				// Set SDA low to send ACK.
	} else {						// If _ACK is 0 -> send NACK (the Master accepts no more data).
		WRITE_SDA_1;				// Set SDA high to send NACK.
	}
	delay_us(3);					// Short delay to let the signal settle.

	WRITE_SCL_1;					// Set SCL high to latch the ACK/NACK state.
	delay_us(5);					// Hold high so the Slave can receive the signal.
	WRITE_SCL_0;					// Set SCL low to end the ACK/NACK cycle.
	delay_us(5);					// Short delay before finishing the read.

	return u8Ret;					// Return the data read from the I2C bus.
}
```
Detailed explanation:
1. **Read mode**: SDA is set high to switch to reading data from the Slave; the loop runs 8 times, reading 1 bit from SDA each time; SCL is set high to latch the data from the Slave, then low to prepare for the next bit.
2. **Processing the data read**: the current data is shifted left to make room for the new bit; if SDA is high, 1 is written to the least significant bit.
3. **Sending ACK/NACK**: if `_ACK = 1`, the Master sends an ACK to indicate successful reception and that it wants more data; if `_ACK = 0`, the Master sends a NACK to indicate that it needs no more data.
4. **Timing**: the `delay_us()` calls create delays that comply with the I2C standard, ensuring stable signals.

### I2C Hardware

#### GPIO Configuration
The pins of each I2C block are predefined by the chip's datasheet.
```c
#define I2C_SCL GPIO_Pin_6
#define I2C_SDA	GPIO_Pin_7
#define I2C1_GPIO GPIOB
```
![image alt](../.assets/i2c1-gpio-pinout.png)

- **SCL**: Output.
- **SDA**: Input/Output (the direction changes depending on whether it is transmitting or receiving).
- Because the I2C bus uses external pull-up resistors, these pins are configured in **Open-Drain (OD)** mode.

![alt](../.assets/i2c-pull-up-resistors.png)

```c
void GPIO_Config(void) {
    // Create a struct variable to hold the GPIO configuration
    GPIO_InitTypeDef GPIO_InitStructure;

    // Enable the clock for GPIO Port B so that its pins can be used
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    // Select the pins to configure: PB6 and PB7
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6 | GPIO_Pin_7; 
    
    // Set the pin mode to Alternate Function Open-Drain (AF_OD)
    // - AF (Alternate Function): the pin operates with its alternate function, here I2C
    // - OD (Open-Drain): the pin can only pull low (0) and needs a pull-up resistor to produce a high level (1)
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;

    // Set the maximum pin switching speed to 50MHz
    // This speed ensures stable I2C communication
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;

    // Apply the configuration to pins PB6 and PB7 of Port B
    GPIO_Init(GPIOB, &GPIO_InitStructure);
}
```

#### I2C Configuration
As with other peripherals, the I2C parameters are configured in the `I2C_InitTypeDef` struct:

- **I2C_Mode:** selects the operating protocol of the peripheral:
	- `I2C_Mode_I2C`: the standard I2C protocol (Standard 100kHz or Fast 400kHz speed, selected through `I2C_ClockSpeed` — not determined by `I2C_Mode`).
	- `I2C_Mode_SMBusDevice` / `I2C_Mode_SMBusHost`: the SMBus (System Management Bus) protocol — a variant of I2C often used for power/system management, not a "slow mode" of I2C.
- **I2C_ClockSpeed:** configures the I2C clock speed — up to 100kHz in Standard Mode (SM) and 400kHz in Fast Mode (FM).
- **I2C_DutyCycle:** configures the clock duty cycle (applies only in Fast Mode):
	- `I2C_DutyCycle_2`: low/high time ratio = 2.
	- `I2C_DutyCycle_16_9`: low/high time ratio = 16/9.
- **I2C_OwnAddress1:** configures the device's own address (when operating as a Slave).
- **I2C_Ack:** enables or disables sending the ACK bit.
- **I2C_AcknowledgedAddress:** configures the number of address bits — 7 or 10.

Some commonly used functions:
- **`I2C_Send7bitAddress(I2C_TypeDef* I2Cx, uint8_t Address, uint8_t I2C_Direction)`**: sends a 7-bit address to identify the target Slave; `I2C_Direction` determines the R/W bit that is appended (read or write).
- **`I2C_SendData(I2C_TypeDef* I2Cx, uint8_t Data)`**: sends 8 bits of data.
- **`I2C_ReceiveData(I2C_TypeDef* I2Cx)`**: returns the 8 bits of data received.
- **`I2C_CheckEvent(I2C_TypeDef* I2Cx, uint32_t I2C_EVENT)`**: checks whether the corresponding `I2C_EVENT` has occurred. Commonly used events:
	- `I2C_EVENT_MASTER_MODE_SELECT`: wait for the bus to confirm that the Start signal was generated (switched to Master mode successfully).
	- `I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED`: wait for the Slave to acknowledge (ACK) the address for the Master's write request.
	- `I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED`: wait for the Slave to acknowledge (ACK) the address for the Master's read request.
	- `I2C_EVENT_MASTER_BYTE_TRANSMITTED`: wait until the Master has finished transmitting 1 byte.
	- `I2C_EVENT_MASTER_BYTE_RECEIVED`: wait until the Master has received a full byte.

A transfer begins when the I2C block generates a Start signal and waits for confirmation that the bus has switched to Master mode:

![alt](../.assets/i2c-message-structure.png)

Next, the Master sends the 7-bit address to identify the Slave and waits for the Slave to acknowledge:
```c
I2C_GenerateSTART(I2C1, ENABLE);
// Send the Start signal to begin I2C communication.
// I2C1 is the I2C interface in use, and ENABLE allows the Start signal to be generated.

while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));
// Wait until I2C switches to master mode, i.e. this device is in control of the communication.
// I2C_EVENT_MASTER_MODE_SELECT is an event flag indicating that the master is ready.

I2C_Send7bitAddress(I2C1, 0x44 << 1, I2C_Direction_Transmitter);
// Send the I2C device address (0x44) with direction **Transmitter** (sending data).
// 0x44 is the 7-bit address; the SPL function does not shift it, so shift left by 1 (0x44 << 1) to leave bit 0 for the R/W bit.

while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED));
// Wait until the master's transmitter mode is selected.
// This event indicates that the master is ready to transmit data.
```
Once the address has been acknowledged, the Master sends or reads each data byte and waits for the transfer-complete event:
```c
void Send_I2C_Data(uint8_t data)
{
    I2C_SendData(I2C1, data);
    // Send data (a byte) over I2C1.
    // The data to send is held in the `data` variable and is sent to the slave through I2C1.
    
    // wait for the data transmitted flag
    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));
    // Check whether the byte has been transmitted by checking the `I2C_EVENT_MASTER_BYTE_TRANSMITTED` event.
    // If the data has not been fully transmitted, the program waits until this event occurs.
}

uint8_t Read_I2C_Data(){
    
    uint8_t data = I2C_ReceiveData(I2C1);
    // Receive data (a byte) from I2C1. The received data is stored in the `data` variable.
    
    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_RECEIVED));
    // Wait until the data byte has been completely received.
    // Check the `I2C_EVENT_MASTER_BYTE_RECEIVED` event to confirm that the data was received successfully.
    
    return data;
    // Return the data byte received from I2C1.
}
```
> **Note**: you should check the `I2C_EVENT_MASTER_BYTE_RECEIVED` event **before** calling `I2C_ReceiveData` (the reverse of the order in the example above) to make sure the data in the register is ready before it is read.

After all the required data has been transmitted/received, the Master ends the communication with a Stop signal (`I2C_GenerateSTOP(I2C1, ENABLE)`).

## UART Software & UART Hardware

### UART Software

#### GPIO Configuration
UART uses only 2 pins for communication: TX and RX.
![alt](../.assets/uart-wiring.png)

The first step is to choose the pins used for UART. Software UART does not require specific pins, so any GPIO pins can be chosen:
```c
#define TX_Pin GPIO_Pin_9
#define RX_Pin GPIO_Pin_10
#define UART_GPIO GPIOA
```
TX is the transmit pin, so it is configured as Output; RX is the receive pin, so it is configured as Input:
```c
void GPIO_Config() {
    // Declare the struct variable used to configure GPIO
    GPIO_InitTypeDef GPIO_InitStructure;

    // Enable the clock for Port GPIOA (UART_GPIO) so the GPIO pins can be used
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

    // --- Configure the TX pin ---
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;    // Output Push-Pull mode (digital output)
    GPIO_InitStructure.GPIO_Pin = TX_Pin;               // Select TX_Pin to configure
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;   // Maximum logic switching speed of 50MHz

    // Apply the configuration to the TX pin
    GPIO_Init(UART_GPIO, &GPIO_InitStructure);

    // --- Configure the RX pin ---
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING; // Input Floating mode (receives the input signal)
    GPIO_InitStructure.GPIO_Pin = RX_Pin;                 // Select RX_Pin to configure
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;     // Speed (has no effect in input mode)

    // Apply the configuration to the RX pin
    GPIO_Init(UART_GPIO, &GPIO_InitStructure);
}
```

#### UART Software code
The baud rate is determined by the time taken to transmit 1 bit. Here the common rate of 9600 baud is used, so each bit takes about 104.17us (~104us):
```c
// Baudrate = 9600 bit/s => 1/9600 s ~ 104.17us per bit
// => round the delay to ~104us
#define BRateTime 104
```
When idle (not transmitting), the TX line is held high. The `UART_Config()` function sets the idle state of the line:
```c
void UART_Config(){
	GPIO_SetBits(UART_GPIO, TX_Pin);
	delay_us(1);
}
```

#### Transmit Function
The transmit function sends the 8 bits of a data byte one by one after the Start signal has been sent:
- Generate the Start bit and hold it for 1 bit period.
- Transmit each data bit, holding it for 1 bit period, then shift to the next bit.
- Generate the Stop bit and hold it for the time corresponding to the configured number of stop bits.

![alt](../.assets/uart-frame-timing.png)
```c
void UART_Transmit(const char DataValue) {
    // Send the Start Bit
    GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_RESET);  // Set low (0) to signal the start of data transmission
    delay_us(BRateTime);                         // Wait one bit period corresponding to the baud rate

    // Send the 8 data bits
    for (unsigned char i = 0; i < 8; i++) {       // Loop over each bit in the data byte
        if (((DataValue >> i) & 0x1) == 0x1) {   // Check whether bit i is 1 or 0
            GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_SET);  // If the bit is 1, output high (1)
        } else {
            GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_RESET); // If the bit is 0, output low (0)
        }
        delay_us(BRateTime);  // Wait one bit period to hold the current logic level
    }

    // Send the Stop Bit
    GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_SET);   // Set high (1) to signal the end of data transmission
    delay_us(BRateTime);                         // Wait one more bit period to settle
}
```
> **Note**: the transmit function must output the signal on **TX_Pin** (corrected from the original version, which mistakenly used `RX_Pin`) — transmitting data on the RX pin has no effect because RX is configured only as an Input.

Depending on the configuration, 1 parity bit can be added to the transmitted data (even, odd, or no parity):
```c
// Define an enum type to configure the Parity Mode
typedef enum {
    Parity_Mode_NONE,  // No parity bit (No Parity)
    Parity_Mode_ODD,   // Odd Parity
    Parity_Mode_EVEN   // Even Parity
} Parity_Mode;  // The name of the enum type is Parity_Mode
```
The parity bit is generated by counting the '1' bits in the data, then appending a 0 or 1 so that the total number of '1' bits has the desired even/odd parity:
```c
// Generate the Parity Bit according to the selected parity mode
// Returns the parity bit value (0 or 1), which is sent right after the 8 data bits
uint8_t Parity_Generate(uint8_t data, Parity_Mode Mode) {
    uint8_t count = 0;  // Counter for the number of '1' bits in the data

    // Count the '1' bits in the input data
    for (int i = 0; i < 8; i++) {  // Loop over each of the 8 data bits
        if (data & 0x01) {  // Check whether the last bit is '1'
            count++;  // Increment the counter
        }
        data >>= 1;  // Shift right by 1 bit to check the next bit
    }

    // Handle the requested parity mode
    switch (Mode) {
        case Parity_Mode_ODD:  // Odd mode: the total number of '1' bits (including parity) must be odd
            return (count % 2) ? 0 : 1;  // If already odd add 0, if even add 1

        case Parity_Mode_EVEN:  // Even mode: the total number of '1' bits (including parity) must be even
            return (count % 2) ? 1 : 0;  // If odd add 1, if already even add 0

        case Parity_Mode_NONE:  // No parity: the parity bit is not sent
        default:  // Invalid case
            return 0;
    }
}
```
#### Receive Function
The receive function reads the 8 data bits one by one in the following order:
- Wait for the Start signal from the sending device.
- Delay for 1.5 bit periods (the whole Start bit + half of the first data bit, so that sampling happens in the middle of the bit).
- For each data bit: read the value on RX, store it in the variable, shift the bit, then delay 1 bit period to move to the next bit.
- Delay another 0.5 bit period and check the Stop bit.

```c
// Receive 8 bits of UART data over the serial protocol
unsigned char UART_Receive(void) {
    unsigned char DataValue = 0;  // Variable holding the received data

    // Wait for the Start Bit (low - 0) on RX_Pin
    while (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1);

    // Delay to synchronize with the baud rate
    delay_us(BRateTime);         // Wait for the Start Bit period to elapse
    delay_us(BRateTime / 2);     // Delay another half bit to reach the center of the first bit

    // Receive the 8 data bits
    for (unsigned char i = 0; i < 8; i++) {  // Loop to process each data bit
        // Read the current bit from RX_Pin
        if (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1) {
            DataValue += (1 << i);  // Store the bit read at the corresponding position in DataValue
        }
        delay_us(BRateTime);  // Delay to move to the next bit
    }

    // Check the Stop Bit
    if (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1) {  // The Stop Bit must be high (1)
        delay_us(BRateTime / 2);  // Extra delay to cover the full transmission time
        return DataValue;  // Return the received data
    }
}
```
> **Note**: if the Stop bit is invalid (frame error), the function above has no `else` branch, so it ends without returning a value — this is undefined behavior in C. In practice you should add `else return ERROR;` (e.g. return 0xFF or a dedicated error code) to handle this case.

After a full data byte has been received, the parity bit can be checked (if parity is used):
```c
// Check the Parity Bit for the input data
uint8_t Parity_Check(uint8_t data, Parity_Mode Mode) {
    uint8_t count = 0;  // Counter for the number of '1' bits in the data

    // Count the '1' bits in the data
    for (int i = 0; i < 8; i++) {  // Loop over each bit of the data (8 bits)
        if (data & 0x01) {  // Check whether the last bit is '1'
            count++;  // Increment the counter if the last bit is '1'
        }
        data >>= 1;  // Shift right by 1 bit to check the next bit
    }

    // Perform the parity check for the selected mode
    switch (Mode) {
        case Parity_Mode_NONE:  // No parity check
            return 1;  // Always return 1 (valid by default)
            break;

        case Parity_Mode_ODD:  // Odd Parity mode
            return (count % 2);  // Return 1 if the number of '1' bits is odd, otherwise 0
            break;

        case Parity_Mode_EVEN:  // Even Parity mode
            return (!(count % 2));  // Return 1 if the number of '1' bits is even, otherwise 0
            break;

        default:  // Undefined case
            return 0;  // Return 0 to indicate an error
            break;
    }
}
```
### UART Hardware

#### GPIO Configuration
![alt](../.assets/usart1-gpio-pinout.png)

The UART blocks in the STM32F1 have fixed, pre-mapped GPIO pins (see the datasheet). As with software UART, TX is configured as Output and RX as Input — but for hardware UART, TX must be configured in Alternate Function (AF) mode to hand control of the pin over to the USART peripheral:
```c
void GPIO_Config() {
    GPIO_InitTypeDef GPIOInitStruct;

    // Configure GPIOA Pin 10 as a "floating" input (no pull-up/pull-down)
    GPIOInitStruct.GPIO_Pin = GPIO_Pin_10;                  // Select GPIOA Pin 10
    GPIOInitStruct.GPIO_Mode = GPIO_Mode_IN_FLOATING;       // Input mode without pull-up/pull-down
    GPIO_Init(GPIOA, &GPIOInitStruct);                      // Apply the configuration to GPIOA Pin 10

    // Configure GPIOA Pin 9 as an Alternate Function Push-Pull output
    GPIOInitStruct.GPIO_Pin = GPIO_Pin_9;                   // Select GPIOA Pin 9
    GPIOInitStruct.GPIO_Speed = GPIO_Speed_50MHz;           // Set the GPIO pin speed to 50MHz
    GPIOInitStruct.GPIO_Mode = GPIO_Mode_AF_PP;             // Alternate Function Push-Pull mode
    GPIO_Init(GPIOA, &GPIOInitStruct);                      // Apply the configuration to GPIOA Pin 9
}
```
#### UART Configuration
As with other peripherals, the UART parameters are configured in the `USART_InitTypeDef` struct:
- **USART_Mode:** selects the UART operating direction:
	- `USART_Mode_Rx`: enables receiving (Receive).
	- `USART_Mode_Tx`: enables transmitting (Transmit).
	- Both can be combined (`USART_Mode_Rx | USART_Mode_Tx`) for duplex operation.
- **USART_BaudRate:** configures the UART baud rate.
- **USART_HardwareFlowControl:** configures hardware handshaking (RTS/CTS) for UART.
- **USART_WordLength:** configures the number of data bits per transfer (8 or 9).
- **USART_StopBits:** configures the number of stop bits.
- **USART_Parity:** configures the parity bit.
```c
void UART_Config() {
    // Initialize the USART configuration

    // Set the baud rate to 9600 bps (bits per second)
    USARTInitStruct.USART_BaudRate = 9600;                        

    // Set the word length to 8 bits
    USARTInitStruct.USART_WordLength = USART_WordLength_8b;       

    // Use 1 Stop Bit after each data word
    USARTInitStruct.USART_StopBits = USART_StopBits_1;            

    // No Parity Bit
    USARTInitStruct.USART_Parity = USART_Parity_No;               

    // No Hardware Flow Control
    USARTInitStruct.USART_HardwareFlowControl = USART_HardwareFlowControl_None;  

    // Enable transmit (Tx) and receive (Rx) modes
    USARTInitStruct.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;   

    // Apply the configuration to USART1
    USART_Init(USART1, &USARTInitStruct);                        

    // Enable USART1
    USART_Cmd(USART1, ENABLE);                                   
}
```
- **`USART_SendData(USART_TypeDef* USARTx, uint16_t Data)`**: transmits data over UARTx. The parity bit (if configured) is added automatically by hardware.
- **`USART_ReceiveData(USART_TypeDef* USARTx)`**: receives data from UARTx.
- **`USART_GetFlagStatus(USART_TypeDef* USARTx, uint16_t USART_FLAG)`**: returns the status of the corresponding `USART_FLAG`:
	- `USART_FLAG_TXE`: transmit flag — set to 1 when the transmit buffer is empty (ready to accept a new byte).
	- `USART_FLAG_RXNE`: receive flag — set to 1 when data has been received.
	- `USART_FLAG_IDLE`: indicates that the line is Idle.
	- `USART_FLAG_PE`: indicates a Parity error.

The transmit/receive process can be described as follows:

- At the start of a transfer, UART clears all data in the DR register to make sure the data is correct.
- Transmit: send each data byte, then wait for the TXE flag to be set.
- Receive: wait for the RXNE flag to be set and read the data from the UART block.
- For a data array, repeat the process for each byte.
  
## External, Timer and Communication Interrupts (Configuration Details)

### External Interrupts (EXTI)
An **External Interrupt (EXTI)** is an interrupt event triggered by an outside signal: from hardware, the user, or another peripheral.

Block diagram of the external interrupt controller:

![alt](../.assets/exti-block-diagram.png)

The STM32F103 has 16 external interrupt lines (EXTI0...EXTI15) corresponding to the 16 pin numbers of the GPIO Ports:

![alt](../.assets/exti-gpio-mapping.png) 

Each interrupt Line is shared by all pins with the same number on every Port. For example:
- **Line0** is shared by pin 0 of all Ports (PA0, PB0, PC0, etc.). If PA0 has been selected as the external interrupt input, PB0, PC0, etc. cannot be used as external interrupts at the same time (because they share Line0).
- **Line1** is shared by pin 1 of all Ports. If PB1 has been selected as an interrupt, pin 1 of the other Ports cannot be used as an external interrupt.

Each interrupt Line is mapped to a corresponding interrupt vector (IRQ) in the NVIC:

![alt](../.assets/exti-interrupt-vectors.png) 

Line0 to Line4 each have their own interrupt vector (EXTI0, EXTI1, EXTI2, EXTI3, EXTI4); Line5 to Line9 share the EXTI9_5 vector; Line10 to Line15 share the EXTI15_10 vector.

NVIC interrupt priority table:

![alt](../.assets/nvic-priority-groups.png)

On the STM32F103 MCU, each interrupt has 2 priority levels: **Preemption Priority** and **Sub Priority**. Because a lower priority number means a higher priority on the NVIC (see section 1.4), when several interrupts occur at the same time they are handled in this order:
- The interrupt whose **Preemption Priority** has the **smaller number** (higher priority) is executed first.
- If 2 interrupts have the same Preemption Priority, the one whose **Sub Priority** has the smaller number is executed first.
- If 2 interrupts have the same Preemption Priority and Sub Priority, whichever arrives first is executed first.

#### External Interrupt Configuration

**GPIO configuration**: the pin used for the external interrupt is configured as an Input, with Pull-up or Pull-down depending on the desired trigger edge.

**NVIC configuration**: the NVIC manages the interrupt vectors and priorities. The parameters are configured in the `NVIC_InitTypeDef` struct:
- **NVIC_IRQChannel**: selects the interrupt channel/vector to enable.
- **NVIC_IRQChannelPreemptionPriority**: configures the main priority level (Preemption Priority).
- **NVIC_IRQChannelSubPriority**: configures the secondary priority level (Sub Priority).
- **NVIC_IRQChannelCmd**: enables the interrupt.

In addition, the `NVIC_PriorityGroupConfig()` function defines the number of bits allocated to Preemption Priority and Sub Priority:
- `NVIC_PriorityGroup_0`: 0 bits for Preemption Priority, 4 bits for Sub Priority.
- `NVIC_PriorityGroup_1`: 1 bit for Preemption Priority, 3 bits for Sub Priority.
- `NVIC_PriorityGroup_2`: 2 bits for Preemption Priority, 2 bits for Sub Priority.
- `NVIC_PriorityGroup_3`: 3 bits for Preemption Priority, 1 bit for Sub Priority.
- `NVIC_PriorityGroup_4`: 4 bits for Preemption Priority, 0 bits for Sub Priority.

**EXTI configuration**: first, to use a GPIO as an external interrupt, the AFIO peripheral must be clocked:
```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);
```
The `GPIO_EXTILineConfig(uint8_t GPIO_PortSource, uint8_t GPIO_PinSource)` function maps a GPIO pin to the corresponding interrupt Line:
- **GPIO_PortSource**: selects the Port used as the external interrupt source.
- **GPIO_PinSource**: selects the Pin to configure.

The external interrupt parameters are configured in the `EXTI_InitTypeDef` struct:
- **EXTI_Line**: selects the interrupt Line.
- **EXTI_Mode**: selects Interrupt or Event mode.
- **EXTI_Trigger**: configures the trigger edge (Rising/Falling/Rising_Falling).
- **EXTI_LineCmd**: enables the interrupt on the configured Line.

#### External Interrupt Service Routine
Each Line (or group of Lines) has its own interrupt service routine with a fixed name: **`EXTIx_IRQHandler()`** (x is the Line number or Line group, e.g. `EXTI0_IRQHandler`, `EXTI9_5_IRQHandler`). This function is called automatically when an interrupt occurs on the corresponding Line.

- **`EXTI_GetITStatus(EXTI_Linex)`**: checks the interrupt flag of Line x — continue processing only if this flag is set (important for vectors shared by several Lines, such as EXTI9_5).
- **`EXTI_ClearITPendingBit(EXTI_Linex)`**: clears the interrupt flag of Line x.

The usual flow inside an external interrupt service routine is:
1. Check which Line the interrupt came from and whether it is the one to be handled.
2. Execute the corresponding handling statements/functions.
3. Clear the interrupt flag of that Line.

### Timer Interrupts

#### Timer Interrupt Configuration
The Timer parameters are configured as usual in the `TIM_TimeBaseInitTypeDef` struct (see section [2.2](#22-timer-configuration-std---spl-library)). Only **TIM_Period** — the number of count cycles before the Timer overflows — needs to be calculated to produce the desired interrupt interval.

- **`TIM_ITConfig(TIMx, TIM_IT_Update, ENABLE)`**: enables the update (counter overflow) interrupt for the corresponding TIMx.

**NVIC configuration**: similar to EXTI external interrupts, but `NVIC_IRQChannel` is changed to `TIMx_IRQn` to match the interrupt vector of the Timer in use.

#### Timer Interrupt Service Routine
- The Timer interrupt service routine has a fixed name: **`TIMx_IRQHandler()`** (x is the Timer number).
- Inside the routine, check the update flag with **`TIM_GetITStatus(TIMx, TIM_IT_Update)`** — this function returns whether the Timer has overflowed (generated an update event).
- When processing is finished, call **`TIM_ClearITPendingBit(TIMx, TIM_IT_Update)`** to clear the interrupt flag.

### Communication Interrupts (UART)

#### UART Interrupt Configuration
First, configure UART as usual: configure RCC → configure GPIO → configure the UART parameters. Before UART can operate in interrupt mode, the UART interrupt must be enabled with the `USART_ITConfig()` function, which takes 3 parameters:
- **`USART_TypeDef* USARTx`**: the UART block to configure.
- **`uint16_t USART_IT`**: selects the UART interrupt source. UART has many interrupt sources; the most commonly used are the transmit interrupt (`USART_IT_TXE`) and the receive interrupt (`USART_IT_RXNE`).
- **`FunctionalState NewState`**: enables (ENABLE) or disables (DISABLE) the interrupt.

**NVIC configuration**: as with other peripherals, select the interrupt vector corresponding to the UART block in use — here `USARTx_IRQn` (x is the UART block number).

#### UART Interrupt Service Routine
The **`USARTx_IRQHandler()`** function is called when an interrupt occurs on the configured UART vector. Inside it, check whether the interrupt is a receive (RXNE) or transmit (TXE) interrupt with the `USART_GetITStatus()` function and handle it accordingly. After handling, clear the interrupt flag if necessary (some UART flags such as TXE/RXNE clear themselves when the data register is written/read, but you should still check the datasheet for each specific flag).

## ADC - Analog Digital Converter

An **ADC (Analog-to-Digital Converter)** is an electronic circuit that takes an analog input voltage and converts it into digital data (a binary value representing that voltage level).

![alt](../.assets/adc-overview.png)

Basically, an ADC works by dividing the analog signal range into discrete levels, each represented by a binary value.

![alt](../.assets/adc-quantization.png)

By comparing the sampled voltage with the predefined levels, the ADC encodes the analog signal into the corresponding binary value.

### Key Concepts
**Resolution**: the number of bits needed to represent all the digital levels at the output. The ADC of the STM32F103C8T6 has a default resolution of 12 bits, i.e. it can convert to 2¹² = 4096 digital levels.

![alt](../.assets/adc-resolution.png) 

**Sampling frequency**: the rate at which the converter samples and digitizes — the shorter the time between 2 conversions, the more accurately the original signal can be reproduced. The sampling cycle is calculated as: signal sampling time + conversion time.

![alt](../.assets/adc-sampling.png)

### ADC in STM32
The ADC block of the STM32F103. Depending on the chip, the STM32F1 supports up to 3 ADCs (ADC1, ADC2, ADC3 — on high-density chips); medium-density parts such as the **STM32F103C8T6 have only 2: ADC1 and ADC2**.

![alt](../.assets/adc-block-diagram.png)

The ADC reference voltage is supplied through the VDDA pin, usually at the same value as the microcontroller supply VDD (+3.3V).

Each ADC supports up to 16 external channels (channels 0–15, mapped to GPIO pins) and 2 internal channels (channel 16: temperature sensor, channel 17: internal reference voltage Vrefint) — the number of ADC pins actually available also depends on the chip package (e.g. the STM32F103C8T6 in LQFP48 brings out only about 10 ADC pins). The ADC supports several operating modes: Single, Continuous, Scan and Discontinuous. The conversion result is stored in a 16-bit data register (the actual data is 12 bits and can be left- or right-aligned).

Some other characteristics:
- 12-bit resolution, corresponding to a maximum value of 4095.
- Supports an interrupt on conversion complete.
- Single (one conversion) or Continuous (continuous conversion) mode.
- Self-calibration, and can be controlled by an external Trigger (Timer, EXTI, etc.).
- Fast conversion time: about 1us at the maximum ADC clock of 14MHz (14 ADC clock cycles in total: at least 1.5 sampling cycles + 12.5 conversion cycles).
- The ADC supply voltage (VDDA) is 2.4V → 3.6V; the input voltage must be within the reference range: VREF− ≤ VIN ≤ VREF+ (usually 0V ≤ VIN ≤ VDDA, e.g. 0V → 3.3V).
- Can be combined with DMA to increase throughput and reduce CPU load when converting many channels continuously.

Example: to measure a voltage in the range 0V → 3.3V, STM32 divides this range into 4096 levels (0 → 4095, since 2¹² = 4096): 0V reads as 0, 1.65V (mid-range) as ~2048, and 3.3V as 4095.

### ADC Configuration for the STM32F103 MCU

#### GPIO Configuration
![alt](../.assets/adc-gpio-pinout.png)

The ADC supports multiple channels (inputs), pre-mapped to the GPIO pins of the Ports. If an input channel from a GPIO is used, that pin must be configured in **AIN (Analog Input)** mode.

First, the ADC is clocked from RCC APB2. For the ADC to work, both the ADC block (to generate the sampling frequency) and the GPIO Port containing the input pin must be clocked.

![alt](../.assets/stm32f103-block-diagram.png)

#### ADC Configuration
The ADC configuration parameters are organized in the `ADC_InitTypeDef` struct:

- **ADC_Mode:** the ADC operating mode — Independent, or combining 2 ADCs (Dual mode, e.g. Interleaved/Alternate trigger); the ADC also supports 2 types of conversion sequence: **Regular** (converts the channels sequentially in the main schedule) and **Injected** (priority conversions, triggered separately by software or another trigger, which can interrupt the Regular sequence).
- **ADC_NbrOfChannel:** configures **the number of channels** to be converted in the Regular sequence (meaningful only when Scan mode is enabled). *(Note: the STM32F1 ADC supports up to 16 external channels + 2 internal channels — Vref and Temperature Sensor — but that is the number of physical channels available, not the value of this parameter.)*
- **ADC_ContinuousConvMode:** configures whether the ADC converts continuously. `ENABLE`: the ADC automatically starts a new conversion as soon as one finishes; `DISABLE`: the Start Conversion command must be called again for each reading.
- **ADC_ExternalTrigConv:** selects the external trigger source for conversions (Timer, EXTI, etc.); use `ADC_ExternalTrigConv_None` (or software triggering) if no external trigger is used.
- **ADC_ScanConvMode:** configures scanning through multiple channels in turn. `ENABLE` to scan several channels consecutively in one conversion run.
- **ADC_DataAlign:** configures the data alignment. Because the ADC result is 12 bits but is stored in a 16-bit register, choose left alignment (`ADC_DataAlign_Left`) or right alignment (`ADC_DataAlign_Right`).

In addition to the parameters above, the sampling time and the order of the channels in the scan sequence must be configured with this function:
```
ADC_RegularChannelConfig(ADC_TypeDef* ADCx, uint8_t ADC_Channel, uint8_t Rank, uint8_t ADC_SampleTime);
```
- **Rank:** the position of the channel in the Regular conversion sequence (1, 2, 3, etc.).
- **ADC_SampleTime:** the signal sampling time (in ADC clock cycles) for that channel.

The STM32F1 ADC also supports **Calibration** to reduce errors caused by internal capacitances. As recommended by the manufacturer, the ADC should be calibrated right after it is powered up, in this order:
1. Reset the calibration register with `ADC_ResetCalibration(ADC_TypeDef* ADCx)`, then wait for the reset to complete.
2. Start calibration with `ADC_StartCalibration(ADC_TypeDef* ADCx)` and wait until it finishes.
3. Once calibration is complete, ADC conversion can be started (`ADC_SoftwareStartConvCmd` or the configured trigger).

## DMA - Direct Memory Access

**DMA (Direct Memory Access)** is used to transfer data at high speed between peripherals and memory, or from memory to memory, without the CPU handling each byte.

DMA can control data transfers between SRAM and peripherals (e.g. UART) in both directions without going through the CPU data bus. As a result, data is transferred quickly, the CPU is freed for other tasks, and there is less risk of losing data when a peripheral receives continuously and the CPU cannot keep up.

![alt](../.assets/dma-overview.png)

DMA operates independently of the CPU's execution flow, so it can transfer data whenever there is a request signal, storing it in a predefined memory area. The user only needs to access that memory area to get the required data.

![alt](../.assets/dma-block-diagram.png)

### DMA Block Diagram in the STM32F1
The STM32F1 has 2 DMA controllers (DMA1, DMA2 — DMA2 exists only on high-density parts), each with several Channels, and each Channel is tied to a fixed set of peripherals that can use DMA (see the channel-peripheral mapping table in the datasheet):

![alt](../.assets/dma1-channel-requests.png)

Key characteristics of DMA on the STM32F1:
- Each Channel is configured independently.
- Each Channel is dedicated to DMA requests from a fixed set of peripherals, or to memory-to-memory transfers.
- 4 programmable priority levels per Channel.
- Data size per transfer: 1 byte, 2 bytes (Half Word) or 4 bytes (Word).
- Supports continuously repeated transfers (Circular mode).
- 3 status/interrupt flags for each channel: Half Transfer, Transfer Complete, Transfer Error (series with a FIFO add 2 more: FIFO Error, Direct Mode Error).
- Can access Flash, SRAM and the APB1 and APB2 peripheral buses.
- The number of data items per transfer is programmable up to 65535.
- Both DMA1 and DMA2 support memory-to-memory (M2M) transfers on their channels.

DMA has 2 operating modes:
- **Normal mode:** DMA transfers data until the declared count (`DMA_BufferSize`) is reached, then stops; to continue it must be restarted (call `DMA_Cmd` again or set the buffer size again).
- **Circular mode:** when DMA has transferred the declared amount of data, it automatically returns to the starting position and continues transferring (similar to a Ring Buffer).

### DMA Configuration
DMA transfers data between a peripheral and memory, so first the peripheral that will use DMA must be clocked and configured.

Unlike other peripherals, DMA is clocked from the AHB bus — both DMA1 and DMA2 use the AHB clock:

![alt](../.assets/stm32f103-block-diagram-dma.png)

The DMA parameters are configured in the `DMA_InitTypeDef` struct:

- **DMA_PeripheralBaseAddr:** the address of the peripheral that DMA reads data from or transfers data to.
- **DMA_MemoryBaseAddr:** the address of the memory area to write/read.
- **DMA_DIR:** the transfer direction — peripheral to memory, or memory to peripheral.
- **DMA_BufferSize:** the buffer size — the number of data items to transfer through DMA.
- **DMA_PeripheralInc:** whether the peripheral address is incremented automatically after each transfer.
- **DMA_MemoryInc:** whether the memory address is incremented automatically after each transfer.
- **DMA_PeripheralDataSize:** the data size (Byte/HalfWord/Word) on the peripheral side.
- **DMA_MemoryDataSize:** the data size (Byte/HalfWord/Word) on the memory side.
- **DMA_Mode:** the operating mode — Normal or Circular.
- **DMA_Priority:** the priority of the DMA channel.
- **DMA_M2M:** enables memory-to-memory transfers (between 2 memory areas) for the DMA channel.

After configuration, simply call the `DMA_Cmd()` function to enable the corresponding channel. The DMA controller then automatically transfers data and writes it to the specified memory area without CPU intervention.

## Flash Memory
Memory is where programs are stored and where the information the CPU is processing is kept. There are 2 basic types:
- **RAM (Random Access Memory):** holds the data the CPU is working with (variables, stack, etc.). The data in RAM is lost when power is removed (volatile memory).
- **ROM/EPROM/EEPROM/Flash:** stores the microcontroller's program (firmware), written when the program is flashed. The contents are retained on power loss or reset (non-volatile memory).

Quick comparison:

| | RAM | FLASH | EEPROM |
|---|---|---|---|
| Read/write speed | Fast, symmetric read/write | Fast read, **slow write** | Slower read/write than Flash |
| Data on power loss | **Lost** | Retained | Retained |
| Erase unit | No erase needed before writing | Must be erased by **Page** before rewriting; single bytes cannot be erased | Can be erased/written byte by byte |
| Read/write unit | Byte | 2/4-byte blocks (Half word/Word) | Byte |

![alt](../.assets/flash-memory-map.png)

### Program Memory
- In the standard ARM Cortex-M memory map, the first 512MB of the address space (0x0000_0000 – 0x1FFF_FFFF) is reserved for the **Code region** (which contains the program Flash) — this is the size of the allocated address range, not the chip's actual Flash capacity (the STM32F103C8 has only 64KB of physical Flash).
- **System Memory:** a ROM area reserved for the Bootloader, programmed by the manufacturer during chip production. This Bootloader allows programs to be loaded through certain peripherals such as USART, USB and CAN.
- **Option Bytes:** contain configuration bits for some MCU features, e.g. Flash Read/Write Protection, Watchdog configuration, etc.

### Flash Memory Structure
On ARM Cortex-M the code memory address starts at `0x00000000`, but on STM32 the program Flash is mapped (aliased) to `0x08000000`. Once a program is flashed, the CPU runs from this address by default: the initial value of the MSP (Main Stack Pointer) is read from `0x08000000`, and the exception entries of the Vector Table start at `0x08000004`, the first being the address of the `Reset_Handler` function.

![alt](../.assets/flash-program-layout.png)

Flash memory is organized into a Main Block of up to 128KB (or 64KB depending on the chip). Because the number of write/erase cycles affects Flash lifetime, and for easier management, STM32 Flash is divided into **Pages** (1KB each): 128KB Flash has 128 Pages, 64KB Flash has 64 Pages — plus a separate Information Block (containing System Memory and Option Bytes). The Main Block starts at address `0x08000000`.

![alt](../.assets/flash-page-organization.png)

Characteristics of Flash operations:
- Flash can be **written** by Word (4 bytes) or Half Word (2 bytes), but can only be **erased** by Page (individual bytes/words cannot be erased).
- Because Flash also holds the main program, if you want to store data in Flash (EEPROM emulation), choose Pages at the end of the memory (e.g. Page 63 or Page 127 depending on the chip capacity) to avoid overwriting the code area.
- **Reading data** from Flash is simple: just access the address directly.
- **Writing data** is more complex: the entire Page containing the address must be erased first, and only then can new data be written (by Word or Half Word).

Because Flash holds the running program, it has a **LOCK/UNLOCK** mechanism to prevent accidental writes/erases: after reset, Flash is always in the LOCK (protected) state; the user must call an UNLOCK function before writing/erasing, and should LOCK it again afterwards to avoid unintended writes/erases. The SPL library provides the `stm32f10x_flash.h` file with ready-made functions for Flash operations.

### Flash LOCK and UNLOCK Functions
- **`FLASH_Unlock(void)`:** unlocks the Flash program/erase controller for the whole memory.
- **`FLASH_UnlockBank1(void)`:** the same, but unlocks only Bank 1. The STM32F103C8T6 has only 1 Flash Bank, so this is equivalent to `FLASH_Unlock()`.
- **`FLASH_UnlockBank2(void)`:** unlocks Bank 2 (only on chips with large Flash divided into several Banks).
- The Unlock functions must be called **before** erasing or writing data to Flash.
- **`FLASH_Lock(void)`:** locks the program/erase controller again for the whole Flash memory.
- **`FLASH_LockBank1(void)` / `FLASH_LockBank2(void)`:** locks Bank 1 or Bank 2 respectively (the STM32F103C8T6 has only 1 Bank).
- The Lock functions should be called **after** erasing/writing, to return Flash to the protected state.

Example of a Flash erase function: Flash is unlocked with `FLASH_Unlock()`, and after erasing, `FLASH_Lock()` returns the memory to the Lock state:
```c
void Flash_Erase(uint32_t addresspage) {
    // Unlock the Flash memory to allow writing or erasing data.
    FLASH_Unlock();

    // TODO: call the corresponding Page erase function, e.g. FLASH_ErasePage(addresspage);

    // Lock the Flash memory again to protect data from accidental overwriting or erasing.
    FLASH_Lock();
}
```

### Flash Erase Functions
Flash can only be erased by Page (1KB per Page on this STM32F103) or by erasing a whole Bank (the STM32F103C8T6 has only 1 Bank):
- **`FLASH_Status FLASH_EraseAllBank1Pages(void)`:** erases all Pages in Bank 1.
- **`FLASH_Status FLASH_EraseAllBank2Pages(void)`:** erases all Pages in Bank 2.
- **`FLASH_Status FLASH_EraseAllPages(void)`:** erases the entire Flash.
- **`FLASH_Status FLASH_ErasePage(uint32_t Page_Address)`:** erases 1 specific Page, starting at address `Page_Address`.

Flowchart of the Flash erase process:

![alt](../.assets/flash-page-erase-flowchart.png)

1. Check the Flash LOCK flag — if it is Locked, Unlock it before continuing.
2. After Unlocking, set the `CR_PER` (Page Erase) bit to 1.
3. Write the address of the Page to erase to the FAR register (Flash Address Register).
4. Set the `CR_STRT` bit to 1 to start erasing.
5. Check the BSY flag and wait until erasing is complete.

After erasing, the Flash area is ready for new data. Flowchart of the write process:

![alt](../.assets/flash-programming-flowchart.png)

1. As with erasing, first check the LOCK flag.
2. After confirming that Flash is Unlocked, set the `CR_PG` (Programming) bit to 1.
3. Write the data to the corresponding address.
4. Check the BSY flag to wait for the write to complete.

**`FlagStatus FLASH_GetFlagStatus(uint32_t FLASH_FLAG)`:** returns the status of a Flash flag — here used to check `FLASH_FLAG_BSY`, which indicates that Flash is busy erasing/writing (set = 1 while busy).

A function that erases 1 Flash Page can then be written as follows:
```c
void Flash_Erase(uint32_t addresspage) {
    // Unlock the Flash memory to allow writing or erasing data.
    FLASH_Unlock();
    
    // Erase the Flash page at the specified address (addresspage).
    FLASH_ErasePage(addresspage);
    
    // Wait until erasing is complete (check the busy flag - BSY).
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // Lock the Flash memory again to protect data from accidental overwriting or erasing.
    FLASH_Lock();
}
```
The `addresspage` parameter is the start address of the Page to erase. With Pages numbered from 0 and 1KB (1024 bytes) each: Page index 0 is at address `0x08000000`; Page index N is at address `0x08000000 + N*1024` (e.g. Page index 63 — the last Page of a 64KB Flash — is at `0x08000000 + 63*1024`). After erasing, the corresponding Flash area is ready to be written.

### Flash Write Functions
Data can be written to Flash in blocks of 2 or 4 bytes with the following functions:
- **`FLASH_Status FLASH_ProgramHalfWord(uint32_t Address, uint16_t Data)`:** writes 2 bytes (Half Word) of data to address `Address`.
- **`FLASH_Status FLASH_ProgramWord(uint32_t Address, uint32_t Data)`:** writes 4 bytes (Word) of data to address `Address`.

The `Flash_WriteInt` function writes 1 integer value (16 bits) to Flash, i.e. 2 bytes of data:
```c
void Flash_WriteInt(uint32_t address, uint16_t value) {
    // Unlock the Flash memory to allow writing data.
    // If it is not unlocked, the write is rejected.
    FLASH_Unlock();
    
   // Write the 16-bit value (2 bytes) to the address specified by address.
   // The address must be 2-byte aligned (0x00, 0x02, 0x04, etc.). Otherwise an error may occur or the written data may be incorrect.
    FLASH_ProgramHalfWord(address, value);

    // Wait until the write is complete (check the busy flag - BSY).
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // Lock the Flash memory again to protect data from accidental overwriting or erasing.
    FLASH_Lock();
}
```
Similarly, the `Flash_WriteFloat` function writes 1 float value (32 bits) to Flash, i.e. 4 bytes of data:
```c
void Flash_WriteFloat(uint32_t address, float value) {
    // Unlock the Flash memory to allow writing data.
    FLASH_Unlock();

    // Declare a 4-byte (32-bit) array to hold the float value.
    uint8_t data[4];

    // Cast the pointer to assign the float value to the byte array.
    *(float*)data = value;

    // Write the 32-bit value (Word) to the specified Flash address.
    FLASH_ProgramWord(address, *(uint32_t*)data);

    // Wait until the write is complete (check the busy flag - BSY).
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // Lock the Flash memory again to protect data from accidental overwriting or erasing.
    FLASH_Lock();
}
```
Here the float value is converted through a 4-byte array (`uint8_t data[4]`) and then written with the `FLASH_ProgramWord` function.

The `Flash_WriteNumByte(uint32_t address, uint8_t *data, int num)` function writes a sequence of `num` bytes from the `data` pointer to Flash, starting at address `address`:
```c
// Write a number of data bytes to Flash memory.
void Flash_WriteNumByte(uint32_t address, uint8_t *data, int num){	
	// Unlock the Flash memory to allow writing data.
	FLASH_Unlock();

	// Create a 16-bit pointer to process the data by half-words.
	uint16_t *ptr = (uint16_t*)data;

	// Loop over each pair of bytes (2 bytes at a time) and write it to Flash.
	for(int i=0; i<((num+1)/2); i++){
		// Write 16 bits (a half-word) to the specified Flash address.
		FLASH_ProgramHalfWord(address+2*i, *ptr);
		// Advance the pointer to the next pair of bytes.
		ptr++;
	}

	// Lock the Flash memory again after writing is finished.
	FLASH_Lock();
}
```
Reading data from Flash is much simpler: just cast the address to a pointer and read the value — **no Unlock/Lock needed**, because the LOCK mechanism only blocks erasing/writing (the CR register) and does not affect reading (Flash can always be read directly over the bus like ordinary memory):
```c
// Read a 16-bit value from Flash memory.
uint16_t Flash_ReadInt(uint32_t address){
	// Read the data at the specified address and return it as a uint16_t.
	return *(uint16_t *) (address);
}
```
The `Flash_ReadFloat` function reads 4 bytes at an address and returns them as a float value:
```c
float Flash_ReadFloat(uint32_t address){
	// Read the data at the specified address as 32 bits (4 bytes).
	uint32_t data = *(__IO uint32_t*)(address);

	// Reinterpret the 32-bit data as a float and return the result.
	return *(float*)(&data);
}
```
The `Flash_ReadNumByte` function reads a sequence of `num` bytes starting at address `address` into the `data` buffer:
```c
// Read a number of data bytes from Flash memory.
void Flash_ReadNumByte(uint32_t address, uint8_t *data, int num) {
    for (int i = 0; i < num; i++) {
        // Read each byte at address address + i and store it in the data buffer.
        data[i] = *(uint8_t *)(address + i);
    }
}
```
> **Note**: the original version of this README mistakenly repeated the `Flash_WriteNumByte` code in the "read function" section (it also called `FLASH_Unlock()`/`FLASH_Lock()` unnecessarily, and placed `FLASH_Lock()` after the `return` statement so it was never executed — dead code). The `Flash_ReadNumByte` code above has been rewritten to read data correctly.

In summary, writing data to Flash takes 2 steps: call `Flash_Erase` to erase the Page containing the target area, then call the corresponding `Flash_Write...` function to write the new data. Reading is simpler: just call a `Flash_Read...` function to get the value directly from the Flash address.

## CAN

**Controller Area Network (CAN)** is a serial protocol with strong support for **distributed real-time control systems**.

It is widely used, especially in the automotive industry, and allows microcontrollers and devices to communicate directly without a host computer.

![](../.assets/can-bus-in-vehicle.png)

### Architecture

#### 1. Bus topology

The CAN protocol uses a **bus topology** to connect devices (**nodes**). All devices are connected in parallel to a shared pair of wires called the **CAN bus**.

CAN uses 2 main signal wires:
- **CANH (CAN High)**: the high signal wire.
- **CANL (CAN Low)**: the low signal wire.

The signal on the CAN bus uses **differential signaling**: information is encoded in the voltage difference between the CANH and CANL wires, rather than in the absolute voltage of one wire relative to ground. This has 2 benefits:
- **Good noise immunity**: environmental noise affects both wires almost equally, so the difference between them is barely affected — the receiver easily rejects common-mode noise.
- **Stable transmission over long distances**: the CAN bus can carry signals reliably at high speed over distances of up to hundreds of meters (maximum speed and distance are inversely related — see the section on transmission speed).

#### 2. Termination Resistors and Characteristic Impedance

When a signal travels along a cable and meets a change in impedance (such as at the end of the wire), it is reflected back. This causes noise or distortion of the signal.

120 ohm resistors are placed at both ends of the line to:
- Match the characteristic impedance of the cable (120 ohm).
- Absorb the signal instead of letting it reflect back.

Characteristic impedance is a property of the cable that depends on:
- The diameter of the conductors.
- The distance between the two wires (CANH and CANL).
- The type of insulation between the two wires.

![](../.assets/can-bus-topology-and-node.png)

These two signal wires are usually twisted together (twisted pair), which helps to:
- **Reduce noise from the environment**: when the wires are twisted, each section of the pair picks up noise with nearly symmetric direction and strength, cancelling most of the electromagnetic interference when the differential signal is computed.
- **Reduce crosstalk**: twisting spreads crosstalk evenly along the cable instead of letting it accumulate at one point.

#### 3. CAN Node
Each CAN node needs an MCU connected to a **CAN Controller**. The CAN Controller is connected to a **CAN Transceiver** through a serial transmit line TX and a serial receive line RX.

- **Microcontroller (MCU)**: performs the Node's main control function — configures the CAN Controller, passes data to be sent to the CAN Controller, and takes received data from the CAN Controller for processing.
- **CAN Controller**: handles data transmission/reception, error detection, bit timing, etc. according to the CAN standard; outputs digital data (logic 0/1) on the TX pin and receives digital data on the RX pin.
- **CAN Transceiver**: converts the digital signal (logic 0/1) on the TX line into an analog (differential) signal on the CAN bus, and conversely converts the analog signal on the CAN bus (CANH, CANL) into a digital signal on the RX line.

![](../.assets/can-node-ecu.svg)

#### 4. Signals on the CAN Bus
The CAN Transceiver converts between digital signals (to and from the CAN Controller) and differential analog signals (to and from the CAN bus). In the CAN protocol:
- The **dominant** level corresponds to logic **0**.
- The **recessive** level corresponds to logic **1**.

There are 2 CAN speed standards based on the differential voltage levels:

**CAN High Speed** (ISO 11898-2):
- Speeds from 125 kb/s to 1 Mb/s.
- The differential voltage (CANH − CANL) is ~2V at the dominant level and ~0V at the recessive level.

![](../.assets/can-high-speed-voltage-levels.svg)

> Image source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISO11898-2.svg), author EE JRW, license [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

**CAN Low Speed / Fault Tolerant** (ISO 11898-3):
- Maximum speed of 125 kb/s, but better fault tolerance (it can still operate when one of the two wires is broken or shorted).
- Dominant level: CANH ~3.6V, CANL ~1.4V (differential voltage ~2.2V). Recessive level: CANH ~0V, CANL ~5V (differential voltage ~−5V) — unlike CAN High Speed, where both wires sit at ~2.5V when recessive.

![](../.assets/can-low-speed-voltage-levels.svg)

> Image source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISO11898-3_Waveform.svg), author EE JRW, license [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The differential nature of the CAN bus signal ensures immunity to electromagnetic interference, because common noise affects both wires at the same time and with the same strength — so when the difference between the 2 wires is taken, the common noise is removed. This is also why CAN wires are usually twisted: noise then affects both wires more evenly.

#### 5. Bus Arbitration
When a node sends a message, it is broadcast to all other nodes on the bus. However, not every node processes the message. Each node uses a filter to check whether the message is relevant to it.

**Arbitration** is an important feature of CAN: when a node sends a message, it is broadcast to all other nodes on the bus, and each node uses its own filter to decide whether to process it. When several nodes want to send data at the same time:
- Each CAN message has a priority ID. Because a dominant bit (0) always wins over a recessive bit (1) when 2 nodes drive different levels onto the bus at the same time, the node whose ID has the **smaller numeric value** (i.e. higher priority) gains access to the bus and sends its message first.
- Other nodes with larger IDs (lower priority) detect that they have been overridden (lost arbitration), stop sending, switch to receive mode, and wait for the next opportunity.
- Arbitration takes place without losing data or disrupting other nodes — CAN is therefore described as having **non-destructive arbitration**.

![](../.assets/can-arbitration.png)

### CAN Frames
The CAN standard defines 4 Frame types:
- **Data Frame**: used when a node wants to send data to other nodes.
- **Remote Frame**: used to request that another node send a Data Frame.
- **Error Frame** and **Overload Frame**: used for error/overload handling.

#### CAN Frame
CAN data is transmitted in Frames. The general frame format is as follows:

![](../.assets/can-data-frame-format.png)

##### 1. Data Frame
Used to transmit data, in two forms: **Standard Frame** (11-bit ID) and **Extended Frame** (29-bit ID):

![](../.assets/can-data-frame-standard-extended.png)

A Data Frame has 7 fields:

- **Start of Frame (SOF):** 1 dominant bit (0), marking the start of the frame.
- **Arbitration Field:** the format differs between standard and extended frames:
	- *Standard frame:* 12 bits, consisting of the 11-bit ID and 1 RTR bit.
	- *Extended frame:* 32 bits, consisting of the 29-bit ID, 1 SRR bit, 1 IDE bit and 1 RTR bit.
	- **RTR (Remote Transmission Request):** distinguishes Data Frames from Remote Frames — always 0 (dominant) for a Data Frame and always 1 (recessive) for a Remote Frame. If a Data Frame and a Remote Frame with the same ID are sent at the same time, the Data Frame (RTR=0, dominant) wins arbitration and takes priority.
	- **SRR (Substitute Remote Request):** only in extended frames, always 1 (recessive) — it takes the position of the standard frame's RTR bit so that arbitration works consistently between the 2 frame types.
- **Control Field:** differs between the 2 frame types:
	- Standard frame: IDE, r0 and DLC (Data Length Code).
	- Extended frame: r1, r0 and DLC.
	- Bits r0, r1 (reserved bits): the sender must transmit them as dominant (0); the receiver accepts both dominant and recessive.
	- **DLC:** 4 bits, specifying the number of bytes in the data field — only values from 0 to 8.
- **Data Field:** 0 to 8 bytes long, according to the DLC value in the control field.

![](../.assets/can-dlc-data-field.png)

- **Cyclic Redundancy Check Field (CRC):** 16 bits, divided into 2 parts:
	- CRC Sequence: the 15-bit CRC sequence.
	- CRC Delimiter: 1 recessive bit separating the CRC field from the ACK field.

![](../.assets/can-crc-ack-field.png)

- **Acknowledge Field (ACK):** 2 bits:
	- ACK Slot: 1 bit — the sender always transmits it as recessive. If one or more nodes receive the message correctly (no errors, CRC matches), they overwrite this bit with a dominant bit to signal ACK to the sender.
	- ACK Delimiter: 1 bit, always recessive. The ACK Slot bit therefore always lies between the 2 recessive bits of the CRC Delimiter and the ACK Delimiter.
- **End of Frame (EOF):** signals the end of a Data Frame or Remote Frame, consisting of 7 recessive bits.

##### 2. Remote Frame
- A Remote Frame is used to request data — it requests a Data Frame from any node on the bus.
- A Remote Frame has the same structure as a Data Frame, with 2 important differences:
	- It is explicitly marked as a Remote Frame (the RTR bit in the Arbitration field is recessive).
	- It has no data field (the Data Field is empty, although the DLC still declares the number of data bytes expected in the response).
- Remote Frames can be in either format: standard or extended.

![](../.assets/can-remote-frame-standard.png)

![](../.assets/can-remote-frame-extended.png)

##### 3. Error Frame
An Error Frame is generated automatically by a CAN node when it detects an error during communication. Its purpose is to notify the other nodes on the network of the error and request that the transmission be restarted. Error Frames are not sent directly by the user; the CAN hardware automatically detects errors and generates them.

Each CAN node has 3 error states, based on its internal Error Counters:
- **Error Active**: the normal state; the node can actively signal errors by transmitting 6 dominant bits (Active Error Flag), directly overwriting the bus.
- **Error Passive**: the node has encountered many errors (exceeded a threshold), so it may no longer actively seize the bus with dominant bits to signal errors — it only transmits 6 **recessive** bits (Passive Error Flag), which barely affect other nodes unless the bus is idle.
- **Bus Off**: the node enters this state when the accumulated error count exceeds an even higher threshold — it is completely disconnected from the bus.

Structure of an Error Frame:
- **Error Flag**: 6 bits — dominant if the node is in the Active state, or recessive if it is in the Passive state.
- **Error Delimiter**: 8 recessive bits, separating the Error Frame from other frames.

![](../.assets/can-error-frame.png)

An Error Frame occurs when a node detects one of the following errors during data transmission:
- Bit Error: occurs when a node detects that the bit it transmitted differs from the bit it received.
- CRC Error: occurs when the CRC check fails.
- ACK Error: occurs when the node does not receive an ACK signal from other nodes.
- Form Error: occurs when a field in the frame does not follow the correct CAN format.
- Stuff Error: occurs when there are more than 5 consecutive identical bits in a frame (CAN uses Bit stuffing to avoid this).

When any error is detected, the node transmits an Error Frame, and the other nodes on the CAN network pause communication and process the frame again.

##### 4. Overload Frame
An Overload Frame is a special frame used to delay data transmission when a node needs more processing time. It contains no data and only signals that the node is overloaded and needs time before continuing — this prevents other frames from being sent too quickly and lets the overloaded node finish processing earlier frames.

Overload Frames are not sent by the user; the CAN hardware generates them automatically when needed, for example when:
- The receiving node's FIFO buffer is full and it needs more time to process the received data.
- The node must finish some internal processing before receiving another data frame.

Structure of an Overload Frame:
- **Overload Flag**: 6 dominant bits, signalling the overload state.
- **Overload Delimiter**: 8 recessive bits, separating the Overload Frame from other frames.

![](../.assets/can-overload-frame.png)

### CAN Transmission Speed and Physical Limits
CAN is designed to work efficiently in embedded systems, with reliable data transmission and low latency. The main factors affecting CAN network performance are the transmission speed (baud rate), the bus length and the termination resistors — all closely related.

#### 1. CAN Baud Rate
The baud rate is the data transmission speed on the CAN bus, usually measured in kbps (kilobits per second) or Mbps (megabits per second). It determines the communication speed between devices on the network and depends on the processing capability of the system as well as the bus length.

CAN networks support baud rates from 10 kbps to 1 Mbps.
- 10 kbps: the lowest speed, usually used in systems that need only slow communication but over long distances.
- 1 Mbps: the highest speed, usually used in applications that require fast communication, such as automotive systems or robots.

Effects of the baud rate:
- Maximum bus length: the higher the speed, the shorter the maximum bus length, because of the signal propagation time on the bus. When high-speed transmission is needed, the system must accept a shorter bus to keep the signal accurate and synchronized.
- Latency: the higher the baud rate, the lower the latency on the network, which improves the responsiveness of the system.

#### 2. Maximum CAN Bus Length
The bus length in a CAN network is limited by the baud rate and the quality of the wiring. The combination of transmission speed and bus length determines whether signals are transmitted correctly and how reliable the network is.
- The higher the speed, the shorter the bus: the signal propagation time on the wire must be less than a certain amount to ensure that all nodes on the bus receive the signal in sync.
- As the baud rate increases, the bit time becomes shorter, meaning the signal must reach the receiving nodes sooner. The maximum bus length must therefore be reduced so that the propagation time suits the baud rate.

### CAN Configuration and Setup

#### 1. Setting the CAN Baud Rate
The baud rate is the data transmission speed on the CAN bus, measured in bits per second (bps). Setting it accurately is an important step because it directly affects data transmission and the bus length.

![](../.assets/can-bit-segments.png)

**Sample Point**:
- The sample point is the moment when the signal on the CAN bus is read to determine the value of a bit (dominant or recessive). The sample is usually taken towards the end of each bit to make sure the signal has settled.
- The position of the sample point is expressed as a percentage of the bit time. The ideal sample point is usually at about 75% to 90% of the bit time.

**Time Segments**: an important element for synchronizing and adjusting communication timing between nodes on the CAN bus. A bit in a CAN network is divided into time segments:
- **Sync Segment**: the first segment of each bit, with a fixed length of 1 time quantum (TQ). It synchronizes all nodes on the bus, ensuring that they all recognize the start of a bit at the same moment. The receiving node detects the signal edge (rising or falling) in this segment and adjusts its own timing to stay synchronized with the other nodes.
- **Propagation Segment**: compensates for the time the signal needs to propagate across the CAN bus from the sending node to the receiving node. This time depends on the bus length and the transmission speed. The Propagation Segment is configured to cover both the propagation delay and the processing delay of the CAN hardware.
- Phase Segment 1 (PS1) and Phase Segment 2 (PS2): these two segments are used to synchronize the signal and compensate for small timing deviations or delays during transmission.
    - PS1 is the time segment before the sample point. It lets the node adjust when it reads the signal so as to synchronize with the actual signal on the bus.
    - PS2 is the time segment after the sample point. It can be lengthened or shortened to compensate for small deviations between nodes, keeping all nodes synchronized. This segment ends the bit.
    - Both PS1 and PS2 can be adjusted flexibly according to the timing changes needed for accurate signal sampling.

![](../.assets/can-bit-time-quanta.png)

#### 2. CAN Filters
In CAN, nodes can receive many messages, but not all of them are relevant to every node. CAN filters let nodes select and receive only the messages they need, based on the message ID or other criteria.

Role of CAN filters:
- Message selection: CAN filters let nodes pick out the messages they need and ignore irrelevant ones. This reduces the load on the microcontroller, which processes only the data it needs.
- Less data to process: by receiving only messages with specific IDs, a node reduces the amount of data it must process, helping the network operate more efficiently.

CAN filters work with two main components:
- **Mask**: specifies which bits of the message ID must be checked.
- **Filter**: compared with the bits of the message ID. If the bits selected by the mask match, the message is accepted and processed.

**Mask:** a sequence of bits — a 1 means the corresponding ID bit must be checked, and a 0 means it is ignored (don't care). The Mask defines the range of IDs the node is interested in.

**Filter:** the value that the ID bits (those the Mask selects for checking) must match. If the message ID matches the Filter at the bit positions selected by the Mask, the message is accepted; otherwise it is ignored.

### CAN on the STM32F103

#### 1. Peripheral Clock Configuration
First, enable the clock for CAN1 and the required GPIO pins (PA11 and PA12 on the STM32F103):
```c
void CAN_Clock_Configuration()
{
	/* Active Clock for CAN1 and GPIOA */
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_CAN1,ENABLE);
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
}
```
#### 2. GPIO Configuration for CAN
After enabling the clocks for CAN1 and GPIOA, the next step is to configure the GPIO pins (PA11 and PA12) for CAN communication. PA11 is used for CAN_RX (receiving data) and PA12 for CAN_TX (transmitting data).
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
- `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;` configures PA11 as an input with Pull-up (i.e. when there is no CAN signal, the pin stays high).
- `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;` configures PA12 as an Alternate Function Push-Pull pin, allowing the microcontroller to output the CAN signal.

#### 3. CAN Configuration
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
**CAN mode configuration**:
- `CAN_TTCM = DISABLE;`: disables Time Trigger Communication Mode.
- `CAN_ABOM = ENABLE;`: enables automatic Bus-Off management. This automatically recovers CAN when the microcontroller goes "bus-off" (unable to transmit data).
- `CAN_AWUM = ENABLE;`: enables Automatic Wake-up Mode. When CAN is in sleep mode, it is woken automatically when a signal arrives.
- `CAN_NART = DISABLE;`: does not disable automatic retransmission (NART = No Automatic Retransmission), i.e. retransmission **remains enabled**. If a transmission fails, the data is retransmitted automatically.
- `CAN_RFLM = DISABLE;`: disables Receive FIFO Locked mode. That mode locks the FIFO when there is no space left in the buffer.
- `CAN_TXFP = DISABLE;`: disables FIFO priority for transmission.
- `CAN_Mode = CAN_Mode_Normal;`: normal CAN mode, allowing data to be transmitted and received on the CAN network.

**Bit Timing configuration**:
- `CAN_SJW = CAN_SJW_1tq;`: sets the Synchronization Jump Width to 1 time quantum (tq). This is the size of the jump allowed during synchronization.
- `CAN_BS1 = CAN_BS1_11tq;`: sets Bit Segment 1 to 11 time quanta (tq). This segment consists of the Propagation Segment and Phase Segment 1, before the sample point.
- `CAN_BS2 = CAN_BS2_3tq;`: sets Bit Segment 2 to 3 time quanta (tq). This segment is Phase Segment 2, after the sample point. With this configuration, the sample point is at (1 + 11) / (1 + 11 + 3) = 80% of the bit time.
- `CAN_Prescaler = 6;`: the frequency divider is set to 6 — the CAN baud rate is calculated from the CAN clock frequency divided by the prescaler and the total number of time quanta per bit (see the formula below).

**Bit Rate calculation:**

```
Bit Rate = Can_Clock / (Prescaler * (Sync Segment + BS1 + BS2))     (bit/s)
Bit Time = (Prescaler * (Sync Segment + BS1 + BS2)) / Can_Clock     (seconds)
```
*(The Sync Segment is always 1 time quantum; note the parentheses — the Prescaler is multiplied by the total number of time quanta before dividing Can_Clock, not evaluated separately from left to right.)*

#### 4. CAN Filter Configuration
```C
void CAN_FilterConfiguration(void) {
    CAN_FilterInitTypeDef CAN_FilterInitStructure;

    CAN_FilterInitStructure.CAN_FilterNumber = 0;  // Filter Number
    CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdMask;  // Filter mode: filter by ID Mask
    CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_32bit;  // Filter scale: 32 bit
    CAN_FilterInitStructure.CAN_FilterIdHigh = 0x321 << 5;  // Standard ID 0x321 (shifted into the 11-bit ID position)
    CAN_FilterInitStructure.CAN_FilterIdLow = 0x0000;
    CAN_FilterInitStructure.CAN_FilterMaskIdHigh = 0xFFE0;  // Mask matching all 11 bits of the ID
    CAN_FilterInitStructure.CAN_FilterMaskIdLow = 0x0000;
    CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_FIFO0;  // Store in FIFO0
    CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;  // Enable the filter

    CAN_FilterInit(&CAN_FilterInitStructure);  // Initialize the CAN filter
}
```
- **`CAN_FilterNumber = 0`**: filter number 0 (the first filter in the list).
- **`CAN_FilterMode = CAN_FilterMode_IdMask`**: filters by ID combined with a Mask (ID Mask mode).
- **`CAN_FilterScale = CAN_FilterScale_32bit`**: uses a 32-bit filter, which can filter both standard IDs (11 bits) and extended IDs (29 bits).
- **`CAN_FilterIdHigh = 0x321 << 5`**: standard ID 0x321. Because the 32-bit filter register holds the standard ID in its top 11 bits (bits 31-21), the ID must be shifted left by 5 bits to be in the correct position.
- **`CAN_FilterIdLow = 0x0000`**: the low part of the filter (unused when filtering only by standard ID).
- **`CAN_FilterMaskIdHigh = 0xFFE0`**: a mask matching all 11 bits of the standard ID (0xFFE0 = 11 consecutive `1` bits at bits 31-21) — meaning the received ID must match 0x321 exactly.
- **`CAN_FilterMaskIdLow = 0x0000`**: the low part of the mask.
- **`CAN_FilterFIFOAssignment = CAN_FIFO0`**: messages that match the filter are stored in FIFO0.
- **`CAN_FilterActivation = ENABLE`**: enables this filter.

#### 5. CAN Transmit Function
```C
void CAN_TransmitData(uint8_t* data, uint8_t length) {
    CanTxMsg TxMessage;

    // Set the Standard ID
    TxMessage.StdId = 0x321;  

    // Set the request type: Data frame
    TxMessage.RTR = CAN_RTR_DATA;  

    // Set the ID type: Standard ID
    TxMessage.IDE = CAN_ID_STD;  

    // Set the data length (Data Length Code)
    TxMessage.DLC = length; 

    // Copy the data into the CAN message
    for (int i = 0; i < length; i++) {
        TxMessage.Data[i] = data[i];
    }

    // Transmit the CAN message
    uint8_t mailbox = CAN_Transmit(CAN1, &TxMessage); 

    // Wait until the transmission is complete
    while (CAN_TransmitStatus(CAN1, mailbox) != CAN_TxStatus_Ok);
}
```
Explanation of the CAN message configuration (`CanTxMsg TxMessage`):
- **`TxMessage.StdId = 0x321`**: the standard ID of the message being sent.
- **`TxMessage.RTR = CAN_RTR_DATA`**: specifies a Data Frame (as opposed to `CAN_RTR_REMOTE`, used for Remote Frames).
- **`TxMessage.IDE = CAN_ID_STD`**: uses a Standard ID (11 bits) — STM32 supports both standard and extended IDs (`CAN_ID_EXT`, 29 bits).
- **`TxMessage.DLC = length`**: the data length (Data Length Code), up to 8 bytes.
- The data from the `data` array is copied into `TxMessage.Data[]` by the `for` loop.
- **`CAN_Transmit(CAN1, &TxMessage)`**: sends the message through one of the "mailboxes" (transmit buffers in the CAN hardware) and returns the index of the mailbox used so that its status can be checked later.
- **`while (CAN_TransmitStatus(CAN1, mailbox) != CAN_TxStatus_Ok)`**: waits until the mailbox reports a successful transmission.

#### 6. CAN Receive Function

This function waits for a CAN message to be available in the CAN FIFO buffer, receives it (`CAN_Receive` releases the FIFO itself so that new messages can be received) and stores the message data in the buffer.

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
- **`while(CAN_MessagePending(CAN1, CAN_FIFO0) < 1);`**: `CAN_MessagePending` returns the number of messages pending in FIFO0. If there are none (< 1), the `while` loop keeps the program waiting here until at least 1 new message arrives.
- **`CanRxMsg RxMessage;`**: declares the `RxMessage` variable to hold the received message information (data, length, ID, etc.).
- **`CAN_Receive(CAN1, CAN_FIFO0, &RxMessage);`**: receives a message from FIFO0 of CAN1, stores all its information in `RxMessage`, then releases FIFO0 so that new messages can be received.
- **`for (int i = 0; i < RxMessage.DLC; i++) { data[i] = RxMessage.Data[i]; }`**: copies `RxMessage.DLC` bytes of data from `RxMessage.Data` to the `data` buffer passed to the function.
- Do not call `CAN_FIFORelease()` after `CAN_Receive()`: this SPL function already releases the FIFO, and calling it again may discard the next pending message.

## LIN
**LIN (Local Interconnect Network)** was created to reduce the complexity and cost of communication between simple electronic devices in a vehicle.

LIN is typically used for non-safety-critical vehicle functions such as power windows, lights, electric mirrors, air conditioning, etc.

![alt image](../.assets/lin-bus-network.webp)

Key characteristics:
- **Master - Slave** model: there is only 1 Master on each LIN bus, and there can be many Slaves.
- Slave nodes respond only when requested by the Master (they never send on their own initiative).
- The Master polls each Slave in turn according to a schedule table to collect data.
- In the vehicle architecture, the LIN Master is usually a gateway node that can gather data from the Slaves and put it on the CAN bus, connecting to other LIN/CAN networks.
- LIN is based on (asynchronous) UART transmission: each character consists of 1 start bit, 8 data bits, no parity bit or an optional one, and 1 stop bit.

### LIN Frame Structure
![alt image](../.assets/lin-frame-structure.png)

##### 1. Break Field
The first part of a LIN frame: a run of 0 bits longer than a normal UART character (at least 13 nominal bit times). It tells the Slaves that a new frame is about to begin and helps resynchronize their receive state — because LIN is asynchronous, the Break Field plays an important role in synchronizing the nodes on the bus. When the Master sends a Break, all Slaves stop their current activity and prepare to receive new data; the Break is longer than a standard character so that every Slave can recognize it.

##### 2. Sync Field
The second byte of the frame, always with the fixed value `0x55` (`01010101` in binary). The Slave uses this byte as a reference pattern to calibrate (measure and adjust) its baud rate to match the Master — because LIN is based on asynchronous UART, the nodes must synchronize their speeds themselves. The value `0x55` was chosen because its evenly alternating 0/1 bits make it easy for the Slave to measure the width of 1 bit accurately and detect speed deviations.

##### 3. Identifier Field (ID)
Contains information about the frame type and determines which Slave must respond. It consists of 6 ID bits and 2 parity bits:
- **6 ID bits** (bits 0-5): identify the message type/action, allowing up to 64 different IDs.
- **2 Parity bits** (bits 6-7): used to detect single-bit errors when the ID is transmitted, calculated as follows:
	- `P0 = ID0 ⊕ ID1 ⊕ ID2 ⊕ ID4`
	- `P1 = ¬(ID1 ⊕ ID3 ⊕ ID4 ⊕ ID5)` (the inverse/NOT of the XOR result)

##### 4. Data Field
Contains the main data (control commands, device status, sensor data, etc.), 2 to 8 bytes long depending on the message type — LIN allows up to 8 bytes per frame, but 2- or 4-byte frames are also common in simple systems.

##### 5. Checksum Field
The last byte of the frame, used to detect transmission errors and ensure the data was not altered in transit. LIN has 2 types of checksum:

**Classic Checksum:**
- Used for LIN 1.x frames, calculated only over the bytes in the Data field (excluding the ID byte).
- The checksum is the one's complement of the sum of the data bytes (added with end-around carry).

**Enhanced Checksum:**
- Used in LIN 2.x, calculated over both the ID byte and the data bytes.
- Calculated like the Classic Checksum (sum, then complement) but including the ID byte, so it detects errors better when the ID plays an important role in identifying the message type.

### Communication Process
1. The Master sends a **Header** (Break + Sync + Identifier Field) to all Slaves on the bus.
2. Each Slave checks whether the ID in the Header matches its own:
   - If the Master requests data (the ID corresponds to a send action) and the ID matches, the corresponding Slave sends a **Response** (Data Field + Checksum) to the Master.
   - If the Master wants to write data, the Master itself sends the Response (Data + Checksum) right after the Header; the Slave with the matching ID reads and processes the data, and the other Slaves ignore it.

## AUTOSAR

**AUTOSAR (AUTomotive Open System ARchitecture)** is an international software architecture standard for automotive electronic systems, created to standardize the software architecture of the embedded ECUs (Electronic Control Units) in vehicles — making application software reusable and independent of specific hardware/suppliers.

![alt text](../.assets/autosar-layered-architecture.jpg)

The AUTOSAR Classic architecture consists of these main layers, from top to bottom:
- **Application Layer**: the top layer, containing application software blocks called **Software Components (SWCs)**, each corresponding to a feature the ECU must support (e.g. power window control and temperature measurement can be separate SWCs). How the SWCs are divided is not strictly standardized; it depends on the system developer's design.
- **AUTOSAR RTE (Runtime Environment)**: an important middle layer that provides communication between SWCs and between SWCs and other ECUs. The Application Layer communicates with the layers below through the RTE via ports.
- **Services Layer**: provides system services to the application layer, e.g. System Services, Memory Services, Crypto Services, Communication Services, Off-board Communication Services.
- **ECU Abstraction Layer**: provides ECU-related abstraction, with sublayers such as I/O Hardware Abstraction, On-board Device Abstraction, Memory Hardware Abstraction, Crypto Hardware Abstraction, etc., making application software independent of specific hardware.
- **MCAL (Microcontroller Abstraction Layer)**: the lowest layer, containing the drivers that let the upper layers interact directly with the microcontroller hardware (GPIO, ADC, PWM, Timer, etc.).

![alt image](../.assets/autosar-classic-platform-layers.png)

### 1. SWC (Software Component)
These are application software blocks, each representing a specific function in the system. SWCs are independent components that communicate with each other and with other components through the RTE.
- Each SWC performs a specific function in the ECU system.
- SWC developers only need to care about the processing logic, not the details of the underlying hardware.

### 2. RTE (Runtime Environment)
The RTE is the middle layer responsible for communication between SWCs and between SWCs and the BSW. It ensures that SWCs communicate transparently, without needing to know the actual underlying communication mechanism. The RTE has 2 main functions:
- Acting as the middle layer that lets SWCs communicate with each other and with the BSW.
- Managing scheduling and coordinating calls to each SWC's processing functions.

### 3. BSW (Basic Software)
The BSW is the foundation software layer that lets the application software (SWCs) run on the hardware. It provides basic services: hardware management, communication, diagnostics and other system services — consisting of 3 main layer groups (corresponding to the layers described in the architecture overview above):
- **Services Layer**: provides the system services, utilities and management needed to support the application layer and the other BSW layers.
- **ECU Abstraction Layer**: provides an abstract interface to the ECU's peripherals and specific hardware (e.g. the sensors used by the ECU), separating application software from hardware details.
- **MCAL (Microcontroller Abstraction Layer)**: provides an abstract interface for direct interaction with microcontroller hardware such as GPIO, ADC, PWM, etc.
