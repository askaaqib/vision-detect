# Vision Detect

Find objects in a photo with boxes and confidence scores. The photo stays on your device.

**Live demo:** https://hafiz-aqib-akhtar.netlify.app/ai/vision-detect/

![Cover](cover.png)

![Screenshot](screenshot.png)

**Model:** Xenova/yolos-tiny (object detection)

A personal project built with AI-assisted development. Everything runs in the browser: no server and no API key.
The first visit downloads the model from Hugging Face, then the browser caches it. Pretrained models are used as they are; none were trained for this project.

## Run locally

```bash
python -m http.server 8000   # then open http://localhost:8000
```

