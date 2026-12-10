# Architecture - BocBang Backend

> Every claim below cites `path:line` in this repository (checked against commit `acdafd5` plus this change). Mermaid diagrams are written for GitHub's renderer; rendering was not verified before push. For the reasons behind the design choices and the open items, see the existing decision log `docs/quyet-dinh-kien-truc.md`; the REST and WebSocket contract is in `docs/api-documentation.md`.

## 1. System context

```mermaid
flowchart LR
  android["Android client / browser demo"]
  be["BocBang Backend - Spring Boot, Java 17"]
  jni["C++ JNI libraries (3 .so)"]
  models[("GGML / GGUF model files")]
  ff["ffmpeg process"]
  prom["Prometheus / load balancer probes"]
  android -- "WebSocket /ws/stt, REST /api/v1/stt" --> be
  be --> jni
  jni --> models
  be --> ff
  prom -- "/actuator/*" --> be
```

- Spring Boot application entry: `src/main/java/com/bocbang/backend/BocBangBackendApplication.java:7`; Java 17 and Spring Boot plugin: `build.gradle.kts:11`, `build.gradle.kts:3`; default port 8099: `src/main/resources/application.yml:15`.
- Realtime endpoint registered at `/ws/stt`: `src/main/java/com/bocbang/backend/websocket/WebSocketConfig.java:29`. REST controller (current and legacy base paths): `src/main/java/com/bocbang/backend/api/SttController.java:30`.
- ffmpeg is launched as an external process for long files: `src/main/java/com/bocbang/backend/stt/jni/FfmpegAudioConverter.java:21`.
- No database: `build.gradle.kts` declares only web, websocket, actuator and the Prometheus registry as runtime dependencies (no JDBC or HTTP-client dependency is declared). Models and native libraries are local files.

## 2. Components and modules

```mermaid
flowchart TB
  subgraph Web["Web layer"]
    WS["websocket/SpeechWebSocketHandler"]
    REST["api/SttController + ApiExceptionHandler"]
    KEY["security/ApiKeyFilter"]
    LEG["api/LegacyApiDeprecationFilter"]
  end
  subgraph RT["runtime/"]
    LIM["SessionLimiter"]
    PIPE["SessionPipeline (per connection)"]
    EXEC["InferenceExecutor (fixed thread pool)"]
    HEALTH["SttHealthIndicator"]
  end
  subgraph STT["stt/"]
    ENG["SpeechToTextEngine (interface)"]
    TS["TranscriptionService (short WAV)"]
    TJ["TranscriptionJobService (long files)"]
    subgraph JNI["stt/jni"]
      JE["JniSpeechEngine"]
      GATE["CpuExecutionGate"]
      VAD["JniVoiceActivityDetector"]
      REF["JniTranscriptRefiner"]
      FF["FfmpegAudioConverter"]
    end
    MOCK["stt/mock/MockSpeechEngine"]
  end
  NATIVE["native/: libbocbang_whisper, libbocbang_transcribe, libbocbang_llama"]
  KEY --> WS
  KEY --> REST
  WS --> LIM --> PIPE --> EXEC --> ENG
  REST --> TS --> ENG
  REST --> TJ
  ENG -.-> JE
  ENG -.-> MOCK
  JE --> GATE --> NATIVE
  TJ --> FF
  TJ --> VAD --> GATE
  TJ --> REF --> GATE
```

- Engine abstraction: `src/main/java/com/bocbang/backend/stt/SpeechToTextEngine.java:11`; JNI engine is the default (`matchIfMissing = true`): `src/main/java/com/bocbang/backend/stt/jni/JniSpeechEngine.java:30`, `src/main/java/com/bocbang/backend/stt/jni/JniSpeechEngine.java:29`; mock engine selected by `stt.engine=mock`: `src/main/java/com/bocbang/backend/stt/mock/MockSpeechEngine.java:21`; configured default: `src/main/resources/application.yml:63`.
- Multi-user runtime: `src/main/java/com/bocbang/backend/runtime/InferenceExecutor.java:18`, `src/main/java/com/bocbang/backend/runtime/SessionPipeline.java:20`, `src/main/java/com/bocbang/backend/runtime/SessionLimiter.java:14`; the pipeline closes a session after 50 consecutive rejected inputs: `src/main/java/com/bocbang/backend/runtime/SessionPipeline.java:44`.
- All native calls are serialized fairly and can be aborted: `src/main/java/com/bocbang/backend/stt/jni/CpuExecutionGate.java:27`; native libraries are loaded by absolute path or by name: `src/main/java/com/bocbang/backend/stt/jni/NativeLoader.java:34`.
- API key auth only in one filter, evaluated on `getServletPath()` so path parameters cannot bypass it: `src/main/java/com/bocbang/backend/security/ApiKeyFilter.java:28`, `src/main/java/com/bocbang/backend/security/ApiKeyFilter.java:83`.
- Readiness state `BUSY` when all slots are used: `src/main/java/com/bocbang/backend/runtime/SttHealthIndicator.java:9`, indicator class `src/main/java/com/bocbang/backend/runtime/SttHealthIndicator.java:14`.
- Native build: one CMake module per library (`transcribe | whisper | llama`): `native/CMakeLists.txt:18`, `native/CMakeLists.txt:63`, `native/CMakeLists.txt:80`, `native/CMakeLists.txt:100`; wrapper script `scripts/build-native.sh:11`.

