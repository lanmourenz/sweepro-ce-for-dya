# SweepPro-CE DYA Studio 固件（完整版）

生成日期：2026-12-28，2026-12-28 晚间修复版。左手和编码器旋转已实机验证；右手按键修复**未经实机验证**，刷机前请保留原固件以便回滚。

## 文件

| 文件 | 说明 | 大小 |
|---|---|---|
| `sweepro-ce_left_dya-studio.uf2` | 左手（central，中枢） | 952 KB |
| `sweepro-ce_right_dya-studio.uf2` | 右手（peripheral） | 691 KB |
| `settings_reset.uf2` | 清除 settings（双边都要刷，见下） | 109 KB |

SHA256：
- left: `d1e871ca71345ba8702ba17291888a8c0295948bd02e3ea874548ee9199ef052`
- right: `d0c8946a578c028f69e2a6c688c6e1ee80f4e5f499ef47409a2de8d71463e857`
- settings_reset: `5641f0ae60775e1f5b8929c65ed6fa52214507d8006b185a49d195fcb5afcb13`

## 基于什么

- 原配置：`lanmourenz/sweepro-ce_config`（keymap、36 键布局原样保留，另加解锁 combo 和 2 个 reserved 层）
- 原 shield 定义来自 `ufan/zmk` support 分支（2022 年旧版）：矩阵、引脚、transform、编码器、墨水屏引脚全部原样移植
- 板子：原 `nrfmacro` 与上游 `nrfmicro` 1.3 引脚定义完全一致（pro_micro 映射、ext-power、电池分压都相同），故改用上游板 `nrfmicro/nrf52840/zmk`。注意它和 nice!nano 引脚不同，不能互换。
- ZMK：cormoran fork `main+dya`（commit `6a60b90f`，与 cormoran/zmk-keyboard-dya2 于 2026-12-27 pin 的一致），Zephyr `v4.1.0+zmk-fixes+nrf-half-duplex-uart`
- DYA 模块版本已全部 pin 到具体 commit（见源码 `config/west.yml`），对应 DYA Studio 2026.12.25.0 时期的 feature set

源码仓库：https://github.com/lanmourenz/sweepro-ce-for-dya

## 启用的 DYA Studio 功能（左手 central）

- ZMK Studio 本体（USB + BLE 两种 transport），**locking 已关闭**，连接后可直接编辑，无需解锁组合键
- Fast keymap、runtime macro / combo / tap dance 在线编辑
- Custom settings、settings RPC（睡眠等设备设置）
- BLE connection management、default layer、OS detection
- Input stream（实时按键显示）、physical layout 预览（含编码器位置）
- Device info、watchdog 诊断
- 右手只开 split relay + custom settings relay 端点（与 dya2 参考一致）

未包含：轨迹球相关、LED animation、devtool/kscan diagnostics 等开发调试模块（dya2 里也是开发版才开）。

编译占用：左手 Flash 60.1% / RAM 45.1%，右手 Flash 43.6% / RAM 26.2%。

## 刷机顺序（重要）

这是从 2022 年旧版 ZMK 跨到 Zephyr 4.1 的大升级，settings 格式不兼容，**必须清 settings**：

1. 左右两边都先刷 `settings_reset.uf2`（双击 reset 进 bootloader，拖入 UF2）
2. 再刷右手 `sweepro-ce_right_dya-studio.uf2`
3. 最后刷左手 `sweepro-ce_left_dya-studio.uf2`
4. 两边同时按 reset 重新配对；电脑/手机蓝牙里把旧的 SweepPro-CE 设备 forget 掉再重新连接

左右必须同版本一起刷，不要只刷一边。

## 连接 DYA Studio

- 打开 https://studio.dya.cormoran.works （Chrome/Edge）
- USB：线插左手，选 USB 连接，选键盘的串口。注意键盘输出也要切到 USB。
- BLE：选 Bluetooth 连接
- 锁定已关闭，不需要解锁组合键，连接后可直接编辑。keymap 里保留的 `&studio_unlock` combo（双编码器按压）现在是空操作。

在 Studio 里保存过 keymap 后，之后再刷带新 keymap 的固件不会生效，需先在 Studio 里 Restore Stock Settings 或刷 settings_reset。

## 修复版刷机说明（已刷首版的用户）

本次只改了锁定配置、编码器按压偏移、SPI MISO 引脚和右手栈/队列大小，keymap 未变，**不需要刷 settings_reset**，也不需要重新配对。左右手直接刷新版 UF2 即可（先右后左）。

刷完请验证：右手每个键、右手编码器旋转和按压、左手编码器按压、DYA Studio 连接后能否直接编辑。若右手按键仍不触发，再双边刷 settings_reset 后按上面顺序重刷并重新配对，并把结果反馈回来（可附 DYA Studio input-stream 页面是否能看到右手按键事件）。

## 已知问题 / 未验证项

- **右手按键修复未实机验证**：首版右手按键不触发、编码器旋转正常。修复版修正了编码器按压的 `col-offset` 拼写（旧拼写 `column-offset` 被驱动静默忽略）、墨水屏 SPI MISO 占用编码器按压脚 P0.10 的冲突，并加大右手 system workqueue 栈与 kscan 事件队列。矩阵引脚经 PCB 原理图核对无误。
- 墨水屏：驱动用上游 ZMK 的 IL0323 驱动，状态屏用内置屏（built-in），原 ufan 的自定义 widget（LVGL 7 API）未移植，所以屏幕样式和原来不一样；原固件的 180° 旋转、自定义 logo 和 15 秒定时全刷（ufan 私有补丁）未保留，方向可能反了，墨水屏残影可能比原来明显。
- 编码器：`sensor-bindings` 原样保留；DYA Studio 里编码器只做位置预览，不能在线改映射。
- cormoran 的 ZMK fork 是实验性的，作者明确说用在非 DYA 键盘上风险自负。
- 若刷完键盘无响应：先双边重刷 settings_reset 再按顺序重刷；还不行就刷回原固件。
