# VideoQC · 视频质检工具

交片前，批量找出时长、分辨率、码率、帧率或画幅不符合要求的视频。Windows x64 本地运行，无需账号，默认不移动原视频。

**[下载 Windows 便携版](https://github.com/smdqymz123/VideoQC/releases/latest/download/VideoQC-v1.0.0-win-x64.zip)** · [发行记录](https://github.com/smdqymz123/VideoQC/releases) · [反馈问题](https://github.com/smdqymz123/VideoQC/issues)

## 第一次使用

1. 下载上方 ZIP，完整解压到本地文件夹，保留 VideoQC.exe 旁的 _internal。无需单独安装 Python 或 FFmpeg。GitHub 的 Source code 压缩包不含程序。
2. 打开 VideoQC.exe，选择待检文件夹。建议先用几份副本试跑，确保上一级目录可写。
3. 调整规则，点「开始质检」。例如只收竖屏素材时，画幅选择「仅竖屏 9:16」。结果表会列出每个文件未通过的具体原因。

| 默认规则 | 判定方式 |
|---|---|
| 时长 | 10 至 600 秒，含边界 |
| 分辨率 | 短边至少 1080 像素 |
| 视频平均码率 | 至少 8 Mbps，不含音频 |
| 平均帧率 | 至少 24 fps，23.976 不算 24 |
| 画幅 | 严格 16:9 或 9:16，可改为不限 |

## 检查后如何整理？

默认只生成 JSONL 清单，位置在待检文件夹的上一级。勾选「检查后自动分类移动」后可选目标位置，留空仍用上一级。目标不能放在待检目录内。确认后逐个处理，清单也写到目标位置。

- **合格**：留在原处。
- **不符合**：参数未达标，不代表损坏。
- **损坏**：检测到容器或解码错误，建议人工复核。
- **无法检测**：例如读取失败、超时、无法确定帧率，不能直接判为坏片。

分类移动保留子目录，遇到重名自动编号。停止不会撤销已完成的移动。需要恢复时，查看清单中“已移动”的记录，将 target 移回 source，先确认原路径没有同名文件。重要素材请备份，检测时不要同时修改文件。

## 常见问题

**快速检测能找到所有坏帧吗？** 不能。快速检测主要核对媒体参数。勾选完整解码可查更多错误，但耗时更长，也不等同于检查黑屏、静帧或内容质量。

**Windows 提示发布者未知？** 本版未做代码签名。请核对来源和发行页 SHA256；如有疑虑，请勿运行。无需关闭系统防护。

**怎样反馈？** 在 Issues 写明 Windows 版本、视频格式、检测参数、预期和实际结果。请勿上传私人视频、完整本地路径或未经脱敏的清单。

本仓库用于免费分发 Windows 程序和使用说明，不含应用源码。第三方组件见 [NOTICE](NOTICE.md)。

## English

VideoQC checks batches of local videos on Windows x64 against duration, short-side resolution, video bitrate, average frame rate and display aspect ratio. The interface is in Chinese. Extract the entire release ZIP and run VideoQC.exe. Keep _internal beside it.

By default, videos stay in place and a JSONL report is written to the parent folder. Full decoding is optional. Moving is opt-in and occurs file by file; stopping does not undo completed moves. Test with copies first. This unsigned binary release is free to use; application source is not included.
