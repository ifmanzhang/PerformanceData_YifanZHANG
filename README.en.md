[中文](README.md) | **English**

# Mindfulness Soap Bubble · Real-Time Prototype

A real-time browser prototype for the film *Mindfulness Soap Bubble*, in which an AI assistant keeps evaluating whether you are calm. **The more it evaluates, the more calm feels like pressure.** The prototype plays back breathing and heartbeat data to drive a soap bubble, music and a voice.

[**Watch the final work →**](https://yifanzhang.dev/en/soap) · Created by Yifan Zhang et al. · 2026

![The bubble in the overload stage](docs/images/overload-stage.jpg)

> This repository holds the first two real-time prototypes and their development records. By default they play back synthetic physiological data. The final film uses offline physical simulation instead; see the project page.

## Getting started

You need Node.js. There are no dependencies to install and no models to download.

```bash
git clone --depth 1 https://github.com/ifmanzhang/PerformanceData_YifanZHANG.git
cd PerformanceData_YifanZHANG
npm start
```

Open <http://127.0.0.1:4173> and click “开始演出” (Start performance). The interface is in Chinese.

## How it works

Physiological data playback → timeline and pressure value → **visuals / music / voice**

- **Visuals.** The GPU simulates the thickness and flow of the soap film, then derives its coloured bands from the thickness.
- **Music.** Four tracks are mixed according to the pressure value.
- **Voice.** Qwen3.5 writes the spoken lines and Qwen3-TTS voices them. By default, the app picks at random from 99 pre-generated English clips. After installing the models, set `VOICE_MODE=live` to generate speech locally; see the [model setup guide](mvp/README.md) (in Chinese).

The performance lasts about five minutes and has five stages: quiet entry, guided relaxation, evaluation, overload and ending.

![Real-time rendering of thin-film interference colours](docs/images/thin-film-render.jpg)

## Folders and branches

| Path | Contents |
|---|---|
| `mvp/` | The runnable app: frontend, server, audio and pre-generated speech |
| `scripts/` | Data preprocessing, speech generation and model installation |
| `data/` | Test data and notes |
| `docs/` | Project plan, development log and evidence index (mostly in Chinese) |
| `artifacts/` | Iteration screenshots and test reports |

The `main` branch holds the real-time prototype. Other key branches:

- `codex/huang-clean-paper-reproduction`: a reproduction of the soap-film paper by Huang et al. (2020)
- `archive/process-evidence-20260623`: curated development evidence

## Data and materials

- Synthetic physiological data is used by default. The repository also includes an open recording from PhysioNet's BIDMC dataset for testing. None of the data comes from the performer in the film.
- Physiological data is used only for artistic control, not for medical assessment.
- The music tracks are CC0; see [sources](mvp/audio/stems/SOURCES.md). 3D rendering uses Three.js (MIT).
