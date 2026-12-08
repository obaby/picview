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

当前登记的最新版本是 0.1.18。

## 更新说明

以下说明对应 0.1.18。

- 设置里可自定义图库数据库与缩略图存放目录，减轻系统盘占用；切换时可迁移现有数据，原位置文件仍保留
- 设置页固定右上角关闭与底部「完成」，内容再长也能直接关掉窗口
- 图库中可按住 Ctrl 滚动滚轮调整缩略图大小；查看页在底部列表上滚动滚轮切换上一张/下一张，图片区域滚轮仍用于缩放；可在设置里开关这些鼠标快捷操作
- 图库扫描分批落库后会增量追加到右侧缩略图，保持当前浏览位置，不用等整个目录扫完，也不会整库重置跳动
- 图库右侧搜索改为地理位置与相机 EXIF；文件名和日期仍用左侧搜索框
- 支持开机自启动与系统托盘：Windows / macOS / Linux 使用各自启动方式；可关闭或最小化到托盘，自启动后可自动藏到托盘
- 查看页底部列表滚轮改为每次只切一张，并加短冷却，避免连跳和顿挫

## 当前文件

| 类型 | 架构 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| 安装包 | arm64 | 0.1.18 | 54.7 MB | [PicView-0.1.18-macos-arm64.dmg](https://github.com/obaby/picview/releases/download/v0.1.18/PicView-0.1.18-macos-arm64.dmg) |
| 便携版 | arm64 | 0.1.18 | 55.9 MB | [PicView-0.1.18-macos-arm64.zip](https://github.com/obaby/picview/releases/download/v0.1.18/PicView-0.1.18-macos-arm64.zip) |
| 安装包 | x64 | 0.1.15 | 54.7 MB | [PicView-0.1.15-windows-x64-setup.exe](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-windows-x64-setup.exe) |
| 便携版 | x64 | 0.1.15 | 55.1 MB | [PicView-0.1.15-windows-x64.zip](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-windows-x64.zip) |
| 安装包 | x64 | 0.1.15 | 58.3 MB | [PicView-0.1.15-linux-x64.deb](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-linux-x64.deb) |
| 便携版 | x64 | 0.1.15 | 73.2 MB | [PicView-0.1.15-linux-x64.tar.gz](https://github.com/obaby/picview/releases/download/v0.1.15/PicView-0.1.15-linux-x64.tar.gz) |

校验值在 [latest.json](packages/latest.json) 的 `sha256` 字段。
