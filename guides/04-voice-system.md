# Voice System — Local Voice Cloning

Give your Claude a voice. No API costs. Runs entirely on your Mac.

## Stack

- **Chatterbox TTS** — Voice cloning model (MIT licensed)
- **MLX-Whisper** — Speech-to-text for transcribing voice messages
- **FFmpeg** — Audio conversion (WAV to OGG for Telegram)

## Step 1: Install Dependencies

```bash
# Chatterbox TTS
pip3 install chatterbox-tts --break-system-packages

# MLX-Whisper (for transcription)
pip3 install mlx-whisper --break-system-packages

# FFmpeg (for audio conversion)
brew install ffmpeg

# Soundfile (for WAV output)
pip3 install soundfile --break-system-packages
```

## Step 2: Create Voice Reference Library

Record or generate 15 voice samples covering different emotions/contexts. Each sample should be 5-15 seconds of clear speech.

Suggested samples:
1. `01_neutral_info.mp3` — Calm, informational tone
2. `02_dry_wit.mp3` — Slightly amused, deadpan
3. `03_confident.mp3` — Strong, assertive
4. `04_warm_casual.mp3` — Friendly, approachable
5. `05_analytical.mp3` — Thoughtful, measured
6. `06_coaching.mp3` — Encouraging, supportive
7. `07_direct_short.mp3` — Brief, no-nonsense
8. `08_thoughtful.mp3` — Reflective, contemplative
9. `09_sarcastic_fond.mp3` — Playful sarcasm
10. `10_urgent.mp3` — Fast, high-energy
11. `11_explaining.mp3` — Patient, educational
12. `12_reassuring.mp3` — Calm, comforting
13. `13_questioning.mp3` — Curious, probing
14. `14_excited_contained.mp3` — Enthusiastic but controlled
15. `15_philosophical.mp3` — Deep, contemplative

Save to: `~/scripts/voice-library/`

## Step 3: Generate Voice Memos

```python
from chatterbox.tts import ChatterboxTTS
import soundfile as sf

# Load model (MPS = Apple GPU, CPU = fallback)
model = ChatterboxTTS.from_pretrained(device='mps')

# Generate with voice cloning
text = "Your message here."
wav = model.generate(
    text,
    audio_prompt_path='~/scripts/voice-library/03_confident.mp3',
    exaggeration=0.5  # 0.0-1.0, controls emotional intensity
)

# Save
sf.write('/tmp/output.wav', wav.squeeze().numpy(), 24000)
```

## Step 4: Convert for Telegram

```bash
ffmpeg -y -i /tmp/output.wav -c:a libopus -b:a 96k /tmp/output.ogg
```

Then send via Telegram reply tool with `files: ["/tmp/output.ogg"]`.

## Step 5: Transcribe Incoming Voice Messages

```python
import mlx_whisper
result = mlx_whisper.transcribe(
    'path/to/voice.oga',
    path_or_hf_repo='mlx-community/whisper-large-v3-turbo'
)
print(result['text'])
```

## Performance Notes

- **Chatterbox on CPU**: ~30 seconds for 10 seconds of audio (slow)
- **Chatterbox on MPS**: ~20 seconds for 10 seconds (faster but still not real-time)
- **Tip**: Keep voice memos under 30 seconds of speech
- **Tip**: Pick the right reference sample for the context (warm for friendly, confident for updates)
- **Future**: Qwen3-TTS via mlx-audio is faster (~11s) but voice cloning quality isn't there yet

## Choosing Reference Audio

The reference sample controls the TONE of the output:
- Giving bad news? Use `08_thoughtful.mp3`
- Celebrating a win? Use `14_excited_contained.mp3`
- Quick status update? Use `07_direct_short.mp3`
- Roasting someone? Use `09_sarcastic_fond.mp3`

The `exaggeration` parameter (0.0-1.0) controls how much emotion shows:
- 0.3 = subtle, professional
- 0.5 = natural, balanced (default)
- 0.7 = expressive, animated
- 0.9 = dramatic (use sparingly)
