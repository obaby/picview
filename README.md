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

当前登记的最新版本是 0.1.5。

## 更新说明

以下说明对应 0.1.5。

- 基本工具改为图标：裁剪、清除裁剪、向左旋转、向右旋转、水平翻转
- 可以一键切换黑白。红、绿、蓝可以单独调整，范围大约 −100 到 100
- 查看画面右下角按住「对比」显示原图，松开回到调整后的画面
- 再次打开已调整的照片时，右侧滑杆和开关回到上次保存的数值

## 当前文件

| 类型 | 架构 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| 安装包 | arm64 | 0.1.5 | 54.4 MB | [PicView-0.1.5-macos-arm64.dmg](https://github.com/obaby/picview/releases/download/v0.1.5/PicView-0.1.5-macos-arm64.dmg) |
| 便携版 | arm64 | 0.1.5 | 55.5 MB | [PicView-0.1.5-macos-arm64.zip](https://github.com/obaby/picview/releases/download/v0.1.5/PicView-0.1.5-macos-arm64.zip) |

校验值在 [latest.json](packages/latest.json) 的 `sha256` 字段。
