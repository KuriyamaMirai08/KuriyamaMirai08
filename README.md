[![栗山未来 · KuriyamaMirai08 ｜ 小米平板 6S Pro 从 boot_a 启动 Android、iPadOS 27 和 Linux](./assets/sheng-boot.svg)](https://github.com/KuriyamaMirai08/kShimC4sheng-3OS)

**一台平板到底能装几个系统？我拿自己的试了试。**

我叫栗山未来，平时最爱折腾手里这台小米平板 6S Pro（`sheng`）。现在 Windows on Arm 已经能日用了，之前踩过的坑、改过的代码和实机测试结果都放在这里。

### 一台平板，几种玩法

**[单槽三系统启动器](https://github.com/KuriyamaMirai08/kShimC4sheng-3OS)**　·　基于 [kShimC4sheng](https://github.com/tc1911/kShimC4sheng) 改造，开机就能选 Android、iPadOS 27 或 Linux。为了把启动镜像塞进 176 MiB 的限制里，我把 UniXNU 的 ramdisk 从 136 MiB 压到了约 70 MiB。

**[UniXNU 构建与排错](https://github.com/KuriyamaMirai08/UniXNU-sheng-Build-Guide)**　·　从失败日志讲到 iPadOS 27 镜像构建。已经编译好镜像，想让重启后的数据还在，可以接着看 [Android + iPadOS 双系统与持久化指南](https://github.com/KuriyamaMirai08/UniXNU-sheng-DualBoot-Guide)。

**[SharkyWoA](https://github.com/SharkyWoA/SharkyWoA-sheng)**　·　在平板上跑起 Windows 以后，我参与修复了 [Wi-Fi 卡死](https://github.com/SharkyWoA/SharkyWoA-sheng/pull/10) 和 [Adreno 740 游戏卡死](https://github.com/SharkyWoA/Adreno740-D3D11-DXVK/pull/5)，也给控制中心加了 [逐游戏显示预设和插拔电源自动切换刷新率](https://github.com/SharkyWoA/NovatekTouch/pull/57)。

### 日常用的小工具

- **[轻屏 ScreenLite](https://github.com/KuriyamaMirai08/ScreenLite)**　从 Windows 托盘直接调显示器的硬件亮度和对比度，省得伸手去摸屏幕背后的按钮。
- **[MaiBot 独立人格插件](https://github.com/KuriyamaMirai08/MaiBot-Per-User-Persona)**　让同一个 QQ 机器人在不同私聊里用不同的性格和说话方式，聊天记录也分开存。

[查看我提交并已被 SharkyWoA 合并的 PR ↗](https://github.com/pulls?q=is%3Apr+is%3Amerged+org%3ASharkyWoA+author%3AKuriyamaMirai08)
