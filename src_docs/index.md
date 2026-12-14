[Vexy Lines for Mac & Windows](https://vexy.art/lines/) | [Download](https://www.vexy.art/lines/#buy) | [Buy](https://www.vexy.art/lines/#buy) | **Batch GUI** | [CLI/MCP](https://vexy.dev/vexy-lines-cli/) | [API](https://vexy.dev/vexy-lines-apy/) | [.lines format](https://vexy.dev/vexy-lines-py/)

# vexy-lines-run

Drop images in. Pick a style. Get vector art out.

![The Lines tab with nine .lines files loaded and a "Vexy Lines" lettering preview](images/lines-mode.png)

**vexy-lines-run** is a desktop batch GUI for [Vexy Lines](https://vexy.art) style transfer. Feed it images, `.lines` documents, or video. Choose an artistic style. Export as SVG, PNG, JPG, or MP4. Built on CustomTkinter, it runs on macOS, Windows, and Linux.

- [On Github](https://github.com/vexyart/vexy-lines-run)
- [On PyPI](https://pypi.org/project/vexy-lines-run/)

## Running Vexy Lines Run

### macOS

Open Terminal, paste, press Enter:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh && "$HOME/.local/bin/uvx" --python 3.12 vexy-lines-run@latest
```

### Windows

Open Command Prompt, paste, press Enter:

```bat
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex; $env:Path = \"$HOME\.local\bin;$HOME\AppData\Roaming\uv;$env:Path\"; uvx --python 3.12 vexy-lines-run@latest"
```

### From Python

```python
from vexy_lines_run import launch
launch()
```

## Three tabs, one workflow

| Tab        | Input                          | What happens                                                  |
| ---------- | ------------------------------ | ------------------------------------------------------------- |
| **Lines**  | `.lines` files                 | Extract embedded previews as PNG/JPG, copy files as LINES     |
| **Images** | PNG, JPG, WEBP, BMP, TIFF, GIF | Apply vector fill patterns through the MCP engine             |
| **Video**  | MP4, MOV, MKV, AVI, WEBM       | Style transfer frame-by-frame with optional audio passthrough |

Pick a primary style from any `.lines` file. Optionally pick an end style: the app interpolates between the two across the input sequence.

## What you get

- **Style picker** with live thumbnail previews
- **Style interpolation**: blend two styles across a batch or video
- **[AI Rename Layers & Fills](gui-guide.md#ai-rename-layers-fills)**: describe each [fill](https://help.vexy.art/lines/articles/fill-properties-1/) with a vision model and rewrite generic captions
- **Drag-and-drop** onto any panel
- **Background export** with live progress on the Export button
- **Output formats:** SVG, PNG, JPG (1x-4x upscale), MP4, LINES
- **Native menu bar** with full keyboard-equivalent access
- **Dark mode** via CustomTkinter

## Documentation

- [Installation](installation.md): quick start, platform notes, dependencies, dev setup
- [GUI Guide](gui-guide.md): what every button does, with screenshots and troubleshooting
- [GUI Technical Documentation](gui-tech.md): architecture, widget tree, threading, implementation details
- [Examples](examples.md): real workflows step by step, plus scripting recipes
- [API Reference](api-reference.md): Python API for App, processing, video, and widgets
- [Changelog](changelog.md): release history
