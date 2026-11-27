# AshDeskHarmony

AshDesk 极帧的鸿蒙（HarmonyOS NEXT）客户端（筹备中）。

- 用 ArkTS 写的界面外壳，经 Node-API 调引擎：连接页、会话画面（XComponent）、工具条、生命周期（切后台、回来重连）。
  视频解码、声音走系统的 AVCodec、OHAudio。
- 远程桌面的协议、会话和编解码调度都在引擎里。引擎不开源，以二进制（HAR 包里的 arm64-v8a .so）提供，这个仓库只放界面和平台相关的代码。
- 总库与发布页：[mrQzs/AshDesk](https://github.com/mrQzs/AshDesk)（本仓库是它的子模块）。

## 许可

本仓库的源码按 [Apache License 2.0](LICENSE) 发布，见 [NOTICE](NOTICE)。链接的 AshDesk 引擎是闭源的，只以二进制提供，不在 Apache-2.0 的范围内。
