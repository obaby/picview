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

当前登记的最新版本是 0.3.1。

## 更新说明

以下说明对应 0.3.1。

- **智能识别（新增）**：在本机识别人脸并自动聚成人物，可以命名、合并、分组，认错的人也能忽略
- **物品、服装、场景（新增）**：各自独立开关，识别结果变成标签，图库里可以按标签浏览照片
- **模型**：首次使用时在应用内下载，也可以离线手动安装；识别结果只留在本机，照片不上传
- **私密文件夹（新增）**：在目录或缩略图上右键「设为私密文件夹」，加密码后即可把整组照片藏起来
- 锁定后这些照片从目录树、搜索、人物和标签里一起消失，托盘和导出也不显示；解锁后缩略图、评分和识别结果都还在
- 私密只做软件内的显示隔离，不移动也不加密文件；密码由你保管，忘记后用安装包自带的「清空私密文件夹」工具重置（需二次确认，只清密码与私密标记，不删照片）
- 底部状态栏分段显示扫描、人物、物品、场景的进度，识别进度固定在右侧，不再互相覆盖
- 缩略图右键可旋转 90°、在文件管理器中定位、重置人物头像；目录右键可刷新缩略图、定位目录、移出图库
- 点搜索框即回到「全部照片」，不会停在人物或标签视图
- 识别在后台进行，扫描期间关窗口、退出都更跟手
- 修复 HEIC（含改名成 .jpg）、webp、tiff 照片识别失败
- 修复 WebP、TIFF、AVIF 照片在缩略图条和图库里只剩灰块：Qt 没带对应解码插件时改用 libvips 生成缩略图
- 修复关到托盘时点关闭没反应、退出后进程残留
- 外接盘暂时离线时不再丢掉已有人脸和标签，插回后点「补扫缺失」即可重试
- 模型没装好时开关保持关闭，不会再出现「已启用但没有模型」的状态

## 当前文件

| 类型 | 架构 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| 安装包 | arm64 | 0.1.18 | 54.7 MB | [PicView-0.1.18-macos-arm64.dmg](https://github.com/obaby/picview/releases/download/v0.1.18/PicView-0.1.18-macos-arm64.dmg) |
| 便携版 | arm64 | 0.1.18 | 55.9 MB | [PicView-0.1.18-macos-arm64.zip](https://github.com/obaby/picview/releases/download/v0.1.18/PicView-0.1.18-macos-arm64.zip) |
| 安装包 | x64 | 0.3.1 | 74.9 MB | [PicView-0.3.1-windows-x64-setup.exe](https://github.com/obaby/picview/releases/download/v0.3.1/PicView-0.3.1-windows-x64-setup.exe) |
| 便携版 | x64 | 0.3.1 | 73.0 MB | [PicView-0.3.1-windows-x64.zip](https://github.com/obaby/picview/releases/download/v0.3.1/PicView-0.3.1-windows-x64.zip) |
| 安装包 | x64 | 0.1.18 | 58.4 MB | [PicView-0.1.18-linux-x64.deb](https://github.com/obaby/picview/releases/download/v0.1.18/PicView-0.1.18-linux-x64.deb) |
| 便携版 | x64 | 0.1.18 | 73.3 MB | [PicView-0.1.18-linux-x64.tar.gz](https://github.com/obaby/picview/releases/download/v0.1.18/PicView-0.1.18-linux-x64.tar.gz) |

校验值在 [latest.json](packages/latest.json) 的 `sha256` 字段。
