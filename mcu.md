# MCU 学习笔记

## 是什么

MCU 是 Microcontroller Unit 的缩写，中文通常叫微控制器或单片机。它把 CPU、内存、Flash、定时器、GPIO、串口等常用外设集成在一颗芯片里，用来控制具体设备。

常见例子：

- 家电控制板
- 传感器采集设备
- 电机控制器
- 智能硬件和物联网设备

## 为什么重要

- 能理解软件如何直接控制硬件
- 能把 C 语言、寄存器、内存、通信协议这些基础知识串起来
- 很多嵌入式开发、机器人、智能硬件都以 MCU 为核心
- 学 MCU 能帮助理解计算机系统从底层到应用的运行方式

## 核心概念

### CPU

MCU 内部负责执行程序的核心。程序编译后会变成机器指令，由 CPU 按顺序执行。

### Flash

用于保存程序代码。断电后内容不会丢失，MCU 上电后通常从 Flash 中读取并执行程序。

### RAM

用于保存程序运行时的数据，例如变量、栈、缓冲区。断电后内容会丢失。

### GPIO

General Purpose Input/Output，通用输入输出引脚。它可以被配置成输入或输出，用来读取按键、点亮 LED、控制继电器等。

### 定时器

用于产生固定时间间隔、测量时间、输出 PWM 信号。很多周期性控制逻辑都依赖定时器。

### 中断

中断是 MCU 对外部事件或内部事件的快速响应机制。例如按键按下、串口收到数据、定时器到点，都可以触发中断。

### 通信接口

MCU 常见通信接口包括：

- UART：常用于串口调试和简单设备通信
- I2C：常用于连接传感器、EEPROM 等低速外设
- SPI：常用于连接显示屏、Flash、无线模块等高速外设
- CAN：常用于汽车电子和工业控制

## 实操记录

学习 MCU 时建议按这个顺序推进：

1. 认识开发板：芯片型号、供电口、下载口、LED、按键、常用引脚。
2. 搭建开发环境：安装编译器、IDE、下载工具和串口工具。
3. 点亮 LED：验证工程、编译、下载、运行这条链路。
4. 读取按键：理解 GPIO 输入和消抖。
5. 使用串口：学会打印日志和接收命令。
6. 使用定时器：理解周期任务和 PWM 输出。
7. 连接传感器：练习 I2C 或 SPI 通信。

## 常见坑点

- 只看代码不看原理图，导致引脚接错或外设无法工作
- 没区分 Flash 和 RAM，以为所有数据断电后都会保留
- 忽略电压等级，例如 3.3V MCU 直接接 5V 信号
- 中断函数里写太多逻辑，导致系统响应变慢
- 串口波特率、校验位、停止位配置不一致，导致乱码
- 没看芯片手册，直接复制别人的初始化代码，出问题时无法定位

## STM32 考试速通问答

### 中断

#### 3. 什么是中断屏蔽？为什么要进行中断屏蔽？如何进行中断屏蔽？

中断屏蔽可以理解成“现在 CPU 正在处理关键事情，暂时不允许某些中断来打断”。它不是删除中断，而是暂时禁止响应中断。

进行中断屏蔽的目的：

- 保护关键代码，防止数据修改到一半被中断打断。
- 避免低优先级中断影响更重要的任务。
- 控制中断嵌套，防止程序执行顺序混乱。

常见方法：

- 关闭某个外设自己的中断使能位。
- 在 NVIC 中关闭某个中断通道。
- 使用全局关中断，暂时禁止所有可屏蔽中断。
- 通过中断优先级，只屏蔽低优先级中断。

考试写法：中断屏蔽是暂时禁止某些或全部中断被 CPU 响应的机制，目的是保护关键程序段、避免中断嵌套干扰和保证程序运行可靠性。可通过外设中断使能位、NVIC 中断使能位或全局中断控制实现。

#### 4. 中断的处理过程是什么？包含哪几个步骤？

中断处理像“主程序正在上课，突然有紧急通知”。CPU 要先停下当前事情，记住停在哪里，再去处理通知，处理完回来继续。

主要步骤：

1. 中断源产生中断请求。
2. CPU 判断中断是否允许、优先级是否满足响应条件。
3. CPU 响应中断，暂停当前主程序。
4. 保存断点和中断现场。
5. 根据中断向量表找到对应中断服务函数入口。
6. 执行中断服务程序。
7. 清除中断标志位。
8. 恢复现场，中断返回，继续执行原程序。

