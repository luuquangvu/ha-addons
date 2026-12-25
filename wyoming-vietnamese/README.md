# Wyoming Vietnamese for Home Assistant

[![Home Assistant App](https://img.shields.io/badge/Home%20Assistant-Add--on-blue?style=for-the-badge&logo=home-assistant)](https://github.com/luuquangvu/ha-addons)

**🇺🇸 English | [🇻🇳 Tiếng Việt](README.vi.md)**

Let Home Assistant Assist listen and answer in natural Vietnamese, entirely inside your own network. This App bundles Vietnamese **speech-to-text (STT)** and **text-to-speech (TTS)** into a single Wyoming Protocol service, so Home Assistant only needs one host and one port.

> [!NOTE]
> This App packages the [Wyoming Vietnamese](https://github.com/luuquangvu/wyoming-vietnamese) service image for Home Assistant, with model storage kept in the App's persistent `/data` volume.

---

## Technical Features

- **All-in-One STT & TTS**: Combines both speech-to-text and text-to-speech over a single Wyoming Protocol port (`10300`), saving system resources and simplifying Home Assistant configuration.
- **100% Local & Privacy First**: All voice commands, recognition, and smart home responses are processed locally without cloud dependencies, API fees, or external data transmission.
- **Dual High-Quality STT Engines**:
  - **Zipformer Engine (`stt_engine: zipformer` - Default)**: Built on `hynt/Zipformer-30M-RNNT-6000h` (30M parameters) via `sherpa-onnx`. Ultra-lightweight with near-instant recognition latency and minimal resource consumption, ideal for Raspberry Pi 4/5 and NAS.
  - **Gipformer Engine (`stt_engine: gipformer`)**: Built on `g-group-ai-lab/gipformer1.5-68M-rnnt` (68M parameters) via `sherpa-onnx`. Delivers state-of-the-art (SOTA) accuracy with superior noise robustness, excelling at real-world conversations and diverse Northern, Central, and Southern dialects.
- **Dual Next-Gen TTS Engines**:
  - **NghiTTS Engine (`tts_engine: nghitts`)**: Built on the VITS architecture (22.05 kHz) powered by the highly optimized C++ `sherpa-onnx` runtime. Sub-second response latency (< 0.2s) with minimal resource consumption, ideal for Raspberry Pi 4/5 and low-power hardware.
  - **ZeroTTS Engine (`tts_engine: zerotts`)**: Utilizes the ZeroTTS neural speech language model (GGUF Q8_0 format) with MOSS Audio Codec 48 kHz via C++ GGML runtime. Delivers studio-grade audio quality, vivid expression, and human-like natural phrasing.
- **Rich Library of 28 Voices**: 20 NghiTTS voices and 8 ZeroTTS voices covering Northern, Central, and Southern accents, male and female, suited for voice assistants, news broadcasters, narrators, and audiobooks.
- **Natural Grammar-Aware Pacing**: Automatically detects sentence and clause boundaries (periods, commas, colons) and paragraph breaks to apply appropriate pauses, ensuring smooth, fluent delivery.
- **Persistent Model Storage & Offline Ready**: Automatically downloads and verifies models (SHA-256) on first start into persistent `/data` storage, ready for long-term offline operation without an ongoing Internet connection.

---

## Quick Comparison: STT Engines

| Criteria                  | Zipformer Engine (`zipformer` - Default)                 | Gipformer Engine (`gipformer`)                                                                   |
| :------------------------ | :------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| **Model**                 | `hynt/Zipformer-30M-RNNT-6000h`                          | `g-group-ai-lab/gipformer1.5-68M-rnnt`                                                           |
| **Core Architecture**     | Zipformer Transducer (INT8 ONNX) via `sherpa-onnx`       | Zipformer Transducer (INT8 ONNX) via `sherpa-onnx`                                               |
| **Parameter Count**       | 30 million (30M)                                         | 68 million (68M)                                                                                 |
| **Recognition Speed**     | Ultra-fast, minimal latency                              | Fast, smooth on modern hardware                                                                  |
| **Recognition Qualities** | Extremely lightweight, standard smart home command vocab | SOTA accuracy, outstanding noise robustness, excels at real-life conversation and local dialects |
| **Hardware Requirements** | Optimized for Raspberry Pi 4/5, Mini PC, NAS             | Well-suited for Raspberry Pi 5, x86 Mini PC, home servers                                        |

---

## Quick Comparison: TTS Engines

| Criteria                  | NghiTTS Engine (`nghitts` - Default)                  | ZeroTTS Engine (`zerotts`)                                                        |
| :------------------------ | :---------------------------------------------------- | :-------------------------------------------------------------------------------- |
| **Core Architecture**     | VITS via C++ runtime `sherpa-onnx`                    | Neural Transformer (GGUF Q8_0) + MOSS Codec via C++ runtime GGML                  |
| **Audio Quality**         | 22.05 kHz (clear, crisp, easy to understand)          | 48 kHz (studio-grade audio, high detail)                                          |
| **Latency**               | Ultra-fast (< 0.2s), near-instant response            | Smooth (~0.5s - 1.5s depending on CPU performance)                                |
| **Voice Characteristics** | Clear, crisp, standard voice assistant & news style   | Highly natural, expressive, authentic human-like intonation and pacing            |
| **Hardware Requirements** | Very light (ideal for Raspberry Pi 4/5, Mini PC, NAS) | Moderate CPU required (recommended x86 Mini PC: Intel N100, Core i, AMD Ryzen...) |
| **Available Voices**      | 20 voices (Northern, Central, Southern)               | 8 voices (Northern)                                                               |

---

## Installation and Configuration

### Step 1: App Installation

1. Add the [**luuquangvu/ha-addons**](https://github.com/luuquangvu/ha-addons) repository to your Home Assistant App Store.
2. Locate and install **Wyoming Vietnamese**.
3. Open the **Configuration** tab and adjust the options below if needed.

### Step 2: First Start

1. Click **Start**. The first start needs Internet access and may take several minutes while the selected STT model and TTS voices are downloaded.
2. Watch the **Log** tab until the service reports that it is ready.

> [!IMPORTANT]
> **Restart** the app after changing any option. If you changed `tts_engine` or `tts_voice`, update the voice list in Home Assistant: go to **Settings → Devices & Services → Wyoming Protocol**, open the **⋮** menu for the Wyoming Vietnamese entry, and select **Reload**.

### Step 3: Home Assistant Integration

1. Go to **Settings > Devices & Services**.
2. Click **Add Integration** and search for **Wyoming Protocol**.
3. Enter the host running Home Assistant (for example `homeassistant.local` or the host IP) and port `10300`.
4. Go to **Settings > Voice assistants**, open your Assist pipeline, and select Wyoming Vietnamese for both **Speech-to-text** and **Text-to-speech**.

### Step 4: Watchdog (Optional)

The App page has a **Watchdog** toggle that restarts the service whenever it stops answering on port `10300`.

Leave it **off** until the first start has finished downloading. The port is opened only after every model is loaded, so an armed watchdog can interrupt a long first download. Once Assist is working, turn it on to recover automatically from a stalled service.

---

## Configuration Options

> [!NOTE]
> After changing `tts_engine` or `tts_voice`, restart the app. Once it is ready, go to **Settings → Devices & Services → Wyoming Protocol**, open the **⋮** menu for the Wyoming Vietnamese entry, and select **Reload** to update the voice list.
>
> For low-end devices (e.g., Raspberry Pi or hardware with limited resources), choose `nghitts` with only **1 voice** in `tts_voice` (e.g., `ngoc-huyen-moi`) to reduce CPU/RAM usage and ensure the smoothest performance.

| Option       | Default                                                                     | Description                                                                                                                    |
| ------------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `stt_engine` | `zipformer`                                                                 | Speech-to-text (STT) engine: `zipformer` (30M, ultra-lightweight) or `gipformer` (Gipformer 1.5 68M SOTA).                     |
| `tts_engine` | `nghitts`                                                                   | TTS engine to use: `nghitts` (NghiTTS via sherpa-onnx) or `zerotts` (ZeroTTS via GGML).                                        |
| `tts_voice`  | `ngoc-huyen-moi, duy-onyx-moi, thanh-phuong-viettel, ngoc-ngan, mai-phuong` | One or more voice IDs separated by commas and/or spaces for the selected engine. The first one is the default voice in Assist. |
| `log_level`  | `info`                                                                      | Use `debug` for detailed logs while troubleshooting.                                                                           |

### Create a local voice with ZeroTTS

> [!IMPORTANT]
> **Media write access:** Home Assistant grants write access to all of `/media`. The app uses this permission only at startup to create the voice sample folder `/media/wyoming-vietnamese` if it is missing. The app does not edit, move, or delete files in Media. ZeroTTS saves generated voice data in the app's own `/data/models/zerotts-voices` directory.

1. Start the app once to create the folder. Record **3–30 seconds** of clear speech without background music. Only use your own voice or a speaker who has given permission.
2. Name the file using lowercase letters without accents and hyphens between words, for example `uyen-nhi.m4a`. As a Home Assistant administrator, open **Media → My media → wyoming-vietnamese → Manage → Add media** and select the file. ZeroTTS accepts WAV, M4A, MP3, FLAC, and OGG up to 32 MiB. Keep uploads under 10 MiB for compatibility with older Home Assistant versions.
3. In the app configuration, select `tts_engine: zerotts` and replace the `tts_voice` list with `uyen-nhi, maichi`. With this naming convention, drop the extension to get the default voice ID `uyen-nhi`. ZeroTTS also accepts accented filenames such as `Uyên Nhi.m4a` and converts them to the same ID. Upload only one of these files and avoid IDs used by presets.
4. Save and restart the app. ZeroTTS downloads about 185 MB of additional models the first time it creates a voice and processes the recording locally.
5. Once the app is ready, go to **Settings → Devices & Services → Wyoming Protocol**. Open the **⋮** menu for the Wyoming Vietnamese entry and select **Reload** to update the voice list. Then select the new voice in Assist.

After the voice is created, you can delete the recording from Media. The generated voice data remains in the app. To stop using the voice, remove its ID from `tts_voice`, keep at least one valid voice, and repeat steps 4 and 5.

### Available Voices

#### NghiTTS Voices (VITS 22.05 kHz)

| Voice ID (`id`)        | Display Name         | Region / Characteristics                                                                  |
| :--------------------- | :------------------- | :---------------------------------------------------------------------------------------- |
| `ngoc-huyen-moi`       | Ngọc Huyền (mới)     | Northern Female (crisp, natural, ideal for daily assistant, reviews & news)               |
| `ban-mai`              | Ban Mai              | Northern Female (gentle, broadcaster style, highly expressive)                            |
| `thanh-phuong-viettel` | Thanh Phương Viettel | Northern Female (clear, articulate, decisive, professional assistant & call center style) |
| `mai-phuong`           | Mai Phương           | Northern Female (soft, warm, suitable for audiobooks and long news)                       |
| `phuong-trang`         | Phương Trang         | Northern Female (deep, warm, expressive, narration & documentary style)                   |
| `duy-onyx-moi`         | Duy Onyx (mới)       | Northern Male (deep, warm, modern, natural intonation, ideal male assistant)              |
| `duy-oryx`             | Duy Oryx             | Northern Male (deep, poised and steady)                                                   |
| `minh-khang`           | Minh Khang           | Northern Male (youthful, energetic, engaging, "Kiến Giải Mã" explanation style)           |
| `minh-quang`           | Minh Quang           | Northern Male (mature, articulate, news broadcast style)                                  |
| `manh-dung`            | Mạnh Dũng            | Northern Male (resonant, energetic, decisive, reportage & documentary style)              |
| `chieu-thanh`          | Chiếu Thành          | Southern Male (deep, warm, martial arts & historical storytelling style)                  |
| `thien-tam`            | Thiện Tâm            | Southern Male (calm, contemplative, serene, conversational & philosophical audio)         |
| `ngoc-ngan`            | Ngọc Ngạn            | Northern Male (deep, witty, iconic Paris By Night host style)                             |
| `tran-thanh`           | Trấn Thành           | Southern Male (eloquent, versatile, vivid and humorous entertainer style)                 |
| `viet-thao`            | Việt Thảo            | Southern Male (witty, lively, approachable, stage MC style)                               |
| `tai-an`               | Tài An               | Northern Male (crisp, articulate, CD Media historical narration style)                    |
| `lac-phi`              | Lạc Phi              | Northern Female (expressive, movie review & narration style)                              |
| `my-tam`               | Mỹ Tâm               | Central / Southern Female (warm signature tone of singer Mỹ Tâm)                          |
| `my-tam-real`          | Mỹ Tâm Real          | Central / Southern Female (signature tone of singer Mỹ Tâm, natural & authentic)          |
| `adam`                 | adam                 | International Male (ElevenLabs Adam timbre reading Vietnamese accurately)                 |

#### ZeroTTS Voices (Neural 48 kHz)

| Voice ID (`id`) | Display Name | Region / Characteristics                                                       |
| :-------------- | :----------- | :----------------------------------------------------------------------------- |
| `maichi`        | Mai Chi      | Northern Female (gentle, friendly, natural like real-life conversation)        |
| `baotrang`      | Bảo Trang    | Northern Female (mature, poised, articulate, neutral, great for news)          |
| `giahuy`        | Gia Huy      | Northern Male (young, warm, intimate, great for storytelling and dialogue)     |
| `hamy`          | Hà My        | Northern Female (young, bright high-pitch, vivid expression, energetic)        |
| `huuduc`        | Hữu Đức      | Northern Male (elderly, calm, deep and warm, traditional storytelling style)   |
| `kimoanh`       | Kim Oanh     | Northern Female (middle-aged, warm, emotionally rich, narration & story style) |
| `quangminh`     | Quang Minh   | Northern Male (young, decisive, clear, standard news anchor style)             |
| `tiendat`       | Tiến Đạt     | Northern Male (young, lively, high energy, sports commentator style)           |

Each additional voice is downloaded and kept loaded in memory, so select only the voices you actually use. On low-end devices, configure only 1 voice with `nghitts` for the smoothest performance and minimal CPU/RAM usage.

---

## Containerized Deployment (Docker)

The same service can run outside Home Assistant.

### Docker Compose

```yaml
services:
  wyoming-vietnamese:
    image: ghcr.io/luuquangvu/wyoming-vietnamese:latest
    container_name: wyoming-vietnamese
    restart: unless-stopped
    stop_grace_period: 60s
    ports:
      - "10300:10300"
    environment:
      WYOMING_PORT: 10300
      STT_ENGINE: "zipformer"
      TTS_ENGINE: "nghitts"
      TTS_VOICE: "ngoc-huyen-moi, duy-onyx-moi, thanh-phuong-viettel, ngoc-ngan, mai-phuong"
      LOG_LEVEL: "info"
    volumes:
      - cache:/app/.cache
      - models:/app/models

volumes:
  cache:
  models:
```

### Docker CLI

```bash
docker run -d \
  --name wyoming-vietnamese \
  --restart unless-stopped \
  -p 10300:10300 \
  -e STT_ENGINE="zipformer" \
  -e TTS_ENGINE="nghitts" \
  -e TTS_VOICE="ngoc-huyen-moi, duy-onyx-moi, thanh-phuong-viettel, ngoc-ngan, mai-phuong" \
  -v wyoming-vietnamese-cache:/app/.cache \
  -v wyoming-vietnamese-models:/app/models \
  ghcr.io/luuquangvu/wyoming-vietnamese:latest
```

To update to a new image or change environment variables, pull the latest image, delete the old container, and start again. Named volumes (`wyoming-vietnamese-cache` and `wyoming-vietnamese-models`) are preserved so downloaded models are not lost:

```bash
docker pull ghcr.io/luuquangvu/wyoming-vietnamese:latest
docker rm -f wyoming-vietnamese
```

### Building Docker Image from Source

For developers or advanced users wishing to customize the codebase:

```bash
git clone https://github.com/luuquangvu/wyoming-vietnamese.git
cd wyoming-vietnamese
docker compose up --build -d
```

---

## Troubleshooting

### 1. Home Assistant reports "Failed to connect" to Wyoming Protocol

- **Check App Status**: Ensure the Wyoming Vietnamese App is running and port `10300` is open.
- **Inspect Logs**: Check the **Log** tab in the App page to verify that the service printed the ready notice (`Wyoming STT/TTS service is ready at tcp://0.0.0.0:10300`).
- **Check Firewall**: Ensure port `10300` on the Home Assistant host is not blocked by a system firewall or network rule.
- **Check Host Address**: Use the correct LAN IP of the Home Assistant host (e.g. `192.168.1.100` or `homeassistant.local`), avoiding `localhost` if Home Assistant and the service reside in separated networking environments.

### 2. App takes long or exits on first start

- **Check Internet Connection**: On first start, Internet access is required to download the selected STT model (Zipformer or Gipformer) and configured TTS voices (typically 1 to 3 minutes depending on network speed).
- **Monitor Download Progress**: Check the **Log** tab in real-time to follow file downloads and SHA-256 integrity verification.
- **Hardware Limitations**: If the system has limited RAM (< 2 GB), select `stt_engine: zipformer`, `tts_engine: nghitts`, and configure only 1 or 2 essential voices to conserve memory.

### 3. Changed `tts_voice` but Home Assistant does not show new voices

- After saving the configuration and restarting the app, go to **Settings → Devices & Services → Wyoming Protocol**. Open the **⋮** menu for the Wyoming Vietnamese entry and select **Reload** to update the voice list.

### 4. Audio stuttering or high latency on Raspberry Pi

- Switch to the `nghitts` engine (`tts_engine: nghitts`). It uses a lightweight VITS model optimized for ARM architectures like Raspberry Pi 4/5. The `zerotts` engine uses a significantly larger neural language model designed for servers with capable x86 CPUs.

---

## Credits

Built upon excellent open-source projects:

- [nghimestudio/nghitts](https://github.com/nghimestudio/nghitts): High-quality Vietnamese text-to-speech voice models for `nghitts`.
- [zeroweight-ai/ZeroTTS](https://github.com/zeroweight-ai/ZeroTTS): ZeroTTS neural speech language models and C++ GGML runtime for `zerotts`.
- [hynt](https://huggingface.co/hynt): Vietnamese speech-to-text recognition model `Zipformer-30M-RNNT-6000h` (STT).
- [g-group-ai-lab](https://huggingface.co/g-group-ai-lab): Vietnamese speech-to-text recognition model `gipformer1.5-68M-rnnt` (STT).
- [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx): Highly optimized offline inference engine for STT and TTS.
- [Wyoming Protocol](https://github.com/OHF-Voice/wyoming): Open voice assistant protocol for the Home Assistant ecosystem.
