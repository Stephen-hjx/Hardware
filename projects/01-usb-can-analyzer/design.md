# 01 · USB-CAN 分析仪（经典 CAN）

> 一句话：把电脑变成能抓**经典 CAN** 总线的调试工具，固件兼容 gs_usb 开源生态，插上即被 SavvyCAN / python-can / candump 识别。

**难度 ★★☆　周期 1–2 周　成本 ~80 元　简历权重 ★★★☆**

---

## 1. 项目定位与简历价值

- **低成本高回报**：硬件自己画，固件基于成熟开源方案，1–2 周出成果。
- **反哺后续项目**：做 02 FOC、06 Klipper 调 CAN 时直接用它。
- **简历关键词**：USB FS、bxCAN、gs_usb 协议、差分阻抗、DFU、开源固件适配、4 层板。

写进简历的一句话：
> 设计 USB-CAN 分析仪，4 层板 + USB/CAN 差分阻抗控制，固件兼容 gs_usb 协议，可被 SavvyCAN / python-can 直接识别，支持 1 Mbps 经典 CAN。

### 关于 CAN FD（V2 预留）

candleLight_fw 目前只对 **STM32G0B1** 有实验性支持：`add_g0b1_target` 漏了 `src/boards/legacy.c`（链接报 `undefined reference to 'config'`），`device_g0.c` 也缺 FDCAN 引脚初始化。**不适合作为第一个项目**。等 01 做完，可以做 V2：选 G0B1、补全板级支持、修好并给上游提 PR——那是更强的简历点。

---

## 2. 系统架构

```
        ┌─────────────┐   USB FS    ┌──────────────┐  bxCAN   ┌──────────┐
 PC ◄──►│  USB-C 口   ├────────────►│  STM32F072   ├─────────►│ SN65HVD230├──► 总线
        │ (ESD+共模)  │             │ (USB+bxCAN)  │          │  3.3V    │
        └─────────────┘             └──────┬───────┘          └──────────┘
                                            │ SWD / UART
                                            ▼
                                      调试排针
```

模块：USB 接口与保护、MCU 最小系统、CAN 收发器 + 终端电阻、电源（USB 5V 供电 + 3.3V LDO）、指示灯。

---

## 3. 关键器件选型

| 功能 | 型号 | 说明 |
|---|---|---|
| MCU | **STM32F072CBT6** | LQFP48，128KB Flash / 16KB RAM，USB FS + bxCAN |
| CAN 收发器 | **SN65HVD230** | 3.3V 单电源，经典 CAN 1Mbps，SOIC-8 |
| USB ESD | USBLC6-2SC6 | |
| 共模电感 | ACT45B-510-2P | 可选 |
| LDO | ME6211C33M5G | USB 5V→3.3V，500mA |
| 终端电阻 | 120Ω + 跳线/拨码 | 可切换 |
| LED | 0603 红/绿 | TX/RX 指示 |

> 嘉立创 SMT 前到立创商城确认库存与封装。

---

## 4. 原理图模块拆解

1. **USB 接口**：Type-C 16P（UFP，CC1/CC2 各 5.1k 下拉），D+/D- 走 ESD + 共模电感 → PA12/PA11。
2. **MCU 最小系统**：F072 用内部 HSI48 做 USB 时钟，**可省掉外部晶振**；SWD（PA13/PA14）、BOOT0 下拉、复位。
3. **CAN 收发器**：SN65HVD230，TXD/RXD 接 PB9/PB8；Rs 接 0Ω 到地（高速）或 10k（斜率控制）。
4. **电源**：USB 5V → LDO 3.3V；每颗芯片 100nF 去耦。
5. **CAN 接口**：CANH/CANL + TVS + 120Ω 跳线终端。
6. **指示灯**：电源 LED + TX/RX LED（PA0/PA1，低电平点亮）。

---

## 5. PCB 设计要点

- **4 层叠层**：L1 信号 / L2 GND / L3 电源 / L4 信号。
- **USB 差分**：90Ω，等长（<5mil），少过孔，不跨分割。
- **CAN 差分**：120Ω，CANH/CANL 等长，终端靠近接口。
- **ESD 靠近连接器**，保护走线短粗。
- **板子小**：目标 40×25mm，方便装壳。

---

## 6. 固件开发路线

用 **candleLight_fw**（gs_usb 协议），目标板 **`CANable_MKS`**（F072、无 PHY 控制、LED 在 PA0/PA1），编译方式见 `implementation.md`。

- 构建产物：`CANable_MKS_fw.bin`
- 烧录：SWD（ST-Link / STM32CubeProgrammer）或 BOOT0 进 DFU（dfu-util）
- 上位机：SavvyCAN、`python-can`（`interface='gs_usb'`）、Linux `candump`

---

## 7. 测试计划与量化指标

| 测试项 | 目标 |
|---|---|
| USB 枚举 | PC 稳定识别，1 小时不掉线 |
| 经典 CAN 1Mbps | 连续收发 1 小时无丢帧 |
| 吞吐量 | 接近理论带宽的合理比例 |
| 终端电阻 | 跳线接入/断开有效 |
| 回环 | 自发自收正常 |
| 温升 | 满载运行温度可接受 |

**必留素材**：CAN 波形、收发截图、协议解码、PC 识别截图。

---

## 8. 开源发布清单

- [ ] oshwhub 工程（原理图 + PCB + BOM + 3D）
- [ ] GitHub：硬件导出 + 固件说明 + 烧录说明
- [ ] 实物图 + 接线图 + 兼容性列表
- [ ] 测试数据表
- [ ] LICENSE：硬件 CERN-OHL-P，固件 MIT

---

## 9. 分阶段实施计划

| 阶段 | 内容 | 预计 |
|---|---|---|
| W1-D1~2 | 引脚确认 + 原理图 | 2 天 |
| W1-D3~5 | PCB + 下单 | 3 天 |
| W1-D6~7 | 固件编译就绪 | 2 天 |
| W2-D1~3 | 焊接 / 上电 / 烧录 | 3 天 |
| W2-D4~5 | 联调 + 测试 + 文档 | 2 天 |
| W2-D6~7 | 开源发布 | 2 天 |

---

## 10. 风险与避坑

- ⚠️ **F072 与 G431 引脚不同**：CAN 仍在 PB8/PB9，但 MCU 封装和外围要按 F072 重画。
- ⚠️ **USB 差分阻抗**：4 层板要在叠层里设好 90Ω。
- ⚠️ **终端电阻**：做成可切换，接总线中间节点要断开。
- ⚠️ **收发器电平**：SN65HVD230 是 3.3V，不需要 5V 供电。
- ⚠️ **BOOT0**：DFU 烧录需要 BOOT0 拉高再上电。
- ⚠️ **CAN FD**：本版不支持，别在简历里写 FD。

---

## 11. 参考资料

- candleLight_fw：https://github.com/candle-usb/candleLight_fw
- CANable 1.0 / CANable-MKS 开源硬件
- STM32F072 参考手册 + 数据手册
