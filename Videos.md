# Videos

Every OriginPass video in one place. The five promotional cuts produced with Andino Games
are narrated in Emmanuel's own voice; the academic cut for Deliverable 3 comes from the
project's own video pipeline.

> **Against the Deliverable 3 rubric.** The rubric asks for one video of 4:00 to 5:00 in
> four parts (pitch, requirements addressed, evidence of compliance, Product Owner
> perception) with every member appearing on camera. **None of the videos below is that
> video yet:** the promotional cuts run 21 to 56 seconds, the academic cut runs 7:23, and
> Emmanuel does not appear on camera in any of them. They are supporting material, and
> can be cut into the required video once it is recorded.

## Promotional videos, narrated with Emmanuel's voice

Produced with Andino Games. The narration is Emmanuel's voice, cloned with OmniVoice
from his own recording; the music was generated locally, without samples; the interface
shots are real captures of OriginPass running on demonstration data. Select a picture or a
name to download the file from the
[promotional release](https://github.com/Pacha-e/OriginPass/releases/tag/originpass-promo-preliminar-2026-10-15).

| | Video | Format | Length | Quality gate |
|---|---|---|---|---|
| [![¿Cuál es el original?](https://raw.githubusercontent.com/wiki/Pacha-e/OriginPass/images/videos/reel-cual-es-el-original.jpg)](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-reel-cual-es-el-original-9x16.mp4) | [**¿Cuál es el original?**](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-reel-cual-es-el-original-9x16.mp4) — reel | Vertical 9:16, 1080×1920 | 0:29 | Fail |
| [![Cómo funciona](https://raw.githubusercontent.com/wiki/Pacha-e/OriginPass/images/videos/reel-como-funciona.jpg)](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-reel-como-funciona-9x16.mp4) | [**Cómo funciona**](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-reel-como-funciona-9x16.mp4) — reel | Vertical 9:16, 1080×1920 | 0:36 | Fail |
| [![Manifiesto](https://raw.githubusercontent.com/wiki/Pacha-e/OriginPass/images/videos/reel-manifiesto.jpg)](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-reel-manifiesto-9x16.mp4) | [**Manifiesto**](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-reel-manifiesto-9x16.mp4) — reel | Vertical 9:16, 1080×1920 | 0:21 | Fail |
| [![Lanzamiento vertical](https://raw.githubusercontent.com/wiki/Pacha-e/OriginPass/images/videos/lanzamiento-9x16.jpg)](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-lanzamiento-9x16.mp4) | [**Lanzamiento**](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-lanzamiento-9x16.mp4) — vertical | Vertical 9:16, 1080×1920 | 0:56 | Pass |
| [![Lanzamiento horizontal](https://raw.githubusercontent.com/wiki/Pacha-e/OriginPass/images/videos/lanzamiento-16x9.jpg)](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-lanzamiento-16x9.mp4) | [**Lanzamiento**](https://github.com/Pacha-e/OriginPass/releases/download/originpass-promo-preliminar-2026-10-15/OriginPass-lanzamiento-16x9.mp4) — horizontal master | Horizontal 16:9, 1920×1080 | 0:56 | Fail |

**What the quality gate measured.** Every cut went through Andino's quality gate:
automatic checks (black or frozen frames, loudness, text size, safe zones) and a visual
critique by two models scored against a rubric, with 4 out of 5 as the pass mark. The
automatic checks raised warnings only, about small text in the captured interface and a
few elements near the edge of the safe zone, and failed none of the cuts. The critique by
Claude scored every cut between 4.00 and 4.11; the critique by Gemini scored each 3.44, and
that score alone is why four of the five are marked Fail. They are published unedited and
labelled as such.

**What the promotional claims mean.** Promotional lines such as *firmado por el taller*
describe the product as it is meant to become. In this MVP the passport is signed with a
key held by the server, not by the workshop, and a scan certifies the state of the record
in the registry, not by itself the physical piece; the scope is set out on
[Deliverable 3](Deliverable-3).

## Academic cut, Deliverable 3

| | Video | Format | Length | Voice |
|---|---|---|---|---|
| [![Entrega 3](https://raw.githubusercontent.com/wiki/Pacha-e/OriginPass/images/videos/entrega-3.jpg)](https://github.com/Pacha-e/OriginPass/releases/download/originpass-kit-portatil-2026-10-15/OriginPass-Entrega-3.mp4) | [**OriginPass — Entrega 3: el MVP**](https://github.com/Pacha-e/OriginPass/releases/download/originpass-kit-portatil-2026-10-15/OriginPass-Entrega-3.mp4) | Horizontal 16:9 | 7:23 | Synthetic |

Built from slides, narration and a recorded walkthrough of the application by the
pipeline in [`tools/video/`](https://github.com/Pacha-e/OriginPass/tree/main/tools/video). The narration is a synthetic
voice (Microsoft edge-tts) standing in for Emmanuel's: the pipeline swaps each section's
audio for his own recording without any other change. At 7:23 it is outside the rubric's
4–5 minute range. It is also inside the presentation kit, in the
[kit release](https://github.com/Pacha-e/OriginPass/releases/tag/originpass-kit-portatil-2026-10-15).

The script and timing of the Deliverable 1 video are on
[Deliverable 1 Video](Deliverable-1-Video).

## Licence and credits

The promotional cuts are published under **CC BY-SA 4.0**, as Emmanuel authorised: five of
the photographs in them are CC BY-SA and appear modified, so the cuts carry the same
licence. Each third-party image, with its author, licence and what was changed, is listed
in [`delivery/CREDITOS-Andino.md`](https://github.com/Pacha-e/OriginPass/blob/main/delivery/CREDITOS-Andino.md), which
is also attached to the release.

> Fotos: Fernan Acosta (CC BY 3.0), María Angélica G (CC BY-SA 4.0), Hurluberlue (CC BY-SA
> 4.0), medea_material (CC BY-SA 3.0), Jdvillalobos (dominio público), Fernando Montaño
> Salgado (CC0), vía Wikimedia Commons. Modificadas. Voz: Emmanuel Hernández Melo. Música
> generada localmente.

## Files

| File | Bytes | SHA-256 |
|---|---|---|
| `OriginPass-reel-cual-es-el-original-9x16.mp4` | 43 307 671 | `cb96ce1595a00ba4858ef771726e8500816128483d90a2d5a60aa6d8d88b7926` |
| `OriginPass-reel-como-funciona-9x16.mp4` | 36 338 741 | `8edb46ce4c937c82b36749baac5e7b58d68ffe09cec3e1bec22b449d9280b84b` |
| `OriginPass-reel-manifiesto-9x16.mp4` | 23 405 183 | `5ba44c582d65324bcffb8e440bf4d23240b5dbe609af320d099be3339f07494a` |
| `OriginPass-lanzamiento-9x16.mp4` | 117 521 748 | `f54c8eb2e0717c191565f227593db025c53d126bd7f2c6973d644d6262384892` |
| `OriginPass-lanzamiento-16x9.mp4` | 121 318 641 | `be83441f696ee97dceca1d361bfa9d6d7f86901e2403de5e8c577fd80028fdfd` |
| `OriginPass-Entrega-3.mp4` | 12 210 333 | `5c959c1b1b0e44b9973d30eeabcff663db53ffb852fddd2e1f963c90fcce7616` |