考试写法：中断处理过程包括中断请求、中断判优、中断响应、保护断点和现场、查找中断向量、执行中断服务程序、清除中断标志、恢复现场和中断返回。

#### 5. STM32F103 优先级分组方法中，什么是抢占优先级？什么是响应优先级？

抢占优先级决定“能不能插队打断别人”。如果一个中断正在执行，另一个抢占优先级更高的中断来了，它可以打断当前中断。

响应优先级也叫子优先级，决定“大家都在等时谁先执行”。如果两个中断抢占优先级相同，它们不能互相打断，只能根据响应优先级决定先后顺序。

考试写法：抢占优先级决定中断能否打断正在执行的低抢占优先级中断；响应优先级用于抢占优先级相同的多个待处理中断之间排序，决定先响应哪一个。

#### 6. 什么是中断向量表？它通常存放在存储器的哪个位置？

中断向量表就是“中断入口地址表”。每个中断都有一个固定位置，表里保存对应中断服务函数的入口地址。CPU 响应中断后，会查表跳转到对应函数。

在 STM32F103 中，中断向量表通常放在 Flash 程序存储器的起始地址处，默认一般是 `0x08000000`，也可以根据需要重映射到 SRAM。

考试写法：中断向量表是存放各中断服务程序入口地址的表。CPU 响应中断时根据中断向量表找到对应服务函数。它通常存放在 Flash 程序存储器的起始位置。

#### 7. 什么是中断服务函数？如何确定中断函数的名称？在哪里编写中断服务程序？

中断服务函数就是中断发生后自动执行的函数，专门用来处理中断事件。

中断函数名不能随便写，要和启动文件中的中断向量表名称一致。例如 USART1 的中断服务函数通常写成：

```c
void USART1_IRQHandler(void)
{
}
```

中断服务程序通常写在 `stm32f10x_it.c`，也可以写在用户自己管理的中断处理文件中，但函数名必须和启动文件匹配。

考试写法：中断服务函数是处理中断事件的特殊函数。中断函数名称由启动文件中的中断向量表决定，必须与向量表中的名称一致，通常编写在 `stm32f10x_it.c` 文件中。

#### 8. 中断服务函数与普通的函数相比有何异同？

相同点：它们本质上都是程序代码，都可以执行语句、访问变量、调用其他函数。

不同点：

- 普通函数由程序主动调用，中断服务函数由硬件中断自动触发。
- 普通函数可以有参数和返回值，中断服务函数通常无参数、无返回值。
- 中断服务函数应尽量短，避免长时间占用 CPU。
- 中断服务函数中通常要判断并清除中断标志位。

考试写法：中断服务函数和普通函数本质上都是 C 函数，但普通函数由软件调用，中断服务函数由硬件中断自动调用。中断服务函数一般无参数、无返回值，执行时间应尽量短，并需要处理中断标志。

#### 9. 什么叫断点？什么叫中断现场？断点和中断现场保护和恢复有什么意义？

断点是程序被中断时，CPU 原来应该继续执行的位置，也就是中断返回后要回去的地址。

中断现场是中断发生时 CPU 的运行状态，例如寄存器、程序计数器、状态寄存器等。

保护断点和现场的意义是：中断处理完以后，CPU 能回到原来的位置，并按照原来的状态继续执行程序。

考试写法：断点是程序被中断时应返回继续执行的地址；中断现场是中断发生时 CPU 和程序的运行状态。保护和恢复断点、现场的意义是保证中断结束后原程序能正确继续执行。

### 定时器

#### 3. STM32F103 微控制器定时器的类型有哪几种？不同类型的定时器有什么区别？

定时器可以理解成 MCU 里的“硬件秒表”。不同类型定时器功能强弱不同。

STM32F103 常见定时器类型：

- 基本定时器：主要用于定时和产生更新中断，功能最简单。
- 通用定时器：可以定时、计数、输入捕获、输出比较、PWM 输出、编码器接口。
- 高级定时器：在通用定时器基础上增加互补输出、死区控制、刹车输入等功能，常用于电机控制。

考试写法：STM32F103 定时器可分为基本定时器、通用定时器和高级定时器。基本定时器主要用于定时；通用定时器支持计数、输入捕获、输出比较和 PWM；高级定时器还支持互补输出、死区控制和刹车等高级控制功能。

#### 4. STM32F103 微控制器通用定时器的常用工作模式有哪些？

通用定时器不只是“到点提醒”，还可以测信号、输出波形。

常用模式：

