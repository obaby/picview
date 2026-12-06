# 图览（PicView）

图览是跨平台桌面看图工具，英文名 PicView。照片留在本机，查看不需要联网。

添加监视文件夹后，缩略图按目录分组，双击进入灯箱，可以缩放、平移和打分。裁剪、旋转、水平翻转和校正倾斜会写入原图，可以一步步撤销。色彩调整记在本机，只有导出才会写出一张新的 JPEG。

支持 Windows、macOS 和 Linux。界面可以跟随系统语言，也可以选简体中文或 English。

- 官网：<https://picview.zhongxiaojie.cn>
- 使用说明：<https://picview.zhongxiaojie.cn/guide.html>
- 常见问题：<https://picview.zhongxiaojie.cn/faq.html>
- 作者：obaby · <https://zhongxiaojie.cn>

## 这个仓库里有什么

这个仓库只保存发版文件，源代码不在这里。

安装包和便携版在 [Releases](https://github.com/obaby/picview/releases)。各系统的下载地址写在 [packages](packages/README.md)。

| 系统 | 安装包 | 便携版 |
| --- | --- | --- |
| macOS | `.dmg`，拖到“应用程序” | `.zip`，解压后打开 PicView.app |
| Windows | 文件名以 `-setup.exe` 结尾 | `.zip`，解压后运行 PicView.exe |
| Linux | `.deb` | `.tar.gz`，解压后运行 PicView.sh |

当前登记的最新版本是 0.1.15。

## 更新说明

以下说明对应 0.1.15。

- Linux 上也可以显示 HEVC 编码的 HEIC 照片。系统缺少 libvips/libheif 模块时会用内置解码，缩略图和查看大图都能出现
- Linux 安装包会带上 libvips / libheif 的 HEIC 模块，换发行版后扫描也不会丢掉 HEIC
- Linux 安装包补上文件夹对话框模块；Deepin 等桌面上「添加文件夹」可以弹出目录列表
- 修复windows 实况图片解析显示问题
- 实况照片不再自动播放，需要点「播放实况」
- 支持拖放添加文件夹到图库
- 优化图库显示
- 修复了一些已知问题

## 当前文件

| 类型 | 架构 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| 安装包 | arm64 | 0.1.15 | 54.7 MB | [PicView-0.1.15-macos-arm64.dmg](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-macos-arm64.dmg) |
| 便携版 | arm64 | 0.1.15 | 55.9 MB | [PicView-0.1.15-macos-arm64.zip](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-macos-arm64.zip) |
| 安装包 | x64 | 0.1.15 | 54.7 MB | [PicView-0.1.15-windows-x64-setup.exe](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-windows-x64-setup.exe) |
| 便携版 | x64 | 0.1.15 | 55.1 MB | [PicView-0.1.15-windows-x64.zip](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-windows-x64.zip) |
| 安装包 | x64 | 0.1.15 | 58.3 MB | [PicView-0.1.15-linux-x64.deb](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-linux-x64.deb) |
| 便携版 | x64 | 0.1.15 | 73.2 MB | [PicView-0.1.15-linux-x64.tar.gz](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-linux-x64.tar.gz) |

校验值在 [latest.json](packages/latest.json) 的 `sha256` 字段。
