# 第三方组件与素材声明（THIRD_PARTY_NOTICES）

AICD 本体采用专有软件许可（见 `LICENSE`）。以下组件/素材来自第三方，各自适用其原许可：

| 组件 / 素材 | 位置 | 许可 | 说明 |
|---|---|---|---|
| qrcode-generator（Kazuhiko Arase） | `web/qrcode.js` | MIT License | 仅用于生成二维码（v1.4.0 起不再用于远程连接卡片，保留文件兼容旧页面/文档）；文件头保留原作者版权与许可声明 |
| Lucide 图标（部分源自 Feather） | `web/icons.js`、`admin` 图标集 | ISC License（Lucide Contributors）；Feather 部分 MIT（Cole Bemis） | 控制台与面板的界面线条图标按 Lucide 原 path 内联引用，文件头保留 ISC 声明；未修改图标含义 |
| 应用 / 服务品牌图标（`web/app_icons/*`） | `web/app_icons/` | 图标集：Simple Icons（CC0 1.0）、Logos by Gil Barbara（CC0 1.0）、Skill Icons（MIT）；各品牌标识为其各自权利人的商标 | 由 `web/app_icons/_build_icons.py` 从 Iconify 图标集导出，用于在快捷启动/应用列表里标明本机已安装或常用软件；仅作指代识别，不代表与这些厂商存在合作、赞助或背书关系 |
| 内置壁纸 11 张 | `web/media/burnin/` | Unsplash License / NASA 媒体准则 | 作者与来源页见 `web/media/burnin/CREDITS.md`；可商用，不得原样打包成竞品图库，不得暗示背书 |
| LibreHardwareMonitor v0.9.6（LibreHardwareMonitorLib.dll 及依赖 DLL） | 安装目录 `lib/hwmon/`（由 `tools/build_hwmon.py` 从官方 Release 下载，SHA-256 校验；不打包进 AICD-Server.exe） | Mozilla Public License 2.0（MPL-2.0） | 用于读取 CPU 温度、风扇转速、电压等传感器；以未修改的二进制形式随安装包分发，许可说明见 `lib/hwmon/LibreHardwareMonitor-MPL-2.0.txt`，源码：https://github.com/LibreHardwareMonitor/LibreHardwareMonitor 。依赖（HidSharp、BlackSharp.Core、RAMSPDToolkit-NDD、DiskInfoToolkit 等）随 LHM 一并分发 |
| PawnIO 2.2.0（PawnIO_setup.exe，官方签名版） | 安装目录 `lib/hwmon/PawnIO_setup.exe`（由 `tools/build_hwmon.py` 从官方 GitHub `namazso/PawnIO.Setup` 下载并校验 SHA-256；安装器勾选「启用硬件传感器」时以 `-install -silent` 静默安装） | GNU General Public License v2.0（GPL-2.0） | LibreHardwareMonitor 在 Windows 上通过 PawnIO 驱动读取 CPU MSR / EC / SuperIO 传感器（CPU 温度、风扇转速、电压）；以未修改的原样形式分发（其安装器声明可原样再分发），说明见 `lib/hwmon/PawnIO-GPL-2.0.txt`，源码/主页：https://github.com/namazso/PawnIO 、https://pawnio.eu/ 。AICD 卸载时**不会**卸载 PawnIO（系统级共享驱动） |
| Python 标准库 | 打包进 EXE | PSF License | 无附加分发义务 |
| PyInstaller（仅打包工具，运行时引导代码随 EXE 分发） | 构建期 | GPLv2 + bootloader 例外条款 | PyInstaller 的 bootloader 例外允许分发打包后的程序；我们未修改 PyInstaller 源码 |
| Edge / Chrome 浏览器 | 用户本机 | 各自许可 | 仅作为控制台界面载体，不随包分发 |
| LibreHardwareMonitor v0.9.6（LibreHardwareMonitorLib.dll 及依赖 DLL） | 安装目录 `lib/hwmon/`（由 `tools/build_hwmon.py` 从官方 Release 下载，SHA-256 校验；不打包进 AICD-Server.exe） | Mozilla Public License 2.0（MPL-2.0） | 用于读取 CPU 温度、风扇转速、电压等传感器；以未修改的二进制形式随安装包分发，许可说明见 `lib/hwmon/LibreHardwareMonitor-MPL-2.0.txt`，源码：https://github.com/LibreHardwareMonitor/LibreHardwareMonitor 。依赖（HidSharp、BlackSharp.Core、RAMSPDToolkit-NDD、DiskInfoToolkit 等）随 LHM 一并分发 |
| PawnIO 2.2.0（PawnIO_setup.exe，官方签名版） | 安装目录 `lib/hwmon/PawnIO_setup.exe`（由 `tools/build_hwmon.py` 从官方 GitHub `namazso/PawnIO.Setup` 下载并校验 SHA-256；安装器勾选「启用硬件传感器」时以 `-install -silent` 静默安装） | GNU General Public License v2.0（GPL-2.0） | LibreHardwareMonitor 在 Windows 上通过 PawnIO 驱动读取 CPU MSR / EC / SuperIO 传感器（CPU 温度、风扇转速、电压）；以未修改的原样形式分发（其安装器声明可原样再分发），说明见 `lib/hwmon/PawnIO-GPL-2.0.txt`，源码/主页：https://github.com/namazso/PawnIO 、https://pawnio.eu/ 。AICD 卸载时**不会**卸载 PawnIO（系统级共享驱动） |
| LibreHardwareMonitor 0.9.6（LibreHardwareMonitorLib.dll 及相关 DLL） | 硬件传感器：CPU 温度 / 风扇转速 / 电压（安装目录 `lib\hwmon`） | MPL-2.0 | 未修改源码，仅以未改动的 DLL 随安装包分发；许可全文见 `lib\hwmon\LibreHardwareMonitor-MPL-2.0.txt`；来源 github.com/LibreHardwareMonitor/LibreHardwareMonitor |
| PawnIO 2.2.0（PawnIO_setup.exe，官方签名发行版） | 硬件传感器读取 CPU MSR / EC / SuperIO 所需的内核驱动；仅当安装时勾选「启用硬件传感器」才静默安装 | GPL-2.0 | 未修改，按原样分发官方签名安装包；许可全文见 `lib\hwmon\PawnIO-GPL-2.0.txt`；来源 github.com/namazso/PawnIO.Setup |

