<p align="center"><img src="docs/assets/icon.svg" alt="BocBang Backend" width="96" height="96"></p>

# BocBang Backend - on-device speech-to-text server

**English** | [Tiếng Việt](README.vi.md) | [Architecture](docs/ARCHITECTURE.md)

A Spring Boot server for a MediaTek G520 (ARMv8.2-A) board that loads four GGML/GGUF models in-process through C++ JNI (no external CLI per request). It takes audio over WebSocket and REST, returns text, serves several users at once on a bounded shared thread pool, and ships health probes, Prometheus metrics and a browser demo. Docs and code comments are mostly Vietnamese; the full REST and WebSocket contract is in [docs/api-documentation.md](docs/api-documentation.md).

## Features

- Realtime transcription: WebSocket `/ws/stt`, 16 kHz 16-bit mono PCM frames, `end` command, JSON messages `ready`, `partial`, `final`, `error`.
- Short WAV transcription: `POST /api/v1/stt/transcriptions` (synchronous, bounded by `max-utterance-seconds`).
- Long audio jobs (5 min to 1 h, up to 500 MB): `POST /api/v1/stt/jobs` returns 202; pipeline ffmpeg conversion, Silero VAD, ASR (`qwen3-asr` or `whisper-en`), optional LLM refiner (Qwen3-4B) for punctuation and fixes; poll or cancel by job id.
- Capacity control: per-connection pipelines, a fixed inference pool, a session limiter that rejects early (WebSocket 1013, HTTP 503), and a CPU gate that runs native calls one at a time and can abort them.
- Optional API keys (`STT_API_KEYS`) for `/api/**` and `/ws/**`; RFC 9457 problem details; deprecated legacy path `/api/stt` kept as an alias.
- Actuator health (liveness, readiness with a BUSY state), metrics and Prometheus; web demo at `/`.
- Pluggable engines: interface `SpeechToTextEngine`; built-in `jni` (default) and `mock` (no models needed).

## Tech stack

Java 17, Spring Boot 4.1 (Web MVC, WebSocket, Actuator, Micrometer Prometheus), Gradle Kotlin DSL, C++ with CMake (whisper.cpp, transcribe.cpp, llama.cpp), three JNI shared libraries, ffmpeg, JUnit 5. CI: GitHub Actions running `./gradlew test`.

## Architecture summary

Web layer (WebSocket handler, REST controller, API-key filter) hands work to a runtime layer (session limiter, per-session pipeline, fixed executor) that calls the `SpeechToTextEngine` abstraction. The JNI engine serializes every native call (VAD, ASR, refiner) through `CpuExecutionGate`. Long files go through `TranscriptionJobService`. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and the decision log in [docs/quyet-dinh-kien-truc.md](docs/quyet-dinh-kien-truc.md) (Vietnamese).

## Run locally

```bash
# no models or .so yet: mock engine
STT_ENGINE=mock ./gradlew bootRun            # Windows cmd: set STT_ENGINE=mock && gradlew.bat bootRun

# with models: build JNI for the host, point to the model folder
./scripts/build-native.sh host
STT_MODEL_DIR=/path/to/models ./gradlew bootRun

./gradlew test --no-daemon                   # tests need no models or .so
```

Default port is 8099 (`SERVER_PORT` overrides it); open `http://localhost:8099/` for the demo. Other native targets: `./scripts/build-native.sh android-arm64` and `linux-arm64`. Push to the board over adb: `./scripts/deploy-board.sh`. Load test: `node tools/load-test.mjs host:port connections seconds file.wav --end-every=8` (Node 22+). Config keys are in `src/main/resources/application.yml` (prefix `stt`); the Vietnamese README lists them in a table.

## Project structure

```
src/main/java/com/bocbang/backend/
  api/ websocket/ runtime/ security/ stt/ (jni/, mock/)
src/main/resources/   application.yml, static demo (index.html, monitor.html)
native/               CMake and JNI sources for the 3 libraries, exports.map
scripts/              build-native.sh, deploy-board.sh, expose-lan.sh
tools/                load-test.mjs, watch-metrics.py
docs/                 api-documentation.md, quyet-dinh-kien-truc.md, ARCHITECTURE.md, overview report
```

## Contributors (from git history)

50 commits: 26 from the account Kieuviet34, 20 from the repo owner's account, 4 from dependabot. Counts come from `git log` and do not measure effort.
