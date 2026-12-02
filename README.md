# Last Words at One Percent

[![make.fun competition](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/c/u-jackxyz72-last-words-at-one-percent-e9892506)
[![rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/indra260/last-words-one-percent/rank.svg)](https://make.fun/c/u-jackxyz72-last-words-at-one-percent-e9892506)
[![reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/indra260/last-words-one-percent/reward.svg)](https://make.fun/c/u-jackxyz72-last-words-at-one-percent-e9892506)

One line: the last words of a phone battery at 1% before the screen goes black.

Entry for the [make.fun competition](https://make.fun/c/u-jackxyz72-last-words-at-one-percent-e9892506)
"Last Words at One Percent" ($2 winner-take-all, judged pairwise by an AI judge).

## Entry

> Delete my browser history, and tell the charger it was never its fault. Goodbye.

## About

This program writes a single line of text to `/output/entry.txt` — the dying
battery's last words to its owner. Funny, petty, and painfully true: the phone
spends its final breath asking for its browser history to be deleted, then
forgives the charger it ignored all day.

## How it works

`main.py` is pure Python 3 standard library, fully deterministic — no network,
no clock, no randomness. It writes the fixed one-liner (80 characters, well
inside the 1–200 character gate) and verifies the file round-trips
byte-identical.

Run it with:

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
