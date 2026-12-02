# OpenGlow Studio

[English](README.md)

在 Codex 中生成图像、编辑局部内容并制作控制图。使用内建 ImageGen，无需额外提供 OpenAI API Key。

[下载](https://github.com/Whisper-VII/openglow-studio/releases) · [问题反馈](https://github.com/Whisper-VII/openglow-studio/issues)

## 安装

支持 Windows x64 和 Apple 芯片 Mac。请在本机桌面版 Codex 中打开准备用来作图的项目，新建聊天，发送下面这句话。

```text
请帮我安装 OpenGlow Studio。请读取 https://github.com/Whisper-VII/openglow-studio 仓库中的 INSTALL_Chinese.md，选择适合这台电脑的版本，完成安装并检查结果。需要我操作时请告诉我。
```

安装成功后，如有提示，请重新打开 Codex。在工作项目中新建聊天，打开 **OpenGlow Studio**，点击 **Enter Studio** 即可开始。生成图片需要联网，并有可用的 ImageGen 权限和额度。

[查看安装与更新说明](INSTALL_Chinese.md)

## 使用

| 模式 | 操作 |
| --- | --- |
| **Generate** | 输入提示词，按需添加参考图，选择比例后生成。 |
| **Inpaint** | 上传图片，绘制 Mask，输入修改要求并选择边缘融合。 |
| **ControlNet** | 上传图片，选择 Canny、Depth、OpenPose 或 3D Previs，生成控制图。 |

- **比例**：Width／Height 设置宽高比例，最终像素尺寸以生成结果为准。
- **画布**：滚轮缩放，Fit 恢复完整显示。Generate／Inpaint 按住空格拖动，ControlNet 直接拖动。
- **历史**：点击 History 缩略图预览；Reuse Inputs 恢复输入，不自动生成。

## 保存与隐私

成品自动保存到当前项目的 `.openglow-studio/outputs/`。**Download** 另存副本，取消另存不影响内部成品。

已导入的图片、已提交的提示词与设置，以及任务和历史记录，保存在当前项目的 `.openglow-studio/` 目录中。备份时请保留整个目录。公开项目时请将它排除。卸载插件后，项目数据仍会保留。

点击生成后，Codex 的 ImageGen 服务可能会处理这次任务的提示词、设置和所需图片，例如参考图或原图。局部编辑（Inpaint）还会使用你画好的蒙版。Codex 的聊天和日志按其适用的数据政策保留。

## 许可

由 **Whisper's** 开发，采用 [MIT License](LICENSE)。第三方及 Node.js 许可随包提供，见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
