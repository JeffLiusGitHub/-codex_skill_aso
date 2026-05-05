---
name: aso-appstore-screenshots
description: Generate App Store promotional screenshots and cover images for iOS apps by analyzing the app, selecting ASO benefit headlines, pairing screenshots, and composing App Store-ready images with local scripts.
---

# ASO App Store Screenshots

Use this skill when the user wants App Store screenshots, App Store cover images, ASO creatives, iPhone promotional screenshots, screenshot headlines, or a conversion-focused screenshot set for an iOS app.

## Workflow

1. **Recall local state**
   - Look for `screenshots/aso-state.md` in the target app project.
   - If it exists, summarize saved benefits, pairings, brand color, and generated outputs.
   - If it does not exist, continue with benefit discovery.

2. **Discover benefits**
   - Inspect the app codebase, marketing copy, screenshots, app metadata, and subscription files.
   - Identify the target user, the top download reason, and the transformation the app delivers.
   - Draft 3-5 short App Store screenshot headlines.
   - Prefer direct benefit headlines over technical descriptions.
   - For two-line ASO layouts, split each headline into:
     - `verb`: one strong action word or short action phrase
     - `desc`: the benefit descriptor

3. **Assess screenshots**
   - Use real simulator or app screenshots.
   - Rate each as `Great`, `Usable`, or `Retake`.
   - Reject empty states, debug UI, sparse screens, inconsistent appearance, or screens that cannot be understood at thumbnail size.
   - Pair each confirmed benefit with the most relevant screenshot.

4. **Compose local scaffolds**
   - Use `scripts/compose.py` for deterministic App Store-ready PNG output.
   - Default output size is `1290x2796` for iPhone 6.7-inch portrait.
   - Put outputs under the app project, usually:

```text
screenshots/
  01-benefit-slug/
    scaffold.png
  final/
    01-benefit-slug.png
  showcase.png
  aso-state.md
```

Example:

```bash
python3 path/to/skill/scripts/compose.py \
  --bg "#0B6B5E" \
  --verb "SCORE" \
  --desc "ON WATCH. REVIEW ON IPHONE." \
  --screenshot AppStoreConnectScreenshots/raw/iphone/live_scoreboard.png \
  --output screenshots/01-score-on-watch/scaffold.png
```

5. **Enhance only when available**
   - If an image editing tool is available and the user wants a more polished creative, use the scaffold as the source image.
   - Preserve the headline wording, app screenshot content, App Store dimensions, and brand color.
   - Do not invent UI that is not in the app.
   - If no image editing tool is available, deliver the deterministic scaffold as the production-safe output.

6. **Create showcase**
   - Use `scripts/showcase.py` to make a side-by-side preview after final images are selected.

Example:

```bash
python3 path/to/skill/scripts/showcase.py \
  --screenshots screenshots/final/01-score-on-watch.png screenshots/final/02-understand-match.png \
  --output screenshots/showcase.png
```

7. **Save state**
   - Create or update `screenshots/aso-state.md` with:
     - app name and bundle id if known
     - target user
     - top download reason
     - transformation
     - confirmed headlines
     - screenshot assessments
     - confirmed pairings
     - brand color
     - generated output paths

## Script Notes

- Requires Pillow.
- `scripts/compose.py` uses `assets/device_frame.png`.
- If the frame asset is missing or needs regeneration, run `scripts/generate_frame.py`.
- On macOS, SF Pro Display is preferred, but scripts fall back to system fonts when SF Pro is unavailable.

## ASO Guidance

- First screenshot should usually answer the main download reason.
- Keep headlines short enough to read in App Store thumbnails.
- Use a consistent background color and typography across the whole set.
- Prefer actual product screens over abstract marketing visuals.
- For Apple Watch companion apps, the first screenshot should clearly show the watch-to-phone workflow when that is the main value.
