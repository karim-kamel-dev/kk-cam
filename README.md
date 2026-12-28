# kk-cam

A phone camera that aims for a digital-camera look instead of a phone look:
softer micro-detail, gentler highlight roll-off, warmer skin, fine grain.

**Open it:** https://karim-kamel-dev.github.io/kk-cam/

## What it does

- Live preview with the whole grade applied, so what you see is what gets saved.
- Four presets: Digital, Portrait, Cinema, Flat (a neutral base for grading later).
- Controls for exposure, temperature, tint, highlights, shadows, contrast,
  saturation, skin, colour grade, sharpness, clarity, grain, glow and vignette.
- Hold the preview to compare it with the untouched camera frame.
- Tap the preview to focus on that point, where the browser supports it.
- Saves a JPEG (`DSC_0001.jpg`). It uses the camera's own still photo through
  `ImageCapture.takePhoto()` when the browser exposes it, and falls back to the
  video frame otherwise.

Everything runs in the page: no server, no uploads, no external libraries, and the
Arabic font is embedded in the file.

## How the grade works

The camera frame goes in untouched and the chain runs in one WebGL pass: white
balance, exposure and a tone curve baked into a 1024-entry LUT, then saturation
with skin protection, split toning, halation, vignette and film-weighted grain.
Sharpening is an unsharp mask with a wide "clarity" pass, not the phone's edge
crunch.

## Limits

- Dynamic range and optical depth of field come from the sensor and the lens, not
  from code.
- A browser gives no RAW/DNG and, on most devices, no manual ISO or shutter. That
  needs an Android app with CameraX/Camera2.
- The phone's own processing happens before the frames reach the page, so detail
  it already removed cannot be brought back.
- Camera access needs https or localhost. Opening the file straight from storage
  may not get the permission.

MIT licensed.
