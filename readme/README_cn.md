# 汽车行业嵌入式系统基础知识

![MCU: STM32F103](https://img.shields.io/badge/MCU-STM32F103-03234B?logo=stmicroelectronics&logoColor=white) ![Core: ARM Cortex-M3](https://img.shields.io/badge/Core-ARM%20Cortex--M3-0091BD?logo=arm&logoColor=white) ![Language: C](https://img.shields.io/badge/Language-C-A8B9CC?logo=c&logoColor=white) ![IDE: STM32CubeIDE](https://img.shields.io/badge/IDE-STM32CubeIDE-1D6FB8?logo=stmicroelectronics&logoColor=white) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](../LICENSE)

[Tiếng Việt](../README.md) | [English](README_en.md) | **中文**

本文汇总 STM32F103（汽车嵌入式领域常用系列）嵌入式编程的基础知识：中断、定时器、通信协议（SPI/UART/I2C/CAN/LIN）、ADC、DMA、Flash 存储器以及 AUTOSAR 架构。示例代码使用 STM32 标准外设库 SPL（Standard Peripheral Library）。

<img src="../.assets/readme-banner.png" alt="image alt">

## 目录
1. [中断与定时器](#1-中断-interrupt)
2. [基本通信协议理论](#基本通信协议理论)
3. [软件 SPI 与硬件 SPI](#软件-spi-与硬件-spi)
4. [软件 I2C 与硬件 I2C](#软件-i2c-与硬件-i2c)
5. [软件 UART 与硬件 UART](#软件-uart-与硬件-uart)
6. [外部中断、定时器中断与通信中断](#外部中断定时器中断与通信中断配置详解)
7. [ADC - 模数转换器](#adc---模数转换器)
8. [DMA - 直接存储器访问](#dma---直接存储器访问)
9. [Flash 存储器](#flash-存储器)
10. [CAN](#can)
11. [LIN](#lin)
12. [AUTOSAR](#autosar)

---

## 1. 中断 (Interrupt)

### 1.1 概念
中断是发生在微控制器内部或外部的紧急事件，要求 CPU 暂停主程序，转去执行中断服务程序（Interrupt Service Routine - ISR），然后返回到主程序被暂停的位置继续执行。

### 1.2 常见的中断类型
- **复位中断**：微控制器上电或复位时发生，使程序回到起始地址（Reset_Handler）。
- **外部中断（External Interrupt - EXTI）**：当配置为中断输入的 GPIO 引脚上的电压发生变化时产生。触发方式包括：低电平（Low）、高电平（High）、上升沿（Rising）和下降沿（Falling）。
- **定时器中断**：当定时器计数寄存器（counter）的值溢出（overflow）时产生。每次溢出后必须清除中断标志，定时器才能产生下一次中断。
- **通信中断**：当 MCU 与其他设备之间发生数据收发事件时产生，常见于 UART、SPI、I2C 等协议。

### 1.3 中断服务程序 (ISR)
每个中断在存储器中都有各自的中断服务程序地址，称为**中断向量（interrupt vector）**。中断发生时，CPU 自动将当前 PC（Program Counter，程序计数器）的值压入栈（Stack），跳转到对应的中断向量地址执行 ISR，待 ISR 完成后再恢复 PC。

发生中断嵌套（在执行某个 ISR 时又发生另一个中断）时：如果新中断的优先级更高，CPU 会暂停当前 ISR（将 PC 及相关寄存器压入栈），转去处理优先级更高的中断；高优先级 ISR 完成后，恢复 PC 并继续执行之前被打断的 ISR，遵循栈的后进先出（LIFO）机制。

### 1.4 中断优先级
各中断具有不同的优先级，决定多个中断同时发生时先执行哪一个。在 STM32（NVIC 中断控制器）上，**优先级数值越小，优先级越高**（0 为最高优先级）。

## 2. 定时器 (Timer)

### 2.1 概念
定时器是用于对时钟脉冲周期进行计数的数字逻辑电路（digital logic）。它可以工作在内部计数模式（时钟来自 MCU 内部总线）或外部计数模式（时钟来自外部信号）。

STM32F1 集成了多个定时器（例如 STM32F103 上的 TIM1...TIM4），可用于产生周期性中断、测量时间、产生 PWM 波、对外部脉冲计数（编码器模式）等。

### 2.2 定时器配置 (STD - SPL 库)
定时器的配置参数组织在结构体 `TIM_TimeBaseInitTypeDef` 中，包括：
- **TIM_Prescaler**：时钟进入定时器计数器之前的预分频系数。
- **TIM_Period**：计数寄存器的最大值（Auto-Reload Register，自动重装载寄存器）；计数器达到该值后溢出回 0，并产生更新事件（若已使能则产生中断）。
- **TIM_ClockDivision**：用于定时器数字滤波器（digital filter）的时钟分频系数。
- **TIM_CounterMode**：向上计数（Up）、向下计数（Down）或中央对齐计数（Center-aligned）。

配置 TIM2 使每个 tick 对应 0.1ms 的示例（定时器时钟为 72MHz，经 Prescaler = 7200 分频后计数频率为 10kHz，即每个 tick 为 0.1ms）：

```c
void Timer_Config(void) {
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;

    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE); // 使能 TIM2 时钟

    TIM_TimeBaseStructure.TIM_Prescaler = 7200 - 1;      // 72MHz / 7200 = 10kHz -> 每个 tick 0.1ms
    TIM_TimeBaseStructure.TIM_Period = 0xFFFF;           // 最大计数值（16 位）
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;

    TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);
    TIM_Cmd(TIM2, ENABLE);                               // 启动 TIM2
}
```

### 2.3 示例：delay_ms 函数
基于上面配置的定时器（每个 tick 对应 0.1ms），`delay_ms` 函数通过重复 `ms` 次以下操作实现精确延时：将计数器清零，然后等待其计满 10 个 tick（1ms）：

```c
void delay_ms(uint16_t ms) {
    while (ms--) {                           // 每次等待 1ms，避免超出 16 位计数器范围
        TIM_SetCounter(TIM2, 0);             // 将计数值清零
        while (TIM_GetCounter(TIM2) < 10);   // 每 0.1ms 为 1 个 tick -> 1ms = 10 个 tick
    }
}
```

## 基本通信协议理论

### SPI

**SPI（Serial Peripheral Interface）** 即串行外设接口，由 Motorola 公司开发。

主要特点：
- **同步（synchronous）**：所有收发过程都与 Master 设备产生的时钟同步。
- **全双工（full-duplex）**：发送和接收可以同时进行。
- **传输速度高**：SPI 可以以 Mbps 级甚至数十 Mbps 的速度传输数据，适用于外部存储器、显示屏、高速传感器等需要快速传输数据的场合。

#### 通信线
SPI 使用 4 根信号线，因此有时也称为“四线”标准：

| 信号 | 含义 | 方向 |
|---|---|---|
| **SCK**（Serial Clock） | SPI 通信的时钟，由 Master 产生并提供给 Slave。每个 SCK 脉冲对应交换 1 位数据。 | Master → Slave |
| **MOSI**（Master Out Slave In） | 由 Master 产生、Slave 接收的数据。 | Master → Slave |
| **MISO**（Master In Slave Out） | 由 Slave 产生、Master 接收的数据。 | Slave → Master |
| **SS/CS**（Slave Select / Chip Select） | 选择要通信的 Slave：Master 将对应 Slave 的 SS 线拉低（Low），开始与该 Slave 通信。 | Master → Slave |

Master 上的 SS/CS 引脚可以是任意配置为输出模式的 GPIO 引脚。一个 Master 可以使用多个独立的 SS 引脚与多个 Slave 通信（每个 Slave 只需 1 个 CS 引脚接收片选信号）。

#### SPI 数据帧
- Master 和 Slave 芯片各有一个 8 位移位寄存器（Shift Register）。发送和接收随 SCK 引脚上的每个时钟周期同时进行——一个字节的数据在两个方向上同时交换。
- 过程开始时，Master 将目标 Slave 的 SS 线拉低，然后在 SCK 上产生时钟脉冲。每个时钟脉冲，Master 通过 MOSI 将其移位寄存器中的 1 位发送到 Slave 的移位寄存器；同时 Slave 通过 MISO 向 Master 发回 1 位。经过 8 个时钟周期后，1 字节数据的收发完成。
- 一条 SPI 总线上只有 1 个 Master，但可以有 1 个或多个 Slave。空闲时，各 Slave 的 SS 引脚保持高电平（1）；要与某个 Slave 通信时，Master 只需将该 Slave 的 SS 引脚拉低（0）。

#### 工作模式 (SPI Mode)
SPI 有 4 种工作模式，取决于 2 个参数：
- **CPOL（Clock Polarity，时钟极性）**：规定 SCK 在空闲状态（不传输）时的电平。CPOL = 0：SCK 空闲时为低电平；CPOL = 1：SCK 空闲时为高电平。
- **CPHA（Clock Phase，时钟相位）**：规定数据在哪个时钟沿采样。CPHA = 0：在第一个时钟沿采样（从空闲状态起的第一个沿）；CPHA = 1：在第二个时钟沿采样。

| 模式 | CPOL | CPHA | SCK 空闲电平 | 数据采样沿 |
|---|---|---|---|---|
| 0（默认） | 0 | 0 | 低 | 上升沿（低 → 高） |
| 1 | 0 | 1 | 低 | 下降沿（高 → 低） |
| 2 | 1 | 0 | 高 | 下降沿（高 → 低） |
| 3 | 1 | 1 | 高 | 上升沿（低 → 高） |

### UART

**UART（Universal Asynchronous Receiver-Transmitter）** 即通用异步收发器，是一种异步串行通信标准（不使用公共时钟线），传输速度可配置。

UART 是一种简单而常用的协议，使用两根独立的信号线：TX（发送）和 RX（接收）。数据以具有标准结构的帧（data frame）形式传输，包括：1 个起始位（start bit）、数据位（data bits）、1 个可选的奇偶校验位（parity bit），以及 1 个或多个停止位（stop bit）。

传输速度（波特率，baud rate）通常取一些标准值：9600、19200、38400、57600、115200 baud 等。波特率表示每秒传输的位数；两个通过 UART 通信的设备必须配置相同的波特率。

UART 可以按以下 3 种模式之一传输数据：
- **单工（Simplex）**：只能沿一个固定方向传输。
- **半双工（Half-duplex）**：数据可以双向传输但不能同时进行——同一时刻只能发送或只能接收。
- **全双工（Full-duplex）**：发送和接收在两根独立的 TX/RX 线上同时进行。

UART 是恰好 2 个设备之间的点对点（point-to-point）通信：一个设备的 TX 引脚直接连接另一个设备的 RX 引脚，反之亦然。信号电压通常为 3.3V 或 5V，取决于具体设备。

UART 模块将并行数据（来自微控制器）转换为串行数据，通过 TX 引脚发送出去；反之，将 RX 引脚接收到的串行数据转换为并行数据，供微控制器处理。

每个 UART 数据包（packet/frame）包括：1 个起始位、5–9 个数据位（取决于配置）、1 个可选的奇偶校验位，以及 1 或 2 个停止位。传输过程如下：处于空闲状态（高电平）的线路被拉低，表示起始位；接着是数据位；然后是奇偶校验位（如有），用于检错；最后停止位使线路回到高电平，结束该数据包。

### I2C

**I2C（Inter-Integrated Circuit）** 结合了 SPI 和 UART 的优点。与 UART 一样，I2C 只用两根线在设备之间传输数据：
- **SDA（Serial Data）**：数据线，由 Master 和 Slave 共用，用于发送/接收。
- **SCL（Serial Clock）**：时钟信号线，始终由 Master 控制。

I2C 是串行传输协议（数据在唯一的 SDA 线上逐位传输），并且与 SPI 一样是同步的（位采样与 Master 控制的公共时钟 SCL 同步）。

I2C 数据以消息（message）的形式传输，每条消息分为多个帧（frame）：一个地址帧（address frame），包含目标 Slave 的地址；以及一个或多个数据帧（data frame），包含要传输的数据。消息中还包括起始/停止条件、读/写位，以及每帧之后的 ACK/NACK 位：

- **起始条件（Start condition）**：SDA 线从高电平变为低电平，且发生在 SCL 线从高电平变为低电平之前。
- **停止条件（Stop condition）**：SCL 线从低电平变为高电平（并保持高电平）之后，SDA 线从低电平变为高电平。
- **地址帧（Address frame）**：每个 Slave 唯一的 7 位或 10 位序列，用于确定 Master 要通信的 Slave。
- **读/写位（R/W）**：1 位，指明 Master 是向 Slave 发送数据（低电平 = 写），还是向 Slave 请求数据（高电平 = 读）。
- **ACK/NACK 位**：消息中每一帧之后都跟随 1 个应答位。如果地址帧或数据帧接收成功，接收设备会向发送设备返回一个 ACK 位。

#### 寻址
I2C 没有像 SPI 那样的 Slave Select 线，因此需要另一种方式让 Slave 知道数据是发给自己还是发给其他 Slave——这就是寻址。地址帧始终是起始条件之后的第一帧。

Master 将要通信的 Slave 地址发送到整条总线（所有已连接的 Slave 都能收到）。每个 Slave 将收到的地址与自身地址比较：如果匹配，Slave 将 SDA 拉低以返回 ACK 位；如果不匹配，Slave 不响应，SDA 保持高电平。

#### 读/写位
地址帧末尾还有 1 位，用于告知 Slave：Master 是要向其写数据还是从其读数据。如果 Master 要写（向 Slave 发送数据），该位为低电平；如果 Master 要读（向 Slave 请求数据），该位为高电平。

#### 数据帧
Master 收到 Slave 的 ACK 位（确认地址正确）后，即可发送第一个数据帧。

每个数据帧固定为 8 位，最高有效位（MSB）先发送。每个数据帧之后紧跟 1 个 ACK/NACK 位，用于确认该帧已成功接收——必须先收到该位，才能继续发送下一个数据帧。

所有数据帧发送完毕后，Master 发送停止条件以结束传输：SCL 线变为高电平（并在整个停止条件期间保持高电平）之后，SDA 线从低变高。

### I2C 数据传输步骤
1. Master 发送起始条件：先将 SDA 从高电平变为低电平，再将 SCL 从高电平变为低电平。
2. Master 发送目标 Slave 的地址帧（7 或 10 位）以及读/写位。
3. 每个 Slave 将收到的地址与自身地址比较：如果匹配，Slave 将 SDA 拉低 1 位的时间以返回 ACK；如果不匹配，Slave 让 SDA 保持高电平（不响应）。
4. Master 发送或接收数据帧。
5. 每个数据帧之后，接收设备向发送设备返回 1 个 ACK 位，确认已成功接收。
6. 结束时，Master 发送停止条件：先将 SCL 变为高电平，再将 SDA 变为高电平。

### 单 Master 多 Slave
I2C 采用寻址机制，因此一个 Master 就可以控制多个 Slave。使用 7 位地址时，最多有 128（2⁷）个可用地址；使用 10 位地址（较少见）时，最多有 1024（2¹⁰）个地址。

### 多 Master 多 Slave
I2C 也支持同一总线上有多个 Master。当两个 Master 同时试图通过 SDA 线发送数据时，就会产生问题（总线竞争）。为解决这一问题，每个 Master 在发送前必须检查 SDA 线的状态：如果 SDA 为低电平，说明另一个 Master 正占用总线，当前 Master 必须等待；如果 SDA 为高电平，说明总线空闲，可以安全发送。

## 软件 SPI 与硬件 SPI

### 软件 SPI
每个系列的微控制器都集成了专用硬件的 SPI 模块（寄存器、IO 等），称为**硬件 SPI（hardware SPI）**。SPI 通信标准在各种芯片上本质相同，但不同系列微控制器的设置和使用方式各不相同。这给学习新系列微控制器带来了困难：必须重新记忆 MISO/SS/MOSI/SCK 引脚、寄存器、工作模式以及每个系列特有的配置方法。

为克服这一问题，可以用软件模拟 SPI 协议，称为**软件 SPI（software SPI）**：仅通过直接控制微控制器的 GPIO 引脚来模拟 SPI 协议（不使用硬件 SPI 模块）。其优点是可以应用于任何微控制器，而无需关心每种芯片特有的寄存器或硬件引脚。

#### 软件 SPI 的 GPIO 配置
SPI 使用 4 个引脚进行收发：MISO、MOSI、CS 和 SCK。

![image alt](../.assets/spi-master-slave-wiring.png)

- **MISO**（Master In Slave Out）：Master 的接收引脚，连接 Slave 的发送引脚 → 在 Master 上配置为输入，在 Slave 上配置为输出。
- **MOSI**（Master Out Slave In）：与 MISO 相反 → 在 Master 上配置为输出，在 Slave 上配置为输入。
- **SCK**（Clock）：Master 向 Slave 传送同步时钟的引脚 → 在 Master 上配置为输出，在 Slave 上配置为输入。
- **CS**（Chip Select）：Master 用于选择目标 Slave 的引脚 → 在 Master 上配置为输出，在 Slave 上配置为输入。Master 可以有多个 CS 引脚以控制多个 Slave。

首先，定义 SPI 使用的 4 个引脚：
```c
#define SPI_SCK_Pin GPIO_Pin_0
#define SPI_MISO_Pin GPIO_Pin_1
#define SPI_MOSI_Pin GPIO_Pin_2
#define SPI_CS_Pin GPIO_Pin_3
#define SPI_GPIO GPIOA
#define SPI_RCC RCC_APB2Periph_GPIOA
```
软件 SPI 的初始化函数：
```c
void SPI_Init(){
GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 0);
GPIO_WriteBit(SPI_GPIO, SPI_CS_Pin, 1);
GPIO_WriteBit(SPI_GPIO, SPI_MISO_Pin, 0);
GPIO_WriteBit(SPI_GPIO, SPI_MOSI_Pin, 0);
}
```
`SPI_Init` 函数设置没有收发事件时各引脚的默认值：
- **SCK = 0**：时钟为低电平（空闲状态）。实际空闲电平可能因 CPOL/CPHA 配置而不同——这里采用简单的模拟约定：时钟为 1 时采样数据，为 0 时是空闲状态。
- **CS = 1**：Master 未进行收发时，所有 Slave 的 CS 都保持高电平（未选中任何 Slave）。
- **MISO, MOSI = 0**：空闲状态下拉到低电平。

#### Master 的软件 SPI 代码
时钟由延时函数配合 SCK 线的置位/复位产生：
```c
void Clock()
{
	GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 1);
	delay(1000);
	GPIO_WriteBit(SPI_GPIO, SPI_SCK_Pin, 0);
	delay(1000);
}
```
每次调用 `Clock` 函数，都会在 SCK 上产生 1 个方波脉冲；数据按该时钟同步发送/接收。

![image alt](../.assets/spi-software-clock-timing.png)

Master 的发送函数：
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
模拟收发过程：
```c
while(1)
{
	for(int i=0; i<7; i++){
		SPI_Master_Transmit(DataTrans[i]);
		delay(5000000);
	}
}
```
`DataTrans` 数组中的字节由 `SPI_Master_Transmit` 函数依次发送。

Slave 的接收函数：
```c
uint8_t SPI_SlaveReceive()
{
  uint8_t i = 0;  uint8_t dataReceive=0x00;bool st=0;
  while (digitalRead(SS));
  for(i=0; i<8;i++)
  {
    while (!digitalRead(SCK));   // 等待 SCK 上升沿
    st = digitalRead(MOSI);      // Slave 通过 MOSI 引脚接收来自 Master 的数据
    dataReceive=dataReceive<<1;
    dataReceive=dataReceive|st;
    while (digitalRead(SCK));    // 等待 SCK 变低后再读取下一位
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
Slave 根据 CS 和 SCK 信号判断 Master 何时在发送数据，以及何时需要读取 MOSI 上的每一位。

### 硬件 SPI
STM32F1 有 2 个 SPI 模块：SPI1 位于 APB2 总线，SPI2 位于 APB1 总线。这些模块有各自的驱动和控制函数，由标准外设库（SPL）提供。

#### SPI 的 GPIO 配置
STM32 有预先分配给 SPI 功能的 GPIO 引脚。

![image alt](../.assets/spi1-gpio-pinout.png) 

以下示例使用 SPI1 及其已映射好的引脚。首先为每个引脚定义名称：
```c
#define SPI1_NSS 	GPIO_Pin_4
#define SPI1_SCK	GPIO_Pin_5
#define SPI1_MISO 	GPIO_Pin_6
#define SPI1_MOSI 	GPIO_Pin_7
#define SPI1_GPIO 	GPIOA
```
SPI 引脚的 GPIO 配置函数：
```c
void GPIO_Cofig(){
	GPIO_InitTypeDef GPIO_InitStructure;
	
	// SCK、MOSI：由 SPI 模块控制
	GPIO_InitStructure.GPIO_Pin = SPI1_SCK| SPI1_MOSI;
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);

	// MISO：Master 的输入
	GPIO_InitStructure.GPIO_Pin = SPI1_MISO;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);

	// NSS：由软件控制，因此是普通输出，空闲时为高电平
	GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_SET);
	GPIO_InitStructure.GPIO_Pin = SPI1_NSS;
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;
	GPIO_Init(SPI1_GPIO, &GPIO_InitStructure);
}
```

#### SPI 配置
与其他外设类似，SPI 参数在结构体 `SPI_InitTypeDef` 中配置：
- **SPI_Mode**：SPI 设备的工作模式（Master/Slave）。
- **SPI_Direction**：设备的传输方式（双线全双工、半双工，或单线只发送/只接收）。
- **SPI_BaudRatePrescaler**：SPI 模块时钟的分频系数。
- **SPI_CPOL**：配置 SCK 的极性，有 2 种模式：
    - `SPI_CPOL_Low`：不发送时钟时 SCK 为 0（空闲低电平）。
    - `SPI_CPOL_High`：不发送时钟时 SCK 为 1（空闲高电平）。
- **SPI_CPHA**：配置数据采样沿，有 2 种模式：
    - `SPI_CPHA_1Edge`：在第一个时钟沿采样数据。
    - `SPI_CPHA_2Edge`：在第二个时钟沿采样数据。
- **SPI_DataSize**：每次传输的位数——8 位或 16 位。
- **SPI_FirstBit**：位传输顺序——MSB 或 LSB 在前。
- **SPI_CRCPolynomial**：启用 CRC 校验时，用于计算 SPI CRC（校验和）的多项式。
- **SPI_NSS**：SS 引脚由硬件（Hard）还是软件（Soft）控制。

`SPI_Config()` 函数配置 SPI 的各项参数：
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
- **`SPI_I2S_SendData(SPI_TypeDef* SPIx, uint16_t Data)`**：根据 `SPI_DataSize` 的配置发送 8 位或 16 位数据。接收 2 个参数：使用的 SPI 模块和要发送的数据。
- **`SPI_I2S_ReceiveData(SPI_TypeDef* SPIx)`**：返回从 SPIx 读取的值（8 位或 16 位）。
- **`SPI_I2S_GetFlagStatus(SPI_TypeDef* SPIx, uint16_t SPI_I2S_FLAG)`**：返回 SPI 寄存器中某个标志的状态。常用标志：
    - `SPI_I2S_FLAG_TXE`：发送标志——发送缓冲区为空（可以接收新的待发送字节）时置 1。
    - `SPI_I2S_FLAG_RXNE`：接收标志——数据接收完成时置 1。
    - `SPI_I2S_FLAG_BSY`：忙标志——SPI 正在发送/接收时置 1。

收发函数可以按如下方式编写。由于 NSS 配置为 Soft（软件），发送时必须由软件主动将 SS 拉低：
```c
void SPI_Send1Byte(uint8_t data){
    GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_RESET);
   
    SPI_I2S_SendData(SPI1, data);
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_TXE)==0);   // 等待发送缓冲区为空
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_BSY)==1);   // 等待最后一位发送完成
   
    GPIO_WriteBit(SPI1_GPIO, SPI1_NSS, Bit_SET);
}

uint8_t SPI_Receive1Byte(void){
    uint8_t temp;
    while(SPI_I2S_GetFlagStatus(SPI1, SPI_I2S_FLAG_RXNE)==0);  // 等待新数据
    temp = (uint8_t)SPI_I2S_ReceiveData(SPI1);
    return temp;
}
```
`SPI_Send1Byte` 将 NSS 拉低，发送 1 个字节，等待 TXE 标志表明发送缓冲区已空，并等待 BSY 标志回到 0（字节已全部移出），然后才将 NSS 释放为高电平。`SPI_Receive1Byte` 等待 RXNE 标志表明有新数据，然后从接收寄存器读取数据。

> **注意**：SPI 的发送和接收同时进行，只有 Master 发送数据时才会产生时钟。因此每次调用 `SPI_Send1Byte` 之后，应调用 `SPI_Receive1Byte` 取出刚收到的字节（即使不使用它），否则溢出标志 OVR 会置位，下一次读取会得到旧的字节。如果只想接收，Master 仍必须发送一个虚拟字节（例如 `0xFF`）。

## 软件 I2C 与硬件 I2C

### 软件 I2C

#### GPIO 配置
I2C 只使用两根线在设备之间传输数据：
- **SDA**（Serial Data）：数据线，由 Master 和 Slave 共用，用于发送/接收。
- **SCL**（Serial Clock）：时钟信号线。

![image alt](../.assets/i2c-bus-configuration.png) 

由于 I2C 使用开漏（open-drain）总线，SDA/SCL 引脚既可以是输入也可以是输出，取决于当时是 Master 还是 Slave 在主动驱动信号电平。
```c
#define I2C_SCL GPIO_Pin_6
#define I2C_SDA	GPIO_Pin_7
#define I2C_GPIO GPIOB

void RCC_Config(){
    // 使能 GPIOB 时钟（用于 I2C 的 SCL 和 SDA 引脚）
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
    
    // 使能 TIM2 时钟（用作计时器，可用于 I2C 或其他任务）
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
}

void GPIO_Config(){
    GPIO_InitTypeDef GPIO_InitStructure;
    
    // 使能 GPIOB 时钟（该端口用于 SDA 和 SCL）
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    // 为 I2C 协议配置 GPIO 引脚（SDA 和 SCL）
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_OD; // 开漏输出模式（Open-Drain）
    GPIO_InitStructure.GPIO_Pin = I2C_SDA | I2C_SCL; // 选择 SDA 和 SCL 引脚
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz; // 将 GPIO 引脚速度配置为 50 MHz
    
    // 按指定配置初始化 GPIOB 引脚
    GPIO_Init(I2C_GPIO, &GPIO_InitStructure);
}
```

#### 软件 I2C 代码
![image alt](../.assets/i2c-frame-timing.png)

在不传输（空闲）状态下，SDA 和 SCL 两根线都为高电平。消息以 Start 信号开始：在 SCL 仍为高电平时将 SDA 拉到 0。以下宏简化了对 SDA/SCL 两个引脚的控制：
```c
// 将 SDA 置为低电平 (0)，输出数据 0
#define WRITE_SDA_0 	GPIO_ResetBits(I2C_GPIO, I2C_SDA)

// 将 SDA 置为高电平 (1)，输出数据 1 或使 SDA 保持空闲状态
#define WRITE_SDA_1 	GPIO_SetBits(I2C_GPIO, I2C_SDA)

// 将 SCL 置为低电平 (0)，产生时钟下降沿
#define WRITE_SCL_0 	GPIO_ResetBits(I2C_GPIO, I2C_SCL)

// 将 SCL 置为高电平 (1)，产生时钟上升沿或使 SCL 保持空闲状态
#define WRITE_SCL_1 	GPIO_SetBits(I2C_GPIO, I2C_SCL)

// 读取 SDA 引脚的逻辑电平 (0 或 1)，以接收来自其他设备的数据
#define READ_SDA_VAL 	GPIO_ReadInputDataBit(I2C_GPIO, I2C_SDA)
```
一个 I2C 传输帧以 **Start** 信号开始（SDA 比 SCL 提前一小段延时拉到 0），以 **Stop** 信号结束（SCL 比 SDA 提前一小段延时拉到 1）：
```c
// 产生 I2C 协议 START 信号的函数
void I2C_Start(){

	WRITE_SCL_1;  	// 确保 SCL（时钟）为高电平，准备发送 START 信号。
	delay_us(3);	// 短暂延时，使信号稳定。

	WRITE_SDA_1;    // 确保 SDA（数据）为高电平，然后再产生下降沿。
	delay_us(3);	// 短暂延时，使信号稳定。

	WRITE_SDA_0;	// 在 SCL 仍为高电平时将 SDA 拉低 (0) -> 产生 START 信号。
	delay_us(3);	// 延时，确保 Slave 识别到 START 信号。

	WRITE_SCL_0;	// 将 SCL 拉低，以便在 START 信号之后继续传输数据。
	delay_us(3);	// 短暂延时，使信号稳定。
}

// 产生 I2C 协议 STOP 信号的函数
void I2C_Stop(){

	WRITE_SDA_0;	// 确保 SDA 为低电平 (0)，然后再产生停止信号。
	delay_us(3);	// 短暂延时，使信号稳定。

	WRITE_SCL_1; 	// 在 SDA 变高之前先将 SCL 置为高电平 -> 准备产生 STOP 信号。
	delay_us(3);	// 短暂延时，使信号稳定。

	WRITE_SDA_1;	// 在 SCL 为高电平时将 SDA 拉高 (1) -> 产生 STOP 信号。
	delay_us(3);	// 延时，确保 Slave 识别到 STOP 信号。
}
```

#### 发送函数
发送函数依次发送 1 字节数据中的 8 位，每一位的步骤为：将数据位输出到 SDA → 在 SCL 上产生时钟脉冲 → 移到下一位。发送 8 位后，Master 释放 SDA，在第 9 个时钟脉冲等待 Slave 返回 ACK 位。

![image alt](../.assets/i2c-write-byte-timing.png)
```c
// 向 I2C 总线写入 8 位数据的函数
status I2C_Write(uint8_t u8Data) {	
	uint8_t i;          // 循环计数变量。
	status stRet;       // 返回状态变量（OK 或 NOT_OK）。

	// 循环写入数据字节的每一位（8 位）。
	for(int i = 0; i < 8; i++) {		
		// 检查数据的最高位 (MSB)。
		if (u8Data & 0x80) {	// 如果该位为 1
			WRITE_SDA_1;      // 将 SDA 置为高电平。
		} else {              // 如果该位为 0
			WRITE_SDA_0;      // 将 SDA 置为低电平。
		}

		delay_us(3);		// 短暂延时，确保信号稳定。

		WRITE_SCL_1;		// 将 SCL 置为高电平 -> Slave 锁存数据。
		delay_us(5);		// 保持高电平，使 Slave 接收数据。

		WRITE_SCL_0;		// 将 SCL 置为低电平，准备下一位。
		delay_us(2);		// 短暂延时，使信号稳定。

		u8Data <<= 1;		// 将数据左移 1 位，准备发送下一位。
	}

	// 产生接收 Slave ACK 的时钟。
	WRITE_SDA_1;			// 释放 SDA，切换到读取模式（Input Mode）。
	delay_us(3);			// 短暂延时，使信号稳定。

	WRITE_SCL_1;			// 将 SCL 置为高电平，使 Slave 发送 ACK。
	delay_us(3);			// 保持高电平，锁存 ACK 状态。

	// 读取 Slave 的 ACK。
	if (READ_SDA_VAL) {	    // 如果 SDA 仍为高电平 -> 没有 ACK (NACK)。
		stRet = NOT_OK;		// 返回失败状态。
	} else {                // 如果 SDA 被拉低 -> 有 ACK。
		stRet = OK;			// 返回成功状态。
	}

	delay_us(2);			// 短暂延时，使信号稳定。
	WRITE_SCL_0;			// 将 SCL 置为低电平，结束 ACK 过程。
	delay_us(5);			// 短暂延时，使信号在结束前稳定。

	return stRet;			// 返回写数据的结果。
}
```
详细说明：
1. **写数据（Write Byte）**：循环执行 8 次，每次处理输入数据 `u8Data` 的 1 位；检查最高位（MSB）并写到 SDA；将 SCL 置高，使 Slave 锁存数据。
2. **接收 ACK（Acknowledgment）**：写完 8 位后，Master 释放 SDA（置为高电平），以便 Slave 响应；Slave 将 SDA 拉低，确认已收到数据（ACK）。如果 SDA 仍为高电平，则表示没有 ACK（NACK），函数返回 `NOT_OK`。
3. **时序（Timing）**：`delay_us()` 语句按 I2C 协议的要求产生延时，确保信号稳定和传输速度正确。

#### 接收函数
接收函数依次读取 1 字节数据中的 8 位：将 SDA 置为高电平（切换到读取模式）→ 读取 SDA 上的数据并写入变量 → 移位。接收 8 位后，Master 在第 9 个时钟脉冲发送 ACK/NACK 信号。

![image alt](../.assets/i2c-read-byte-timing.png)

```c
// 从 I2C 总线读取 8 位数据的函数。
uint8_t I2C_Read(ACK_Bit _ACK) {	
	uint8_t i;						// 循环计数变量。
	uint8_t u8Ret = 0x00;			// 保存接收数据的变量，初始值为 0。

	WRITE_SDA_1;					// 释放 SDA，切换到读取模式（Input Mode）。
	delay_us(3);					// 短暂延时，使信号稳定。

	// 循环从 SDA 读取数据的每一位。
	for (i = 0; i < 8; ++i) {		
		u8Ret <<= 1;				// 左移 1 位，准备接收下一位。

		WRITE_SCL_1;				// 将 SCL 置为高电平 -> 从 SDA 读取数据。
		delay_us(3);				// 保持高电平，使数据稳定。

		if (READ_SDA_VAL) {			// 读取 SDA 的状态。
			u8Ret |= 0x01;			// 如果 SDA 为高电平 -> 将最低位写为 1。
		}

		delay_us(2);				// 短暂延时，使信号稳定。
		WRITE_SCL_0;				// 将 SCL 置为低电平，结束该位的读取。
		delay_us(5);				// 短暂延时，然后读取下一位。
	}

	// 发送 ACK 或 NACK 信号。
	if (_ACK) {						// 如果 _ACK 为 1 -> 发送 ACK（Master 接受数据）。
		WRITE_SDA_0;				// 将 SDA 置为低电平以发送 ACK。
	} else {						// 如果 _ACK 为 0 -> 发送 NACK（Master 不再接受更多数据）。
		WRITE_SDA_1;				// 将 SDA 置为高电平以发送 NACK。
	}
	delay_us(3);					// 短暂延时，使信号稳定。

	WRITE_SCL_1;					// 将 SCL 置为高电平，锁存 ACK/NACK 状态。
	delay_us(5);					// 保持高电平，使 Slave 接收信号。
	WRITE_SCL_0;					// 将 SCL 置为低电平，结束 ACK/NACK 周期。
	delay_us(5);					// 短暂延时，然后结束读取过程。

	return u8Ret;					// 返回从 I2C 总线读取的数据。
}
```
详细说明：
1. **数据读取模式**：将 SDA 置为高电平，切换到从 Slave 读取数据的模式；循环执行 8 次，每次从 SDA 读取 1 位；将 SCL 置为高电平以锁存来自 Slave 的数据，然后置低，准备读取下一位。
2. **处理读取的数据**：将当前数据左移，为新的一位腾出位置；如果 SDA 为高电平，则将数据的最低位写为 1。
3. **发送 ACK/NACK 信号**：如果 `_ACK = 1`，Master 发送 ACK，表示已成功接收并希望继续接收数据；如果 `_ACK = 0`，Master 发送 NACK，表示不需要继续接收。
4. **时序（Timing）**：`delay_us()` 语句产生符合 I2C 标准的延时，确保信号稳定。

### 硬件 I2C

#### GPIO 配置
每个 I2C 模块的引脚已由芯片的数据手册（datasheet）预先规定。
```c
#define I2C_SCL GPIO_Pin_6
#define I2C_SDA	GPIO_Pin_7
#define I2C1_GPIO GPIOB
```
![image alt](../.assets/i2c1-gpio-pinout.png)

- **SCL**：输出。
- **SDA**：输入/输出（方向随发送或接收而切换）。
- 由于 I2C 总线使用外部上拉（pull-up）电阻，这些引脚配置为**开漏（Open-Drain，OD）** 模式。

![alt](../.assets/i2c-pull-up-resistors.png)

```c
void GPIO_Config(void) {
    // 创建结构体变量以保存 GPIO 配置
    GPIO_InitTypeDef GPIO_InitStructure;

    // 使能 GPIO Port B 的时钟，以便使用其引脚
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);

    // 选择要配置的引脚：PB6 和 PB7
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6 | GPIO_Pin_7; 
    
    // 将引脚模式设置为复用开漏输出 (AF_OD)
    // - AF（Alternate Function）：引脚工作在复用功能，这里是 I2C
    // - OD（Open-Drain）：引脚只能拉到低电平 (0)，需要上拉电阻才能产生高电平 (1)
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;

    // 将引脚的最大翻转速度设置为 50MHz
    // 该速度可确保 I2C 通信稳定
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;

    // 将配置应用到 Port B 的 PB6 和 PB7 引脚
    GPIO_Init(GPIOB, &GPIO_InitStructure);
}
```

#### I2C 配置
与其他外设类似，I2C 参数在结构体 `I2C_InitTypeDef` 中配置：

- **I2C_Mode：** 选择外设的工作协议：
	- `I2C_Mode_I2C`：标准 I2C 协议（Standard 100kHz 或 Fast 400kHz 速度，通过 `I2C_ClockSpeed` 选择——不由 `I2C_Mode` 决定）。
	- `I2C_Mode_SMBusDevice` / `I2C_Mode_SMBusHost`：SMBus（System Management Bus）协议——I2C 的一种变体，常用于电源/系统管理，并不是 I2C 的“低速模式”。
- **I2C_ClockSpeed：** 配置 I2C 的时钟速度——标准模式 Standard Mode（SM）最高 100kHz，快速模式 Fast Mode（FM）最高 400kHz。
- **I2C_DutyCycle：** 配置时钟占空比（仅在使用 Fast Mode 时有效）：
	- `I2C_DutyCycle_2`：低电平/高电平时间比 = 2。
	- `I2C_DutyCycle_16_9`：低电平/高电平时间比 = 16/9。
- **I2C_OwnAddress1：** 配置设备自身的地址（工作在 Slave 模式时）。
- **I2C_Ack：** 允许或禁止发送 ACK 位。
- **I2C_AcknowledgedAddress：** 配置地址位数——7 位或 10 位。

一些常用函数：
- **`I2C_Send7bitAddress(I2C_TypeDef* I2Cx, uint8_t Address, uint8_t I2C_Direction)`**：发送 7 位地址以确定目标 Slave；`I2C_Direction` 决定附加的 R/W 位（读或写）。
- **`I2C_SendData(I2C_TypeDef* I2Cx, uint8_t Data)`**：发送 8 位数据。
- **`I2C_ReceiveData(I2C_TypeDef* I2Cx)`**：返回接收到的 8 位数据。
- **`I2C_CheckEvent(I2C_TypeDef* I2Cx, uint32_t I2C_EVENT)`**：检查对应的 `I2C_EVENT` 事件是否已发生。常用事件：
	- `I2C_EVENT_MASTER_MODE_SELECT`：等待总线确认已产生 Start 信号（成功切换到 Master 模式）。
	- `I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED`：等待 Slave 对 Master 写请求的地址作出应答（ACK）。
	- `I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED`：等待 Slave 对 Master 读请求的地址作出应答（ACK）。
	- `I2C_EVENT_MASTER_BYTE_TRANSMITTED`：等待 Master 发送完 1 字节数据。
	- `I2C_EVENT_MASTER_BYTE_RECEIVED`：等待 Master 接收完 1 字节数据。

收发过程从 I2C 模块产生 Start 信号并等待确认总线已切换到 Master 模式开始：

![alt](../.assets/i2c-message-structure.png)

接着，Master 发送 7 位地址以确定 Slave，并等待 Slave 应答：
```c
I2C_GenerateSTART(I2C1, ENABLE);
// 发送 Start 信号，开始 I2C 通信。
// I2C1 是所使用的 I2C 接口，ENABLE 允许产生 Start 信号。

while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));
// 等待 I2C 切换到 master 模式，即本设备正在主导通信。
// I2C_EVENT_MASTER_MODE_SELECT 是表示 master 已就绪的事件标志。

I2C_Send7bitAddress(I2C1, 0x44 << 1, I2C_Direction_Transmitter);
// 发送 I2C 设备地址 (0x44)，传输方向为 **Transmitter**（发送数据）。
// 0x44 是 7 位地址；SPL 函数不会自动移位，因此必须左移 1 位 (0x44 << 1)，为 R/W 位留出 bit 0。

while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED));
// 等待 master 的发送模式（transmitter mode）被选中。
// 该事件表示 master 已准备好发送数据。
```
地址得到应答后，Master 逐字节发送或读取数据，并等待收发完成事件：
```c
void Send_I2C_Data(uint8_t data)
{
    I2C_SendData(I2C1, data);
    // 通过 I2C1 发送数据（字节）。
    // 要发送的数据保存在变量 `data` 中，并通过 I2C1 发送给 slave。
    
    // wait for the data transmitted flag
    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));
    // 通过检查 `I2C_EVENT_MASTER_BYTE_TRANSMITTED` 事件判断字节是否已发送完成。
    // 如果数据尚未发送完成，程序将等待该事件发生。
}

