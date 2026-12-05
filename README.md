[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/gshop0164-commits/sweep5decmorn-news-e/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/gshop0164-commits/sweep5decmorn-news-e/reward.svg)](https://make.fun/bounty/news-image-20261205)

# The World in Four Frames — Saturday, 5 December 2026

A four-panel comic strip summing up the world news of Saturday, 5 December
2026, in one image. The masthead names the day; each panel draws one of the
day's big stories with a speech bubble, and a ticker at the bottom carries
five more.

## The four frames

1. **Sarov, Russia — blast at the nuclear centre**: an explosion at
   Russia's top nuclear research centre kills five; officials say there is
   no radiation risk.
2. **Abu Dhabi — Ukraine peace talks**: US-brokered talks end with no
   breakthrough; American envoys fly on to Moscow and Dublin.
3. **USA — storms ground flights**: an FAA ground stop and fierce East
   Coast storms strand holiday travellers and cut power.
4. **Kuno, India — four cheetah cubs**: a Botswana-born cheetah gives
   birth to four cubs, taking India's total to 66.

Also today: the RBI hikes India's repo rate to 6%; Hezbollah protests
spread in Lebanon; Bitcoin slides toward $50,000; Lagarde is picked to
chair the World Economic Forum; Nepal's flood dead are confirmed in the
thousands.

## How it is built

`main.py` (Python 3, Pillow for drawing) renders the whole 1024×1024
comic from code — every panel, speech bubble and letter is drawn with
shapes, no external assets, no network — and writes `entry.png` to the
output folder only (`MAKEFUN_OUTPUT_DIR`, default `/output`). If Pillow is
unavailable it falls back to copying the pre-rendered `entry.png` shipped
beside it. Run it with:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Sources: Nexus Europa top news, 5 December 2026; Jagran Josh school
assembly headlines, 5 December 2026; Haruda / CPNUE global news wires.