- 定时计数模式：用于周期定时和产生中断。
- 输入捕获模式：用于测量外部信号频率、周期或脉宽。
- 输出比较模式：计数值达到设定值时改变输出状态。
- PWM 输出模式：输出频率和占空比可调的方波。
- 编码器接口模式：用于读取编码器方向和速度。

考试写法：通用定时器常用工作模式有定时计数模式、输入捕获模式、输出比较模式、PWM 输出模式和编码器接口模式。

#### 5. 定时器初始化时，如何确定预分频寄存器 TIMx_PSC 和自动重装载寄存器 TIMx_ARR 的值？

`TIMx_PSC` 用来把定时器时钟先分频变慢，`TIMx_ARR` 决定计数器数到多少产生溢出或更新事件。

核心公式：

```text
定时时间 = (PSC + 1) * (ARR + 1) / TIMclk
更新频率 = TIMclk / ((PSC + 1) * (ARR + 1))
```

例如定时器时钟是 72 MHz，想要 1 ms 更新一次，可以先让 `PSC = 7199`，得到 10 kHz 计数频率；再让 `ARR = 9`，计数 10 次就是 1 ms。

考试写法：根据定时器时钟频率和目标定时时间确定 PSC 与 ARR，使其满足 `T = (PSC + 1)(ARR + 1) / TIMclk`，或 `f = TIMclk / ((PSC + 1)(ARR + 1))`。

#### 6. 在 PWM 输出模式中，如何确定 PWM 波的频率？如何确定 PWM 波的占空比？如何确定 PWM 波输出的极性？

PWM 可以理解成“高速开关”。频率决定开关快慢，占空比决定一个周期内有效电平占多长时间。

PWM 频率：

```text
fPWM = TIMclk / ((PSC + 1) * (ARR + 1))
```

PWM 占空比通常由捕获比较寄存器 `CCR` 决定：

```text
占空比约等于 CCR / (ARR + 1)
```

PWM 极性由通道输出极性控制位决定，可以配置为高电平有效或低电平有效。高电平有效时，占空比表示高电平所占比例；低电平有效时，输出波形相当于反向。

考试写法：PWM 频率由定时器时钟、PSC 和 ARR 决定；占空比由 CCR 与 ARR 的比值决定；输出极性由定时器通道的极性控制位设置，可选择高电平有效或低电平有效。

#### 7. STM32F103 微控制器通用定时器有哪几种计数方式？何时可以产生更新事件？

通用定时器常见计数方式：

- 向上计数：从 0 计到 ARR。
- 向下计数：从 ARR 计到 0。
- 中央对齐计数：先向上计数，再向下计数。

产生更新事件的常见情况：

- 向上计数溢出。
- 向下计数下溢。
- 软件主动产生更新事件。
- 部分定时器在重复计数结束时产生更新事件。

考试写法：通用定时器有向上计数、向下计数和中央对齐计数方式。当计数器溢出、下溢或软件产生更新请求时，可以产生更新事件。

### USART

#### 3. 什么叫波特率？串行通信对波特率有什么基本要求？

波特率表示串行通信每秒传送多少个码元，常简单理解为每秒传输多少位，单位通常是 bps。

串口通信双方必须使用相同或误差很小的波特率。否则发送方和接收方节奏对不上，接收数据就会出错，表现为乱码。

考试写法：波特率表示串行通信中单位时间内传输的码元数，常用 bps 表示。串行通信要求收发双方波特率一致或误差在允许范围内，否则会产生接收错误或乱码。

#### 4. 串行通信数据传送方向控制共有几种制式？

串行通信按方向可以分为三种：

- 单工：数据只能单方向传输。
- 半双工：数据可以双向传输，但同一时刻只能一个方向传。
- 全双工：数据可以双向同时传输。

考试写法：串行通信数据传送方向控制共有单工、半双工和全双工三种制式。

#### 5. USART 数据帧由哪些部分组成？

USART 一帧数据像一段固定格式的消息，通常包括：

- 起始位：表示一帧数据开始。
- 数据位：真正要传输的数据。
- 校验位：可选，用于简单错误检测。
- 停止位：表示一帧数据结束。

考试写法：USART 数据帧通常由起始位、数据位、可选校验位和停止位组成。

#### 6. 概述 STM32F103 微控制器的 USART 的内部结构。

USART 内部可以记成“速度控制 + 发送 + 接收 + 状态控制”。

主要结构：

