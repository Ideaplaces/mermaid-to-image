# mermaid-to-image

CLI tool to render Mermaid diagrams from Markdown files to PNG images using Playwright.

Designed for AI assistants (Claude Code, etc.) that need to visually verify their own Mermaid diagram output. Render, screenshot, read the image, iterate.

## Install

```bash
# Clone
git clone https://github.com/Ideaplaces/mermaid-to-image.git ~/mermaid-to-image

# Ensure playwright is installed
pip install playwright && playwright install chromium
```

No other dependencies. Uses CDN-hosted Mermaid JS.

## Usage

```bash
# Render all diagrams from a markdown file to a directory
~/mermaid-to-image/mermaid-to-image docs/diagrams.md /tmp/diagrams/

# Render a specific diagram by index
~/mermaid-to-image/mermaid-to-image --index 3 docs/diagrams.md /tmp/diagram-3.png

# Render inline Mermaid code
~/mermaid-to-image/mermaid-to-image --code "graph TD; A-->B-->C" /tmp/simple.png

# List all diagrams in a file without rendering
~/mermaid-to-image/mermaid-to-image --extract docs/diagrams.md

# Customize
~/mermaid-to-image/mermaid-to-image --width 1800 --theme forest --bg '#f5f5f5' input.md output/
```

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `--width <px>` | 1400 | Viewport width |
| `--theme <name>` | default | Mermaid theme: default, dark, forest, neutral |
| `--bg <color>` | white | Background color |
| `--wait <ms>` | 3000 | Wait for Mermaid to render |
| `--code <mermaid>` | | Inline Mermaid code |
| `--extract` | | List diagrams without rendering |
| `--index <n>` | all | Render only the nth diagram (1-based) |

## How It Works

1. Extracts ```` ```mermaid ```` blocks from Markdown files
2. Wraps each in an HTML page with Mermaid JS from CDN
3. Uses Playwright to open the page in headless Chromium
4. Takes a full-page screenshot
5. Outputs PNG files

## AI Self-Verification Pattern

When writing Mermaid diagrams programmatically:

```
1. Write the diagram to a .md file
2. Run: mermaid-to-image --index N file.md /tmp/verify.png
3. Read /tmp/verify.png to visually inspect
4. If not readable, fix the Mermaid code and repeat
```
