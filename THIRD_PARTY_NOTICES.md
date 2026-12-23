# 第三方组件与素材声明（THIRD_PARTY_NOTICES）

AICD 本体采用专有软件许可（见 `LICENSE`）。以下组件/素材来自第三方，各自适用其原许可：

| 组件 / 素材 | 用在哪里 | 许可 | 说明 |
|---|---|---|---|
| qrcode-generator（Kazuhiko Arase） | 程序内的二维码生成 | MIT License | 仅用于生成二维码；文件头保留原作者版权与许可声明 |
| Lucide 图标（部分源自 Feather） | 控制台与面板的界面线条图标 | ISC License（Lucide Contributors）；Feather 部分 MIT（Cole Bemis） | 按 Lucide 原 path 内联引用，未修改图标含义 |
| 应用 / 服务品牌图标 | 快捷启动与应用列表 | 图标集：Simple Icons（CC0 1.0）、Logos by Gil Barbara（CC0 1.0）、Skill Icons（MIT）；各品牌标识为其各自权利人的商标 | 仅用来标明本机已安装或常用软件，不代表与这些厂商存在合作、赞助或背书关系 |
| 内置壁纸 11 张 | 屏保与相框页 | Unsplash License / NASA 媒体准则 | 来源为开源图库的真实照片；作者与出处清单见仓库 `web/media/burnin/CREDITS.md`；可商用，不得原样打包成竞品图库，不得暗示背书 |
| Python 标准库 | 打包进 `AICD-Server.exe` | PSF License | 无附加分发义务 |
| PyInstaller（打包工具，引导代码随 EXE 分发） | 打包 `AICD-Server.exe` 与 `AICD控制台.exe` | GPLv2 + bootloader 例外条款 | bootloader 例外允许分发打包后的程序；未修改 PyInstaller 源码 |
| Edge / Chrome 浏览器 | 用户本机 | 各自许可 | 仅作为控制台界面载体，不随包分发 |

## 补充

- 服务端仅使用 Python 标准库与 Windows 系统 API（ctypes），不依赖需要随附许可的第三方 pip 库；安卓面板只使用 Android SDK 自带 API，未引入 AndroidX 或第三方 AAR。
- 品牌图标（Windows、Chrome、Steam、微信等）的商标权归各自权利人，程序内只在界面里用来指代对应软件，不暗示任何合作或背书。
- 安装包不包含 `vendor` 等可选外设工具；若用户自行放置独立程序，其许可由该程序自身决定。
- 若未来版本引入其他第三方库，会在本文件追加一行并说明来源与许可。
