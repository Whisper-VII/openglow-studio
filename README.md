# OpenGlow Studio

[简体中文](README_Chinese.md)

Generate images, edit selected areas, and create control maps in Codex. Powered by the built-in ImageGen, with no separate OpenAI API key required.

[Download](https://github.com/Whisper-VII/openglow-studio/releases) · [Report an issue](https://github.com/Whisper-VII/openglow-studio/issues)

## Installation

Supports Windows x64 and Apple Silicon Macs. In the Codex desktop app on your computer, open the project you want to use for your images, start a new chat, and send this message.

```text
Please install OpenGlow Studio for me. Read INSTALL.md in https://github.com/Whisper-VII/openglow-studio, choose the version for this computer, complete the installation, and check the result. Let me know if I need to do anything.
```

After installation, restart Codex if prompted. Start a new chat in your working project, open **OpenGlow Studio**, and click **Enter Studio**. Image generation requires an internet connection, ImageGen access, and available quota.

[Installation and update instructions](INSTALL.md)

## Usage

| Mode | Workflow |
| --- | --- |
| **Generate** | Enter a prompt, optionally add reference images, choose an aspect ratio, and generate. |
| **Inpaint** | Upload an image, paint a Mask, enter your editing instructions, and choose the edge blending level. |
| **ControlNet** | Upload an image and select Canny, Depth, OpenPose, or 3D Previs to generate a control map. |

- **Aspect ratio**: Width / Height set the aspect ratio. Final pixel dimensions depend on the generated result.
- **Canvas**: Use the mouse wheel to zoom and Fit to show the entire image. In Generate and Inpaint, hold Space while dragging to pan. In ControlNet, drag directly.
- **History**: Click a History thumbnail to preview a result. Reuse Inputs restores its inputs without starting generation.

## Saving and privacy

Completed images are saved automatically to `.openglow-studio/outputs/` in the current project. **Download** saves a separate copy. Canceling the save dialog does not affect the internally saved image.

OpenGlow Studio stores imported images, submitted prompts and settings, and job and history records in the current project’s `.openglow-studio/` folder. Back up the whole folder and exclude it before making your project public. Your project data stays in place when you uninstall the plugin.

When you start generation, Codex’s ImageGen service may process the prompt, settings, and images needed for that task, such as reference images or a source image. Inpaint also uses the final mask you draw. Codex retains chats and logs according to its applicable data policies.

## License

Developed by **Whisper's**. Licensed under the [MIT License](LICENSE). Third-party and Node.js licenses are included. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
