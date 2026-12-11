# 编译依赖

各系统编译 / 打包需要的第三方预编译库，来自 [Releases](https://github.com/obaby/picview/releases/tag/ai-deps-v1.17.3)。这个仓库不保存源代码。

当前版本：`1.17.3`（ONNX Runtime，MIT 许可证）

| 系统 | 架构 | 文件 | 大小 | 下载 |
| --- | --- | --- | --- | --- |
| macOS | arm64 | `onnxruntime-1.17.3-macos-arm64.tgz` | 6.9 MB | [下载](https://github.com/obaby/picview/releases/download/ai-deps-v1.17.3/onnxruntime-1.17.3-macos-arm64.tgz) |
| macOS | x64 | `onnxruntime-1.17.3-macos-x64.tgz` | 7.9 MB | [下载](https://github.com/obaby/picview/releases/download/ai-deps-v1.17.3/onnxruntime-1.17.3-macos-x64.tgz) |
| Windows | arm64 | `onnxruntime-1.17.3-windows-arm64.zip` | 57.9 MB | [下载](https://github.com/obaby/picview/releases/download/ai-deps-v1.17.3/onnxruntime-1.17.3-windows-arm64.zip) |
| Windows | x64 | `onnxruntime-1.17.3-windows-x64.zip` | 59.2 MB | [下载](https://github.com/obaby/picview/releases/download/ai-deps-v1.17.3/onnxruntime-1.17.3-windows-x64.zip) |
| Linux | arm64 | `onnxruntime-1.17.3-linux-arm64.tgz` | 4.7 MB | [下载](https://github.com/obaby/picview/releases/download/ai-deps-v1.17.3/onnxruntime-1.17.3-linux-arm64.tgz) |
| Linux | x64 | `onnxruntime-1.17.3-linux-x64.tgz` | 5.5 MB | [下载](https://github.com/obaby/picview/releases/download/ai-deps-v1.17.3/onnxruntime-1.17.3-linux-x64.tgz) |

校验值和上游地址见 [onnxruntime.json](onnxruntime.json)。

`scripts/fetch_ai_deps.sh` 会自动按当前系统 / 架构取对应归档，无需手动下载。