## 3. Main flows

### 3.1 Realtime transcription over WebSocket

```mermaid
sequenceDiagram
  participant C as Client
  participant K as ApiKeyFilter
  participant H as SpeechWebSocketHandler
  participant L as SessionLimiter
  participant P as SessionPipeline
  participant E as InferenceExecutor + Engine
  C->>K: GET /ws/stt?sampleRate=16000 (key if enabled)
  K->>H: allowed
  H->>L: acquire slot (else close 1013 capacity_exceeded)
  H-->>C: ready (sampleRate, encoding, maxFrameBytes)
  loop audio
    C->>H: binary PCM s16le frame
    H->>P: enqueue
    P->>E: accept(audio)
  end
  C->>H: text {"type":"end"}
  P->>E: finish()
  E-->>C: final {text, lagMs}
```

- Handler methods: `src/main/java/com/bocbang/backend/websocket/SpeechWebSocketHandler.java:98`, `src/main/java/com/bocbang/backend/websocket/SpeechWebSocketHandler.java:144`, `src/main/java/com/bocbang/backend/websocket/SpeechWebSocketHandler.java:168`. The handler only passes messages; model work runs on the executor through the pipeline (rule stated in `CLAUDE.md`, structure in `src/main/java/com/bocbang/backend/runtime/SessionPipeline.java:20`).

### 3.2 Long audio job (REST)

```mermaid
sequenceDiagram
  participant C as Client
  participant S as SttController
  participant J as TranscriptionJobService
  participant F as ffmpeg
  participant V as VAD (JNI)
  participant A as ASR (JNI)
  participant R as Refiner (JNI)
  C->>S: POST /api/v1/stt/jobs (file, model, refine)
  S->>J: submit
  S-->>C: 202 Accepted + jobId
  J->>F: CONVERTING to 16 kHz mono WAV
  J->>V: DETECTING_SPEECH
  J->>A: TRANSCRIBING segments
  J->>R: REFINING (optional)
  C->>S: GET /jobs/{jobId} polls progress
  C->>S: DELETE /jobs/{jobId} aborts native work
```

- Endpoints: `src/main/java/com/bocbang/backend/api/SttController.java:93`, `src/main/java/com/bocbang/backend/api/SttController.java:78`, `src/main/java/com/bocbang/backend/api/SttController.java:114`; submit: `src/main/java/com/bocbang/backend/stt/TranscriptionJobService.java:116`.
- Stages in order: `src/main/java/com/bocbang/backend/stt/TranscriptionJobService.java:176`, `src/main/java/com/bocbang/backend/stt/TranscriptionJobService.java:199`, `src/main/java/com/bocbang/backend/stt/TranscriptionJobService.java:210`, `src/main/java/com/bocbang/backend/stt/TranscriptionJobService.java:270`.
- Short synchronous WAV transcription shares the same engine and pool: `src/main/java/com/bocbang/backend/stt/TranscriptionService.java:28`.
- Error format: RFC 9457 problem details from `src/main/java/com/bocbang/backend/api/ApiExceptionHandler.java:18`; legacy `/api/stt` responses carry deprecation headers: `src/main/java/com/bocbang/backend/api/LegacyApiDeprecationFilter.java:16`.

## 4. Data model

There is no database. State is in memory: session queues in the runtime package, job state inside `TranscriptionJobService` (`src/main/java/com/bocbang/backend/stt/TranscriptionJobService.java:47`), and uploaded and converted audio under a job directory on disk that is cleaned on shutdown and at startup (decision 13 in the decision log, `docs/quyet-dinh-kien-truc.md`). Long files are read in windows via `Wav` instead of loading the whole PCM into memory: `src/main/java/com/bocbang/backend/stt/Wav.java:13`.

## 5. Deployment

```mermaid
flowchart LR
  dev["Dev PC: Gradle bootJar + build-native.sh"] -- "deploy-board.sh over adb" --> board["MediaTek G520 board (Termux / Linux chroot)"]
  board --> jar["Spring Boot fat JAR"]
  board --> so["3 x .so in /data/local/tmp/..."]
  board --> mdl[("4 model files")]
  ci["GitHub Actions: ./gradlew test (Ubuntu, JDK 17)"] -.-> dev
```

- Native targets `host`, `android-arm64`, `linux-arm64`: `scripts/build-native.sh:11`; push script that switches adb to root and installs JAR, .so and optional models: `scripts/deploy-board.sh:72`.
- CI runs the test suite without models or .so files: `.github/workflows/ci.yml:31`; weekly Dependabot: `.github/dependabot.yml:3`.
- The end-to-end test starts the server on a random port with a fake engine: `src/test/java/com/bocbang/backend/SttEndToEndTest.java:45`.
- Not verified: behaviour and capacity of the `jni` engine on the real board (the decision log lists this as open work), and Mermaid rendering.
