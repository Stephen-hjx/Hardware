# 01 · USB-CAN 分析仪 — 实施手册（F072 · 经典 CAN）

> 配套：`design.md`（方案）· `README.md`（进度）
> 本文档到"引脚分配 / 逐模块连线 / BOM / 第一周计划 / 上电顺序"级别。

---

## 0. 方案确认（先记住这张图）

```
 USB-C Type-C ──[ESD/共模]── D+/D- ──► PA12/PA11 (USB FS)
      │
      └─ VBUS 5V ──[保险/TVS]──[LDO 3.3V]─── 3.3V ──► F072 / SN65HVD230
                                                      │
 bxCAN: PB9(TX) ──► SN65HVD230 TXD                    │
        PB8(RX) ◄── SN65HVD230 RXD                    │
                         │                            │
                    CANH/CANL ──[TVS]──[120Ω 跳线]── 端子 ──► 总线
```

- MCU：**STM32F072CBT6**（LQFP48）
- 收发器：**SN65HVD230**（3.3V，经典 CAN 1Mbps）
- 固件：**candleLight_fw**，目标 **`CANable_MKS`**（gs_usb）

> 为什么不是 G431/G0B1：G431 固件不支持；G0B1（CAN FD）构建缺 `legacy.c`、引脚初始化不全，实验性，不适合首版。详见 `design.md` 第 1 节。

---

## 1. 引脚分配（查数据手册确认，无需 CubeMX）

> 引脚依据：candleLight_fw 的 `src/device/device_f0.c`（CAN 固定 PB8/PB9，AF4）+ STM32F072 数据手册。
> **CubeMX 可选**，装不上不影响；立创商城商品页就能下到 F072 数据手册。

| 功能 | 外设/信号 | 推荐引脚 | 说明 |
|---|---|---|---|
| USB D− | USB_DM | **PA11** | 固定 |
| USB D+ | USB_DP | **PA12** | 固定 |
| CAN RX | CAN_RX | **PB8** | AF4 |
| CAN TX | CAN_TX | **PB9** | AF4 |
| SWDIO | SWD | **PA13** | 调试 |
| SWCLK | SWD | **PA14** | 调试 |
| 复位 | NRST | **NRST 专用脚** | 低有效 |
| BOOT0 | — | **BOOT0 专用脚** | 10k 下拉，按钮到 3.3V（DFU）|
| TX LED | GPIO | **PA0** | 低电平点亮（匹配 CANable_MKS）|
| RX LED | GPIO | **PA1** | 低电平点亮（匹配 CANable_MKS）|
| 串口 TX | USART1_TX | **PA9** | 可选调试 |
| 串口 RX | USART1_RX | **PA10** | 可选 |

> **无需外部晶振**：F072 用内部 HSI48 + CRS 做 USB 时钟，candleLight_fw 的 F0 配置在无 `CONFIG_HSE_OSC_SPEED` 时走内部时钟。

---

## 2. 原理图逐模块连线

### 2.1 电源

| 网络 | 连接 |
|---|---|
| VBUS(5V) | Type-C VBUS → 保险丝(500mA) → TVS(SMAJ5.0A) → LDO 输入 |
| +3V3 | LDO 输出 → 10µF + 100nF；供 MCU、SN65HVD230 |
| LDO | ME6211C33M5G（500mA），EN 接 VBUS |

> SN65HVD230 只需 3.3V，**不需要 5V 轨**（USB 的 5V 只喂 LDO）。

### 2.2 USB 接口（Type-C 16P，UFP）

| 信号 | 连接 |
|---|---|
| VBUS | → 保险→TVS→LDO |
| GND | 地 |
| CC1 / CC2 | 各 5.1kΩ → GND |
| D+ (A6/B6) | 两脚短接 → ESD → 共模电感 → PA12 |
| D− (A7/B7) | 两脚短接 → ESD → 共模电感 → PA11 |
| SBU1/2 | 悬空 |

- ESD：**USBLC6-2SC6**（I/O 接 D−/D+，VBUS 接 5V）。
- 共模电感：**ACT45B-510-2P**（可选）。

### 2.3 MCU 最小系统

| 项目 | 连接 |
|---|---|
| VDD/VSS | +3V3 / GND，每脚 100nF，就近 |
| VDDA/VREF+ | +3V3，100nF + 1µF |
| NRST | 100nF → GND |
| BOOT0 | 10k 下拉，按钮到 3.3V（DFU 用）|
| SWD | PA13/PA14 + 3V3 + GND（4P 排针）|
| 晶体 | **不焊**（内部 HSI48）|

