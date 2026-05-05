# ASO App Store Screenshots for Codex

This is a Codex skill for ASO screenshot generation.

Inspired by https://github.com/adamlyttleapps/claude-skill-aso-appstore-screenshots.

It helps create App Store promotional screenshots and cover images by guiding Codex through:

1. ASO benefit discovery
2. screenshot assessment
3. benefit-to-screenshot pairing
4. deterministic local composition with Pillow
5. optional image enhancement when an image editing tool is available
6. showcase preview generation

## Skill Layout

```text
aso-appstore-screenshots/
├── SKILL.md
├── scripts/
│   ├── compose.py
│   ├── generate_frame.py
│   └── showcase.py
└── assets/
    └── device_frame.png
```

## Install for Codex

Copy or symlink this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R claude-skill-aso-appstore-screenshots ~/.codex/skills/aso-appstore-screenshots
```

Restart Codex after installing.

## Requirements

```bash
pip install Pillow
```

The scripts prefer SF Pro Display on macOS, but fall back to system fonts when SF Pro is not installed.

## Compose One Screenshot

From your app project:

```bash
python3 path/to/aso-appstore-screenshots/scripts/compose.py \
  --bg "#0B6B5E" \
  --verb "SCORE" \
  --desc "ON WATCH. REVIEW ON IPHONE." \
  --screenshot AppStoreConnectScreenshots/raw/iphone/live_scoreboard.png \
  --output screenshots/01-score-on-watch/scaffold.png
```

The output is a `1290x2796` PNG suitable for iPhone 6.7-inch App Store screenshots.

## Generate Showcase

```bash
python3 path/to/aso-appstore-screenshots/scripts/showcase.py \
  --screenshots screenshots/final/01-score-on-watch.png screenshots/final/02-understand-match.png \
  --output screenshots/showcase.png
```

## State File

For resumable work in a project, keep progress in:

```text
screenshots/aso-state.md
```

Track confirmed headlines, screenshot ratings, pairings, brand color, and output paths there.

## License

MIT.

Inspired by https://github.com/adamlyttleapps/claude-skill-aso-appstore-screenshots.