- 波特率发生器：产生通信所需的时钟节奏。
- 发送器：把并行数据转换成串行数据发送出去。
- 接收器：把接收到的串行数据转换成并行数据。
- 数据寄存器：用于收发数据。
- 状态寄存器：保存发送完成、接收完成、错误等标志。
- 控制寄存器：配置 USART 使能、收发使能、中断、校验、停止位等。

考试写法：STM32F103 的 USART 主要由波特率发生器、发送器、接收器、数据寄存器、状态寄存器和控制寄存器组成，可完成串并转换、并串转换、状态检测以及中断和 DMA 请求。

#### 7. 简述 STM32F103 微控制器 USART 串口初始化一般包含哪些步骤。

USART 初始化一般按“开时钟、配引脚、配串口、开中断、使能”的顺序记。

常见步骤：

1. 开启 GPIO 和 USART 外设时钟。
2. 配置 TX 引脚为复用推挽输出。
3. 配置 RX 引脚为输入模式，常用浮空输入或上拉输入。
4. 配置 USART 参数，包括波特率、数据位、停止位、校验位、收发模式。
5. 如果使用中断，配置 USART 中断和 NVIC。
6. 如果使用 DMA，配置 DMA 请求和 DMA 通道。
7. 使能 USART。

考试写法：USART 初始化一般包括开启外设时钟、配置 GPIO 复用功能、设置波特率和数据帧格式、配置收发模式、配置中断或 DMA，最后使能 USART。

#### 8. STM32F103 微控制器的 USART 有哪些中断事件？可以产生哪些 DMA 请求？

常见 USART 中断事件：

- 接收数据寄存器非空中断 `RXNE`。
- 发送数据寄存器空中断 `TXE`。
- 发送完成中断 `TC`。
- 空闲线路中断 `IDLE`。
- 错误中断，例如溢出错误、噪声错误、帧错误、校验错误。

USART 可以产生的 DMA 请求：

- 发送 DMA 请求。
- 接收 DMA 请求。

考试写法：USART 可产生接收非空、发送数据寄存器空、发送完成、空闲线路和错误等中断事件；可以产生发送 DMA 请求和接收 DMA 请求。

### SPI 和 OLED

#### 4. 在 SPI 时序控制中，CPOL 和 CPHA 的不同取值对时序有什么影响？

SPI 靠时钟边沿传输和采样数据。`CPOL` 决定时钟空闲时是什么电平，`CPHA` 决定在第几个时钟边沿采样数据。

- `CPOL = 0`：时钟空闲时为低电平。
- `CPOL = 1`：时钟空闲时为高电平。
- `CPHA = 0`：在第一个时钟边沿采样数据。
- `CPHA = 1`：在第二个时钟边沿采样数据。

二者组合形成四种 SPI 模式：

- 模式 0：`CPOL = 0`，`CPHA = 0`。
- 模式 1：`CPOL = 0`，`CPHA = 1`。
- 模式 2：`CPOL = 1`，`CPHA = 0`。
- 模式 3：`CPOL = 1`，`CPHA = 1`。

考试写法：CPOL 决定 SPI 时钟空闲电平，CPHA 决定数据采样边沿。二者组合形成 SPI 的四种工作模式，主从设备的 CPOL 和 CPHA 必须配置一致才能正确通信。

#### 5. 什么是 OLED？OLED 显示屏的主要特点是什么？

OLED 是有机发光二极管显示屏。它的重点是“自发光”，也就是像素自己能发光，不需要背光源。

主要特点：

- 自发光，不需要背光。
- 对比度高，黑色显示效果好。
- 视角宽。
- 响应速度快。
- 功耗较低。
- 屏幕可以做得轻薄。

考试写法：OLED 是有机发光二极管显示器，具有自发光、对比度高、视角宽、响应速度快、功耗较低、结构轻薄等特点。

#### 6. STM32F103 微控制器与 OLED 显示屏的 SPI 连接方式有哪两种？

STM32F103 连接 OLED 的 SPI 方式主要有两种：

- 硬件 SPI：使用 STM32 内部 SPI 外设产生时序，速度快、效率高。
- 软件模拟 SPI：使用普通 GPIO 模拟 SPI 时序，灵活但速度较慢，占用 CPU 更多。

常见 OLED SPI 引脚包括：

- `SCL` 或 `SCK`：时钟线。
- `SDA` 或 `MOSI`：数据线。
- `CS`：片选。
- `DC`：数据或命令选择。
- `RES` 或 `RST`：复位。