### 2.4 CAN 收发器（SN65HVD230，SOIC-8）

| 引脚 | 连接 |
|---|---|
| 1 TXD (D) | MCU **PB9** |
| 2 GND | GND |
| 3 VCC | +3V3 |
| 4 RXD (R) | MCU **PB8** |
| 5 Vref | 悬空，或 100nF 到 GND |
| 6 CANL | 总线 CANL |
| 7 CANH | 总线 CANH |
| 8 RS | **0Ω 到 GND**（高速），或 10k 做斜率控制 |

- **终端电阻**：CANH—CANL 之间 **120Ω**，串 2P 跳线，可断开。
- **总线保护**：CANH/CANL 加 TVS 阵列（PESD1CAN）到 GND。
- 收发器电源脚旁 100nF。

### 2.5 连接器与指示

| 器件 | 连接 |
|---|---|
| CAN 端子 | KF128-2P 或 4P 排针：CANH / CANL / GND |
| 电源 LED | +3V3 → 1k → LED → GND |
| TX LED | PA0 → 1k → LED → +3V3（**低电平点亮**，匹配固件）|
| RX LED | PA1 → 1k → LED → +3V3（低电平点亮）|
| 测试点 | VBUS、+3V3、CANH、CANL、GND |

> LED 接法要匹配 `CANable_MKS` 配置：`LEDRX=PA1`、`LEDTX=PA0`、`Active_High=0`、开漏。上拉到 3.3V、低电平点亮。

---

## 3. BOM（下单前到立创商城核实库存/封装）

| 位号 | 名称 | 型号/参数 | 数量 |
|---|---|---|---|
| U1 | MCU | **STM32F072CBT6** | 1 |
| U2 | CAN 收发器 | **SN65HVD230** | 1 |
| U3 | LDO | ME6211C33M5G | 1 |
| U4 | USB ESD | USBLC6-2SC6 | 1 |
| L1 | 共模电感 | ACT45B-510-2P | 1（可选）|
| J1 | Type-C 母座 | 16P | 1 |
| J2 | CAN 端子 | KF128-2P | 1 |
| J3 | SWD 排针 | 4P 2.54mm | 1 |
| R1/R2 | CC 下拉 | 5.1k 1% | 2 |
| R3 | BOOT0 下拉 | 10k | 1 |
| R4 | 终端电阻 | 120Ω 1% | 1 |
| R5/R6 | LED 限流 | 1k | 2 |
| R7 | RS 电阻 | 0Ω 或 10k | 1 |
| C | 去耦 | 100nF ×10、10µF ×2、1µF ×2 | — |
| D1/D2 | LED | 0603 红/绿 | 2 |
| D3 | TVS | SMAJ5.0A | 1 |
| F1 | 保险 | 500mA 自恢复 | 1 |
| SW1/SW2 | 复位/BOOT0 | 轻触 | 2（可选）|

> LCSC 料号下单时实时搜索确认，不要照抄任何文档里的编号。

---

## 4. PCB 落地要点（4 层）

1. 叠层：L1 信号 / L2 GND / L3 电源 / L4 信号。
2. USB 差分：设 **90Ω**，等长（≤5mil），少过孔，不跨分割。
3. CAN 差分：设 **120Ω**，CANH/CANL 等长，终端靠近端子。
4. ESD 靠近连接器。
5. 板尺寸 ~40×25mm。
6. 丝印：`USB-CAN V1.1` + 日期。
7. 下单：4 层 + SMT 经济型，先跑 DFM。

---

## 5. 第一周每日任务

### Day 1 · 环境 + 引脚确认
- [ ] 装立创EDA 专业版
- [ ] 对照 F072 数据手册确认第 1 节引脚（USB PA11/PA12、CAN PB8/PB9、SWD PA13/PA14、LED PA0/PA1）
- [ ] 立创EDA 新建工程，放上 MCU 符号，核对封装 LQFP48
- [ ] **产出**：引脚分配表截图

### Day 2 · 原理图 A（电源 + USB + MCU）
- [ ] 电源（5V→3.3V）、Type-C + ESD + 共模电感、MCU 最小系统
- [ ] **产出**：原理图 v0.1 截图

### Day 3 · 原理图 B（CAN + 接口 + LED）
- [ ] SN65HVD230 + 终端跳线 + TVS、连接器、LED（PA0/PA1）、测试点
- [ ] ERC 全过，加版本号
- [ ] **产出**：原理图定稿

