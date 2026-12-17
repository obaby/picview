# 图览（PicView）

图览是跨平台桌面看图工具，英文名 PicView。照片留在本机，查看不需要联网。

添加监视文件夹后，缩略图按目录分组，双击进入灯箱，可以缩放、平移和打分。裁剪、旋转、水平翻转和校正倾斜会写入原图，可以一步步撤销。色彩调整记在本机，只有导出才会写出一张新的 JPEG。

支持 Windows、macOS 和 Linux。界面可以跟随系统语言，也可以选简体中文或 English。

- 官网：<https://photoview.cn>
- 使用说明：<https://photoview.cn/guide.html>
- 常见问题：<https://photoview.cn/faq.html>
- 作者：obaby · <https://zhongxiaojie.cn>

## 相关工具：PicPress 轻压

需要批量压缩或转换图片时，可以用同作者的 [PicPress 轻压](https://picpress.cn)。它是跨平台桌面压缩工具，支持 JPG、PNG、WebP、AVIF，也能按目标体积压缩和调整尺寸；图片只在本机处理，不上传。

- 官网：<https://picpress.cn>

## 这个仓库里有什么

这个仓库只保存发版文件，源代码不在这里。

安装包和便携版在 [Releases](https://github.com/obaby/picview/releases)。各系统的下载地址写在 [packages](packages/README.md)。

| 系统 | 安装包 | 便携版 |
| --- | --- | --- |
| macOS | `.dmg`，拖到“应用程序” | `.zip`，解压后打开 PicView.app |
| Windows | 文件名以 `-setup.exe` 结尾 | `.zip`，解压后运行 PicView.exe |
| Linux | `.deb` | `.tar.gz`，解压后运行 PicView.sh |

当前登记的最新版本是 0.3.2。

## 更新说明

以下说明对应 0.3.2。

- 修复 macOS 简体中文系统下应用名称显示为 PicView 的问题：对齐 PicPress 的实现，提供 en.lproj、zh-Hans.lproj（UTF-16 BE）并在 Info.plist 中加入 CFBundleDisplayName、LSHasLocalizedDisplayName 和 CFBundleLocalizations，访达、聚焦、程序坞和菜单栏恢复显示「图览」
- Windows 安装包改为中英双语，按系统语言生成开始菜单/桌面快捷方式及「应用和功能」里的名称：中文系统显示「图览」，英文系统显示「PicView」；卸载时会清理两种语言名称的快捷方式
- Linux 桌面菜单补充 Name[zh] 等中文回退项，任意中文环境（不限于 zh_CN）都显示「图览」；联动的开机启动项同步补齐
- 修复切换界面语言后系统托盘提示文字未同步更新的问题
- 设置里新增「自动解析地理位置」开关，默认开启；关闭后打开或切换照片不再自动向天地图查询地名
- 关闭自动解析后，图片查看页的位置区域仍可点「解析位置 / 重新解析」手动解析当前照片
- 设置里新增「清空地理位置」，可一键删除所有已解析的地名并同步刷新图库与查看页，照片里的 GPS 坐标会保留，后续可重新解析
- 批量解析、单张手动解析与清空操作的状态会显示在底部状态栏，便于确认结果
- 图片查看页在「按住查看原图」按钮左侧新增「在文件管理器中定位文件」按钮，点击后在资源管理器 / 访达中选中当前照片
- 打印窗口新增「打印区域」选择：默认打印当前图片，也可以打印图片查看窗口内当前显示的局部（放大、平移后按窗口可见范围裁剪）
- 打印窗口新增「打印参数」选择：支持使用调整后的参数打印、打印原始图片，以及同时打印两种效果的对比打印
- 对比打印时右侧预览变为两页，可在预览底部翻页切换调整后图片与原始图片
- 修复下拉框悬停选项时上下边距跳动的问题

## 当前文件

| 类型 | 架构 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| 安装包 | arm64 | 0.3.2 | 83.1 MB | [PicView-0.3.2-macos-arm64.dmg](https://github.com/obaby/picview/releases/download/v0.3.2/PicView-0.3.2-macos-arm64.dmg) |
| 便携版 | arm64 | 0.3.2 | 84.2 MB | [PicView-0.3.2-macos-arm64.zip](https://github.com/obaby/picview/releases/download/v0.3.2/PicView-0.3.2-macos-arm64.zip) |
| 安装包 | x64 | 0.3.2 | 75.0 MB | [PicView-0.3.2-windows-x64-setup.exe](https://github.com/obaby/picview/releases/download/v0.3.2/PicView-0.3.2-windows-x64-setup.exe) |
| 便携版 | x64 | 0.3.2 | 73.0 MB | [PicView-0.3.2-windows-x64.zip](https://github.com/obaby/picview/releases/download/v0.3.2/PicView-0.3.2-windows-x64.zip) |
| 安装包 | x64 | 0.3.2 | 78.9 MB | [PicView-0.3.2-linux-x64.deb](https://github.com/obaby/picview/releases/download/v0.3.2/PicView-0.3.2-linux-x64.deb) |
| 便携版 | x64 | 0.3.2 | 95.8 MB | [PicView-0.3.2-linux-x64.tar.gz](https://github.com/obaby/picview/releases/download/v0.3.2/PicView-0.3.2-linux-x64.tar.gz) |

校验值在 [latest.json](packages/latest.json) 的 `sha256` 字段。