考试写法：STM32F103 与 OLED 显示屏的 SPI 连接方式主要有硬件 SPI 和软件模拟 SPI。硬件 SPI 使用芯片内部 SPI 外设，速度快、效率高；软件 SPI 用 GPIO 模拟时序，灵活但速度较慢。

#### 7. OLED12864 显示屏共划分多少行？每行有多少个点？整个屏幕共有多少个像素？

`12864` 可以直接记成 `128 * 64`：宽 128 个点，高 64 个点。

- 共 64 行。
- 每行 128 个点。
- 整个屏幕共有 `128 * 64 = 8192` 个像素。

如果按常见页寻址方式，64 行通常分成 8 页，每页 8 行，每页有 128 列。

考试写法：OLED12864 显示屏共有 64 行，每行 128 个点，整个屏幕共有 `128 * 64 = 8192` 个像素。按页寻址方式通常分为 8 页，每页 8 行。

## STM32 代码题实验速通

### 外部中断按键实验

这个实验本质上是：把某个按键 GPIO 接到 EXTI 外部中断线。按键电平变化时，CPU 不用一直轮询按键，而是由 EXTI 触发中断，在中断服务函数里处理按键事件。

要记住的核心关系：

- 每个 GPIO 都可以作为外部中断输入。
- `GPIOx.0` 对应 `EXTI0`，`GPIOx.1` 对应 `EXTI1`，一直到 `GPIOx.15` 对应 `EXTI15`。
- 同一编号的不同端口不能同时映射到同一条 EXTI 线，例如 `PA0` 和 `PB0` 都对应 `EXTI0`。
- `EXTI0` 到 `EXTI4` 各有一个独立中断函数。
- `EXTI5` 到 `EXTI9` 共用 `EXTI9_5_IRQHandler`。
- `EXTI10` 到 `EXTI15` 共用 `EXTI15_10_IRQHandler`。

外部中断服务函数常考名称：

```text
EXTI0_IRQHandler
EXTI1_IRQHandler
EXTI2_IRQHandler
EXTI3_IRQHandler
EXTI4_IRQHandler
EXTI9_5_IRQHandler
EXTI15_10_IRQHandler
```

代码题最重要的配置顺序：

1. 开启 GPIO 时钟和 AFIO 复用时钟。
2. 配置按键 GPIO 为输入模式。
3. 用 `GPIO_EXTILineConfig()` 建立 GPIO 和 EXTI 线的映射。
4. 用 `EXTI_Init()` 配置中断线、触发方式和使能。
5. 用 `NVIC_Init()` 配置中断优先级并使能中断通道。
6. 编写对应的 `EXTIx_IRQHandler()`。
7. 在中断服务函数里判断并清除中断挂起位。

常用库函数只背这几个：

```c
GPIO_EXTILineConfig(GPIO_PortSourceGPIOE, GPIO_PinSource2);
EXTI_Init(&EXTI_InitStructure);
EXTI_GetITStatus(EXTI_Line2);
EXTI_ClearITPendingBit(EXTI_Line2);
NVIC_Init(&NVIC_InitStructure);
```

外部中断按键代码模板，以 `PE2` 下降沿触发 `EXTI2` 为例：

```c
void KEY_EXTI_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    EXTI_InitTypeDef EXTI_InitStructure;
    NVIC_InitTypeDef NVIC_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOE | RCC_APB2Periph_AFIO, ENABLE);

    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_2;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_Init(GPIOE, &GPIO_InitStructure);

    GPIO_EXTILineConfig(GPIO_PortSourceGPIOE, GPIO_PinSource2);

    EXTI_InitStructure.EXTI_Line = EXTI_Line2;
    EXTI_InitStructure.EXTI_Mode = EXTI_Mode_Interrupt;
    EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Falling;
    EXTI_InitStructure.EXTI_LineCmd = ENABLE;
    EXTI_Init(&EXTI_InitStructure);

    NVIC_InitStructure.NVIC_IRQChannel = EXTI2_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 2;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 2;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);
}

void EXTI2_IRQHandler(void)
{
    if (EXTI_GetITStatus(EXTI_Line2) != RESET)
    {
        LED1 = !LED1;
        EXTI_ClearITPendingBit(EXTI_Line2);
    }
}
```

考试记忆法：外部中断就是“GPIO 输入 + AFIO 映射 + EXTI 触发 + NVIC 放行 + IRQHandler 清标志”。

### 定时器中断 LED 闪烁实验

