# 01 · USB-CAN FD 分析仪 — 实施手册（可照着画图）

> 配套文档：`01-USB-CAN分析仪.md`（项目大纲）
> 本文档到"原理图逐模块连线 / BOM / 第一周计划 / 上电调试顺序"级别。

---

## 0. 方案确认（先记住这张图）

```
 USB-C Type-C ──[ESD/共模]── D+/D- ──► PA12/PA11 (USB FS)
      │
      └─ VBUS 5V ──[保险/TVS]──[LDO 3.3V]─── 3.3V ──► MCU / TCAN332
                                                        │
 FDCAN1: PB9(TX) ──► TCAN332 TXD                        │
         PB8(RX) ◄── TCAN332 RXD                        │
                         │                              │
                    CANH/CANL ──[TVS]──[120Ω 跳线]── 端子 ──► 总线
```

- MCU：**STM32G431CBU6**（UFQFPN48，需 SMT）
- 收发器：**TCAN332**（3.3V，CAN FD 5Mbps）
- 固件：**candleLight_fw**（gs_usb 协议，上位机 SavvyCAN / python-can 直接认）

---

## 1. 引脚分配（先核对，再画图）

> ⚠️ **画图前必须做这一步**：用 STM32CubeMX 选 `STM32G431CBU6`，按表分配引脚，
> 确认 **没有红色冲突**、且 PB8/PB9 在 48 脚封装上确实引出。以 CubeMX / 数据手册为准。

| 功能 | 外设/信号 | 推荐引脚 | 说明 |
|---|---|---|---|
| USB D− | USB_DM | **PA11** | 固定 AF |
| USB D+ | USB_DP | **PA12** | 固定 AF |
| CAN RX | FDCAN1_RX | **PB8** | 待确认 |
| CAN TX | FDCAN1_TX | **PB9** | 待确认 |
| SWDIO | SWD | **PA13** | 调试 |
| SWCLK | SWD | **PA14** | 调试 |
| 复位 | NRST | **PG10** | 低有效 |
| BOOT0 | — | **BOOT0 引脚** | 下拉 10k |
| 外部晶振 | OSC_IN | **PF0** | 8MHz（可选）|
| 外部晶振 | OSC_OUT | **PF1** | |
| 串口 TX | USART2_TX | **PA2** | 调试日志 |
| 串口 RX | USART2_RX | **PA3** | |
| 状态 LED | GPIO | **PC6** | 软件控制 |
| 电源 LED | — | 直连 3.3V | |

**确认无误后截图保存**，作为文档素材（简历/开源 README 都能用）。

---

## 2. 原理图逐模块连线

### 2.1 电源

| 网络 | 连接 |
|---|---|
| VBUS(5V) | Type-C VBUS → 保险丝(F1, 500mA 自恢复) → TVS(D3, 如 SMAJ5.0A) → LDO 输入 |
| +3V3 | LDO 输出 → 10µF + 100nF 去耦 |
| LDO | **ME6211C33M5G**（500mA）或 AMS1117-3.3；EN 接 VBUS，GND 接地 |

- 每颗 IC 电源脚旁 **100nF**，MCU 主电源再加 **10µF**。
- USB 只做设备（不供电给外部），VBUS 仅取电。

### 2.2 USB 接口（Type-C 16P，UFP 设备）

| 信号 | 连接 |
|---|---|
| VBUS | → 保险→TVS→LDO 输入 |
| GND | 地 |
| CC1 | 5.1kΩ → GND |
| CC2 | 5.1kΩ → GND |
| D+ (A6/B6) | 两脚短接 → ESD→共模电感→PA12 |
| D− (A7/B7) | 两脚短接 → ESD→共模电感→PA11 |
| SBU1/SBU2 | 悬空 |
| 外壳 SHIELD | 1MΩ ∥ 4.7nF → GND（可选）|

- ESD：**USBLC6-2SC6**，I/O1/I/O2 接 D−/D+，VBUS 接 5V，GND 接地。
- 共模电感：**ACT45B-510-2P**（可选，但加分），串在 D+/D− 上。
- 顺序：连接器 → ESD → 共模电感 → MCU。

### 2.3 MCU 最小系统

| 项目 | 连接 |
|---|---|
| VDD (各脚) | +3V3，每脚 100nF，就近 |
| VDDA/VREF+ | +3V3，100nF + 1µF，可选磁珠隔离 |
| VSS/VSSA | GND |
| NRST (PG10) | 100nF → GND；10k 上拉（内部已有，可省）|
| BOOT0 | 10k 下拉；按钮到 3.3V（DFU 用，可选）|
| HSE (PF0/PF1) | 8MHz 晶振 + 2×负载电容（按晶振 CL 算，常见 22pF）|
| SWD | PA13/PA14 + 3V3 + GND（4P 排针）|
| 去耦 | 每个 VDD 100nF + 全局 10µF |

> G4 内部有 HSI48+CRS，可做 USB 时钟；是否必须外接 8MHz 取决于 candleLight_fw 的时钟配置，
> 建议先按参考工程来，保留 HSE 位置，不反正也焊。

