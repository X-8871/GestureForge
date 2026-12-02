# GestureForge

基于 **ALINX AX7020（Zynq-7000 `xc7z020clg400-2`）** 的 5 类手势检测（`fist`、`palm`、`one`、`two_up`、`three`）FPGA 原型系统与硬件加速验证工程，面向 YOLOv4-tiny（INT8，38 层）部署，包含算子级/网络级 SystemVerilog RTL、Vivado xsim / Verilator 仿真回归脚本及 Python 黄金参考工具链。

> **工程状态说明**：主分支已完成核心算子 RTL、Python INT8/CRC 黄金参考流程、子系统级 RTL 仿真（8/8 离线用例 & 7/7 链路回归数值一致性通过）以及 OV5640 相机采集与独立 720p60 HDMI 显示链路验证；相机—VDMA—推理—显示整链协同目前定位到 `SR=0x14810` / `raw_nz=0` 状态异常（`MVP_CHAIN_PARTIAL`），历史阶段归档与原始证据保留于各归档分支 `codex/archive/20261101/*`。

## 目录结构

| 目录 | 说明 |
|---|---|
| `src/` | YOLOv4-tiny INT8 加速器核心 SystemVerilog RTL（卷积/池化/Route/Upsample 引擎、调度器、CSR 控制与单 outstanding 存储主接口 `s2a_memory_master.sv`、`s2a_network_backend.sv`） |
| `sim/` | Vivado xsim / SystemVerilog Testbench 与回归 Tcl 脚本 |
| `verification/` | Python 量化校准（512 张校准集）、109 组冻结测试用例黄金参考、CRC 校验与 Verilator 回归驱动脚本 |
| `vivado/` / `vitis/` / `board/` | AX7020 Vivado 工程入口与板级软硬件说明 |
| `scripts/` / `web/` / `data/` | 辅助脚本、演示前端及数据说明 |

## 核心已验证模块与子系统

1. **Python 黄金参考与 INT8 量化验证**（`verification/`）
   - 构建 512 张校准集与 109 组冻结测试用例（105 实采 + 4 合成边界），实现逐层 CPU 黄金参考输出与 CRC 一致性校验。
2. **RTL 仿真与数字链路回归**（`src/`、`sim/`、`verification/`）
   - 覆盖 INT8 MAC 累加器、卷积引擎、MaxPool、Route、Upsample、CSR 控制及 `s2a_network_backend` 38 层串行调度，通过 Vivado xsim 与 Verilator 联合回归校验。
3. **板级子系统联调与异常定位记录**
   - **采集链路**：OV5640（GPIO 模拟 I2C/SCCB 初始化及 ID `0x5640` 校验）至 DDR 31 分钟耐久采集通过。
   - **显示链路**：独立 720p60 HDMI 显示链路（60 fps、零欠载、30 分钟长稳）与 `seqlock` 时基（`age_pub=9 ms`）验证通过。
   - **未闭合定位点**：排查并记录了单 MAC 吞吐瓶颈与 VDMA—推理联动异常（`SR=0x14810`、`raw_nz=0`），后续可基于双缓冲/Burst 访存与 VDMA 状态机握手继续推进闭环。

## 快速克隆与仿真检查

```bash
git clone https://github.com/X-8871/GestureForge.git
cd GestureForge
```

- 仿真与 Python 黄金校验入口见 `verification/README.md` 与 `sim/README.md`。
- 如需查看历史竞赛阶段的完整归档备份与原始证据快照，请切换至远端对应归档分支（如 `codex/archive/20261101/w4`、`codex/archive/20261101/stage7`）。
