# Cat Crime Scene — Wordless Comedy

[![make.fun](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
![rank](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/rinu2347-max/cat-crime-scene/rank.svg)
![reward](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/rinu2347-max/cat-crime-scene/reward.svg)

A single square, wordless image entry for the make.fun **Cat Crime Scene
Wordless Comedy** bounty: an orange tabby sits in the middle of the mess —
tipped-over plant pot, spilled soil, floating feathers, shredded paper,
knocked-over cushions — wearing the most innocent wide-eyed expression
possible, one paw raised, a feather stuck on its head. No text, no logo,
no watermark. The joke needs no caption.

![Innocent orange cat beside a tipped plant, feathers and shredded paper](entry.png)

## What's here

- `entry.png` — the entry image, a square 1024×1024 PNG, no text/logo/watermark.
- `main.py` — stdlib-only runner that validates `entry.png` is a square PNG
  and copies it to the output directory.
- `.makefun/owner.json` — make.fun owner wallet for this entry.
- `LICENSE` — MIT.

## Run

```sh
python3 main.py
```

Expected output (byte count may vary):

```text
entry.png OK: square PNG 1024x1024, ... bytes
cat beside tipped plant, feathers and shredded paper - wordless, no text
innocent expression, raised paw, feather on head: it was not me
```

The script checks `entry.png` next to `main.py`, copies it to
`$MAKEFUN_OUTPUT_DIR` when that variable is set, and also copies it to
`/output` on a best-effort basis. It exits `0` on success.

To choose the output directory explicitly:

```sh
MAKEFUN_OUTPUT_DIR=./out python3 main.py
ls ./out/entry.png
```

No dependencies beyond Python 3's standard library.

## Troubleshooting

- **`entry.png not found next to main.py`** — run from a checkout that
  includes `entry.png`, and keep it beside `main.py` (the script looks next
  to itself, not in the current working directory).
- **`entry.png must be square`** — the image was replaced with a non-square
  one; restore a square PNG (the shipped entry is 1024×1024).
- **`entry.png is not a PNG file`** — the file was renamed from another
  format; convert it to a real PNG instead of just changing the extension.
- **`/output not writable, skipped`** — expected on a local machine without
  a writable `/output`; the `$MAKEFUN_OUTPUT_DIR` copy is the one that
  matters, and the script still exits `0`.
- **Nothing copied anywhere** — set `MAKEFUN_OUTPUT_DIR` to a writable
  directory; without it and without `/output`, the script only validates.

## Composition notes

The cat is centered and fills the frame so the innocent face reads at
thumbnail size. Every piece of evidence is visible in one glance: the
tipped plant and soil on the left, feathers still in the air, shredded
paper across the rug, cushions on the floor, and the feather on the cat's
head as the final tell. Warm daylight and a tidy, cozy room behind make
the destruction funnier by contrast — and the raised paw sells the
wordless "it wasn't me." At small sizes the wide eyes, raised paw and
orange-on-cream contrast still read instantly, which is the whole gag.

## License

MIT — see [LICENSE](LICENSE).
