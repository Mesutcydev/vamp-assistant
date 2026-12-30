# Third-Party Notices & Acknowledgments

Vamp Assistant is primarily licensed under the [MIT License](LICENSE). The third-party software, fonts, runtimes, and libraries listed in Section 1 are distributed under their own licenses, which are **not** replaced by the MIT License. Model weights listed in Section 2 are optional user downloads governed by their publishers' licenses. Section 3 gives respectful credit to open-source projects that inspired Vamp Assistant's design and engineering.

---

## Section 1 — Bundled Software, Libraries, Fonts & Runtimes

### 1.1 Liquid AI `lfm3-metal` (LFM Open License v1.0)

- **Location:** `ThirdParty/lfm3-metal/`
- **Upstream:** <https://github.com/Liquid4All/lfm3-metal> (commit `2ac2333bb1`)
- **License:** **LFM Open License v1.0** — **NOT MIT.** Full license text: [ThirdParty/lfm3-metal/LFM3-Metal-LICENSE.txt](ThirdParty/lfm3-metal/LFM3-Metal-LICENSE.txt) (also bundled inside `Vamp Assistant.app/Contents/Resources/LFM3-Metal-LICENSE.txt`).
- **Commercial Use Notice:** Under the LFM Open License v1.0, commercial use by an entity with **$10 million USD or more in annual revenue** requires a separate commercial license from Liquid AI.
- **Modifications in Vamp Assistant:**
  - `lfm.h`: Include guard for Swift bridging header; exposes standalone `lfm_convert_target` and `lfm_convert_draft`.
  - `lfm.mm`: macOS `lfm3.metallib` bundle lookup, macOS 15.0 deployment-target-safe `MTLGPUFamily(1010)` check, chunked prefill with multi-checkpoint shortconv/KV prefix reuse, `on_token` cancellation, `n = 0` prefill-only priming, `top_p`, `lfm_forget`, `lfm_close` pool drain.
  - `lfm.metal`: Adds `ST_TOPP = 59` nucleus sampling in `topk_list`.
  - `lfm_convert.mm`: Self-contained GGUF v2/v3 converter (zero `ggml`/`gguf` library dependency; supports `F32`, `F16`, `Q4_0`, `Q8_0`, `Q6_K`, `BF16`).
  - `lfm3-draft-vocab.bin`: 49,152 sorted `int32` draft vocabulary token IDs (`196,608` bytes).

### 1.2 Bundled GGUF Inference Runtimes (`llama.cpp`)

