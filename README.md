# News Image 5 Dec v2: The World in One Page — Winner Formula

A newspaper front page summing up world news of **Saturday, 5 December 2026**,
built on the formula the day's own top 3 use: **40 sourced stories, 13 numbered
full cards** (drawn scene + headline + body + WHY IT MATTERS + source + status
badge), an IN NUMBERS strip, a UTC timeline, a numbered world map, an ALSO ON
list of 27 more stories, a DATE CHECK strip of excluded stories, and a badge
legend.

[![Bounty](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/korepsii1/news-image-20261205-v2/rank.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/korepsii1/news-image-20261205-v2/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

## Why v2, and what changed vs v1

- **v1 scored 97.0567% (#189/1.229)** — outside the top-50 paid cutoff
  (97.8401%) — with the 4 Dec poster formula (lead + 5 cards + 25 grid).
- **The 5 Dec top 3 all use the same richer formula** and score 98.65–98.86%:
  #1 98.8586% (40 stories), #2 98.7571% (29), #3 98.6467% (43) — 13 full
  cards + numbers + timeline + map + also-on + date-check + badge legend.
- **Six free advisors voted the winner formula #1 unanimously** (5 of 6 voting;
  OVHcloud rate-limited): Nvidia z-ai/glm-5.3-flash — the judge model — ranked
  it #1, and it beat v1 head to head **2–0 at the judge model** (Nvidia NIM
  leg, margin 4; OpenRouter glm leg, margin 4).
- **Density done carefully**: the 3/4 Dec v6 failures came from bad execution
  (unreadable map blob, overlapping text), not density. Here the map is a
  simple recognisable equirectangular world with numbered pins spread apart,
  and every card's text is length-checked against its box at build time
  (the build fails on any overflow).

## The 13 cards

1. **Cuba condemns leaflet plane over Havana** (BBC, REPORTED)
2. **Hostages seized at Reko Diq mine** — BLF claims 20+ held (Reuters, REPORTED)
3. **Bitcoin below $50,000 as AI stocks rout** — BTC $48,490 (WSJ, CONFIRMED)
4. **Bolton jailed for secrets** — ex-NSA chief, 6 months (WSJ/AP/CNN, OFFICIAL)
5. **Fort Hood execution today** — firing squad, 1pm CT (USA Today, TODAY)
6. **Kyiv hit again, strikes deep** (AFP, REPORTED)
7. **Grenade wounds 3 soldiers in Lebanon** (Al Jazeera, CONFIRMED)
8. **India passes women's quota, expands house** — 177–65 (The Hindu, CONFIRMED)
9. **Sindarov lets a win slip** — Game 9 draw, 5.5–3.5 (Chess.com, CONFIRMED)
10. **Floods swamp Gaza camps** — 22,500 tents (Guardian/UN, CONFIRMED)
11. **3 more tankers hit mines in Hormuz** (Reuters, CLAIM)
12. **Gambia votes today** — marble ballots, 1.15M voters (AP, OFFICIAL)
13. **Four cheetah cubs at Kuno** (PIB, OFFICIAL)

Plus 27 more in ALSO ON (entries 14–40): Germany summons the Russian envoy,
Nobel chair ousted, EU shields the ICC, AI war warning, Macron on youth hiring,
Lebanon PM's cancelled Qatar trip, Eisenkot's Arab outreach, Vance's Iran
outreach, 500 Gaza troops planned, Abby Choi killers jailed for life, Putin's
India oil promise, Nepal floods, ADB's $350M for Bangladesh, Starlink's India
clearance, four tigers dead in Maharashtra, Hasina's return plan, ECOWAS's
$873M shortfall, Kenya's Mutiso bail denial, EU observers in Gambia, the UN's
$2.8bn Horn of Africa appeal, Trump defending Nvidia's CEO, Gonzalez returning
from exile, Carney welcoming Modi, Wall Street's all-night trading, the WBBL
final, and Fiji's M6.4 quake.

## The image

`entry.png` (1024×1024) is drawn procedurally by `main.ts`: masthead,
"Saturday 5 December 2026" headline, sub-headline ticker, region pills,
UTC timeline, IN NUMBERS strip (62 Papua dead · $48,490 Bitcoin · 20+ Reko
Diq hostages · 177–65 Rajya Sabha · 22,500 Gaza tents · −6,000 US payrolls),
13 numbered cards, world map with pins 1–13, ALSO ON list, DATE CHECK strip
(RBI hike, Sarov blast, Kyiv 25 dead, Kim in Beijing — all dated 4 Dec or
earlier, so left out), and a badge legend (OFFICIAL / CONFIRMED / REPORTED /
CLAIM / TODAY).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only, no network) draws the page with a
hand-made stroke font, procedural scene painters and a from-scratch PNG
encoder, and writes `$MAKEFUN_OUTPUT_DIR/entry.png` — deterministically:
two runs write byte-identical output.
