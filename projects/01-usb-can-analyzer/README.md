# 01 · USB-CAN 分析仪（经典 CAN）

> 状态：🚧 进行中 · 难度 ★★☆ · 周期 1–2 周 · 成本 ~80 元

把电脑变成能抓**经典 CAN** 总线的调试工具，固件兼容 gs_usb，插上即被 SavvyCAN / python-can 识别。

## 文档

- [设计大纲](design.md) — 方案、选型、架构
- [实施手册](implementation.md) — 引脚分配、逐模块连线、BOM、第一周计划、上电顺序
- [数据手册速查](datasheet-cheatsheet.md) — 中文，画图不用读英文手册
- [MCU 页问题总结](mcu-page-notes.md) — 电源/去耦问题与定稿连接表

## 进度

- [x] 工具链验证（RT-Thread GCC + 便携 CMake/Ninja）
- [x] 固件构建验证（`CANable_MKS_fw.bin`，25KB）
- [ ] 引脚确认（CubeMX，STM32F072CBT6）
- [ ] 原理图
- [ ] PCB 布线与下单
- [ ] 打样 + SMT
- [ ] 焊接 / 上电检查
- [ ] 烧录与 CAN 测试
- [ ] 开源发布

## 技术要点

- MCU：**STM32F072CBT6**（USB FS + bxCAN，HSI48 免晶振）
- 收发器：**SN65HVD230**（3.3V，经典 CAN 1Mbps）
- 固件：candleLight_fw，目标 `CANable_MKS`
- CAN 引脚：PB8(RX)/PB9(TX)；USB：PA11/PA12；LED：PA0/PA1

## 目录

> 开工后创建：

- `hardware/` — 立创EDA 导出、原理图 PDF、Gerber、BOM、坐标
- `firmware/` — 固件源码 / 构建脚本（当前在 `D:/hw_work/candleLight_fw`）
- `test/` — 测试数据、示波器截图
- `images/` — 实物图、装配图

## 外部链接

- 立创开源平台：<!-- 待发布 -->
- 固件：candleLight_fw（目标 CANable_MKS）
