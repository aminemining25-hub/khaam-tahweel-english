# Khaam-Tahweel English + Kokoro TTS on GitHub Actions

This repository contains a GitHub Actions workflow that generates 2D animated videos with **English voiceover using Kokoro TTS (free, local, no API keys needed)**.

## Quick Start

### Option 1: Trigger via GitHub CLI (recommended)

```bash
# Trigger with default traffic light plan
gh workflow run film-english-kokoro.yml -R YOUR_USERNAME/khaam-tahweel-english

# Trigger with custom plan content
gh workflow run film-english-kokoro.yml -R YOUR_USERNAME/khaam-tahweel-english \
  -f plan_content='{"title":"My Video","stages":[{"say":"Hello world"}]}'

# Trigger with a plan file in the repo
gh workflow run film-english-kokoro.yml -R YOUR_USERNAME/khaam-tahweel-english \
  -f plan_file=plans/my-plan.json

# Use a different Kokoro voice
gh workflow run film-english-kokoro.yml -R YOUR_USERNAME/khaam-tahweel-english \
  -f kokoro_voice=am_adam

# Generate silent video (no voiceover)
gh workflow run film-english-kokoro.yml -R YOUR_USERNAME/khaam-tahweel-english \
  -f generate_voice=false
```

### Option 2: Trigger via GitHub Web UI

1. Go to your repo → Actions → "Film English (Kokoro TTS)"
2. Click "Run workflow"
3. Fill in the inputs and click "Run workflow"

## Available Kokoro Voices

| Voice | Gender | Accent | Description |
|-------|--------|--------|-------------|
| `af_heart` | Female | US | Warm, natural (default) |
| `af_bella` | Female | US | Clear, professional |
| `af_nicole` | Female | US | Friendly, conversational |
| `af_sarah` | Female | US | Calm, measured |
| `am_adam` | Male | US | Deep, authoritative |
| `am_michael` | Male | US | Natural, conversational |
| `bf_emma` | Female | UK | British, elegant |
| `bf_isabella` | Female | UK | British, warm |
| `bm_george` | Male | UK | British, distinguished |
| `bm_lewis` | Male | UK | British, friendly |

## Plan Format

The plan JSON follows the khaam-tahweel format. Key fields:

```json
{
  "title": "Video Title",
  "dialect": "en-US",
  "length": "short",
  "voice": "designed",
  "music": false,
  "hook": [[{"t": "Hook line 1"}], [{"t": "Hook line 2"}]],
  "places": [{"id": "road", "place": "street"}],
  "parts": {
    "pole": {"kind": "pipe", "x": 0, "y": 0, "path": [[0,0],[0,-460]], "r": 16, "mat": "dark", "z": 2},
    "lantern": {"kind": "light", "x": 0, "y": -460, "w": 92, "color": "yellow", "z": 5, "state": {"on": 1}}
    // ... more parts
  },
  "stages": [
    {
      "name": "Stage Name",
      "place": "road",
      "say": "Narration text for this stage. This will be spoken by Kokoro TTS.",
      "frame0": {"ids": ["pole", "lantern"], "pad": 1.1},
      "events": [
        {"at": 0, "part": "lantern", "set": {"on": 1}, "dur": 0, "sound": null, "noCam": true},
        {"word": "key word", "part": "part_name", "set": {"on": 0.5}, "dur": 1, "sound": "click"}
      ]
    }
  ]
}
```

## How It Works

1. **Plan Preparation**: The workflow reads your plan JSON (from file or direct input)
2. **Kokoro TTS Setup**: Installs Python, creates venv, installs `kokoro-onnx`, downloads model
3. **Voice Generation**: Extracts all `say` texts from stages, concatenates them, generates audio + word timings
4. **Video Rendering**: Runs `build.mjs` which uses HyperFrames (Chromium) to render animation frames
5. **Audio Sync**: The build system aligns animation events with word timings from `words.json`
6. **Final Output**: Produces 1080×1920 MP4 video with voiceover at -14 LUFS

## Output Artifacts

- **film-english-kokoro**: The final video (`جاهز/<title>/<title>.mp4`), board images, cover, report
- **kokoro-voice-files**: Generated voice audio (`.wav`) and word timings (`.json`)

## Example Plans

See `plans/traffic-light.json` for a complete example (How a Lantern Becomes a Traffic Light).

## Customizing

### Add Your Own Plans

1. Create a JSON file in `plans/` directory
2. Commit and push to your repo
3. Trigger workflow with `-f plan_file=plans/your-plan.json`

### Modify Voice Generation

Edit the Python script in the workflow's "Generate voiceover with Kokoro TTS" step to:
- Adjust speaking speed (`speed` parameter)
- Add pauses between stages
- Use different voices for different stages
- Add SSML-style emphasis

## Requirements

- GitHub repository with Actions enabled
- No secrets or API keys needed (Kokoro runs locally on the runner)
- ~3-5 minutes per video on GitHub Actions runners

## Troubleshooting

**Voice generation fails**: Check the "Generate voiceover with Kokoro TTS" step logs. Common issues:
- Model download failed (network issues)
- Voice name typo (check available voices above)
- Text too long (Kokoro has limits, split into multiple stages)

**Video rendering fails**: Check "Run build (film)" step. Common issues:
- Plan format errors (validate JSON)
- Missing parts referenced in stages
- Chromium/ffmpeg issues (usually auto-fixed by install steps)

**Workflow not showing**: Ensure the workflow file is in `.github/workflows/` and the repo has Actions enabled.

## Credits

- [khaam-tahweel](https://github.com/aminemining25-hub/khaam-tahweel-actions) - Original 2D animation engine
- [Kokoro TTS](https://github.com/hexgrad/kokoro) - Local TTS model
- [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) - ONNX runtime for Kokoro
- [HyperFrames](https://github.com/hyperframes/hyperframes) - Browser-based rendering