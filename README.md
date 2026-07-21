# ascii-portrait

Turn a photo into a self-typing, monochrome ASCII portrait SVG that animates inside a GitHub profile README. No JavaScript, no third-party services — all the motion lives in the SVG's SMIL animations, which GitHub renders natively.

This is what powers the portrait on [my profile](https://github.com/gmazaratti).

## Usage

```bash
pip install pillow numpy opencv-python-headless rembg onnxruntime
python make_ascii_svg.py photo.jpg ascii.svg
```

The first run downloads a ~176 MB background-removal model (one time only).

## Pipeline

1. **Background removal** (`rembg`) — everything outside the subject maps to blank space
2. **CLAHE** — local contrast so the face gets real highlights and shadows
3. **Brightness → character ramp** — ` .`:-=+*cs#%@`, monochrome on purpose
4. **SMIL typing animation** — each row wipes in behind a cursor, top to bottom, prints once and stops

## Input photo tips

ASCII draws with shadow, not detail. Side lighting, a plain background, and a tight crop (chin to just above the hair) matter more than any parameter. Pre-crop so the face fills the frame.

## Tuning

| Symptom | Fix |
| --- | --- |
| Wall of `@` and `%` | Background not removed, or raise `GAMMA` |
| Washed out, barely any characters | Lower `GAMMA`, or raise `CLAHE_CLIP` |
| Noisy, speckled skin | Lower `CLAHE_CLIP`, stronger bilateral filter |
| Silhouette only, face unreadable | Crop tighter or raise `COLS` |
