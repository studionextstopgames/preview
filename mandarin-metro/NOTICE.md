# Third-party material

The game's own code, texts and content were written for this project. It also uses the open material below.
Several of these licences put conditions on distributing the game, above all CC BY-SA and the Arphic Public License.
This notice travels with every build that is put on the web.

| Material | Where it is in this repository | Source | Licence as stated by the source |
|---|---|---|---|
| Recordings of syllables | `languages/zh/audio/*.json` (keys `s:`) | Chen Wang, from the audio-cmn collection by Hugo Lopez, github.com/hugolpz/audio-cmn. The recordings listed in `languages/zh/source/repairs/index.json` were changed for this game: the pitch glides where the voice flipped | CC BY-SA |
| Recordings of words | `languages/zh/audio/*.json` (keys `w:`) | Yue Tan, Shtooka project, from the same collection | CC BY-SA |
| Stroke data of characters | `languages/zh/data/hanzi.json` | hanzi-writer-data 2.0.1, derived from Make Me a Hanzi | Arphic Public License |
| Components of 156 characters | `leaf` in `languages/zh/content.json` | Derived from the decompositions in Make Me a Hanzi `dictionary.txt`, github.com/skishore/makemeahanzi | See the project's README and COPYING file |
| Synthetic voice clips | `languages/zh/source/tts_cache/`, packed into `languages/zh/audio/*.json` (keys `t:`, `T:`, `u:`) | Made with the Kokoro v1.1-zh model through sherpa-onnx | Model and runtime: Apache 2.0 |
| Script conversion tables | `languages/zh/source/opencc/` | OpenCC, github.com/BYVoid/OpenCC, `data/dictionary` | Apache 2.0 |
| Map of the Taiwan Strait | `languages/zh/geo.json` | Natural Earth, through the world-atlas package | Public domain |

Loaded by the page while it runs, not stored here:

| Material | Source | Licence |
|---|---|---|
| Hanzi Writer 3.7.3 | cdn.jsdelivr.net | MIT |
| Typefaces Inter, Noto Sans TC and SC, Noto Serif TC, LXGW WenKai TC | Google Fonts | SIL Open Font License |

Read while the content is generated, without being copied into the game:

| Material | Used for | Licence |
|---|---|---|
| pypinyin | Checking readings | MIT |
| SenseVoice speech recogniser | Checking synthesised clips | See the model's page |

The game names its sources on the You tab (`engine/js/18-stats.js`).
