# tasmee-model

Offline **tasmee** model files for `tasmee-engine` 0.4.5 — the files the Android app downloads instead of bundling them inside the APK.

## Files

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `model.tsm` | 24,594,952 | `5ffe9f58cff84f2013611c6b760b67191c968f959b7104565f340abfe138994c` |
| `tokens.txt` | 284 | `038861c0d9b133fd809e313b9965da1475f729b794244245966724304012976f` |
| `word_spans.json` | 1,754,195 | `6a34e4f826dbb4e8e983a1f41065dff69b8dd2248cb14b37ba57bd505219cf2a` |

Download them from the [v0.4.5 release](https://github.com/adeljx/tasmee-model/releases/tag/v0.4.5). Put `model.tsm`, `tokens.txt` and `word_spans.json` side by side in the app's `assets/tasmee/` folder, and check each SHA-256 after downloading.

## Source

Taken unchanged from Golden Quran's `tasmee-engine` release 0.4.5: https://github.com/Golden-Quran/tasmee-engine

## Licence

- Model weights (`model.tsm`): **CC BY-SA 4.0** — https://creativecommons.org/licenses/by-sa/4.0/
  Credit: "Tasmee model by Golden Quran (https://github.com/Golden-Quran/tasmee-engine), CC BY-SA 4.0"
- `tokens.txt` and `word_spans.json` are derived from the Tanzil Quran text (CC BY 3.0). See `NOTICE`.
- The tasmee-engine code is public domain under the Unlicense. See `LICENSE`.

`MODEL_LICENSE.md` and `NOTICE` must stay with these files.