uint8_t Read_I2C_Data(){
    
    uint8_t data = I2C_ReceiveData(I2C1);
    // 从 I2C1 接收数据（字节）。接收到的数据保存在变量 `data` 中。
    
    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_RECEIVED));
    // 等待数据字节完全接收。
    // 检查 `I2C_EVENT_MASTER_BYTE_RECEIVED` 事件，确认数据已成功接收。
    
    return data;
    // 返回从 I2C1 接收到的数据字节。
}
```
> **注意**：应在调用 `I2C_ReceiveData` **之前**检查 `I2C_EVENT_MASTER_BYTE_RECEIVED` 事件（与上面示例的顺序相反），以确保读取前寄存器中的数据已就绪。

所有需要的数据收发完成后，Master 以 Stop 信号结束通信（`I2C_GenerateSTOP(I2C1, ENABLE)`）。

## 软件 UART 与硬件 UART

### 软件 UART

#### GPIO 配置
UART 只使用 2 个引脚进行传输，即 TX 和 RX。
![alt](../.assets/uart-wiring.png)

第一步是确定 UART 使用的引脚。软件 UART 不要求特定引脚，因此可以选择任意 GPIO 引脚：
```c
#define TX_Pin GPIO_Pin_9
#define RX_Pin GPIO_Pin_10
#define UART_GPIO GPIOA
```
TX 是发送引脚，因此配置为输出；RX 是接收引脚，因此配置为输入：
```c
void GPIO_Config() {
    // 声明用于配置 GPIO 的结构体变量
    GPIO_InitTypeDef GPIO_InitStructure;

    // 使能 Port GPIOA (UART_GPIO) 的时钟，以便使用 GPIO 引脚
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

    // --- 配置 TX 引脚 ---
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;    // 推挽输出模式（输出数字信号）
    GPIO_InitStructure.GPIO_Pin = TX_Pin;               // 选择要配置的引脚 TX_Pin
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;   // 最大逻辑翻转速度 50MHz

    // 将配置应用到 TX 引脚
    GPIO_Init(UART_GPIO, &GPIO_InitStructure);

    // --- 配置 RX 引脚 ---
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING; // 浮空输入模式（接收输入信号）
    GPIO_InitStructure.GPIO_Pin = RX_Pin;                 // 选择要配置的引脚 RX_Pin
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;     // 速度（在输入模式下无影响）

    // 将配置应用到 RX 引脚
    GPIO_Init(UART_GPIO, &GPIO_InitStructure);
}
```

#### 软件 UART 代码
波特率由传输 1 位所需的时间决定。这里使用常见的 9600 baud，每位约占 104.17us（~104us）：
```c
// Baudrate = 9600 bit/s => 1/9600 s ~ 每位 104.17us
// => 延时取整为 ~104us
#define BRateTime 104
```
在空闲状态（不传输）下，TX 线保持高电平。`UART_Config()` 函数设置线路的空闲状态：
```c
void UART_Config(){
	GPIO_SetBits(UART_GPIO, TX_Pin);
	delay_us(1);
}
```

#### 发送函数
发送 Start 信号之后，发送函数依次发送 1 字节数据中的 8 位：
- 产生 Start 位，并保持 1 个位周期（period time）。
- 逐位发送数据，每位保持 1 个位周期，然后移到下一位。
- 产生 Stop 位，保持时间与所配置的停止位数相对应。

![alt](../.assets/uart-frame-timing.png)
```c
void UART_Transmit(const char DataValue) {
    // 发送起始位 (Start Bit)
    GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_RESET);  // 置为低电平 (0)，表示数据传输开始
    delay_us(BRateTime);                         // 等待与波特率对应的一个位周期

    // 发送 8 位数据
    for (unsigned char i = 0; i < 8; i++) {       // 遍历 1 字节数据中的每一位
        if (((DataValue >> i) & 0x1) == 0x1) {   // 检查第 i 位是 1 还是 0
            GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_SET);  // 如果该位为 1，输出高电平 (1)
        } else {
            GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_RESET); // 如果该位为 0，输出低电平 (0)
        }
        delay_us(BRateTime);  // 等待一个位周期，保持当前逻辑电平
    }

    // 发送停止位 (Stop Bit)
    GPIO_WriteBit(UART_GPIO, TX_Pin, Bit_SET);   // 置为高电平 (1)，表示数据传输结束
    delay_us(BRateTime);                         // 再等待一个位周期，使信号稳定
}
```
> **注意**：发送函数必须将信号输出到 **TX_Pin** 引脚（原版误用了 `RX_Pin`，此处已更正）——向 RX 引脚发送数据不会起作用，因为 RX 仅配置为输入。

根据配置，发送的数据可以附加 1 个奇偶校验位（偶校验、奇校验或无校验）：
```c
// 定义枚举类型 (enum)，用于配置奇偶校验模式 (Parity Mode)
typedef enum {
    Parity_Mode_NONE,  // 不使用校验位 (No Parity)
    Parity_Mode_ODD,   // 奇校验 (Odd Parity)
    Parity_Mode_EVEN   // 偶校验 (Even Parity)
} Parity_Mode;  // 该枚举类型的名称为 Parity_Mode
```
奇偶校验位的产生方法是：统计数据中 '1' 的个数，然后在位序列末尾附加相应的 0 或 1，使 '1' 的总数满足所需的奇偶性：
```c
// 根据所选校验模式产生奇偶校验位 (Parity Bit) 的函数
// 返回校验位的值 (0 或 1)，该位紧跟在 8 位数据之后发送
uint8_t Parity_Generate(uint8_t data, Parity_Mode Mode) {
    uint8_t count = 0;  // 统计数据中 '1' 的个数的变量

    // 统计输入数据 (data) 中 '1' 的个数
    for (int i = 0; i < 8; i++) {  // 遍历 8 位数据中的每一位
        if (data & 0x01) {  // 检查最后一位是否为 '1'
            count++;  // 计数加一
        }
        data >>= 1;  // 右移 1 位，检查下一位
    }

    // 按要求处理校验模式
    switch (Mode) {
        case Parity_Mode_ODD:  // 奇校验：'1' 的总数（包括校验位）必须为奇数
            return (count % 2) ? 0 : 1;  // 已为奇数则加 0，为偶数则加 1

        case Parity_Mode_EVEN:  // 偶校验：'1' 的总数（包括校验位）必须为偶数
            return (count % 2) ? 1 : 0;  // 为奇数则加 1，已为偶数则加 0

        case Parity_Mode_NONE:  // 不使用校验：不发送校验位
        default:  // 无效情况
            return 0;
    }
}
```
#### 接收函数
接收函数按以下顺序依次读取 8 位数据：
- 等待发送设备的 Start 信号。
- 延时 1.5 个位周期（整个 Start 位 + 第一个数据位的一半，以便在位的中间采样）。
- 对每个数据位：读取 RX 上的值，写入变量，移位，然后延时 1 个位周期进入下一位。
- 再延时 0.5 个位周期，并检查 Stop 位。

```c
// 通过串行通信协议接收 8 位 UART 数据的函数
unsigned char UART_Receive(void) {
    unsigned char DataValue = 0;  // 保存接收数据的变量

    // 等待 RX_Pin 引脚上的起始位（低电平 - 0）
    while (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1);

    // 延时，与波特率同步
    delay_us(BRateTime);         // 等待起始位的时间结束
    delay_us(BRateTime / 2);     // 再延时半个位周期，定位到第一位的中心

    // 接收 8 位数据
    for (unsigned char i = 0; i < 8; i++) {  // 循环处理每个数据位
        // 从 RX_Pin 引脚读取当前位
        if (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1) {
            DataValue += (1 << i);  // 将读取的位写入 DataValue 的对应位置
        }
        delay_us(BRateTime);  // 延时，进入下一位
    }

    // 检查停止位 (Stop Bit)
    if (GPIO_ReadInputDataBit(UART_GPIO, RX_Pin) == 1) {  // 停止位必须为高电平 (1)
        delay_us(BRateTime / 2);  // 再延时，确保传输时间足够
        return DataValue;  // 返回接收到的数据
    }
}
```
> **注意**：如果 Stop 位无效（帧错误/frame error），上面的函数没有 `else` 分支，因此会在不返回值的情况下结束——这在 C 语言中属于未定义行为（undefined behavior）。实际应用中应添加 `else return ERROR;`（例如返回 0xFF 或专用的错误码）来处理这种情况。

接收完 1 字节数据后，可以继续检查奇偶校验位（如果使用了校验）：
```c
// 检查输入数据奇偶校验位 (Parity Bit) 的函数
uint8_t Parity_Check(uint8_t data, Parity_Mode Mode) {
    uint8_t count = 0;  // 统计数据中 '1' 的个数的变量

    // 统计数据 (data) 中 '1' 的个数
    for (int i = 0; i < 8; i++) {  // 遍历数据的每一位（8 位）
        if (data & 0x01) {  // 检查最后一位是否等于 '1'
            count++;  // 如果最后一位为 '1'，计数加一
        }
        data >>= 1;  // 右移 1 位，检查下一位
    }

    // 根据所选模式进行校验检查
    switch (Mode) {
        case Parity_Mode_NONE:  // 不检查校验位
            return 1;  // 始终返回 1（默认有效）
            break;

        case Parity_Mode_ODD:  // 奇校验模式 (Odd Parity)
            return (count % 2);  // 如果 '1' 的个数为奇数则返回 1，否则返回 0
            break;

        case Parity_Mode_EVEN:  // 偶校验模式 (Even Parity)
            return (!(count % 2));  // 如果 '1' 的个数为偶数则返回 1，否则返回 0
            break;

        default:  // 未定义的情况
            return 0;  // 返回 0 表示错误
            break;
    }
}
```
### 硬件 UART

#### GPIO 配置
![alt](../.assets/usart1-gpio-pinout.png)

STM32F1 中的各 UART 模块都有固定映射的 GPIO 引脚（见数据手册）。与软件 UART 类似，TX 配置为输出，RX 配置为输入——但对于硬件 UART，TX 需要配置为复用功能（Alternate Function，AF）模式，将引脚的控制权交给 USART 外设：
```c
void GPIO_Config() {
    GPIO_InitTypeDef GPIOInitStruct;

    // 将 GPIOA Pin 10 配置为浮空输入（无上拉/下拉）
    GPIOInitStruct.GPIO_Pin = GPIO_Pin_10;                  // 选择 GPIOA Pin 10
    GPIOInitStruct.GPIO_Mode = GPIO_Mode_IN_FLOATING;       // 配置为无上拉/下拉的输入模式
    GPIO_Init(GPIOA, &GPIOInitStruct);                      // 初始化 GPIOA Pin 10 的配置

    // 将 GPIOA Pin 9 配置为复用推挽输出 (Alternate Function Push-Pull)
    GPIOInitStruct.GPIO_Pin = GPIO_Pin_9;                   // 选择 GPIOA Pin 9
    GPIOInitStruct.GPIO_Speed = GPIO_Speed_50MHz;           // 将 GPIO 引脚速度设置为 50MHz
    GPIOInitStruct.GPIO_Mode = GPIO_Mode_AF_PP;             // 配置为复用推挽模式
    GPIO_Init(GPIOA, &GPIOInitStruct);                      // 初始化 GPIOA Pin 9 的配置
}
```
#### UART 配置
与其他外设类似，UART 参数在结构体 `USART_InitTypeDef` 中配置：
- **USART_Mode：** 选择 UART 的工作方向：
	- `USART_Mode_Rx`：允许接收（Receive）。
	- `USART_Mode_Tx`：允许发送（Transmit）。
	- 可以将两者组合（`USART_Mode_Rx | USART_Mode_Tx`）以实现双工。
- **USART_BaudRate：** 配置 UART 的波特率。
- **USART_HardwareFlowControl：** 配置 UART 的硬件握手模式（RTS/CTS）。
- **USART_WordLength：** 配置每次传输的数据位数（8 位或 9 位）。
- **USART_StopBits：** 配置停止位（stop bit）的数量。
- **USART_Parity：** 配置奇偶校验位。
```c
void UART_Config() {
    // 初始化 USART 配置

    // 将波特率设置为 9600 bps（每秒位数）
    USARTInitStruct.USART_BaudRate = 9600;                        

    // 将传输字长设置为 8 位
    USARTInitStruct.USART_WordLength = USART_WordLength_8b;       

    // 每个数据之后设置 1 个停止位 (Stop Bit)
    USARTInitStruct.USART_StopBits = USART_StopBits_1;            

    // 不使用奇偶校验位 (Parity Bit)
    USARTInitStruct.USART_Parity = USART_Parity_No;               

    // 不使用硬件流控制 (Hardware Flow Control)
    USARTInitStruct.USART_HardwareFlowControl = USART_HardwareFlowControl_None;  

    // 使能发送 (Tx) 和接收 (Rx) 模式
    USARTInitStruct.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;   

    // 将配置应用到 USART1
    USART_Init(USART1, &USARTInitStruct);                        

    // 使能 USART1
    USART_Cmd(USART1, ENABLE);                                   
}
```
- **`USART_SendData(USART_TypeDef* USARTx, uint16_t Data)`**：通过 UARTx 发送数据。奇偶校验位（如已配置）由硬件自动添加。
- **`USART_ReceiveData(USART_TypeDef* USARTx)`**：从 UARTx 接收数据。
- **`USART_GetFlagStatus(USART_TypeDef* USARTx, uint16_t USART_FLAG)`**：返回对应 `USART_FLAG` 标志的状态：
	- `USART_FLAG_TXE`：发送标志——发送缓冲区为空（可以接收新字节）时置 1。
	- `USART_FLAG_RXNE`：接收标志——数据接收完成时置 1。
	- `USART_FLAG_IDLE`：表示线路处于空闲（Idle）状态。
	- `USART_FLAG_PE`：表示奇偶校验（Parity）错误。

收发过程可以描述如下：

- 开始收发时，UART 清除 DR 寄存器中的所有数据，以确保数据正确。
- 发送：逐字节发送数据，然后等待 TXE 标志置位。
- 接收：等待 RXNE 标志置位，并从 UART 模块读取数据。
- 对于数据数组，对每个字节重复上述过程。
  
## 外部中断、定时器中断与通信中断（配置详解）

### 外部中断 (EXTI)
**外部中断（External Interrupt，EXTI）** 是由外部信号触发的中断事件：来自硬件、用户或其他外设。

外部中断控制器框图：

![alt](../.assets/exti-block-diagram.png)

STM32F103 芯片有 16 条外部中断线（EXTI0...EXTI15），对应 GPIO 各端口（Port）的 16 个引脚编号：

![alt](../.assets/exti-gpio-mapping.png) 

每条中断线（Line）由所有端口上相同编号的引脚共用。例如：
- **Line0** 由所有端口的 0 号引脚共用（PA0、PB0、PC0 等）。如果已选择 PA0 作为外部中断输入，就不能同时将 PB0、PC0 等用作外部中断（因为共用 Line0）。
- **Line1** 由所有端口的 1 号引脚共用。如果已选择 PB1 作为中断，其他端口的 1 号引脚就不能用作外部中断。

每条中断线映射到 NVIC 中对应的中断向量（IRQ）：

![alt](../.assets/exti-interrupt-vectors.png) 

Line0 到 Line4 各有独立的中断向量（EXTI0、EXTI1、EXTI2、EXTI3、EXTI4）；Line5 到 Line9 共用 EXTI9_5 向量；Line10 到 Line15 共用 EXTI15_10 向量。

NVIC 中断优先级表：

![alt](../.assets/nvic-priority-groups.png)

在 STM32F103 MCU 上，每个中断有 2 种优先级：**抢占优先级（Preemption Priority）** 和**子优先级（Sub Priority）**。由于 NVIC 上优先级数值越小优先级越高（见 1.4 节），多个中断同时发生时的处理顺序为：
- **抢占优先级**的**数值较小**（优先级较高）的中断先执行。
- 如果 2 个中断的抢占优先级相同，则**子优先级**数值较小的中断先执行。
- 如果 2 个中断的抢占优先级和子优先级都相同，则先到的中断先执行。

#### 外部中断配置

**GPIO 配置**：用作外部中断的引脚配置为输入模式，并根据所需的触发沿选择上拉（Pull-up）或下拉（Pull-down）。

**NVIC 配置**：NVIC 管理中断向量和优先级。参数在结构体 `NVIC_InitTypeDef` 中配置：
- **NVIC_IRQChannel**：选择要使能的中断通道/向量。
- **NVIC_IRQChannelPreemptionPriority**：配置主优先级（抢占优先级 Preemption Priority）。
- **NVIC_IRQChannelSubPriority**：配置次优先级（子优先级 Sub Priority）。
- **NVIC_IRQChannelCmd**：使能（enable）中断。

此外，`NVIC_PriorityGroupConfig()` 函数规定分配给抢占优先级和子优先级的位数：
- `NVIC_PriorityGroup_0`：抢占优先级 0 位，子优先级 4 位。
- `NVIC_PriorityGroup_1`：抢占优先级 1 位，子优先级 3 位。
- `NVIC_PriorityGroup_2`：抢占优先级 2 位，子优先级 2 位。
- `NVIC_PriorityGroup_3`：抢占优先级 3 位，子优先级 1 位。
- `NVIC_PriorityGroup_4`：抢占优先级 4 位，子优先级 0 位。

**EXTI 配置**：首先，要将 GPIO 用作外部中断，需要使能 AFIO 外设的时钟：
```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);
```
`GPIO_EXTILineConfig(uint8_t GPIO_PortSource, uint8_t GPIO_PinSource)` 函数将一个 GPIO 引脚映射到对应的中断线：
- **GPIO_PortSource**：选择作为外部中断源的端口（Port）。
- **GPIO_PinSource**：选择要配置的引脚（Pin）。

外部中断的参数还在结构体 `EXTI_InitTypeDef` 中配置，包括：
- **EXTI_Line**：选择中断线。
- **EXTI_Mode**：选择中断（Interrupt）或事件（Event）模式。
- **EXTI_Trigger**：配置中断触发沿（Rising/Falling/Rising_Falling）。
- **EXTI_LineCmd**：使能已配置中断线上的中断。

#### 外部中断服务函数
每条中断线（或一组中断线）都有各自的中断服务函数，名称固定：**`EXTIx_IRQHandler()`**（x 为对应的 Line 编号或 Line 组，例如 `EXTI0_IRQHandler`、`EXTI9_5_IRQHandler`）。对应的中断线发生中断时，该函数会被自动调用。

- **`EXTI_GetITStatus(EXTI_Linex)`**：检查 Line x 的中断标志——只有该标志置位时才应继续处理（对于多条线共用的向量尤为重要，如 EXTI9_5）。
- **`EXTI_ClearITPendingBit(EXTI_Linex)`**：清除 Line x 的中断标志。

外部中断服务函数中的处理流程通常为：
1. 检查中断来自哪条线，是否为需要处理的中断线。
2. 执行相应的处理语句/函数。
3. 清除该中断线的中断标志。

### 定时器中断

#### 定时器中断配置
定时器参数仍在结构体 `TIM_TimeBaseInitTypeDef` 中正常配置（见 [2.2](#22-定时器配置-std---spl-库) 节）。只有 **TIM_Period**（定时器溢出前的计数周期数）需要计算，以产生所需的中断间隔。

- **`TIM_ITConfig(TIMx, TIM_IT_Update, ENABLE)`**：使能对应 TIMx 的更新（计数器溢出）中断。

**NVIC 配置**：与 EXTI 外部中断类似，但将 `NVIC_IRQChannel` 改为 `TIMx_IRQn`，以匹配所用定时器的中断向量。

#### 定时器中断服务函数
- 定时器中断服务函数的名称固定：**`TIMx_IRQHandler()`**（x 为对应的定时器编号）。
- 在中断函数中，使用 **`TIM_GetITStatus(TIMx, TIM_IT_Update)`** 检查更新标志——该函数返回的状态表明定时器是否已溢出（产生更新事件）。
- 处理完成后，调用 **`TIM_ClearITPendingBit(TIMx, TIM_IT_Update)`** 清除中断标志。

### 通信中断 (UART)

#### UART 中断配置
首先，按常规方式配置 UART：配置 RCC → 配置 GPIO → 配置 UART 参数。在使 UART 工作于中断模式之前，需要用 `USART_ITConfig()` 函数使能 UART 中断，该函数接收 3 个参数：
- **`USART_TypeDef* USARTx`**：要配置的 UART 模块。
- **`uint16_t USART_IT`**：选择 UART 中断源。UART 有多种中断源，最常用的是发送中断（`USART_IT_TXE`）和接收中断（`USART_IT_RXNE`）。
- **`FunctionalState NewState`**：使能（ENABLE）或禁止（DISABLE）中断。

**NVIC 配置**：与其他外设类似，需要选择与所用 UART 模块对应的中断向量——这里是 `USARTx_IRQn`（x 为所用 UART 模块的编号）。

#### UART 中断服务函数
当已配置的 UART 向量上发生中断时，会调用 **`USARTx_IRQHandler()`** 函数。在该函数中，需要用 `USART_GetITStatus()` 函数检查是接收中断（RXNE）还是发送中断（TXE），然后进行相应处理。处理完成后，必要时应清除中断标志（某些 UART 标志如 TXE/RXNE 在写/读数据寄存器时会自动清除，但仍应根据数据手册确认每个标志的具体行为）。

## ADC - 模数转换器

**ADC（Analog-to-Digital Converter，模数转换器）** 是将输入端的模拟电压转换为数字数据（代表该电压大小的二进制值）的电子电路。

![alt](../.assets/adc-overview.png)

ADC 的基本工作原理是将模拟信号范围划分为多个离散等级，每个等级用一个二进制值表示。

![alt](../.assets/adc-quantization.png)

通过将采样得到的电压值与预先确定的等级比较，ADC 将模拟信号编码为对应的二进制值。

### 需要了解的概念
**分辨率（Resolution）**：表示输出端所有数字等级所需的位数。STM32F103C8T6 的 ADC 默认分辨率为 12 位，即可以转换为 2¹² = 4096 个数字等级。

![alt](../.assets/adc-resolution.png) 

**采样频率**：转换器采样和数字化的速度——两次数字化之间的时间越短，还原原始信号就越准确。采样周期的计算方法为：信号采样时间 + 转换时间。

![alt](../.assets/adc-sampling.png)

### STM32 中的 ADC
STM32F103 的 ADC 模块。根据芯片系列的不同，STM32F1 最多支持 3 个 ADC（ADC1、ADC2、ADC3——位于 high-density 芯片上）；而 medium-density 系列如 **STM32F103C8T6 只有 2 个：ADC1 和 ADC2**。

![alt](../.assets/adc-block-diagram.png)

ADC 的参考电压通过 VDDA 引脚提供，通常与微控制器的电源 VDD（+3.3V）相同。

每个 ADC 最多支持 16 个外部通道（channel 0–15，映射到 GPIO 引脚）和 2 个内部通道（channel 16：温度传感器，channel 17：内部参考电压 Vrefint）——实际可用的 ADC 引脚数还取决于芯片封装（例如 LQFP48 封装的 STM32F103C8T6 只引出约 10 个 ADC 引脚）。ADC 支持多种工作模式：单次（Single）、连续（Continuous）、扫描（Scan）和间断（Discontinuous）。转换结果保存在 16 位数据寄存器中（实际数据为 12 位，可左对齐或右对齐）。

其他一些特点：
- 12 位分辨率，对应的最大值为 4095。
- 支持转换完成中断。
- 单次模式（Single，转换 1 次）或连续模式（Continuous，连续转换）。
- 自动校准（calibration），并可由外部触发信号（Trigger）控制（定时器、EXTI 等）。
- 转换速度快：ADC 时钟最高 14MHz 时约为 1us（共 14 个 ADC 时钟周期：最少 1.5 个采样周期 + 12.5 个转换周期）。
- ADC 的供电电压（VDDA）范围为 2.4V → 3.6V；输入电压需在参考范围内：VREF− ≤ VIN ≤ VREF+（通常为 0V ≤ VIN ≤ VDDA，例如 0V → 3.3V）。
- 可以与 DMA 结合，在连续转换多个通道时提高处理速度并减轻 CPU 负担。

示例：需要测量 0V → 3.3V 范围内的电压。STM32 将该范围划分为 4096 个等级（0 → 4095，因为 2¹² = 4096）：0V 对应的测量值为 0，1.65V（量程中点）对应 ~2048，3.3V 对应 4095。

### STM32F103 MCU 的 ADC 配置

#### GPIO 配置
![alt](../.assets/adc-gpio-pinout.png)

ADC 支持多个通道（输入），并已映射到各端口的 GPIO 引脚。如果使用来自 GPIO 的输入通道，该引脚必须配置为 **AIN（Analog Input，模拟输入）** 模式。

首先，ADC 的时钟来自 RCC APB2。要使 ADC 工作，需要同时为 ADC 模块（用于产生采样频率）和输入引脚所在的 GPIO 端口提供时钟。

![alt](../.assets/stm32f103-block-diagram.png)

#### ADC 配置
ADC 的配置参数组织在结构体 `ADC_InitTypeDef` 中，包括：

- **ADC_Mode：** ADC 的工作模式——独立（Independent）或 2 个 ADC 组合（Dual mode，例如 Interleaved/Alternate trigger）；此外 ADC 还支持 2 种转换序列：**规则组（Regular）**（按主序列依次转换各通道）和**注入组（Injected）**（优先转换，由软件或其他触发信号单独触发，可以插入到规则序列中）。
- **ADC_NbrOfChannel：** 配置规则序列中要转换的**通道数量**（仅在启用扫描模式时有意义）。*（注意：STM32F1 的 ADC 最多支持 16 个外部通道 + 2 个内部通道——Vref 和 Temperature Sensor——但那是可用的物理通道数，不是该参数的值。）*
- **ADC_ContinuousConvMode：** 配置 ADC 是否连续转换。`ENABLE`：ADC 完成一次转换后立即自动开始下一次；`DISABLE`：每次读取都必须重新调用开始转换（Start Conversion）命令。
- **ADC_ExternalTrigConv：** 选择外部触发转换的信号源（定时器、EXTI 等）；如果不使用外部触发，则使用 `ADC_ExternalTrigConv_None`（或由软件触发）。
- **ADC_ScanConvMode：** 配置依次扫描多个通道的模式。如果要在一次转换中连续扫描多个通道，则设为 `ENABLE`。
- **ADC_DataAlign：** 配置数据对齐方式。由于 ADC 结果为 12 位但保存在 16 位寄存器中，需要选择左对齐（`ADC_DataAlign_Left`）或右对齐（`ADC_DataAlign_Right`）。

除上述参数外，还需要通过以下函数配置采样时间和各通道在扫描序列中的顺序：
```
ADC_RegularChannelConfig(ADC_TypeDef* ADCx, uint8_t ADC_Channel, uint8_t Rank, uint8_t ADC_SampleTime);
```
- **Rank：** 通道在规则转换序列中的顺序（1、2、3……）。
- **ADC_SampleTime：** 该通道的信号采样时间（以 ADC 时钟周期数计）。

STM32F1 的 ADC 还支持**校准（Calibration）**，以减小内部电容引起的误差。按照制造商的建议，应在 ADC 上电后立即进行校准，步骤如下：
1. 使用 `ADC_ResetCalibration(ADC_TypeDef* ADCx)` 函数复位校准寄存器，然后等待复位完成。
2. 使用 `ADC_StartCalibration(ADC_TypeDef* ADCx)` 启动校准，并等待校准完成。
3. 校准完成后，即可开始 ADC 转换（`ADC_SoftwareStartConvCmd` 或已配置的触发信号）。

## DMA - 直接存储器访问

**DMA（Direct Memory Access，直接存储器访问）** 用于在外设与存储器之间，或存储器与存储器之间高速传输数据，而无需 CPU 逐字节干预。

DMA 可以控制 SRAM 与外设（例如 UART）之间的双向数据传输，而不经过 CPU 的数据总线。这样数据传输更快，CPU 可以腾出来处理其他任务，并降低了外设连续接收而 CPU 来不及处理时丢失数据的风险。

![alt](../.assets/dma-overview.png)

DMA 独立于 CPU 的执行流程工作，因此只要有请求信号，就可以随时收发数据，并将数据保存到预先指定的存储区。用户只需访问该存储区即可获取所需数据。

![alt](../.assets/dma-block-diagram.png)

### STM32F1 的 DMA 框图
STM32F1 有 2 个 DMA 控制器（DMA1、DMA2——DMA2 仅存在于 high-density 系列），每个控制器包含多个通道（Channel），每个通道对应一组固定的可使用 DMA 的外设（见数据手册中的通道-外设映射表）：

![alt](../.assets/dma1-channel-requests.png)

STM32F1 上 DMA 的主要特点：
- 每个通道独立配置。
- 每个通道专用于一组固定外设的 DMA 请求，或用于存储器到存储器（memory-to-memory）的传输。
- 每个通道有 4 个可编程优先级。
- 每次传输的数据宽度：1 字节、2 字节（Half Word）或 4 字节（Word）。
- 支持连续重复传输数据（循环模式 Circular mode）。
- 每个通道有 3 个状态/中断标志：半传输（Half Transfer）、传输完成（Transfer Complete）、传输错误（Transfer Error）（带 FIFO 的系列另有 2 个：FIFO Error、Direct Mode Error）。
- 可以访问 Flash、SRAM 以及 APB1、APB2 外设总线。
- 每次传输的数据数量可编程，最大为 65535。
- DMA1 和 DMA2 的通道都支持存储器到存储器（M2M）传输模式。

DMA 有 2 种工作模式：
- **普通模式（Normal mode）：** DMA 传输到声明的数量（`DMA_BufferSize`）后停止；要继续传输必须重新启动（重新调用 `DMA_Cmd` 或重新设置 buffer size）。
- **循环模式（Circular mode）：** 当 DMA 传输完声明的数据数量后，会自动回到起始位置继续传输（机制类似环形缓冲区 Ring Buffer）。

### DMA 配置
DMA 在外设与存储器之间传输数据，因此首先需要为使用 DMA 的外设提供时钟并配置参数。

与其他外设不同，DMA 的时钟来自 AHB 总线——DMA1 和 DMA2 都使用 AHB 时钟：

![alt](../.assets/stm32f103-block-diagram-dma.png)

DMA 的参数在结构体 `DMA_InitTypeDef` 中配置，包括：

- **DMA_PeripheralBaseAddr：** DMA 从中读取数据或向其传输数据的外设地址。
- **DMA_MemoryBaseAddr：** 要写入/读取数据的存储区地址。
- **DMA_DIR：** 传输方向——从外设到存储器，或从存储器到外设。
- **DMA_BufferSize：** 缓冲区大小——通过 DMA 传输的数据数量。
- **DMA_PeripheralInc：** 每次传输后外设地址是否自动递增。
- **DMA_MemoryInc：** 每次传输后存储器地址是否自动递增。
- **DMA_PeripheralDataSize：** 外设侧的数据宽度（Byte/HalfWord/Word）。
- **DMA_MemoryDataSize：** 存储器侧的数据宽度（Byte/HalfWord/Word）。
- **DMA_Mode：** 工作模式——Normal 或 Circular。
- **DMA_Priority：** DMA 通道的优先级。
- **DMA_M2M：** 允许 DMA 通道进行存储器到存储器（2 个存储区之间）的传输。

配置完成后，只需调用 `DMA_Cmd()` 函数使能对应的通道。DMA 控制器将自动收发数据并写入指定的存储区，无需 CPU 干预。

## Flash 存储器
存储器（memory）用于存储程序或保存 CPU 正在处理的信息。有 2 种基本类型：
- **RAM（Random Access Memory）：** 保存 CPU 正在使用的数据（变量、栈等）。断电后 RAM 中的数据会丢失（易失性存储器 - volatile）。
- **ROM/EPROM/EEPROM/Flash：** 存储微控制器的程序（firmware），在烧录程序时写入。断电或复位后内容不会丢失（非易失性存储器 - non-volatile）。

快速比较：

| | RAM | FLASH | EEPROM |
|---|---|---|---|
| 读/写速度 | 快，读写对称 | 读快，**写慢** | 读/写比 Flash 慢 |
| 断电后的数据 | **丢失** | 不丢失 | 不丢失 |
| 擦除单位 | 写入前无需擦除 | 重新写入前必须按**页（Page）** 擦除，不能擦除单个字节 | 可以按字节擦除/写入 |
| 读/写单位 | 字节 | 2/4 字节块（Half word/Word） | 字节 |

![alt](../.assets/flash-memory-map.png)

### 程序存储器
- 根据 ARM Cortex-M 的标准存储器映射，前 512MB 地址空间（0x0000_0000 – 0x1FFF_FFFF）保留给**代码区（Code）**（包含程序 Flash 的区域）——这是所分配地址区域的大小，而不是芯片实际的 Flash 容量（STM32F103C8 实际只有 64KB Flash）。
- **System Memory（系统存储器）：** 专用于引导加载程序（Bootloader）的 ROM 区，由制造商在芯片生产过程中预先编程。该 Bootloader 允许通过 USART、USB、CAN 等外设下载程序。
- **Option Bytes（选项字节）：** 包含 MCU 某些功能的配置位，例如 Flash 读/写保护（Read/Write Protection）、看门狗（Watchdog）配置等。

### Flash 存储器结构
在 ARM Cortex-M 上，代码存储器地址从 `0x00000000` 开始，但在 STM32 上，程序 Flash 区映射（alias）到 `0x08000000`。烧录程序后，CPU 默认从该地址开始运行：MSP（Main Stack Pointer，主栈指针）的初始值从 `0x08000000` 读取，中断向量表（Vector Table）从 `0x08000004` 开始，第一项是 `Reset_Handler` 函数的地址。

![alt](../.assets/flash-program-layout.png)

Flash 存储器组织为一个主存储块（Main Block），最大容量为 128KB（或 64KB，取决于芯片）。由于写/擦次数会影响 Flash 寿命，并且为便于管理，STM32 的 Flash 被划分为多个**页（Page）**（每页 1KB）：128KB Flash 有 128 页，64KB Flash 有 64 页——另外还有一个独立的信息块（Information Block，包含 System Memory 和 Option Bytes）。主存储块的起始地址为 `0x08000000`。

![alt](../.assets/flash-page-organization.png)

Flash 操作的特点：
- 可以按 Word（4 字节）或 Half Word（2 字节）**写入**，但只能按页**擦除**（不能擦除单个字节/字）。
- 由于 Flash 也存储主程序，如果要用 Flash 保存数据（模拟 EEPROM），应选择存储区末尾的页（例如 Page 63 或 Page 127，取决于芯片容量），以避免覆盖代码区。
- 从 Flash **读取数据**很简单：只需直接访问要读取的地址。
- **写入数据**较复杂：必须先擦除（erase）包含该地址的整个页，然后才能写入新数据（按 Word 或 Half Word）。

由于 Flash 存储系统运行的程序，为避免误写/误擦，Flash 具有 **LOCK/UNLOCK** 机制：复位后 Flash 始终处于 LOCK（受保护）状态；用户在写/擦之前必须调用 UNLOCK 函数，完成后应重新 LOCK，以避免意外写/擦。SPL 标准库提供了 `stm32f10x_flash.h` 文件，其中包含现成的 Flash 操作函数。

### Flash 的 LOCK 和 UNLOCK 函数
- **`FLASH_Unlock(void)`：** 解锁整个存储区的 Flash 擦/写控制器。
- **`FLASH_UnlockBank1(void)`：** 类似，但只解锁 Bank 1。STM32F103C8T6 只有 1 个 Flash Bank，因此功能等同于 `FLASH_Unlock()`。
- **`FLASH_UnlockBank2(void)`：** 解锁 Bank 2（仅存在于分为多个 Bank 的大容量 Flash 芯片）。
- Unlock 函数需要在擦除或写入 Flash 数据**之前**调用。
- **`FLASH_Lock(void)`：** 重新锁定整个 Flash 存储区的擦/写控制器。
- **`FLASH_LockBank1(void)` / `FLASH_LockBank2(void)`：** 分别重新锁定 Bank 1 或 Bank 2（STM32F103C8T6 只有 1 个 Bank）。
- Lock 函数应在擦/写完成**之后**调用，使 Flash 回到受保护状态。

Flash 擦除函数示例：用 `FLASH_Unlock()` 解锁 Flash，擦除完成后用 `FLASH_Lock()` 使存储区回到 Lock 状态：
```c
void Flash_Erase(uint32_t addresspage) {
    // 解锁 Flash 存储器，允许写入或擦除数据。
    FLASH_Unlock();

    // TODO：调用对应的页擦除函数，例如 FLASH_ErasePage(addresspage);

    // 重新锁定 Flash 存储器，防止数据被误覆盖或误擦除。
    FLASH_Lock();
}
```

### Flash 擦除函数
Flash 只能按页擦除（此 STM32F103 每页 1KB）或擦除整个 Bank（STM32F103C8T6 只有 1 个 Bank）：
- **`FLASH_Status FLASH_EraseAllBank1Pages(void)`：** 擦除 Bank 1 中的所有页。
- **`FLASH_Status FLASH_EraseAllBank2Pages(void)`：** 擦除 Bank 2 中的所有页。
- **`FLASH_Status FLASH_EraseAllPages(void)`：** 擦除整个 Flash。
- **`FLASH_Status FLASH_ErasePage(uint32_t Page_Address)`：** 擦除从地址 `Page_Address` 开始的 1 个指定页。

Flash 擦除过程流程图：

![alt](../.assets/flash-page-erase-flowchart.png)

1. 检查 Flash 的 LOCK 标志——如果处于 Lock 状态，需要先 Unlock 再继续。
2. Unlock 后，将 `CR_PER`（Page Erase）位置 1。
3. 将要擦除的页地址写入 FAR 寄存器（Flash Address Register）。
4. 将 `CR_STRT` 位置 1，开始擦除。
5. 检查 BSY 标志，等待擦除过程完成。

擦除后，Flash 存储区即可写入新数据。数据写入过程流程图：

![alt](../.assets/flash-programming-flowchart.png)

1. 与擦除过程类似，首先检查 LOCK 标志。
2. 确认已 Unlock 后，将 `CR_PG`（Programming）位置 1。
3. 将数据写入对应地址。
4. 检查 BSY 标志，等待写入过程完成。

**`FlagStatus FLASH_GetFlagStatus(uint32_t FLASH_FLAG)`：** 返回某个 Flash 标志的状态——这里用于检查 `FLASH_FLAG_BSY`，该标志表示 Flash 正忙于擦/写（忙时为 1）。

这样，擦除 1 个 Flash 页的函数可以写成：
```c
void Flash_Erase(uint32_t addresspage) {
    // 解锁 Flash 存储器，允许写入或擦除数据。
    FLASH_Unlock();
    
    // 擦除指定地址 (addresspage) 处的 Flash 页。
    FLASH_ErasePage(addresspage);
    
    // 等待擦除过程完成（检查忙标志 - BSY）。
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // 重新锁定 Flash 存储器，防止数据被误覆盖或误擦除。
    FLASH_Lock();
}
```
参数 `addresspage` 是要擦除的页的起始地址。页从 0 开始编号，每页 1KB（1024 字节）：Page index 0 的地址为 `0x08000000`；Page index N 的地址为 `0x08000000 + N*1024`（例如 Page index 63，即 64KB Flash 的最后一页，地址为 `0x08000000 + 63*1024`）。擦除完成后，对应的 Flash 存储区即可写入数据。

### Flash 数据写入函数
可以按 2 字节或 4 字节的块向 Flash 写入数据，对应以下函数：
- **`FLASH_Status FLASH_ProgramHalfWord(uint32_t Address, uint16_t Data)`：** 向地址 `Address` 写入 2 字节（Half Word）数据。
- **`FLASH_Status FLASH_ProgramWord(uint32_t Address, uint32_t Data)`：** 向地址 `Address` 写入 4 字节（Word）数据。

`Flash_WriteInt` 函数向 Flash 写入 1 个整数值（16 位），对应 2 字节数据：
```c
void Flash_WriteInt(uint32_t address, uint16_t value) {
    // 解锁 Flash 存储器，允许写入数据。
    // 如果不解锁，写操作将被拒绝。
    FLASH_Unlock();
    
   // 将 16 位值（2 字节）写入由 address 指定的地址。
   // 地址必须按 2 字节对齐（0x00、0x02、0x04 等），否则可能出错或写入的数据不正确。
    FLASH_ProgramHalfWord(address, value);

    // 等待写入过程完成（检查忙标志 - BSY）。
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // 重新锁定 Flash 存储器，防止数据被误覆盖或误擦除。
    FLASH_Lock();
}
```
类似地，`Flash_WriteFloat` 函数向 Flash 写入 1 个 float 值（32 位），对应 4 字节数据：
```c
void Flash_WriteFloat(uint32_t address, float value) {
    // 解锁 Flash 存储器，允许写入数据。
    FLASH_Unlock();

    // 声明 4 字节（32 位）数组，用于保存 float 类型的值。
    uint8_t data[4];

    // 强制转换指针，将 float 值赋给字节数组。
    *(float*)data = value;

    // 将 32 位值 (Word) 写入 Flash 中的指定地址。
    FLASH_ProgramWord(address, *(uint32_t*)data);

    // 等待写入过程完成（检查忙标志 - BSY）。
    while (FLASH_GetFlagStatus(FLASH_FLAG_BSY) == 1);

    // 重新锁定 Flash 存储器，防止数据被误覆盖或误擦除。
    FLASH_Lock();
}
```
这里 float 值通过 4 字节数组（`uint8_t data[4]`）进行类型转换，然后由 `FLASH_ProgramWord` 函数写入。

`Flash_WriteNumByte(uint32_t address, uint8_t *data, int num)` 函数将指针 `data` 指向的 `num` 个字节写入 Flash，起始地址为 `address`：
```c
// 向 Flash 存储器写入若干字节数据的函数。
void Flash_WriteNumByte(uint32_t address, uint8_t *data, int num){	
	// 解锁 Flash 存储器，允许写入数据。
	FLASH_Unlock();

	// 创建 16 位指针，按半字 (half-word) 处理数据。
	uint16_t *ptr = (uint16_t*)data;

	// 遍历每对字节（每次 2 字节）并写入 Flash 存储器。
	for(int i=0; i<((num+1)/2); i++){
		// 将 16 位（半字）写入 Flash 中的指定地址。
		FLASH_ProgramHalfWord(address+2*i, *ptr);
		// 指针递增，指向下一对字节。
		ptr++;
	}

	// 写入完成后重新锁定 Flash 存储器。
	FLASH_Lock();
}
```
从 Flash 读取数据要简单得多：只需将要读取的地址强制转换为指针并取值——**无需 Unlock/Lock**，因为 LOCK 机制只锁定擦/写权限（CR 寄存器），不影响读取数据（Flash 始终可以像普通存储区一样通过总线直接读取）：
```c
// 从 Flash 存储器读取 16 位值的函数。
uint16_t Flash_ReadInt(uint32_t address){
	// 从指定地址读取数据，并以 uint16_t 类型返回。
	return *(uint16_t *) (address);
}
```
`Flash_ReadFloat` 函数读取某个地址处的 4 个字节，并以 float 值返回：
```c
float Flash_ReadFloat(uint32_t address){
	// 从指定地址读取 32 位（4 字节）数据。
	uint32_t data = *(__IO uint32_t*)(address);

	// 将 32 位数据转换为 float 并返回结果。
	return *(float*)(&data);
}
```
`Flash_ReadNumByte` 函数从地址 `address` 开始读取 `num` 个字节，保存到缓冲区 `data`：
```c
// 从 Flash 存储器读取若干字节数据的函数。
void Flash_ReadNumByte(uint32_t address, uint8_t *data, int num) {
    for (int i = 0; i < num; i++) {
        // 读取地址 address + i 处的每个字节，并保存到缓冲区 data。
        data[i] = *(uint8_t *)(address + i);
    }
}
```
> **注意**：本 README 的原版在“读取函数”部分误将 `Flash_WriteNumByte` 的代码重复了一遍（同时不必要地调用了 `FLASH_Unlock()`/`FLASH_Lock()`，并将 `FLASH_Lock()` 放在 `return` 语句之后，因此永远不会执行——dead code）。上面的 `Flash_ReadNumByte` 代码是按正确的读取功能重写的版本。

总之，向 Flash 写入数据分为 2 步：调用 `Flash_Erase` 擦除包含目标存储区的页，然后调用相应的 `Flash_Write...` 函数写入新数据。读取则更简单：只需调用 `Flash_Read...` 函数，直接从 Flash 地址获取值。

## CAN

**控制器局域网（Controller Area Network，CAN）** 是一种串行协议，能够有力支持**分布式实时控制系统（Distributed Real-time Control System）**。

该协议应用广泛，尤其是在汽车行业，它允许微控制器和各种设备直接通信，而无需主机。

![](../.assets/can-bus-in-vehicle.png)

### 架构

#### 1. 总线拓扑 (Bus topology)

CAN 协议使用**总线拓扑（bus topology）** 结构连接各设备（**节点，node**）。所有设备并联到一对公共通信线上，这对线称为 **CAN 总线（CAN bus）**。

CAN 使用 2 根主要信号线：
- **CANH（CAN High）**：高电平信号线。
- **CANL（CAN Low）**：低电平信号线。

CAN 总线上传输的是**差分信号（differential signaling）**：信息由 CANH 和 CANL 两根线之间的电压差编码，而不是由某根线相对于地（ground）的绝对电压编码。这带来 2 个好处：
- **抗干扰能力强**：环境噪声对两根线的影响几乎相同，因此两者之间的差值受影响很小——接收器可以轻松消除共模噪声（common-mode noise）。
- **远距离传输稳定**：CAN 总线可以在长达数百米的距离上高速稳定地传输信号（最高速度与最大距离成反比——详见传输速度部分）。

#### 2. 终端电阻与特性阻抗

当信号沿电缆传输并遇到阻抗变化（例如在线缆末端）时，信号会被反射回来，从而产生噪声或使信号失真。

在线路两端放置 120 欧姆电阻是为了：
- 与线缆的特性阻抗（120 欧姆）匹配。
- 吸收信号，而不是让信号反射回来。

特性阻抗（characteristic impedance）是电缆的一种属性，取决于：
- 导线的直径。
- 两根线（CANH 和 CANL）之间的距离。
- 两根线之间绝缘材料的类型。

![](../.assets/can-bus-topology-and-node.png)

这两根信号线通常绞合在一起（双绞线，twisted pair），有助于：
- **减少来自外部环境的干扰**：导线绞合后，线对的每一段接收到的噪声方向和强度几乎对称，在计算差分信号（differential）时可抵消大部分电磁干扰。
- **减少串扰（crosstalk）**：双绞使串扰沿电缆长度均匀分散，避免在某一点累积。

#### 3. CAN 节点
每个 CAN 节点都需要一个与 **CAN 控制器（CAN Controller）** 相连的 MCU。CAN 控制器通过一条串行数据发送线 TX 和一条串行数据接收线 RX 与 **CAN 收发器（CAN Transceiver）** 相连。

- **微控制器（Microcontroller，MCU）**：执行节点的主要控制功能——配置 CAN 控制器的工作方式，将要发送的数据交给 CAN 控制器，并从 CAN 控制器取出接收到的数据进行处理。
- **CAN 控制器（CAN Controller）**：按照 CAN 标准处理数据收发、错误检测、位时序计算等；在 TX 引脚输出数字数据（逻辑电平 0/1），并通过 RX 引脚接收数字数据。
- **CAN 收发器（CAN Transceiver）**：将 TX 线上的数字信号（逻辑电平 0/1）转换为 CAN 总线上的模拟（差分）信号，反之将 CAN 总线（CANH、CANL）上的模拟信号转换为 RX 线上的数字信号。

![](../.assets/can-node-ecu.svg)

#### 4. CAN 总线上的信号
CAN 收发器在数字信号（与 CAN 控制器通信）和差分模拟信号（与 CAN 总线通信）之间相互转换。在 CAN 协议中：
- **显性（dominant）** 电平对应逻辑 **0**。
- **隐性（recessive）** 电平对应逻辑 **1**。

根据差分电压电平，CAN 有 2 种传输速度标准：

**高速 CAN（CAN High Speed）**（ISO 11898-2）：
- 速度从 125 kb/s 到 1 Mb/s。
- 差分电压（CANH − CANL）在显性电平时为 ~2V，在隐性电平时为 ~0V。

![](../.assets/can-high-speed-voltage-levels.svg)

> 图片来源：[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISO11898-2.svg)，作者 EE JRW，许可证 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。

**低速/容错 CAN（CAN Low Speed / Fault Tolerant）**（ISO 11898-3）：
- 最高速度 125 kb/s，但容错能力更强（两根线中有一根断开或短路时仍可工作）。
- 显性电平：CANH ~3.6V，CANL ~1.4V（差分电压 ~2.2V）。隐性电平：CANH ~0V，CANL ~5V（差分电压 ~−5V）——与高速 CAN 不同，后者在隐性时两根线都处于 ~2.5V。

![](../.assets/can-low-speed-voltage-levels.svg)

> 图片来源：[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ISO11898-3_Waveform.svg)，作者 EE JRW，许可证 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。

由于 CAN 总线信号的差分特性，共模噪声会同时以相同强度影响两根线，因此取两根线之差时，共模噪声部分会被消除，从而保证了抗电磁干扰能力。这也是 CAN 线通常要绞合的原因：使噪声对两根线的影响更加均匀。

#### 5. 总线仲裁
当一个节点发送消息时，该消息会广播到总线上的所有其他节点。但并非所有节点都会处理该消息。每个节点使用过滤器检查消息是否与自己相关。

**仲裁（arbitration）** 机制是 CAN 的一个重要特点：当一个节点发送消息时，消息会传送到总线上的所有其他节点（broadcast），每个节点使用自己的过滤器决定是否处理该消息。当多个节点同时想要发送数据时：
- 每条 CAN 消息都有一个优先级 ID。由于 2 个节点同时向总线驱动不同电平时，显性位（0）总是胜过隐性位（1），因此 ID **数值较小**（即优先级较高）的节点将获得总线访问权并先发送消息。
- ID 较大（优先级较低）的其他节点检测到自己被压制（仲裁失败）后，会自动停止发送，转为接收模式，并等待下一次机会。
- 仲裁过程不会造成数据丢失，也不会中断其他节点——因此 CAN 被称为**非破坏性仲裁（non-destructive arbitration）** 系统。

![](../.assets/can-arbitration.png)

### CAN 的传输帧
CAN 标准定义了 4 种帧（Frame）：
- **数据帧（Data Frame）**：节点要向其他节点发送数据时使用。
- **远程帧（Remote Frame）**：用于请求另一个节点发送数据帧。
- **错误帧（Error Frame）** 和**过载帧（Overload Frame）**：用于错误/过载处理。

#### CAN 帧
CAN 数据以帧（Frame）的形式传输。帧的一般格式如下：

![](../.assets/can-data-frame-format.png)

##### 1. 数据帧 (Data Frame)
用于传输数据，有两种形式：**标准帧（Standard Frame）**（11 位 ID）和**扩展帧（Extended Frame）**（29 位 ID）：

![](../.assets/can-data-frame-standard-extended.png)

一个数据帧有 7 个字段：

- **帧起始（Start of Frame - SOF）：** 1 个显性位（0），标志帧的开始。
- **仲裁段（Arbitration Field）：** 标准帧与扩展帧的格式不同：
	- *标准帧：* 12 位，包括 11 位 ID 和 1 位 RTR。
	- *扩展帧：* 32 位，包括 29 位 ID、1 位 SRR、1 位 IDE 和 1 位 RTR。
	- **RTR（Remote Transmission Request）：** 区分数据帧和远程帧——数据帧始终为 0（显性），远程帧始终为 1（隐性）。如果相同 ID 的数据帧和远程帧同时发送，数据帧（RTR=0，显性）将赢得仲裁并优先发送。
	- **SRR（Substitute Remote Request）：** 仅存在于扩展帧，值始终为 1（隐性）——占据标准帧中 RTR 位的位置，使仲裁在 2 种帧之间统一工作。
- **控制段（Control Field）：** 2 种帧之间有所不同：
	- 标准帧：包括 IDE、r0 和 DLC（Data Length Code）。
	- 扩展帧：包括 r1、r0 和 DLC。
	- r0、r1 位（保留位）：发送方必须以显性电平（0）发送，接收方对显性和隐性都接受。
	- **DLC：** 4 位，规定数据段的字节数——只取 0 到 8 的值。
- **数据段（Data Field）：** 长度为 0 到 8 字节，由控制段中的 DLC 值决定。

![](../.assets/can-dlc-data-field.png)

- **CRC 段（Cyclic Redundancy Check Field）：** 16 位，分为 2 部分：
	- CRC Sequence：15 位 CRC 序列。
	- CRC Delimiter：1 个隐性位，将 CRC 段与 ACK 段分隔开。

![](../.assets/can-crc-ack-field.png)

- **应答段（Acknowledge Field - ACK）：** 2 位，包括：
	- ACK Slot：1 位——发送方始终以隐性电平发送。如果一个或多个节点正确接收到消息（无错误，CRC 匹配），这些节点会用 1 个显性位覆盖该位，向发送方报告 ACK。
	- ACK Delimiter：1 位，始终为隐性电平。因此 ACK Slot 位始终位于 CRC Delimiter 和 ACK Delimiter 这 2 个隐性位之间。
- **帧结束（End of Frame - EOF）：** 表示数据帧或远程帧的结束，由 7 个隐性位组成。

##### 2. 远程帧 (Remote Frame)
- 远程帧用于请求数据——向总线上的任意节点请求数据帧。
- 远程帧的结构与数据帧相同，但有 2 点重要区别：
	- 明确标记为远程帧（仲裁段中的 RTR 位为隐性电平）。
	- 没有数据段（数据段为空，尽管 DLC 仍声明期望响应的数据字节数）。
- 远程帧可以是标准和扩展 2 种格式。

![](../.assets/can-remote-frame-standard.png)

![](../.assets/can-remote-frame-extended.png)

##### 3. 错误帧 (Error Frame)
错误帧是 CAN 节点在通信过程中检测到错误时自动发出的帧。其目的是通知网络中的其他节点检测到错误，并请求重新开始通信过程。错误帧不由用户直接发送，而是由 CAN 硬件在出错时自动检测并发出。

每个 CAN 节点根据内部错误计数器（Error Counter）有 3 种错误状态：
- **主动错误（Error Active）**：正常状态，节点可以通过发送 6 个显性位（Active Error Flag）主动报告错误，直接覆盖总线。
- **被动错误（Error Passive）**：节点已遇到较多错误（超过阈值），因此不再有权用显性位主动占用总线来报告错误——只发送 6 个**隐性**位（Passive Error Flag），除非总线空闲，否则几乎不影响其他节点。
- **总线关闭（Bus Off）**：当累积错误数超过更高的阈值时，节点进入该状态——节点与总线完全断开。

错误帧的结构：
- **Error Flag**：6 位——节点处于 Active 状态时为显性，处于 Passive 状态时为隐性。
- **Error Delimiter**：8 个隐性位，将错误帧与其他帧分隔开。

![](../.assets/can-error-frame.png)

当节点在数据传输过程中检测到以下错误之一时，会产生错误帧：
- 位错误（Bit Error）：节点检测到发送的位与接收到的位不一致时发生。
- CRC 错误（CRC Error）：CRC 校验过程中出现错误时发生。
- 应答错误（ACK Error）：节点未收到其他节点的 ACK 信号时发生。
- 格式错误（Form Error）：帧中某个字段不符合 CAN 协议的正确格式时发生。
- 填充错误（Stuff Error）：帧中出现超过 5 个连续相同的位时发生（CAN 使用位填充 Bit stuffing 来避免这种情况）。

检测到任何错误时，节点会发出错误帧，CAN 网络上的其他节点将暂停通信并重新处理该帧。

##### 4. 过载帧 (Overload Frame)
过载帧是一种特殊的帧，用于在节点需要更多处理时间时延迟数据传输。该帧不包含数据，仅表示节点过载，需要一段时间才能继续通信——防止其他帧发送过快，使过载节点能够处理完之前的帧。

过载帧不由用户主动发送，而是由 CAN 硬件在需要时自动产生，例如：
- 接收节点的 FIFO 缓冲区已满，需要更多时间处理已接收的数据。
- 节点需要在接收新的数据帧之前完成某项内部处理。

过载帧的结构：
- **Overload Flag**：6 个显性位，表示过载状态。
- **Overload Delimiter**：8 个隐性位，将过载帧与其他帧分隔开。

![](../.assets/can-overload-frame.png)

### CAN 的传输速度与物理限制
CAN 旨在嵌入式系统中高效工作，具有可靠的数据传输能力和低延迟。影响 CAN 网络性能的主要因素有：传输速度（波特率）、总线长度和终端电阻（termination resistor）——这些因素彼此密切相关。

#### 1. CAN 的波特率
波特率是 CAN 总线上的数据传输速度，通常以 kbps（千比特每秒）或 Mbps（兆比特每秒）为单位。波特率决定网络上各设备之间的通信速度，并取决于系统的处理能力和总线长度。

CAN 网络支持从 10 kbps 到 1 Mbps 的波特率范围。
- 10 kbps：最低速度，通常用于通信速度要求低但传输距离远的系统。
- 1 Mbps：最高速度，通常用于需要快速通信的应用，例如汽车系统或机器人。

波特率的影响：
- 总线最大长度：由于信号在总线上传播需要时间，传输速度越高，总线最大长度越短。这意味着需要高速传输数据时，系统必须接受缩短总线长度，以确保信号传输准确且同步。
- 延迟：波特率越高，网络上信息传输的延迟越低，有助于提高系统的响应能力。

#### 2. CAN 总线的最大长度
CAN 网络中的总线长度受波特率和线缆（总线）质量限制。传输速度与总线长度的组合决定了信号能否正确传输以及网络的可靠性。
- 传输速度越高，总线长度越短：信号在导线上的传播时间必须小于一定值，以确保总线上的所有节点都能同步接收信号。
- 波特率升高时，位时间缩短，意味着信号必须更快到达接收节点。因此必须减小总线最大长度，以确保信号传播时间与波特率相适应。

### CAN 的配置与设置过程

#### 1. 设置 CAN 波特率
波特率（baud rate）是 CAN 总线上的数据传输速度，以每秒传输的位数（bps - bit per second）计算。准确设置波特率是重要的一步，因为它直接影响数据传输能力和总线长度。

![](../.assets/can-bit-segments.png)

**采样点（Sample Point）**：
- 采样点是读取 CAN 总线上的信号以确定一个位的值（显性或隐性）的时刻。通常在每个位的靠后位置采样，以确保信号已稳定。
- 采样点的位置以位时间的百分比计算。理想的采样点通常位于一个位时间的约 75% 到 90% 处。

**时间段（Time Segment）**：是在 CAN 总线各节点之间同步和调整通信时序的重要组成部分。CAN 网络中的一个位被划分为多个时间段，包括：
- **Sync Segment（同步段）**：每个位的第一段，长度固定为 1 个 time quanta（TQ）。该段用于同步总线上的所有节点，确保所有节点在同一时刻识别位的开始。接收节点在该段检测 CAN 信号的跳变沿（rising edge 或 falling edge），以调整自身时序，确保与总线上的其他节点同步。
- **Propagation Segment（传播段）**：该段补偿信号通过 CAN 总线从发送节点传播到接收节点所需的时间。信号从一个节点到另一个节点需要时间，该时间取决于总线长度和传输速度。传播段的配置应涵盖传播延迟和 CAN 硬件的处理延迟。
- Phase Segment 1（PS1，相位段 1）和 Phase Segment 2（PS2，相位段 2）：这两段用于同步信号，并补偿传输过程中的微小时间偏差或延迟。
    - PS1 是采样点之前的时间段。该段允许节点调整读取信号的时间，以与总线上的实际信号同步。
    - PS2 是采样点之后的时间段。它可以延长或缩短，以补偿节点之间的微小偏差，使所有节点保持同步。该段结束 1 个位。
    - PS1 和 PS2 都可以根据所需的时间变化灵活调整，以确保准确采样信号。

![](../.assets/can-bit-time-quanta.png)

#### 2. CAN 过滤器
在 CAN 中，节点可能接收到很多消息，但并非所有消息都与所有节点相关。CAN 过滤器允许节点根据消息 ID 或其他条件，选择并只接收需要的消息。

CAN 过滤器的作用：
- 选择消息：CAN 过滤器帮助节点筛选出需要的消息，忽略不相关的消息。这可以减轻微控制器的负担，因为它只处理所需的数据。
- 减少数据处理量：通过只接收具有特定 ID 的消息，节点可以减少需要处理的数据量，使网络更高效地工作。

CAN 过滤器基于两个主要部分工作：
- **Mask（掩码）**：规定消息 ID 中哪些位需要检查。
- **Filter（过滤器）**：用于将消息 ID 的位与过滤器中规定的值进行比较。如果掩码所选的位匹配，则接受并处理该消息。

**Mask：** 一个位序列——值为 1 表示对应的 ID 位需要检查，值为 0 表示忽略（不关心）。Mask 用于确定节点关心的 ID 范围。

**Filter：** ID 位（由 Mask 允许检查的位）必须匹配的值。如果消息 ID 在 Mask 要求检查的位上与 Filter 匹配，则接受该消息；如果不匹配，则忽略该消息。

### STM32F103 上的 CAN

#### 1. 外设时钟配置
首先，需要使能 CAN1 和所需 GPIO 引脚（STM32F103 上的 PA11 和 PA12）的时钟：
```c
void CAN_Clock_Configuration()
{
	/* Active Clock for CAN1 and GPIOA */
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_CAN1,ENABLE);
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);
}
```
#### 2. CAN 的 GPIO 配置
使能 CAN1 和 GPIOA 的时钟后，下一步是配置用于 CAN 通信的 GPIO 引脚（PA11 和 PA12）。具体来说，PA11 用于 CAN_RX（接收数据），PA12 用于 CAN_TX（发送数据）。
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
- `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;` 将 PA11 配置为上拉输入（即没有 CAN 信号时，该引脚处于高电平）。
- `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;` 将 PA12 配置为复用推挽（Alternate Function Push-Pull）引脚，允许微控制器向外发送 CAN 信号。

#### 3. CAN 配置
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
**CAN 模式配置**：
- `CAN_TTCM = DISABLE;`：关闭时间触发通信模式（Time Trigger Communication Mode）。
- `CAN_ABOM = ENABLE;`：启用自动 Bus-Off 管理。当微控制器进入“bus-off”（无法发送数据）状态时，可自动恢复 CAN。
- `CAN_AWUM = ENABLE;`：启用自动唤醒模式（Automatic Wake-up Mode）。CAN 处于休眠状态时，一旦有信号就会自动唤醒 CAN。
- `CAN_NART = DISABLE;`：不关闭自动重传（NART = No Automatic Retransmission），即重传功能**仍然启用**。如果数据发送失败，将自动重新发送。
- `CAN_RFLM = DISABLE;`：关闭接收 FIFO 锁定模式（Receive FIFO Locked）。该模式会在缓冲区没有空间时锁定 FIFO。
- `CAN_TXFP = DISABLE;`：关闭数据发送的 FIFO 优先模式。
- `CAN_Mode = CAN_Mode_Normal;`：CAN 正常模式，允许在 CAN 网络中发送和接收数据。

**位时序（Bit Timing）配置**：
- `CAN_SJW = CAN_SJW_1tq;`：将同步跳转宽度（Synchronization Jump Width）设为 1 个 time quantum（tq）。这是同步过程中跳转步长的宽度。
- `CAN_BS1 = CAN_BS1_11tq;`：将 Bit Segment 1 的宽度设为 11 个 time quanta（tq）。该段包括 Propagation Segment 和 Phase Segment 1，位于采样点之前。
- `CAN_BS2 = CAN_BS2_3tq;`：将 Bit Segment 2 的宽度设为 3 个 time quanta（tq）。该段即 Phase Segment 2，位于采样点之后。在此配置下，采样点位于位时间的 (1 + 11) / (1 + 11 + 3) = 80% 处。
- `CAN_Prescaler = 6;`：分频系数设为 6——CAN 的波特率由 CAN 时钟频率除以 prescaler 值和每位的 time quanta 总数得出（见下面的公式）。

**传输速度（Bit Rate）计算：**

```
Bit Rate = Can_Clock / (Prescaler * (Sync Segment + BS1 + BS2))     (bit/s)
Bit Time = (Prescaler * (Sync Segment + BS1 + BS2)) / Can_Clock     (秒)
```
*（Sync Segment 始终等于 1 个 time quantum；注意括号——Prescaler 先乘以 time quanta 总数，再用 Can_Clock 去除，而不是按从左到右的顺序分别计算。）*

#### 4. CAN 过滤器配置
```C
void CAN_FilterConfiguration(void) {
    CAN_FilterInitTypeDef CAN_FilterInitStructure;

    CAN_FilterInitStructure.CAN_FilterNumber = 0;  // 过滤器编号 (Filter Number)
    CAN_FilterInitStructure.CAN_FilterMode = CAN_FilterMode_IdMask;  // 过滤模式：按 ID Mask 过滤
    CAN_FilterInitStructure.CAN_FilterScale = CAN_FilterScale_32bit;  // 过滤器位宽：32 位
    CAN_FilterInitStructure.CAN_FilterIdHigh = 0x321 << 5;  // 标准 ID 0x321（移到 11 位 ID 的位置）
    CAN_FilterInitStructure.CAN_FilterIdLow = 0x0000;
    CAN_FilterInitStructure.CAN_FilterMaskIdHigh = 0xFFE0;  // 匹配 ID 全部 11 位的掩码
    CAN_FilterInitStructure.CAN_FilterMaskIdLow = 0x0000;
    CAN_FilterInitStructure.CAN_FilterFIFOAssignment = CAN_FIFO0;  // 存入 FIFO0
    CAN_FilterInitStructure.CAN_FilterActivation = ENABLE;  // 启用过滤器

    CAN_FilterInit(&CAN_FilterInitStructure);  // 初始化 CAN 过滤器
}
```
- **`CAN_FilterNumber = 0`**：0 号过滤器（列表中的第一个过滤器）。
- **`CAN_FilterMode = CAN_FilterMode_IdMask`**：按 ID 结合 Mask 过滤（ID Mask 模式）。
- **`CAN_FilterScale = CAN_FilterScale_32bit`**：使用 32 位过滤器，可以过滤标准 ID（11 位）和扩展 ID（29 位）。
- **`CAN_FilterIdHigh = 0x321 << 5`**：标准 ID 0x321。由于 32 位过滤器寄存器将标准 ID 放在最高 11 位（bit 31-21），ID 必须左移 5 位才能位于正确位置。
- **`CAN_FilterIdLow = 0x0000`**：过滤器的低位部分（只按标准 ID 过滤时不使用）。
- **`CAN_FilterMaskIdHigh = 0xFFE0`**：匹配标准 ID 全部 11 位的掩码（0xFFE0 = bit 31-21 位置上连续 11 个 `1`）——即接收到的 ID 必须与 0x321 完全匹配。
- **`CAN_FilterMaskIdLow = 0x0000`**：掩码的低位部分。
- **`CAN_FilterFIFOAssignment = CAN_FIFO0`**：与过滤器匹配的消息将存入 FIFO0。
- **`CAN_FilterActivation = ENABLE`**：启用该过滤器。

#### 5. CAN 发送函数
```C
void CAN_TransmitData(uint8_t* data, uint8_t length) {
    CanTxMsg TxMessage;

    // 配置标准 ID (Standard ID)
    TxMessage.StdId = 0x321;  

    // 配置请求类型：数据帧 (Data frame)
    TxMessage.RTR = CAN_RTR_DATA;  

    // 配置 ID 类型：标准 ID (Standard)
    TxMessage.IDE = CAN_ID_STD;  

    // 配置数据长度 (Data Length Code)
    TxMessage.DLC = length; 

    // 将数据写入 CAN 消息
    for (int i = 0; i < length; i++) {
        TxMessage.Data[i] = data[i];
    }

    // 发送 CAN 消息
    uint8_t mailbox = CAN_Transmit(CAN1, &TxMessage); 

    // 等待发送完成
    while (CAN_TransmitStatus(CAN1, mailbox) != CAN_TxStatus_Ok);
}
```
CAN 消息配置（`CanTxMsg TxMessage`）说明：
- **`TxMessage.StdId = 0x321`**：所发送消息的标准 ID。
- **`TxMessage.RTR = CAN_RTR_DATA`**：指定为数据帧（区别于用于远程帧的 `CAN_RTR_REMOTE`）。
- **`TxMessage.IDE = CAN_ID_STD`**：使用标准 ID（Standard，11 位）——STM32 同时支持标准 ID 和扩展 ID（`CAN_ID_EXT`，29 位）。
- **`TxMessage.DLC = length`**：数据长度（Data Length Code），最大 8 字节。
- 数组 `data` 中的数据通过 `for` 循环复制到 `TxMessage.Data[]`。
- **`CAN_Transmit(CAN1, &TxMessage)`**：通过其中一个“mailbox”（CAN 硬件的发送缓冲单元）发送消息，并返回所用 mailbox 的编号，以便之后检查状态。
- **`while (CAN_TransmitStatus(CAN1, mailbox) != CAN_TxStatus_Ok)`**：等待 mailbox 报告发送成功。

#### 6. CAN 接收函数

该函数等待 CAN 的 FIFO 缓冲区中有可用消息，然后接收该消息（`CAN_Receive` 会自动释放 FIFO 以接收新消息），并将消息中的数据保存到缓冲区。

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
- **`while(CAN_MessagePending(CAN1, CAN_FIFO0) < 1);`**：`CAN_MessagePending` 返回 FIFO0 中等待的消息数。如果没有消息（< 1），`while` 循环会使程序在此等待，直到至少有 1 条新消息。
- **`CanRxMsg RxMessage;`**：声明变量 `RxMessage`，用于保存接收到的消息信息（数据、长度、ID 等）。
- **`CAN_Receive(CAN1, CAN_FIFO0, &RxMessage);`**：从 CAN1 的 FIFO0 接收消息，将全部信息保存到 `RxMessage`，然后自动释放 FIFO0，以便接收新消息。
- **`for (int i = 0; i < RxMessage.DLC; i++) { data[i] = RxMessage.Data[i]; }`**：将 `RxMessage.DLC` 个字节的数据从 `RxMessage.Data` 复制到传入函数的缓冲区 `data`。
- 在 `CAN_Receive()` 之后不要再调用 `CAN_FIFORelease()`：SPL 的该函数已自动释放 FIFO，再次调用可能会丢失正在等待的下一条消息。

## LIN
**LIN（Local Interconnect Network，本地互连网络）** 的出现是为了降低车内简单电子设备之间通信的复杂性和成本。

LIN 通常用于车辆中与安全无关（non-safety-critical）的功能，例如控制电动车窗、车灯、电动后视镜、空调等。

![alt image](../.assets/lin-bus-network.webp)

主要特点：
- **Master - Slave** 模型：每条 LIN 总线上只有 1 个 Master，可以有多个 Slave。
- Slave 节点只在 Master 请求时响应（不会主动发送）。
- Master 按照调度表（schedule table）依次轮询（poll）每个 Slave 以收集数据。
- 在车辆架构中，LIN Master 通常是一个网关（gateway）节点，可以汇总来自 Slave 的数据并送到 CAN 总线，与其他 LIN/CAN 网络连接。
- LIN 以 UART（异步）传输标准为物理基础：传输格式包括 1 个起始位、8 个数据位、无或有奇偶校验位，以及 1 个停止位。

### LIN 帧结构
![alt image](../.assets/lin-frame-structure.png)

##### 1. Break Field（间隔场）
LIN 帧的第一部分：一串比普通 UART 字符更长的 0 位（至少 13 个标称位时间）。该信号告知各 Slave 一个新帧即将开始，帮助它们重新同步接收状态——由于 LIN 是异步传输，Break Field 在同步总线各节点方面起着重要作用。当 Master 发出 Break 时，所有 Slave 停止当前活动并准备接收新数据；Break 时间比标准字符更长，以确保所有 Slave 都能识别该信号。

##### 2. Sync Field（同步场）
帧的第二个字节，值始终固定为 `0x55`（二进制 `01010101`）。Slave 以该字节为标准样本，自行校准（测量并调整）自身波特率以与 Master 匹配——由于 LIN 基于异步 UART，各节点需要自行同步传输速度。选择 `0x55` 是因为它的 0/1 位均匀交替，便于 Slave 准确测量 1 位的宽度并检测速度偏差。

##### 3. Identifier Field（标识符场 - ID）
包含帧类型信息，并确定哪个 Slave 需要响应。包括 6 位 ID 和 2 位奇偶校验：
- **6 位 ID**（bit 0-5）：确定消息/动作的类型，最多允许 64 个不同的 ID。
- **2 位 Parity**（bit 6-7）：用于检测传输 ID 时的单比特错误，按以下公式计算：
	- `P0 = ID0 ⊕ ID1 ⊕ ID2 ⊕ ID4`
	- `P1 = ¬(ID1 ⊕ ID3 ⊕ ID4 ⊕ ID5)`（对 XOR 结果取反/NOT）

##### 4. Data Field（数据场）
包含主要数据内容（控制命令、设备状态、传感器数据等），长度为 2 到 8 字节，取决于消息类型——LIN 每帧最多允许 8 字节，但 2 或 4 字节的帧在简单系统中也很常见。

##### 5. Checksum Field（校验和场）
帧的最后一个字节，用于检测数据传输错误，确保数据在传输过程中未被改变。LIN 有 2 种校验和：

**经典校验和（Classic Checksum）：**
- 用于 LIN 1.x 帧，仅基于 Data 场中的字节计算（不包括 ID 字节）。
- 校验和的值是各数据字节之和的反码（one's complement）（带循环进位相加——end-around carry）。

**增强校验和（Enhanced Checksum）：**
- 用于 LIN 2.x，对 ID 字节和各数据字节一起计算。
- 计算方法与经典校验和类似（求和后取反码），但包含 ID 字节，因此当 ID 在确定消息类型方面起重要作用时，检错能力更强。

### 通信过程
1. Master 向总线上的所有 Slave 发送 **Header**（包括 Break + Sync + Identifier Field）。
2. 每个 Slave 检查 Header 中的 ID 是否与自己匹配：
   - 如果 Master 请求读取数据（ID 对应发送动作）且 ID 匹配，对应的 Slave 向 Master 发送 **Response**（Data Field + Checksum）。
   - 如果 Master 要写数据，Master 会在 Header 之后立即自行发送 Response（Data + Checksum）；ID 匹配的 Slave 读取并处理该数据，其他 Slave 忽略。

## AUTOSAR

**AUTOSAR（AUTomotive Open System ARchitecture，汽车开放系统架构）** 是汽车电子系统软件架构的国际标准，旨在统一车内嵌入式 ECU（Electronic Control Unit，电子控制单元）的软件架构——使应用软件可以重复使用，并独立于特定的硬件/供应商。

![alt text](../.assets/autosar-layered-architecture.jpg)

AUTOSAR Classic 架构由以下主要层组成，从上到下为：
- **应用层（Application Layer）**：最上层，包含称为**软件组件（Software Component，SWC）** 的应用软件模块，每个 SWC 对应 ECU 需要支持的一项功能（例如：电动车窗控制、温度测量可以是各自独立的 SWC）。SWC 的划分没有硬性规定，取决于系统开发者的设计。
- **AUTOSAR RTE（Runtime Environment，运行时环境）**：重要的中间层，提供 SWC 之间以及 SWC 与其他 ECU 之间的通信。应用层通过 RTE 的端口（port）与下面各层通信。
- **服务层（Services Layer）**：为应用层提供系统服务，例如：System Services、Memory Services、Crypto Services、Communication Services、Off-board Communication Services。
- **ECU 抽象层（ECU Abstraction Layer）**：提供与 ECU 相关的抽象，包括 I/O Hardware Abstraction、On-board Device Abstraction、Memory Hardware Abstraction、Crypto Hardware Abstraction 等子层，使应用软件独立于具体硬件。
- **MCAL（Microcontroller Abstraction Layer，微控制器抽象层）**：最底层，包含供上层直接与微控制器硬件（GPIO、ADC、PWM、Timer 等）交互的驱动程序。

![alt image](../.assets/autosar-classic-platform-layers.png)

### 1. SWC（软件组件）
SWC 是应用软件模块，代表系统中的某项具体功能。各 SWC 是独立的组件，通过 RTE 相互通信并与其他组件通信。
- 每个 SWC 在 ECU 系统中执行一项具体功能。
- SWC 的开发者只需关心处理逻辑，无需关心底层硬件的细节。

### 2. RTE（运行时环境）
RTE 是中间层，负责 SWC 之间以及 SWC 与 BSW 之间的通信。RTE 确保各 SWC 以透明（transparent）的方式相互通信，无需了解底层实际的通信机制。RTE 有 2 项主要功能：
- 作为中间层，使各 SWC 能够相互通信并与 BSW 通信。
- 管理调度（scheduling），并协调各 SWC 处理函数的调用。

### 3. BSW（基础软件）
BSW 是基础软件层，支持应用软件（SWC）在硬件上运行。BSW 提供基本服务：硬件管理、通信、诊断以及其他系统服务——包括 3 个主要层组（对应上面总体架构中介绍的各层）：
- **服务层（Services Layer）**：提供支持应用层和其他 BSW 层所需的系统服务、实用功能和管理功能。
- **ECU 抽象层（ECU Abstraction Layer）**：为 ECU 的外设和特定硬件（例如 ECU 使用的传感器）提供抽象接口，将应用软件与硬件细节分离。
- **MCAL（微控制器抽象层）**：提供抽象接口，用于直接与微控制器硬件（如 GPIO、ADC、PWM 等）交互。
