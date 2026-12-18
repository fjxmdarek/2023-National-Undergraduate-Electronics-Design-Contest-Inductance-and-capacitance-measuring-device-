# 2023 全国大学生电子设计竞赛 · 电感电容测量装置 / Inductance & Capacitance Meter (2023 NUEDC)

## 中文

2023 年全国大学生电子设计竞赛作品，主控是 **TI MSP430F5529**。

基本原理：由 AD9850 DDS 产生激励正弦波（40 kHz / 500 kHz 两档），加到待测元件和标准电阻（约 198.8 Ω）串联的电路上；MSP430 的 ADC 通过 DMA 同时采集两路电压，求出幅值比和相位差，进而计算阻抗，得到电感 L / 电容 C 以及 Q 值、D 值等参数，结果显示在 OLED 屏上。

按键操作：单击 = 暂停/继续，双击 = 在电感和电容测量之间切换。

### 目录结构

```
├── User/           主程序（main.c）与 PID 等用户代码
├── HardWare/       外设驱动（OLED、按键、LED 等）
├── Drivers/        MSP430F5529 片上外设库，以及 AD9850、FFT 等驱动
├── System/         启动文件与系统配置
├── Lib/            FatFs、uC/OS-II 等第三方库
├── Config/         链接脚本
└── Template.eww    IAR Embedded Workbench 工程
```

工程的基本框架和部分外设驱动来自网上开源的 MSP430F5529 测试代码，测量相关的功能代码是参赛时编写的。

### 编译

用 IAR Embedded Workbench for MSP430 打开 `Template.eww` 编译即可。

> 注意：源码中的中文注释是 GBK 编码，在 GitHub 网页上可能显示为乱码，在 IAR 中正常。

## English

This is our entry to the 2023 National Undergraduate Electronics Design Contest (China), built on a **TI MSP430F5529**.

An AD9850 DDS generates a sine excitation at 40 kHz or 500 kHz, which drives the device under test in series with a reference resistor (≈198.8 Ω). The MSP430 ADC samples both voltages through DMA. From their amplitude ratio and phase difference the firmware computes the impedance, which gives the inductance or capacitance along with the Q and D factors. Results appear on an OLED display.

Button controls: a single click pauses or resumes, and a double click switches between L and C measurement.

### Layout

- `User/` – main program (`main.c`) and user code
- `HardWare/` – peripheral drivers (OLED, keys, LEDs, …)
- `Drivers/`, `System/` – MSP430F5529 peripheral library plus the AD9850 and FFT code, startup and system files
- `Lib/` – third-party libraries (FatFs, uC/OS-II)
- `Config/` – linker configuration
- `Template.eww` – IAR Embedded Workbench workspace

The base framework and several peripheral drivers come from open-source MSP430F5529 test code available online. The measurement code was written for the contest.

### Build

Open `Template.eww` in IAR Embedded Workbench for MSP430 and build.

> Note: The Chinese comments in the source are GBK-encoded, so they may look garbled on GitHub but display correctly in IAR.
