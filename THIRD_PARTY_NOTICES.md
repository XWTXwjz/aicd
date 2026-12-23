# 第三方组件与素材声明（THIRD_PARTY_NOTICES）

AICD 本体采用专有软件许可（见 `LICENSE`）。以下组件/素材来自第三方，各自适用其原许可：

| 组件 / 素材 | 用在哪里 | 许可 | 说明 |
|---|---|---|---|
| qrcode-generator（Kazuhiko Arase） | 程序内的二维码生成 | MIT License | 仅用于生成二维码 |
| 内置壁纸 11 张 | 屏保与相框页 | Unsplash License / NASA 媒体准则 | 来源为开源图库的真实照片；可商用，不得原样打包成竞品图库，不得暗示背书 |
| Python 标准库 | 打包进 `AICD-Server.exe` | PSF License | 无附加分发义务 |
| PyInstaller（打包工具，引导代码随 EXE 分发） | 打包 `AICD-Server.exe` 与 `AICD控制台.exe` | GPLv2 + bootloader 例外条款 | bootloader 例外允许分发打包后的程序；未修改 PyInstaller 源码 |
| Edge / Chrome 浏览器 | 用户本机 | 各自许可 | 仅作为控制台界面载体，不随包分发 |

## 补充

- 服务端仅使用 Python 标准库与 Windows 系统 API（ctypes），不依赖需要随附许可的第三方 pip 库。
- 安装包不包含 `vendor` 等可选外设工具；若用户自行放置独立程序，其许可由该程序自身决定。
- 若未来版本引入其他第三方库，会在本文件追加一行并说明来源与许可。
