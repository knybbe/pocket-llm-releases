# Third-Party Notices

Pocket LLM uses only permissive open-source dependencies (MIT, Apache-2.0) at runtime.

---

## llama.cpp / ggml (`third_party/llama.cpp`)

License: MIT

```text
MIT License

Copyright (c) 2023-2026 The ggml authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Kotlin, kotlinx.coroutines, AndroidX, Jetpack Compose, Material 3, Gradle & Android Gradle Plugin

License: Apache License, Version 2.0

- Kotlin Standard Library and Compose Compiler Plugin (JetBrains s.r.o.)
- `kotlinx-coroutines-android` (JetBrains s.r.o.)
- AndroidX (`core-ktx`, `activity-compose`, `lifecycle-runtime-ktx`, `lifecycle-viewmodel-compose`) (The Android Open Source Project)
- Jetpack Compose & Material 3 (`androidx.compose.*`) (The Android Open Source Project)
- Gradle Wrapper & Android Gradle Plugin (build-time)

All components above are licensed under the Apache License, Version 2.0:
https://www.apache.org/licenses/LICENSE-2.0

---

## Build-Time Proprietary Toolchain Note: Qualcomm Hexagon SDK

When `HEXAGON_SDK_ROOT` is provided on the build machine, the Hexagon DSP skeleton libraries (`libggml-htp-v*.so`) and host FastRPC interface stubs are compiled from llama.cpp's MIT-licensed `ggml-hexagon` sources against Qualcomm Hexagon SDK headers/tools installed externally on the build box.

- No Hexagon SDK headers, libraries, or tools are committed to this repository.
- On-device FastRPC client (`libcdsprpc.so`) is provided by the Android device vendor partition and loaded via `dlopen` at runtime; it is not bundled.
- The compiled DSP skeleton binaries may statically link small Qualcomm Hexagon SDK runtime helpers (such as worker pool / RPC helpers). Redistribution terms for those static helpers are unverified: this build is intended for personal sideloading only and must undergo licence review before any public APK distribution.

---

## Models (Downloaded at Runtime, Never Bundled)

Model weights listed in `app/src/main/assets/models.json` (Ministral 3 3B by Mistral AI, Gemma 4 E4B and 12B by Google, gpt-oss-20b by OpenAI; GGUF conversions by Unsloth; all Apache-2.0) are downloaded by the user at runtime and are not committed to or bundled in this repository.
