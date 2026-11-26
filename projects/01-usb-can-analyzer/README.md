# 01 · USB-CAN FD 分析仪

> 状态：🚧 进行中 · 难度 ★★☆ · 周期 1–2 周 · 成本 ~80 元

把电脑变成能抓 CAN / CAN FD 总线的调试工具，固件兼容 gs_usb，插上即被 SavvyCAN / python-can 识别。

## 文档

- [设计大纲](design.md) — 方案、选型、架构
- [实施手册](implementation.md) — 引脚分配、逐模块连线、BOM、第一周计划、上电顺序

## 进度

- [ ] 引脚确认（CubeMX 分配，验证 PB8/PB9）
- [ ] 原理图
- [ ] PCB 布线与下单
- [ ] 打样 + SMT
- [ ] 焊接 / 上电检查
- [ ] 固件（candleLight_fw）
- [ ] CAN / CAN FD 测试
- [ ] 开源发布

## 目录

> 开工后创建：

- `hardware/` — 立创EDA 导出、原理图 PDF、Gerber、BOM、坐标
- `firmware/` — 固件源码
- `test/` — 测试数据、示波器截图
- `images/` — 实物图、装配图

## 外部链接

- 立创开源平台：<!-- 待发布 -->
- 固件仓库：<!-- 待发布 -->
- 参考：candleLight_fw、CANable 2.0 开源硬件