### 2.4 CAN 收发器（TCAN332）

| TCAN332 引脚 | 连接 |
|---|---|
| VCC | +3V3 |
| GND | GND |
| TXD | MCU **PB9**（FDCAN1_TX）|
| RXD | MCU **PB8**（FDCAN1_RX）|
| CANH | 总线 CANH 端子 |
| CANL | 总线 CANL 端子 |
| STB/SILENT（如有）| 按数据手册接固定电平（通常接地使能）|

- **终端电阻**：CANH—CANL 之间 **120Ω**，串联 2P 跳线/拨码，可断开（总线中间节点要断开）。
- **总线保护**：CANH/CANL 各串 0Ω 或磁珠，加 TVS 阵列（如 PESD1CAN）到 GND。
- 收发器电源脚旁 100nF。

### 2.5 连接器与指示

| 器件 | 连接 |
|---|---|
| CAN 端子 | 4P 排针或 KF128-2P：CANH / CANL / GND（可加 5V）|
| 电源 LED | +3V3 → 1kΩ → LED → GND |
| 状态 LED | PC6 → 1kΩ → LED → GND（低电平点亮）|
| 测试点 | VBUS、+3V3、CANH、CANL、GND 各留 TP（1mm 焊盘）|

---

## 3. BOM（下单前到立创商城核实库存/封装）

| 位号 | 名称 | 型号/参数 | 数量 | 备注 |
|---|---|---|---|---|
| U1 | MCU | **STM32G431CBU6** | 1 | UFQFPN48，必须 SMT |
| U2 | CAN FD 收发器 | **TCAN332** | 1 | 3.3V，SOIC-8（封装以料号为准）|
| U3 | LDO | ME6211C33M5G（或 AMS1117-3.3）| 1 | 500mA |
| U4 | USB ESD | USBLC6-2SC6 | 1 | |
| L1 | 共模电感 | ACT45B-510-2P | 1 | 可选 |
| J1 | Type-C 母座 | 16P 贴片/沉板 | 1 | 确认立创封装 |
| J2 | CAN 端子 | KF128-2P 或 4P 排针 | 1 | |
| J3 | SWD 排针 | 4P 2.54mm | 1 | |
| Y1 | 晶振 | 8MHz 贴片 | 1 | 可选 |
| C1/C2 | 晶振负载 | 22pF（按 CL 算）| 2 | 可选 |
| R1/R2 | CC 下拉 | 5.1k 1% | 2 | |
| R3 | BOOT0 下拉 | 10k | 1 | |
| R4 | 终端电阻 | 120Ω 1% | 1 | 配跳线 |
| R5/R6 | LED 限流 | 1k | 2 | |
| R7/R8 | CAN 串阻 | 0Ω 或磁珠 | 2 | 可选 |
| C | 去耦 | 100nF ×12、10µF ×2、1µF ×2 | — | |
| D1/D2 | LED | 0603 红/绿 | 2 | |
| D3 | TVS | SMAJ5.0A | 1 | VBUS 保护 |
| F1 | 保险 | 500mA 自恢复 | 1 | |
| SW1 | 复位 | 轻触 | 1 | 可选 |
| SW2 | BOOT0 | 轻触 | 1 | 可选 |

> **LCSC 料号请在下单时用型号搜索后填入**，不要照抄任何文档里的 C 编号；
> 优先选"基础库/扩展库 → 有库存 → SMT 可贴"。

---

## 4. PCB 落地要点（4 层）

1. **叠层**：L1 信号 / L2 GND / L3 电源 / L4 信号（立创EDA 专业版里设）。
2. **阻抗**：USB 差分线设 **90Ω**（用阻抗计算器按叠层算线宽/间距，填进规则）。
3. **USB 差分**：PA11/PA12 → 连接器，等长（≤5mil 误差），少过孔，不跨分割，不包地也行但靠近 GND。
4. **CAN 差分**：PB8/PB9 → 收发器 → 端子，CANH/CANL 等长，120Ω 终端靠近端子，跳线可断。
5. **ESD 靠近连接器**，保护走线短粗。
6. **晶振**：靠近 MCU，包地，下方不走线（若焊）。
7. **电源**：LDO 输入输出电容就近，地平面完整。
8. **尺寸**：目标 40×25mm 左右，方便装壳。
9. **丝印**：`USB-CAN FD V1.0` + 日期 + 引脚定义。
10. **下单**：4 层、SMT 经济型；下单前跑 DFM 检查。

---

## 5. 第一周每日任务（打勾执行）

### Day 1 · 环境 + 引脚确认
- [ ] 装立创EDA 专业版；注册嘉立创账号
- [ ] 下载 STM32G431 数据手册，打开引脚定义表
- [ ] 装 STM32CubeMX（或 CubeIDE），选 STM32G431CBU6
- [ ] 按第 1 节分配引脚，确认无冲突、PB8/PB9 存在
- [ ] **产出**：引脚分配截图 + 一段说明（记录为什么这样分配）

