# STM32F072 数据手册速查（中文）

> 目的：画本项目原理图时**不用通读英文手册**。
> 原则：只看三类引脚（电源 / 专用 / 功能），其余忽略。引脚以立创EDA 元件符号上的名称为准。

---

## 1. 这颗芯片是什么

| 项目 | 参数 |
|---|---|
| 型号 | STM32F072CBT6 |
| 内核 | ARM Cortex-M0，最高 48 MHz |
| 存储 | 128 KB Flash / 16 KB RAM |
| 封装 | LQFP48 |
| 供电 | 2.0–3.6 V（本板用 **3.3 V**）|
| 本项目用到的外设 | USB 2.0 全速设备、CAN（bxCAN）、GPIO、SWD |

---

## 2. 引脚只看三类

### ① 电源脚（全部接 3.3V / GND）
| 引脚名 | 接到 | 说明 |
|---|---|---|
| **VDD**（可能多个）| **+3V3** | 数字电源，每个脚旁 **100nF** |
| **VSS**（可能多个）| **GND** | 数字地 |
| **VDDA** | **+3V3** | 模拟电源，**100nF + 1µF** |
| **VSSA** | **GND** | 模拟地 |
| **VDDIO2**（若有此脚）| **+3V3** | 部分 IO 的独立供电，**不接会导致对应 IO/SWD 异常** |
| **VBAT**（若有此脚）| **+3V3** | 不做 RTC 备份就接 3.3V |

> 符号上没出现的电源脚就跳过；出现了就必须接。

### ② 专用脚
| 引脚名 | 接到 | 说明 |
|---|---|---|
| **NRST** | 100nF 到 GND | 复位，低电平有效 |
| **BOOT0** | 10k 下拉到 GND；按钮到 3.3V | 0=正常启动，1=进 DFU 烧录 |

### ③ 功能脚（本项目固定）
| 引脚名 | 用途 |
|---|---|
| **PA11** | USB D− |
| **PA12** | USB D+ |
| **PB8** | CAN RX（AF4）|
| **PB9** | CAN TX（AF4）|
| **PA13** | SWDIO |
| **PA14** | SWCLK |
| **PA0** | TX LED（低电平点亮）|
| **PA1** | RX LED（低电平点亮）|

---

## 3. 最小系统接线清单（照着连）

```
所有 VDD   → +3V3，每脚 100nF 到 GND
所有 VSS   → GND
VDDA       → +3V3，100nF + 1µF 到 GND
VSSA       → GND
VDDIO2(若有) → +3V3
VBAT(若有)  → +3V3
NRST       → 100nF 到 GND
BOOT0      → 10k 下拉到 GND（按钮到 3V3 可选）
PA11/PA12  → USB 连接器 D−/D+
PB8/PB9    → CAN 收发器 RXD/TXD
PA13/PA14  → SWD 排针
PA0/PA1    → LED
```

---

## 4. 数据手册怎么看（只看这几节）

打开 PDF，用左侧目录（Bookmarks）跳转，**只看了这几节就够**：

1. **Features**（第 1 页）——确认型号、主频、外设。
2. **Pinouts and pin description**（引脚定义表）——查每个脚是什么功能。
3. **Memory mapping / Alternate function**（复用功能表）——查 PB8/PB9 的 AF 编号（本项目已确认是 AF4）。
4. **Electrical characteristics**（电气特性）——只看：
   - Absolute maximum ratings（绝对最大额定值，别超）
   - Recommended operating conditions（推荐工作条件，3.3V 在这里）
   - 去耦建议
5. **Package information**（封装尺寸）——画封装/下单时看。

> 其余章节（ADC 时序、DMA、USB 协议细节等）本项目**不需要**。

---

## 5. 常用英文术语对照

| 英文 | 中文 | 说明 |
|---|---|---|
| VDD / VSS | 数字电源 / 地 | VSS = Ground |
| VDDA / VSSA | 模拟电源 / 地 | ADC 用 |
| VDDIO2 | IO 电源 | 部分 IO 独立供电 |
| VBAT | 备份电池电源 | RTC 备份 |
| NRST | 复位 | 低有效 |
| BOOT0 | 启动模式选择 | 0=Flash，1=系统存储器 |
| I/O | 输入/输出 | GPIO |
| AF (Alternate Function) | 复用功能 | 引脚的第二功能 |
| HSI / HSE | 内部 / 外部高速时钟 | F072 可用内部 HSI48 做 USB |
| PLL | 锁相环 | 倍频时钟 |
| USART / SPI / I2C | 串口 / SPI / I2C | 通信外设 |
| CAN / bxCAN | 控制器局域网 | 本项目用 |
| USB FS | 全速 USB（12Mbps）| |
| LQFP | 四方扁平封装 | LQFP48 = 48 脚 |
| Decoupling | 去耦 | 电源旁 100nF |
| Absolute maximum ratings | 绝对最大额定值 | 超过会损坏 |
| Recommended operating conditions | 推荐工作条件 | 正常设计范围 |

---

## 6. 什么时候必须查手册

- 想知道某个引脚还能干什么（复用功能）→ 查 **Alternate function table**
- 想确认电压/电流上限 → 查 **Absolute maximum ratings**
- 画封装、下单 → 查 **Package information**
- 做 USB/CAN 电气设计 → 查对应外设章节的电气参数

**本项目的 8 个功能脚、电源脚接法上面已经给全，照着画即可。**

---

## 7. 实用提示

- 立创EDA 的 STM32F072CBT6 符号会把 `VDD`、`VSS`、`VDDA`、`VDDIO2`、`BOOT0`、`NRST`、`PAx`、`PBx` 都标出来，**按名字连，不用记引脚号**。
- 电源脚用网络标签 `+3V3` / `GND` 连，不必画线。
- 拿不准某个脚，先看符号上的名字；名字和本文档对不上，再查数据手册那张引脚表。
