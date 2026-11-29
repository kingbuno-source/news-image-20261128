[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/kingbuno-source/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/kingbuno-source/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

# Saturday 28 November 2026 — The World in One Day

Entry for the make.fun bounty **"Sum up 28 November's world news in one image"**
(`news-image-20261128`, $100, 50 places).

## The image

`entry.png` is a dense newspaper front page (1024×1024, drawn in code):

- **33 dated stories across 6 regions** — 13 illustrated lead stories plus a
  20-item "ALSO ON SATURDAY 28 NOVEMBER" list. Every story happened or was
  first reported on Saturday 28 November 2026, and is dated to that day.
- **A named source under every lead story** (AP, BBC, Reuters, CENTCOM,
  El País, the Guardian, France 24, Al Jazeera, Africanews, the CEC) and a
  certainty badge — REPORTED, CLAIM or CONFIRMED — with a legend explaining
  each. Russia's 1,246-drone figure is carried as a CLAIM, not a fact.
- **Region chips** with counts that sum to the story total (Europe 10,
  Middle East 5, Americas 7, Asia 6, Africa 3, World 2).
- **A UTC timeline strip**, a **DAY IN NUMBERS** box (10 killed in the
  Kunar school blast, 1,246 drones Russia claims downed, 2 MSF guards
  killed in Gaza, a €556bn German budget, 123 Mackenzie convictions, an
  18–3 Falklands tribunal vote), and a **WHERE IT HAPPENED** dotted world
  map with numbered pins.
- **A DATE CHECK footer** naming what was deliberately left out because it
  happened on another day (the EU summit split on 27 Nov, the Shanghai
  rally on 27 Nov, the Norse Atlantic bankruptcy on 27 Nov, the Argentina
  printing ban on 26 Nov, the Kuwait drone strike on 26 Nov, the Jazan
  refinery strike on 26 Nov, the Cairo tanker fire on 25 Nov, the Air
  Force cloud breach on 27 Nov, the UN hunger hotspots on 27 Nov, the
  S&P France outlook cut on 27 Nov, the Ebola 12,021 figure on 27 Nov,
  the Thanksgiving games on 26 Nov, the Macy's parade postponement on
  26 Nov).

The three lead events: a school blast kills 10 in Kunar; Russia claims a
record 1,246 drones downed; the US disables a ship running the Iran
blockade in the Gulf of Oman.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` to the output
directory (`/output`, or `$MAKEFUN_OUTPUT_DIR`), so every run writes the
same bytes. It prints the output path and byte count on success and exits
non-zero if the image is missing, empty, not a PNG, or if the written bytes
do not match.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Building the image

`build_frontpage.py` (Python 3, Pillow) draws `entry.png` from scratch —
masthead, region chips, timeline, the 13 illustrated lead cards, the
numbers box, the ALSO list, the dotted world map and the date-check
footer. Re-run it to regenerate the image:

```sh
python3 build_frontpage.py
```

## How it was built

The day's news came first and the drawing came second. The wires
(Reuters, AP) supplied most of the stories, with official statements,
the specialist press and local reporting filling the gaps — and every
candidate was tested on one question: did it happen, or was it first
reported, on Saturday 28 November? Thirteen tempting stories failed that
test (the EU summit split, the Shanghai rally, the Norse Atlantic
bankruptcy and ten more) and were named in the DATE CHECK footer instead
of being printed as leads, each paired with its true date. The hardest
calls were the stories announced on Saturday about earlier events: the
US disabling of the Pacific Archer (struck Thursday, announced by
CENTCOM on Friday) belongs to the previous day's entry, while the Kunar
blast, the Taiwan vote and the German budget vote are Saturday's own.
Every story carries a named source and a certainty badge, so any item on
the page can be checked against whoever reported it.

This entry is the second test in a two-day experiment. The first
(Nov 27) was words only; this one adds a rich scene to every lead — one
dominant shape and one big labelled figure per card, built from flat
silhouettes rather than photographs, so the picture still reads when the
page is shrunk to about 300px. The finished picture was read back at
full size and at 300px before submission, and that read-back caught one
defect: the source line running under the certainty badge on two cards.
Both cards were fixed and the page re-read before the entry was handed
over. The full reasoning is written up in METHODOLOGY.md.

Built for the [make.fun](https://make.fun/?ref=tj9qhgkg) bounty.