## 不随包分发的 vendor 内容

`vendor/BatteryHub/` 内含第三方 GPLv3 程序（BatteryHub、HeadsetControl 4.3.0），
**当前 `AICD-Server.exe` 与 `aicd.apk` 均未打包 `vendor/` 目录**，仅在用户自行放置独立程序时调用。
如将来随包分发，需同时提供对应 GPLv3 全文与源码获取方式。

## 补充

- 项目 `requirements.txt` 为空：服务端仅使用 Python 标准库与 Windows 系统 API（ctypes），
  不存在需要随附许可的 pip 依赖。v1.6.0 的硬件传感器改用独立的 `lib/hwmon/` 目录承载第三方 .NET 库
  LibreHardwareMonitor（MPL-2.0，通过系统自带 PowerShell 调用），同样不引入 pip 依赖、不塞进单文件 EXE。
  安卓面板工程只使用 Android SDK 自带 API（WebView / Service 等），未引入 AndroidX 或第三方 AAR。
- Beta 功能包（`AICD-Beta-*.zip`：`panel-beta.js`、`theme-studio.html`）为 AICD 自有代码，随主程序专有许可；单独下载到 `data/beta/`，SHA-256 校验通过才安装。
- 内置 FPS 采集（`server/rtss.py`）仅读取本机已安装的 RTSS（RivaTuner Statistics Server，MSI Afterburner 组件）公开的共享内存，不随包分发 RTSS，也不修改其任何文件。
- 品牌图标（Windows、Chrome、Steam、微信等）的商标权归各自权利人，本软件只在界面里用来指代对应软件，不暗示任何合作或背书。
- 若未来引入其他第三方库，请在本文件追加一行并在「关于」页列出来源与许可。
