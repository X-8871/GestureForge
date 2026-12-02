# Simulation Package

保存仿真脚本、SystemVerilog Testbench 与回归入口。

## Layer35 参数化行级全通道验证

原分散的 `row0`~`row25` 及 `attempt*` 重复 Testbench 已合并为单一参数化测试平台 `tb_s2a_conv_layer35_row_all_channels.sv`：

- `+TARGET_ROW=<0..25>`：指定待验证的输出行号（自动切换首尾行 5-tap 角点与中间行 3-tap 边缘 padding 断言）。
- `+FIXTURE_DIR=<path>`：指定 `feature_input.bin`、`layer35_weights.bin`、`golden.bin`、`vectors.txt` 所在目录（默认 `fixture`）。
- `+OUT_DIR=<path>`：指定 `observed_raw.bin` 与 `observed_output.bin` 写出目录（默认 `.`）。
