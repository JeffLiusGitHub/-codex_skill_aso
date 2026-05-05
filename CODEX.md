# CODEX.md

This repository is a Codex skill for App Store screenshot and ASO cover generation.

## Structure

- `SKILL.md`: Codex skill instructions.
- `scripts/compose.py`: Pillow compositor that renders a `1290x2796` App Store screenshot with headline, device frame, and app screenshot.
- `scripts/generate_frame.py`: Regenerates `assets/device_frame.png`.
- `scripts/showcase.py`: Creates a side-by-side preview image.
- `assets/device_frame.png`: iPhone device frame used by `compose.py`.

## Local Commands

```bash
python3 scripts/compose.py \
  --bg "#0B6B5E" \
  --verb "SCORE" \
  --desc "ON WATCH. REVIEW ON IPHONE." \
  --screenshot ../AppStoreConnectScreenshots/raw/iphone/live_scoreboard.png \
  --output /tmp/aso-test.png
```

```bash
python3 scripts/generate_frame.py
```

```bash
python3 scripts/showcase.py \
  --screenshots /tmp/aso-test.png \
  --output /tmp/aso-showcase.png
```

## Notes

- Requires Pillow.
- Keep generated app-specific screenshots in the target app project, not in this skill folder.
- Preserve the original MIT license.