### Day 4 · PCB 布局
- [ ] 4 层叠层 + USB 90Ω 规则
- [ ] USB 口→ESD→电感→MCU；CAN 靠 MCU→端子
- [ ] **产出**：布局截图

### Day 5 · PCB 布线 + 下单
- [ ] USB/CAN 差分、电源、地；DRC 全绿
- [ ] 3D 预览；导出 Gerber + BOM + 坐标；嘉立创下单
- [ ] **产出**：下单截图

### Day 6–7 · 固件 + 烧录工具（等板）
- [ ] 按第 6 节复现 `CANable_MKS_fw.bin` 构建
- [ ] 装烧录工具：STM32CubeProgrammer（SWD）或 dfu-util（DFU）
- [ ] 装 SavvyCAN
- [ ] **产出**：`.bin` + 工具就绪

---

## 6. 固件与工具链（已在本机验证）

### 本机已验证的环境
- GCC：RT-Thread Studio 自带 `arm-none-eabi-gcc 5.4.1`
- CMake：便携版 `D:/hw_work/tools/cmake-wheel/cmake/data/bin/cmake.exe`
- Ninja：`D:/hw_work/tools/ninja-wheel/ninja-1.13.2.data/scripts/ninja.exe`
- 源码：`D:/hw_work/candleLight_fw`（SSH over 443 克隆）

### 构建命令
```bash
export TOOLCHAIN_BIN_DIR="/d/RT-ThreadStudio/repo/Extract/ToolChain_Support_Packages/ARM/GNU_Tools_for_ARM_Embedded_Processors/5.4.1/bin"
CMK="D:/hw_work/tools/cmake-wheel/cmake/data/bin/cmake.exe"
NINJA="D:/hw_work/tools/ninja-wheel/ninja-1.13.2.data/scripts/ninja.exe"
SRC="D:/hw_work/candleLight_fw"

"$CMK" -S "$SRC" -B "$SRC/build" -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE="$SRC/cmake/arm-none-eabi-gcc.cmake" \
  -DCMAKE_MAKE_PROGRAM="$NINJA" -DCMAKE_BUILD_TYPE=Release

"$CMK" --build "$SRC/build" --target CANable_MKS_fw -j 4
```

产物：`D:/hw_work/candleLight_fw/build/CANable_MKS_fw.bin`
实测占用：Flash 25.2 KB / 128 KB，RAM 4.3 KB / 16 KB。

> ⚠️ **工作区必须放纯英文路径**（如 `D:/hw_work`）。放在 `D:/硬件` 这种含中文的路径，MinGW/CMake 会解析失败。

### 烧录
- SWD：ST-Link + STM32CubeProgrammer
- DFU：拉高 BOOT0 上电，`dfu-util -a 0 -s 0x08000000 -D CANable_MKS_fw.bin`（需先装 dfu-util）

### 上位机
- SavvyCAN（Windows 抓包/发帧）
- `python-can`（`interface='gs_usb'`）

---

## 7. 上电调试顺序

1. **不通电**：万用表测 +3V3 对地阻抗，排除短路。
2. **限流供电**：100mA 限流，供 5V，测 3.3V、摸温度。
3. **SWD**：连 ST-Link，能读芯片 ID。
4. **烧固件**：烧 `CANable_MKS_fw.bin`。
5. **USB**：插 PC，设备管理器出现 gs_usb 设备。
6. **CAN 回环**：接另一 CAN 节点/分析仪，1Mbps 收发。
7. **终端电阻**：跳线接入/断开验证。
8. **长时间**：连续收发 1 小时，观察丢帧/发热。

每步拍照/截图，作为开源文档素材。

---

## 8. 立创EDA 操作清单

- [ ] 工程命名 `USB-CAN_V1.1`
- [ ] 标题栏：项目名、版本、作者、日期
- [ ] 网络命名 `+3V3`、`VBUS`、`GND`
- [ ] 差分对 `USB_DP/USB_DM`、`CANH/CANL`，设差分规则
- [ ] ERC 全过再转 PCB；DRC 全过再下单
- [ ] 导出 Gerber、BOM、坐标、原理图 PDF 存档

---

## 9. 验收标准（V1.1 成功）

- [ ] PC 稳定识别，1 小时不掉线
- [ ] 经典 CAN 1Mbps 收发正常
- [ ] 终端电阻跳线有效
- [ ] 无异常发热，3.3V 纹波可接受
- [ ] 有完整原理图 / PCB / BOM / 固件 / 测试记录

达标后发 oshwhub + GitHub，进入 02（FOC）。CAN FD 留作 V2。
