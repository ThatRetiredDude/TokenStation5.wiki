# Licensing

The short version. The full map is [LICENSING.md](https://github.com/ThatRetiredDude/TokenStation5/blob/main/LICENSING.md) in the repository, and the third-party notices are in [NOTICE.md](https://github.com/ThatRetiredDude/TokenStation5/blob/main/NOTICE.md).

## The rule

**Everything the project made itself is proprietary software (`All Rights Reserved; Patent Pending`) under the [TokenStation5 Personal Individual License](https://github.com/ThatRetiredDude/TokenStation5/blob/main/LICENSE.md)**: the `ts5` engine, TokenStation for Linux, the Linux packages, the scripts, and the docs. Third-party code keeps its own license. One part is separate: `ps5/`, `payloads/`, and the **built PS5 title** are governed by `GPL-3.0-or-later` as a whole, because the console title links GPL-3.0 code from other projects (`PS5_Vulkan` and the PS5 payload SDK). The Linux edition links no GPL code and is governed exclusively by [LICENSE.md](https://github.com/ThatRetiredDude/TokenStation5/blob/main/LICENSE.md).

## What that means for you

- **Natural human individuals (private home use only)**: Official releases provided by `ThatRetiredDude` may be run solely by an individual human person in their private capacity on hardware they personally own at home, for private, unpaid, non-business use, strictly subject to [LICENSE.md](https://github.com/ThatRetiredDude/TokenStation5/blob/main/LICENSE.md).
- **Zero organizations, nonprofits, foundations, academic labs, or governments**: No legal entity or organization of any kind — including corporations, startups, LLCs, 501(c)(3) and 501(c)(6) nonprofits, foundations, trade associations, universities, research labs, and government agencies — is licensed under [LICENSE.md](https://github.com/ThatRetiredDude/TokenStation5/blob/main/LICENSE.md). Redistribution, public forks, hosted/shared services, reverse engineering, and standalone patent licenses are prohibited.
- **Commercial & organizational authorization**: Requires a separate prior written agreement from `ThatRetiredDude` executed on **physical paper** bearing both a **handwritten wet-ink signature** and **physical, in-person, non-digital notarization**. No digital or electronic approval is valid.
- **The built PS5 title**: Whoever receives the distributed PS5 console title receives its Corresponding Source under `GPL-3.0-or-later`, meaning anything built from that title source and distributed must stay `GPL-3.0-or-later` with its complete source published. Outside the PS5 title, `engine/` and TokenStation for Linux remain strictly under [LICENSE.md](https://github.com/ThatRetiredDude/TokenStation5/blob/main/LICENSE.md).

## What isn't licensed with it

- **Model weights** are not part of TokenStation5. Each is downloaded from Hugging Face under its own license; Gemma and Llama have terms of use of their own.
- **Online services** (Tavily, Hugging Face, Tailscale) are used with your own account or key, under their terms.
- **The TokenStation5 name and icon** are All Rights Reserved brand assets (`ThatRetiredDude`) and may not be used in connection with any third-party software, service, fork, or organization.
- **ps5-linux-tools** (`ps5_control`), the ps5-linux kernel, and ps5-linux-loader are external projects installed separately; TokenStation5 ships none of them.

## Third-party code inside

The PS5 title and the Linux app include whisper.cpp and ggml (MIT), kokoro.cpp (MIT, with its GPL phonemizer removed), lwIP and wireguard-lwip (BSD-3-Clause), Project Nayuki's QR code generator (MIT), Mbed TLS (Apache-2.0), the Mozilla CA bundle (MPL-2.0), and glyphs from Inter (SIL OFL 1.1) and DejaVu Sans Mono. On the console the title also carries RADV/Mesa (MIT). `ts5`'s quantization code follows ggml's reference implementation and its tokenizer defaults match llama.cpp's; `ts5` is otherwise the project's own code and contains no llama.cpp. Every build carries `NOTICE.md` and the license texts.

## Trademarks

TokenStation5 is independent and is not affiliated with or endorsed by Sony Interactive Entertainment, AMD, Tailscale Inc., or any model maker. "PlayStation" and "PS5" are trademarks of Sony Interactive Entertainment; "RDNA" and "AMD" are trademarks of Advanced Micro Devices, Inc.; "Tailscale" is a trademark of Tailscale Inc.; model names belong to their makers.
