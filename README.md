<p align="center">
  <img src="assets/brand/phonlet-ai-wake-cover.svg" alt="Phonlet Wake: custom wake word detection" width="960">
</p>

# Phonlet Wake: your own wake word, in 1 MB

Type a wake word like "hey nova" and your app, website or gadget starts listening for it. Like
"Alexa" or "Hey Siri", but with your words, on your device.

**No training. No voice samples. No cloud. No account.**

Works live on streaming audio, and on finished recordings too.

### [▶ Try it in your browser](https://phonletai.com/#lab)

Type a wake word, press start and say it. Nothing to install.

![Phonlet Wake listening for custom wake words in the browser](docs/images/browser-demo.png)

## What you can build

| | |
| --- | --- |
| **Your own voice assistant** | Say "hey jarvis" and your AI starts listening. No button, no Alexa. |
| **A smart home that stays home** | A small ESP32-S3 board hears "hey nova" and turns on the lights, without the internet. |
| **Hands-free apps** | Cooking, workouts, the workshop: start by voice when your hands are full or dirty. |
| **Voice on a website** | Visitors talk to your page, and the listening happens in their own browser tab. |
| **Robots and toys** | A robot that answers to the name your kid gave it. |
| **Games** | Shout the spell to cast it. Every spell is just another typed phrase. |
| **Podcasts and recordings** | Find every moment someone says your phrase in a finished audio file. |
| **Accessibility** | Start an action by voice when a button or touch screen is hard to use. |

## Why 1 MB changes everything

A wake word has to listen all day, so it should cost you almost nothing. Usually you have to pick:
train a model for every word, sign up for a key, or ship a big speech model. Here you just type.

- **Tiny.** The whole model is 1 MB, smaller than a phone photo. One file covers every wake word, so
  ten wake words are still 1 MB.
- **Fast.** It uses 0.7% of one laptop core and gets through an hour of audio in 25 seconds.
- **Fits on a chip.** It runs completely on an ESP32-S3, with no server behind it.
- **Streaming or not.** Listen live to a microphone, or run through a finished recording. Same engine,
  same results.
- **Private.** Your audio never leaves the device, and it keeps working offline.
- **Accurate.** In noise it catches 95 out of 100 wake words ([benchmark](#benchmark)).

## Benchmark

How often each engine catches the wake word in a noisy room, with at most one false alarm in 10 hours:

| Wake word engine | Add a new wake word | Caught in noise | What it takes |
| --- | --- | ---: | --- |
| Picovoice Porcupine v4 | Make it in their console | 97.3% | An account key, closed source |
| **Phonlet Wake** | **Type it** | **94.9%** | **1 MB** |
| Hark v0.3 | Type it | 78.1% | An 8.7 MB model plus eSpeak |
| Snowboy | Record it | 68.1% | Voice recordings |
| sherpa-onnx KWS | Type it | 66.0% | A 3.3M-parameter speech model |

Six wake words on [Picovoice's public benchmark](docs/benchmark.md), 24 hours of audio per word. Ours
is measured with the "wait for a pause" option on; the others are as published in November 2026.

## Get started in three steps

**1. Make your wake word.** Type it in the [wake word generator](https://phonletai.com/generator)
and download `keywords.json`.

**2. Install.** For Python on Linux:

```sh
pip install sounddevice \
  https://github.com/phonlet-ai/wake/releases/download/v0.1.0/phonlet_wake-0.1.0-py3-none-linux_x86_64.whl \
  https://github.com/phonlet-ai/wake/releases/download/v0.1.0/phonlet_wake_model_en-0.1.0-py3-none-any.whl
```

**3. Listen.**

```python
import sounddevice as sd
from phonlet_wake import Wake
from phonlet_wake_model_en import english

with Wake.create(model=english["model"], keywords="keywords.json", sensitivity=0.5) as wake, \
     sd.InputStream(samplerate=16000, channels=1, dtype="int16") as mic:
    while True:
        audio, _ = mic.read(512)
        for hit in wake.process(audio[:, 0]):
            print("Heard:", hit.keyword)
```

**Have a recording instead of a microphone?** In Python, pass the whole file at once:

```python
import wave
import numpy as np
from phonlet_wake import Wake
from phonlet_wake_model_en import english

with wave.open("recording.wav") as f:  # 16 kHz, mono, 16-bit
    audio = np.frombuffer(f.readframes(f.getnframes()), np.int16)
audio = np.append(audio, np.zeros(8000, np.int16))  # half a second of silence, to catch a last-second wake word

with Wake.create(model=english["model"], keywords="keywords.json", sensitivity=0.5) as wake:
    for hit in wake.process(audio):
        print(hit.keyword, "at", round(hit.time_seconds, 1), "seconds")
```

Too many false triggers? Lower `sensitivity`. Missing you? Raise it.

## Platforms

| Platform | Guide |
| --- | --- |
| Browser and React | [Web SDK](sdk/web/README.md) · [React hook](sdk/react/README.md) |
| Python (Linux) | [Python SDK](sdk/python/README.md) |
| Node.js (Linux) | [Node.js SDK](sdk/nodejs/README.md) |
| Android | [Android SDK](sdk/android/README.md) |
| ESP32-S3 | [ESP32 wake word component](sdk/esp32/wake/README.md) · [demo with microphone and LED](demos/esp32/README.md) |
| C and C++ (Linux, Windows) | [C API](include/phonlet_wake.h) · [examples](demos/native/README.md) |
| Java (Linux) | [Java SDK](sdk/java/README.md) |
| .NET (Windows) | [.NET SDK](sdk/dotnet/README.md) |

All files are in the [latest release](https://github.com/phonlet-ai/wake/releases/latest), and the
wake word model is on [Hugging Face](https://huggingface.co/phonletai/wake-en-1).
Using an AI coding agent? Give it [phonletai.com/agents.md](https://phonletai.com/agents.md).

## Choosing a good wake word

- Use two to four syllables: "hey nova" works better than "hey".
- Avoid words you say all the time.
- Pick something distinctive: phrases that sound almost the same can trigger it too. Test yours in the
  [live demo](https://phonletai.com/#lab).

## Questions

**What is a wake word?** The word or phrase that makes a device start listening, also called a
wakeword, hotword or trigger word. Finding it in live audio is called wake word detection or
keyword spotting.

**Does it need the internet?** No. Once it is installed, detection works offline.

**Which languages?** English for now.

**Does it work with Home Assistant?** There is no ready-made integration yet.

**Can I use it in a commercial product?** Yes, with a commercial licence: [contact us](https://phonletai.com/contact/).

## Learn more

[How wake word detection works](docs/engine.md) · [Wake words and keyword files](docs/keywords.md) ·
[Benchmark](docs/benchmark.md) · [All documentation](docs/README.md) · [Demos](demos/README.md) ·
[Build from source](docs/development.md) · [Contributing](CONTRIBUTING.md)

## Licence

Free for personal projects, study, research, schools, charities and government under the
[PolyForm Noncommercial License 1.0.0](LICENSE). Selling a product, shipping a device or running a
company service with it needs a [commercial licence](COMMERCIAL.md). Third-party components and
training data are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