这个实验本质上是：让定时器按固定周期溢出，每溢出一次产生一次更新中断，在中断服务函数里翻转 LED。这样 LED 闪烁不依赖主循环延时。

定时器中断代码题最常用的是内部时钟。默认 `SystemInit()` 配置下：

- `SYSCLK = 72 MHz`。
- `APB1 = 36 MHz`。
- APB1 分频系数不是 1，所以挂在 APB1 上的通用定时器时钟通常是 `72 MHz`。

最重要公式：

```text
Tout = (ARR + 1) * (PSC + 1) / Tclk
```

如果要每 `500 ms` 中断一次，定时器时钟按 `72 MHz` 算：

```text
PSC = 7199
ARR = 4999
Tout = (4999 + 1) * (7199 + 1) / 72000000 = 0.5 s
```

代码题最重要的配置顺序：

1. 开启定时器时钟。
2. 用 `TIM_TimeBaseInit()` 配置 `PSC`、`ARR`、计数方式。
3. 用 `TIM_ITConfig()` 开启更新中断。
4. 用 `NVIC_Init()` 配置并使能定时器中断通道。
5. 用 `TIM_Cmd()` 使能定时器。
6. 编写 `TIMx_IRQHandler()`。
7. 在中断服务函数里判断并清除中断挂起位。

常用库函数只背这几个：

```c
TIM_TimeBaseInit(TIM3, &TIM_TimeBaseStructure);
TIM_ITConfig(TIM3, TIM_IT_Update, ENABLE);
TIM_Cmd(TIM3, ENABLE);
TIM_GetITStatus(TIM3, TIM_IT_Update);
TIM_ClearITPendingBit(TIM3, TIM_IT_Update);
NVIC_Init(&NVIC_InitStructure);
```

定时器中断代码模板，以 `TIM3` 每 `500 ms` 翻转一次 `LED1` 为例：

```c
void TIM3_Int_Init(void)
{
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
    NVIC_InitTypeDef NVIC_InitStructure;

    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3, ENABLE);

    TIM_TimeBaseStructure.TIM_Period = 4999;
    TIM_TimeBaseStructure.TIM_Prescaler = 7199;
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
    TIM_TimeBaseInit(TIM3, &TIM_TimeBaseStructure);

    TIM_ITConfig(TIM3, TIM_IT_Update, ENABLE);

    NVIC_InitStructure.NVIC_IRQChannel = TIM3_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 1;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);

    TIM_Cmd(TIM3, ENABLE);
}

void TIM3_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM3, TIM_IT_Update) != RESET)
    {
        LED1 = !LED1;
        TIM_ClearITPendingBit(TIM3, TIM_IT_Update);
    }
}
```

考试记忆法：定时器中断就是“开时钟 + 配 PSC/ARR + 开更新中断 + NVIC + 启动定时器 + IRQHandler 清标志”。

### 代码题容易扣分的点

- 忘记开启 `RCC_APB2Periph_AFIO`，导致 GPIO 和 EXTI 线没有正确映射。
- EXTI 线和 GPIO 引脚编号不一致，例如 `PE2` 应配 `EXTI_Line2`。
- 中断函数名写错，CPU 就找不到正确服务函数。
- 共用中断函数里忘记判断具体中断线，例如 `EXTI9_5_IRQHandler` 里要判断是哪一条线触发。
- 中断服务函数里忘记清除挂起位，导致反复进入中断。
- 定时器忘记 `TIM_ITConfig()`，只启动计数器但不会进中断。
- 定时器忘记 `TIM_Cmd()`，配置完成但计数器没有运行。
- `PSC` 和 `ARR` 计算时忘记都要加 1。

## 练习任务

### 练习 1：判断一个设备是否可能使用 MCU

<!-- task_id: linux-stage1-mcu-identify -->

**难度**：入门
**预计时间**：15 分钟

**场景描述**：你看到一个智能台灯，它可以通过按键切换亮度，也可以记住上次关闭前的亮度。

**任务目标**：

- 判断这个台灯内部是否可能使用 MCU
- 写出至少 3 个判断理由
- 说明 MCU 在这个设备里可能负责哪些事情

<details>
<summary>方向提示</summary>

从输入、输出、记忆状态、控制逻辑这几个角度分析。

</details>

<details>
<summary>命令提示</summary>

这个练习不需要命令。可以在笔记里用列表记录分析结果。

</details>

**验证命令**：

```bash
test -f mcu.md
```

## 参考资料

- 芯片数据手册
- 开发板原理图
- 官方示例工程