### Day 2 · 原理图 A（电源 + USB + MCU）
- [ ] 建工程，画电源模块（USB 5V→3.3V）
- [ ] 画 Type-C + ESD + 共模电感 + USB 差分网络
- [ ] 画 MCU 最小系统（去耦、复位、BOOT0、SWD、晶振位）
- [ ] **产出**：原理图 v0.1 截图

### Day 3 · 原理图 B（CAN + 接口 + LED）
- [ ] 画 TCAN332 + 终端电阻跳线 + 总线 TVS
- [ ] 画连接器、LED、测试点
- [ ] 全局 ERC 检查、修警告，加版本号 `V1.0`
- [ ] **产出**：原理图定稿 + ERC 报告

### Day 4 · PCB 布局
- [ ] 建 4 层叠层，设 USB 90Ω 差分规则
- [ ] 布局：USB 口→ESD→电感→MCU 一条线；CAN 收发器靠近 MCU→端子
- [ ] 电源、晶振、去耦就近摆放
- [ ] **产出**：布局截图（记录布局思路）

### Day 5 · PCB 布线 + 下单
- [ ] 布 USB/CAN 差分、电源、地；DRC 全绿
- [ ] 3D 预览检查装配
- [ ] 导出 Gerber + BOM + 坐标，嘉立创下单（4 层 + SMT）
- [ ] **产出**：下单截图 + Gerber 备份

### Day 6–7 · 固件与工具链准备（等板）
- [ ] 装 `arm-none-eabi-gcc`、`make`、`git`
- [ ] clone `candleLight_fw`，找 STM32G431/CANable 2.0 target
- [ ] 编译出 `.elf/.bin`
- [ ] 装 STM32CubeProgrammer 或 DFU 工具
- [ ] 装 SavvyCAN；Linux 侧装 `can-utils`
- [ ] **产出**：可烧录固件 + 工具就绪截图

---

## 6. 固件与工具链

### candleLight_fw（gs_usb）
```bash
git clone https://github.com/candle-usb/candleLight_fw
cd candleLight_fw
# 查看 README / Makefile 支持的板子（找 STM32G431 / CANable 2.0）
# 按目标板编译（示例，具体以仓库 README 为准）
make
```
- 若没有现成 G431 板定义：复制一份最接近的板定义，改 **引脚宏**（USB、FDCAN、LED）。
- 烧录：SWD 用 ST-Link / STM32CubeProgrammer；或 BOOT0 进 DFU。
- **VID/PID** 沿用 gs_usb 默认即可，电脑会识别为 candleLight 设备。

### 上位机
- Windows：**SavvyCAN**（图形化抓包/发帧）
- Python：`python-can`，`interface='gs_usb'`
- Linux：`candump can0`、`cansend`（先 `ip link set can0 up type can bitrate 1000000`）

> 备选：先跑 **SLCAN**（USB CDC + 串口协议），更简单，但 CAN FD 支持不如 gs_usb，建议还是 candleLight_fw。

---

## 7. 上电调试顺序（务必按顺序）

1. **不通电**：万用表测 +3V3 对 GND 阻抗，排除短路。
2. **限流供电**：实验室电源限流 100mA，供 5V，测 +3V3 是否正常、有无发热。
3. **时钟**：示波器/频率计看晶振是否起振（若焊了）。
4. **SWD**：连 ST-Link，CubeProgrammer 能读芯片 ID。
5. **烧固件**：烧 candleLight_fw，重新上电。
6. **USB**：插电脑，设备管理器出现 gs_usb 设备，无掉线。
7. **CAN 回环**：用另一块 CAN 板/分析仪连总线，1Mbps 收发测试。
8. **FD 测试**：5Mbps 数据段握手，记录误码/丢帧。

每步拍照/截图，作为开源文档的"调试记录"。

---

## 8. 立创EDA 操作清单

- [ ] 专业版新建工程，命名 `USB-CAN-FD_V1.0`
- [ ] 图纸加标题栏：项目名、版本、作者、日期
- [ ] 电源网络命名 `+3V3`、`VBUS`、`GND`
- [ ] 差分对命名 `USB_DP/USB_DM`、`CANH/CANL`，并设差分规则
- [ ] 关键网络加标签，方便查线
- [ ] ERC 全过再转 PCB
- [ ] 叠层管理里设 4 层 + 阻抗
- [ ] DRC 全过再下单
- [ ] 导出：Gerber、BOM、坐标、原理图 PDF（全部存档）

---

## 9. 验收标准（做完算 V1.0 成功）

- [ ] 电脑稳定识别，1 小时不掉线
- [ ] 经典 CAN 1Mbps 收发正常
- [ ] CAN FD 5Mbps 数据段可用
- [ ] 终端电阻跳线有效
- [ ] 无异常发热，+3V3 纹波可接受
- [ ] 有完整原理图/PCB/BOM/固件/测试记录

达标后：发 oshwhub + GitHub，然后进入 02（FOC）。
