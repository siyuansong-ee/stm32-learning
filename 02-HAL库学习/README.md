# 02-HAL库学习

2026.11 起：STM32F103C8T6 + CubeMX + HAL 库 + Keil MDK。

| 工程 | 内容 |
|---|---|
| [Beep](Beep/) | GPIO 输入输出：按键控制蜂鸣器 |
| [LED_1](LED_1/) | GPIO 输出：RGB LED |
| [LED_key](LED_key/) | GPIO 输入：按键控制 LED |
| [STM32_MDK](STM32_MDK/) | CubeMX + MDK 工程模板 |

说明：只保留 `Core/`、`Drivers/`、`.ioc`、`.mxproject`、`MDK-ARM` 工程文件；`Objects/`、`Listings/`、`MDK-ARM/<工程名>/` 等编译产物不入库。

计划模块：EXTI → TIM/PWM → UART → ADC/DMA → I2C/SPI