- **`ggml-org/llama.cpp` (`b12611`)** — MIT License (<https://github.com/ggml-org/llama.cpp>)
  - Bundled inside `Vamp Assistant.app/Contents/Resources/Runtimes/llama-b12611/` alongside its upstream `LICENSE` file.
- **`PrismML-Eng/llama.cpp` (`prism-b12220-41c86f7`)** — MIT License (<https://github.com/PrismML-Eng/llama.cpp>)
  - Bundled inside `Vamp Assistant.app/Contents/Resources/Runtimes/llama-prism-b12220-41c86f7/` alongside its upstream `LICENSE` file.

### 1.3 Swift Package Manager Dependencies (`Package.resolved`)

| Package | Upstream | Version | License |
|---|---|---|---|
| `eventsource` | <https://github.com/mattt/EventSource> | `1.4.2` | MIT |
| `mlx-swift` | <https://github.com/ml-explore/mlx-swift> | `0.32.3` | MIT |
| `mlx-swift-lm` | <https://github.com/ml-explore/mlx-swift-lm> | `3.32.3` | MIT |
| `sparkle` | <https://github.com/sparkle-project/Sparkle> | `2.10.0` | MIT |
| `swift-argument-parser` | <https://github.com/apple/swift-argument-parser> | `1.8.2` | Apache-2.0 |
| `swift-asn1` | <https://github.com/apple/swift-asn1> | `1.7.1` | Apache-2.0 |
| `swift-atomics` | <https://github.com/apple/swift-atomics> | `1.3.1` | Apache-2.0 |
| `swift-collections` | <https://github.com/apple/swift-collections> | `1.6.0` | Apache-2.0 |
| `swift-crypto` | <https://github.com/apple/swift-crypto> | `4.5.1` | Apache-2.0 |
| `swift-huggingface` | <https://github.com/huggingface/swift-huggingface> | `0.9.0` | Apache-2.0 |
| `swift-jinja` | <https://github.com/huggingface/swift-jinja> | `2.4.2` | Apache-2.0 |
| `swift-nio` | <https://github.com/apple/swift-nio> | `2.101.3` | Apache-2.0 |
| `swift-numerics` | <https://github.com/apple/swift-numerics> | `1.1.1` | Apache-2.0 |
| `swift-syntax` | <https://github.com/swiftlang/swift-syntax> | `603.0.2` | Apache-2.0 |
| `swift-system` | <https://github.com/apple/swift-system> | `1.8.1` | Apache-2.0 |
| `swift-transformers` | <https://github.com/huggingface/swift-transformers> | `1.3.3` | Apache-2.0 |
| `swiftterm` | <https://github.com/migueldeicaza/SwiftTerm> | `1.19.0` | MIT |
| `yyjson` | <https://github.com/ibireme/yyjson> | `0.12.0` | MIT |

### 1.4 Native Rust Search Core (`Native/VampNativeCore`)

`Native/VampNativeCore/lib/libvamp_native_core.a` is statically linked into `Vamp Assistant` and `BeetCodeCLI` to provide embedded `.gitignore`-aware workspace regex search powered by Andrew Gallant's (BurntSushi) `ripgrep` library crates. Exact crates from `Native/VampNativeCore/Cargo.lock`:

| Crate | Version | License |
|---|---|---|
| `aho-corasick` | `1.1.5` | Unlicense OR MIT |
| `bstr` | `1.14.0` | MIT OR Apache-2.0 |
| `cfg-if` | `1.0.5` | MIT OR Apache-2.0 |
| `crossbeam-deque` | `0.8.8` | MIT OR Apache-2.0 |
| `crossbeam-epoch` | `0.9.21` | MIT OR Apache-2.0 |
| `crossbeam-utils` | `0.8.23` | MIT OR Apache-2.0 |
| `encoding_rs` | `0.8.44` | (Apache-2.0 OR MIT) AND BSD-3-Clause |
| `encoding_rs_io` | `0.1.8` | MIT OR Apache-2.0 |
| `globset` | `0.4.22` | Unlicense OR MIT |
| `grep-matcher` | `0.1.10` | Unlicense OR MIT |
| `grep-regex` | `0.1.15` | Unlicense OR MIT |
| `grep-searcher` | `0.1.18` | Unlicense OR MIT |
| `ignore` | `0.4.35` | Unlicense OR MIT |
| `itoa` | `1.0.19` | MIT OR Apache-2.0 |
| `libc` | `0.2.192` | MIT OR Apache-2.0 |
| `log` | `0.4.35` | MIT OR Apache-2.0 |
| `memchr` | `2.8.4` | Unlicense OR MIT |
| `memmap2` | `0.9.12` | MIT OR Apache-2.0 |
| `multiversion_no_op` | `1.0.0` | Apache-2.0 OR MIT |
| `proc-macro2` | `1.0.113` | MIT OR Apache-2.0 |
| `quote` | `1.0.47` | MIT OR Apache-2.0 |
| `regex-automata` | `0.4.19` | MIT OR Apache-2.0 |
| `regex-syntax` | `0.8.12` | MIT OR Apache-2.0 |
| `rustversion` | `1.0.23` | MIT OR Apache-2.0 |
| `same-file` | `1.0.6` | Unlicense/MIT |
| `scopeguard` | `1.2.0` | MIT OR Apache-2.0 |
| `serde` | `1.0.230` | MIT OR Apache-2.0 |
| `serde_core` | `1.0.230` | MIT OR Apache-2.0 |
| `serde_derive` | `1.0.230` | MIT OR Apache-2.0 |
| `serde_json` | `1.0.157` | MIT OR Apache-2.0 |
| `simdutf8` | `0.1.5` | MIT OR Apache-2.0 |
| `syn` | `3.0.12` | MIT OR Apache-2.0 |
| `unicode-ident` | `1.0.27` | (MIT OR Apache-2.0) AND Unicode-3.0 |
| `walkdir` | `2.5.1` | Unlicense/MIT |
| `zmij` | `1.0.23` | MIT |

*Note: `Cargo.lock` also records conditional cross-platform entries (`core_detect 1.0.0`, `winapi-util 0.1.11`, `windows-link 0.2.1`, `windows-sys 0.61.2`) that are not compiled or linked on macOS (`aarch64-apple-darwin`).*

### 1.5 OpenMono Font Family (SIL Open Font License 1.1)

- **Location:** `App/Fonts/` (`OpenMono-Regular.ttf`, `OpenMono-Italic.ttf`, `OpenMono-Medium.ttf`, `OpenMono-SemiBold.ttf`, `OpenMono-Bold.ttf`) — bundled in `Vamp Assistant.app/Contents/Resources/Fonts/`.
- **Upstream:** <https://github.com/anomalyco/openmono> (Anomaly / OpenCode; derived from **Iosevka** by Renzhi Li / Belleve Invis).
- **License:** **SIL Open Font License, Version 1.1 (OFL-1.1)** — full text reproduced below:

```text
Copyright (c) 2015-2026, Renzhi Li (aka. Belleve Invis, belleve@typeof.net)
Copyright (c) 2025, Ahmed Hatem (https://github.com/ahatem).
Copyright (c) 2026, Anomaly.

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org

-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this License and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

### 1.6 TinyASR Native Runtime (`Native/TinyASR`)

- **Upstream:** <https://github.com/dkaraush/tinyasr> (commit `c2e03f26442ab2e4b9e14c3919a85eede2f86d84`)
- **License:** Apache-2.0
- **Integration:** Statically linked as `libtinyasr.a` (prepared by `scripts/bootstrap-voice-runtimes.py`) for on-device streaming speech recognition (`tinyasr`) and spoken language identification (`tinylid`).

### 1.7 ONNX Runtime (`Native/OnnxRuntime`)

- **Upstream:** <https://github.com/microsoft/onnxruntime> (`v1.32.0`, `onnxruntime-osx-arm64-1.32.0.tgz`)
- **License:** MIT License
- **Integration:** Embedded as `Contents/Frameworks/libonnxruntime.dylib` (prepared by `scripts/bootstrap-voice-runtimes.py`) and loaded lazily through the C bridge in `Native/OnnxRuntime/bridge/` to run Supertonic 3 text-to-speech.

---

## Section 2 — Model Catalog & Quantization Ecosystem Attributions

Optional local models and speculative drafters listed in `Core/ModelManager/ModelCatalog.swift` are **not** bundled with Vamp Assistant. Users download them directly from Hugging Face under their respective upstream licenses and terms:

### Model Publishers

- **Alibaba Qwen Team** (`Qwen3.5`, `Qwen3`, `Qwen3-Coder`, `Qwen2.5-Coder`) — Apache-2.0 / Qwen License
- **Google DeepMind** (`Gemma 4`, `Gemma 3`) — Apache-2.0 / Gemma Terms of Use
- **Meta** (`Muse Glimmer 1.5`, `Llama 3.1 / 3.2 / 3.3`) — Meta License / Llama Community License
- **Thinking Machines Lab** (`Inkling 2 Mini`) — Apache-2.0
- **Nanbeige / BOSS Zhipin** (`Nanbeige 4.3`, `Nanbeige 4.1`, `Nanbeige4.3-3B-Dflash2`) — Apache-2.0
- **Liquid AI** (`LFM3`, `LFM2.5`, `LFM3-1.7B-DFlash2`, `LFM3-VL-2B-DFlash2`) — **LFM Open License v1.0** (not MIT; commercial revenue threshold applies)
- **Prism ML** (`Ternary Bonsai 2.5`, `Ternary Bonsai 2`) — see respective Hugging Face model cards
- **Ornith AI** (`Ornith 1.5`, `Ornith 1.0`) — see respective Hugging Face model cards
- **Mistral AI** (`Mistral Small 3.1`, `Devstral Small`) — Apache-2.0
- **Microsoft** (`Phi-4`, `Phi-4-mini`) — MIT
- **DeepSeek** (`DeepSeek-R1-Distill`) — MIT
- **NVIDIA** (`Nemotron-3`, `Nemotron-3.5`) — NVIDIA Open Model License / see respective model cards
- **HuggingFaceTB / Hugging Face** (`SmolVLM2`) — Apache-2.0
- **Supertone** (`Supertone/supertonic-3` text-to-speech weights) — OpenRAIL-M (reference Swift inference pipeline adapted from <https://github.com/supertone-inc/supertonic>, MIT License)
- **Telegram / TinyASR** (`TelegramMessenger/TinyASR` multilingual Zipformer INT4 speech packs, `tinylid`, `tinypar`) — Apache-2.0
- **Silero Team** (`silero_vad.onnx` voice activity detector distributed alongside TinyASR) — MIT License

### Quantization, Conversion & Speculative Drafter Contributors

Sincere thanks to the maintainers converting, quantizing, and publishing Apple Silicon MLX and GGUF checkpoints referenced in `ModelCatalog.swift` and `GGUFEngine.swift`:

- **Hugging Face `mlx-community`** — MLX 4-bit / 8-bit / BF16 conversions
- **Unsloth** (`unsloth`) — QAT and dynamic GGUF quantizations (`Qwen3.5`, `Qwen3`, `Gemma 4`, `LFM2.5`)
- **Ora Computing** (`oracomputing`) — `Muse Glimmer 1.5` and `Inkling 2 Mini` Ora GGUF builds
- **ISTA-DASLab** (`ISTA-DASLab`) — `Qwen3.8-27B-GSQ-RCO-GGUF`
- **bartowski** (`bartowski`) — `Qwen2.5-Coder-7B-Instruct-GGUF`
- **Brooooooklyn** (`Brooooooklyn`) — `Ornith-1.0-35B-UD-Q4_K_XL-mlx`
- **oneiron-dev** (`oneiron-dev`) — `Qwen3.5-4B-DFlash2-GGUF`
- **Anbeeld** (`Anbeeld`) — `Qwen3.5-9B-DFlash-GGUF`
- **Hugme06** (`Hugme06`) — `iOS-macOS-RE` reverse-engineering fine-tunes

---

## Section 3 — Acknowledgments & Respect (Community Inspiration — Not Bundled)

These open-source projects are **not** bundled inside Vamp Assistant, and we deeply appreciate and respect the craft, research, and engineering they shared with the community:

- **OpenCode** (<https://github.com/anomalyco/opencode>, MIT) — OpenMono, multi-session agent workflows, and slash/mode ergonomics
- **Iosevka** (<https://github.com/be5invis/Iosevka>, OFL-1.1) — Renzhi Li (Belleve Invis), the foundation of OpenMono
- **Zed** (<https://github.com/zed-industries/zed>) — crisp native agent panel and inline diff-review ideas
- **Goose** (<https://github.com/block/goose>, Apache-2.0) — checkpoint timelines and MCP extension ergonomics
- **Cline** (<https://github.com/cline/cline>, Apache-2.0) — Plan → Act → Verify loop and per-file approval UX
- **Jan** (<https://github.com/janhq/jan>, Apache-2.0) — calm local-first desktop UX
- **Ghostty** (<https://github.com/ghostty-org/ghostty>, MIT) — native macOS rendering discipline and typographic restraint
- **Fullmoon** (<https://github.com/mainframecomputer/fullmoon-ios>, MIT) & **Enchanted** (<https://github.com/gluonfield/enchanted>, Apache-2.0) — lean native SwiftUI local LLM apps
- **Open WebUI** (<https://github.com/open-webui/open-webui>) — non-linear conversation branching concepts
- **Cherry Studio** (<https://github.com/CherryHQ/cherry-studio>) — side-by-side multi-model A/B compare UX
- **LobeChat** (<https://github.com/lobehub/lobe-chat>) — interactive artifact split-pane polish
- **Mesutcydev/ios-local-llm** (<https://github.com/Mesutcydev/ios-local-llm>, MIT) — memory, thermal, downloader, and lifecycle patterns
- **incoai/splash** (<https://github.com/incoai/splash>, Apache-2.0) — Apple Silicon Metal DFlash-2 inference research
- **trymirai/uzu** (<https://github.com/trymirai/uzu>, MIT) — Rust + Metal Apple unified-memory engine
- **EricLBuehler/mistral.rs** (<https://github.com/EricLBuehler/mistral.rs>, MIT) — Rust Metal PagedAttention & speculative decoding
- **huggingface/candle** (<https://github.com/huggingface/candle>, MIT/Apache-2.0) — Rust + Metal tensor engine
- **waybarrios/vllm-mlx** (<https://github.com/waybarrios/vllm-mlx>, Apache-2.0) — MLX paged KV & SSD-tiered caching ideas
- **fermionresearch/collider** (<https://github.com/fermionresearch/collider>) — compressed reasoning model research (*Neutrino-2*)
- **anomalyco/blood** — zero-capability native kernel systems inspiration
- **ripgrep** (<https://github.com/BurntSushi/ripgrep>, MIT/Unlicense) — Andrew Gallant's search ecosystem powering `Native/VampNativeCore`
