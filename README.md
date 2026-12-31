<div align="center">

<img src="assets/ic_launcher_app.png" alt="小娜语音助手 XiaonaTS Logo" width="108" height="108" style="border-radius: 24px;" />

# 小娜语音助手 (XiaonaTS)

**专为安卓车机 / 老车机打造的 10MB 级轻量高德离线语音唤醒助手**

*喊一声「你好小娜」，离线秒醒，直达高德地图车机版免点击语音导航*

[![Latest Release](https://img.shields.io/github/v/release/xicunw2027-del/XiaonaTS?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=0066FF&style=flat-square)](https://github.com/xicunw2027-del/XiaonaTS/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/xicunw2027-del/XiaonaTS/total?label=GitHub%20%E4%B8%8B%E8%BD%BD&color=16C767&style=flat-square)](https://github.com/xicunw2027-del/XiaonaTS/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?style=flat-square&logo=android&logoColor=white)](#下载安装)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-5A6776?style=flat-square)](#下载安装)
[![Website](https://img.shields.io/badge/%E5%AE%98%E7%BD%91%E9%AB%98%E9%80%9F%E4%B8%8B%E8%BD%BD-donen.cn%2FXiaonaTS-2E8CFF?style=flat-square)](https://donen.cn/XiaonaTS/)

**简体中文** | [English](README_EN.md) | [完整使用说明](docs/GUIDE.md) | [更新日志](CHANGELOG.md) | [官网镜像下载](https://donen.cn/XiaonaTS/)

</div>

---

<div align="center">
  <img src="assets/hero-cockpit.jpg" alt="小娜语音助手安卓车机高德语音导航实拍效果" width="760" />
</div>

## 简介

**小娜语音助手（XiaonaTS）** 是一款专为 **TS18、TS10、方易通（FYT UIS7862 / UIS8581）、掌讯、鼎微、诺威达** 等后装安卓大屏车机与老车机设计的 **纯地图轻量语音唤醒助手**。

很多安卓车机自带的语音助手体积臃肿、收费激活、响应慢，或者与新版高德地图车机版不兼容。小娜语音助手专注“**唤醒 → 导航**”这一件事：采用本地离线神经网络唤醒（`你好小娜`），直接通过高德车机版标准广播控制搜索与免点击直达导航，**仅约 13–14 MB**，低内存老车机也能长期稳定后台运行。

> **说明**：本仓库为小娜语音助手的**官方公开文档与安装包发布仓库**，仅分发免费编译安装包（APK）与使用文档，**不包含应用源代码**。

---

## 核心亮点

| 特性 | 说明 |
| :--- | :--- |
| **极速离线唤醒** | 本地 ONNX 离线监听唤醒词「**你好小娜**」，低 CPU 占用，不依赖车机缺失的系统语音服务 |
| **高德免点击直达** | 说「去人民广场」弹出结果后，直接说「**第一个 / 第二个 / 第三个**」即可自动发起坐标导航，全程不低头戳屏 |
| **仅 10MB 级轻量体量** | 拒绝臃肿全家桶，无多余后台常驻进程，4 核 / 2GB 内存老车机也能流畅运行 |
| **老车机广泛兼容** | 最低支持 **Android 7.0（API 24）**，同时提供 **64 位（`arm64-v8a`）** 与 **32 位（`armeabi-v7a`）** 双版本 |
| **多版本高德自动识别** | 车机同时装了车机版/共存版/手机版高德时，自动检测并支持一键切换目标地图 |
| **不抢车载音乐** | 悬浮光晕与提示音温和不霸道，不影响酷狗、QQ音乐、网易云等车载播放器正常听歌 |
| **开机自启 & 自动更新** | 支持车机开机/快启自动恢复监听、麦克风占用自动重试，内置 HTTPS + SHA-256 校验安全更新 |
| **可定制悬浮球** | 悬浮麦克风球支持 **小 / 中 / 大** 三档调节与自由拖动记忆位置，空态自动收起全屏层零遮挡 |

---

## 下载安装

当前最新版本：**`v0.1.77-map`**（支持直接覆盖安装，与历史版本签名一致）

| 版本 | 适用车机 | GitHub Releases 下载 | 国内官网高速下载 |
| :--- | :--- | :--- | :--- |
| **64 位标准版** (`arm64-v8a`) | 新款 8 核车机（如 TS18 / 7862 / 8581 等，**98% 车主首选**） | [下载 arm64 APK](https://github.com/xicunw2027-del/XiaonaTS/releases/latest/download/XiaonaTS-v0.1.77-map-arm64-v8a.apk) | [官网下载 64 位](https://donen.cn/XiaonaTS/app-arm64-v8a.apk) |
| **32 位老车机版** (`armeabi-v7a`) | 老款 4 核 / Android 7.0–8.1 32 位车机 | [下载 armv7 APK](https://github.com/xicunw2027-del/XiaonaTS/releases/latest/download/XiaonaTS-v0.1.77-map-armeabi-v7a.apk) | [官网下载 32 位](https://donen.cn/XiaonaTS/app-armeabi-v7a.apk) |

> 不确定车机架构？优先安装 **64 位（`arm64-v8a`）**，若系统提示无法安装再改用 32 位；或通过 ADB 查询：`adb shell getprop ro.product.cpu.abilist`。

<details>
<summary>查看 v0.1.77-map 安装包 SHA-256 校验值</summary>

- `arm64-v8a`：`606c7ca86f8b63fbb2edb90646f523a4723b105ad6ed11b57b8a7404061a2d18`
- `armeabi-v7a`：`64d3469af5898fc63bb24fb7f5707cd28f9ec20f04a28a235bae34415476d181`

</details>

---

## 常用语音口令速查

喊「**你好小娜**」（或轻点悬浮麦克风图标）听到提示后，直接说出以下任意口令：

| 使用场景 | 语音口令示例 | 执行效果 |
| :--- | :--- | :--- |
| **唤醒 / 启动地图** | `你好小娜` / `打开高德` / `打开地图` | 离线唤醒助手，或直接切回高德地图车机版前台 |
| **搜索目的地** | `去人民广场` / `导航去北京南站` / `带我去机场` | 唤起高德搜索结果页，并准备语音选点 |
| **免点击选点出发** | `第一个` / `第二个` / `第三个` | 无需手点屏幕，直接按对应坐标启动高德导航 |
| **常用一键导航** | `回家` / `去公司` / `导航回家` | 调用高德车机版预设的家/公司地址直接出发 |
| **沿途加油站** | `沿途加油站` / `途经加油站` / `加油站` | 自动查找沿途或周边 10km 最近加油站并添加途经点 |
| **清空途经点** | `删除途经点` / `清空途经点` | 一键删除当前导航的全部途经点 |
| **导航控制** | `开始导航` / `刷新路线` / `结束导航` / `退出导航` | 控制路线概览出发、重新规划路线或退出导航 |
| **随时打断 / 取消** | `取消` / 再次喊 `你好小娜` / 再次点击悬浮球 | 立刻取消当前操作或重新输入指令 |

> 在播音乐或夹杂口语时，支持从整句中提取导航控制关键词触发指令。详细说明见 [完整使用说明](docs/GUIDE.md)。

---

## 三步快速上手

1. **安装对应架构 APK**：U 盘拷贝或在车机浏览器打开 [donen.cn/XiaonaTS](https://donen.cn/XiaonaTS/) 直接下载安装。
2. **授予基础权限**：打开「小娜语音助手」→ 点击「**开始监听**」→ 允许**录音权限**和**悬浮窗（显示在其他应用上层）权限**。
3. **关闭车机自带语音唤醒（如有冲突）**：若提示「麦克风被占用」，点击主界面「**关闭自带唤醒**」关闭系统自带全时唤醒，主界面亮起**绿灯**即可开车随时喊「你好小娜」。

> 详细权限排查、后台保活、多高德版本选择与常见问题请查阅：[docs/GUIDE.md](docs/GUIDE.md)

---

## 适配车型与反馈

本助手已在 **TS18** 及多款 **Android 7.0 – 13** 后装安卓车机实测运行。欢迎通过 Issue 提交你的实测车机型号、问题或功能建议：

- 🚗 [提交车机适配实测报告](https://github.com/xicunw2027-del/XiaonaTS/issues/new?template=device_compatibility.yml)
- 🐛 [反馈 Bug / 唤醒与导航问题](https://github.com/xicunw2027-del/XiaonaTS/issues/new?template=bug_report.yml)
- 💡 [提出新功能建议](https://github.com/xicunw2027-del/XiaonaTS/issues/new?template=feature_request.yml)
- 💬 **免费使用 / 交流反馈与兑换码获取**：QQ `6477078` | 官网：[https://donen.cn/XiaonaTS/](https://donen.cn/XiaonaTS/)

---

## 开源致谢与许可

小娜语音助手免费提供给广大车友使用，本项目在构建中感谢以下优秀开源组件：

- [voicute/onnx-wakeword](https://github.com/voicute/onnx-wakeword)（MIT License）
- [ONNX Runtime](https://github.com/microsoft/onnxruntime)（MIT License）
- [OkHttp](https://github.com/square/okhttp)（Apache-2.0 License）

详见 [LICENSE](LICENSE)。如果这个小工具让你的老车机重新顺手起来，欢迎点右上角 **Star ⭐** 支持！
