# SweepPro-CE DYA Studio 固件（完整版）

> **出处与致谢**：SweepPro-CE 键盘原设计由 [ufan](https://github.com/ufan) 无私奉献开源，本仓库是在其开源设计与固件基础上移植 DYA Studio 支持的衍生版本。感谢 ufan 的无私分享。原作者地址：https://github.com/ufan

## 文件

| 文件 | 说明 | 大小 |
|---|---|---|
| `sweepro-ce_left_dya-studio.uf2` | 左手（central，中枢） | 965 KB |
| `sweepro-ce_right_dya-studio.uf2` | 右手（peripheral） | 691 KB |
| `settings_reset.uf2` | 清除 settings | 109 KB |

SHA256：
- left: `dcacfe97ee1201bbef602ae0e163c2e8b15d1477659d9de2a97da0f7e5fdb09f`
- right: `d0c8946a578c028f69e2a6c688c6e1ee80f4e5f499ef47409a2de8d71463e857`
- settings_reset: `5641f0ae60775e1f5b8929c65ed6fa52214507d8006b185a49d195fcb5afcb13`

## 基于什么

- 原设计与原配置均出自 [ufan](https://github.com/ufan) 无私奉献开源的 SweepPro-CE
- 原 shield 定义来自 ufan 的 `ufan/zmk` support 分支（2022 年旧版）：矩阵、引脚、transform、编码器、墨水屏引脚全部原样移植。原作者地址：https://github.com/ufan
- 板子：原 `nrfmacro` 与上游 `nrfmicro` 1.3 引脚定义完全一致（pro_micro 映射、ext-power、电池分压都相同），故改用上游板 `nrfmicro/nrf52840/zmk`。注意它和 nice!nano 引脚不同，不能互换。
- ZMK：cormoran fork `main+dya`（commit `6a60b90f`，与 cormoran/zmk-keyboard-dya2 于 2026-12-27 pin 的一致），Zephyr `v4.1.0+zmk-fixes+nrf-half-duplex-uart`
- DYA 模块版本已全部 pin 到具体 commit（见源码 `config/west.yml`），对应 DYA Studio 2026.12.25.0 时期的 feature set

原作者源码仓库：https://github.com/ufan

## 启用的 DYA Studio 功能（左手 central）

- ZMK Studio 本体（USB + BLE 两种 transport），**locking 已关闭**，连接后可直接编辑，无需解锁组合键
- Fast keymap、runtime macro / combo / tap dance 在线编辑：宏最多 8 个（名字 ≤24 字节，全部宏共享 1024 字节池，单个 ≤256 字节），runtime combo 最多 8 个（每个最多 16 个键位）。固件里不再有内置的 DTS combo/macro，combo 与宏都由 DYA Studio 运行时添加，保存后持久化
- Custom settings、settings RPC（睡眠等设备设置）
- BLE connection management、default layer、OS detection
- Input stream（实时按键显示）、physical layout 预览（含编码器位置）
- Runtime sensor rotate（`cormoran/zmk-behavior-runtime-sensor-rotate`）：DYA Studio 里可按层在线配置左右编码器的顺/逆时针绑定，保存后持久化，重启不丢失
- Device info、watchdog 诊断
- 右手只开 split relay + custom settings relay 端点（与 dya2 参考一致）

未包含：轨迹球相关、LED animation、devtool/kscan diagnostics 等开发调试模块（dya2 里也是开发版才开）。

墨水屏：驱动用上游 ZMK 的 IL0323 驱动，状态屏用内置屏（built-in），原 ufan 的自定义 widget（LVGL 7 API）未移植；原固件的 180° 旋转、自定义 logo 和 15 秒定时全刷未保留。

编译占用：左手 Flash 60.9% / RAM 45.9%，右手 Flash 43.6% / RAM 26.2%。

## 连接 DYA Studio

- 打开 https://studio.dya.cormoran.works （Chrome/Edge）
- USB：线插左手，选 USB 连接，选键盘的串口。注意键盘输出也要切到 USB。
- BLE：选 Bluetooth 连接
- 锁定已关闭，不需要解锁组合键，连接后可直接编辑。

在 Studio 里保存过 keymap 后，之后再刷带新 keymap 的固件不会生效，需先在 Studio 里 Restore Stock Settings 或刷 settings_reset。

