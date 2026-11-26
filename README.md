# 硬件学习日志 · Hardware Learning Log

> 从零到完整的嵌入式硬件项目记录：立创EDA 设计 → 嘉立创打样 → 焊接调试 → 固件 → 开源。
> 目标：把每个项目做成「完整闭环 + 量化指标 + 可复现」的作品。

---

## 项目进度

| # | 项目 | 状态 | 文档 | 开源 |
|---|------|------|------|------|
| 01 | USB-CAN 分析仪（经典 CAN） | 🚧 进行中 | [设计](projects/01-usb-can-analyzer/design.md) · [实施手册](projects/01-usb-can-analyzer/implementation.md) | 待发布 |
| 02 | FOC 无刷电机驱动器 | ⚪ 未开始 | [设计](projects/02-foc-driver/design.md) | — |
| 03 | 多节锂电池 BMS | ⚪ 未开始 | [设计](projects/03-bms/design.md) | — |
| 04 | USB PD 可编程电源 | ⚪ 未开始 | [设计](projects/04-usb-pd-power/design.md) | — |
| 05 | RP2040 逻辑分析仪 | ⚪ 未开始 | [设计](projects/05-logic-analyzer/design.md) | — |
| 06 | Klipper 3D 打印机主板 | ⚪ 未开始 | [设计](projects/06-klipper-board/design.md) | — |

> 状态图例：⚪ 未开始 · 🚧 进行中 · ✅ 完成 · 📦 已开源

**推荐顺序**：01 热身 → 02 旗舰 → 03/04 二选一 → 06 大工程。

---

## 目录结构

```
.
├── README.md                 # 本文件：总索引
├── docs/                     # 学习笔记、基础知识、选型参考
├── resources/                # 书单、链接、数据手册、应用笔记
└── projects/
    ├── 01-usb-can-analyzer/
    │   ├── README.md         # 项目概览 + 进度
    │   ├── design.md         # 设计大纲
    │   ├── implementation.md # 实施手册
    │   ├── hardware/         # 立创EDA 导出、原理图PDF、Gerber、BOM
    │   ├── firmware/         # 固件源码
    │   ├── test/             # 测试数据、示波器截图
    │   └── images/           # 实物图、装配图
    ├── 02-foc-driver/
    └── ...
```

> 每个项目文件夹在开工时才创建 `hardware/ firmware/ test/ images/`，避免空目录。

---

## 学习笔记

`docs/` 下按主题记录，例如：

- `docs/电路基础.md`
- `docs/PCB设计规范.md`
- `docs/电源设计.md`
- `docs/EMC基础.md`
- `docs/元器件选型.md`

（边学边补，宁缺毋滥。）

---

## 通用设计规范

### 硬件
- [ ] 4 层板：信号 / GND / 电源 / 信号
- [ ] 高速信号做阻抗控制：USB 90Ω、CAN 120Ω
- [ ] 电源入口：保险丝 / TVS / 反接保护 / 大去耦
- [ ] 关键节点留测试点（TP）
- [ ] 丝印标注版本号 `Vx.y` 和日期
- [ ] 预留 SWD + UART 调试口

### 固件
- [ ] `bsp / driver / app` 分层
- [ ] 关键参数可配置
- [ ] 串口日志 + 调试命令
- [ ] 版本号 / 编译日期开机打印

### 开源
- [ ] 立创开源平台（oshwhub）发布完整工程
- [ ] GitHub 发布固件 + 文档 + 测试数据
- [ ] README 含：简介、实物图、指标、接线、快速上手
- [ ] `docs/` 含设计说明与调试记录
- [ ] LICENSE：硬件 CERN-OHL-P，固件 MIT

---

## 简历呈现模板

```
项目名 | 独立完成 | 2026.xx – 2026.xx | [oshwhub] [GitHub]

· 主导 XXX 硬件设计：4 层板，完成电源树 / 驱动 / 信号完整性，实现 XX 指标。
· 编写 XXX 固件（STM32 / HAL / 自制算法），实现 XX 控制，XX 项测试通过。
· 开源后获 XX star / XX 次复刻。
```

量化关键词：`4层板` `阻抗控制` `差分对` `大电流` `热设计` `EMC` `DFM` `CAN FD` `USB PD` `FOC` `闭环` `PID` `RTOS` `DMA` `协议栈` `精度标定` `效率曲线`

---

## 外部链接

- 立创开源硬件平台：<!-- 填入 oshwhub 主页 -->
- 个人主页 / 博客：<!-- 可选 -->
- B 站 / 视频演示：<!-- 可选 -->

---

## 如何复现某个项目

1. 进入对应 `projects/xx/` 文件夹，读 `README.md` 和 `design.md`。
2. 按 `implementation.md`（如有）分阶段执行。
3. 硬件文件在 `hardware/`，固件在 `firmware/`，测试记录在 `test/`。
4. 有问题提 Issue。
