# World News in One Image — Friday 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/khaliefk/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/khaliefk/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

![entry](entry.png)

One 1024×1024 image summing up the world news of Friday 4 December 2026
(events that happened or were first reported on 4 December 2026 in some
time zone; the big Thursday-evening stories reached Asia-Pacific readers
in their Friday 4 December news cycle).

## The stories

1. **Kyiv mall hit — 5 dead** (Europe · war). A Russian strike hit the
   Oasis shopping centre in Kyiv's Obolon district on the third straight
   day of daytime attacks; five people were killed and dozens wounded.
   Sources: AP, BBC, Al Jazeera (via europesays.com/234radio.com mirrors),
   Kyiv24.
2. **Nvidia chips smuggled** (Tech · USA–China). Nvidia CEO Jensen Huang
   told the US Senate Banking Committee he believes computers with Nvidia
   AI chips are being smuggled into China, in a bruising bipartisan
   grilling over export controls and national security.
   Sources: Reuters, WSJ, USA Today, AP.
3. **Strongest El Niño ever** (Climate · Pacific). The WMO warned the
   2026/27 El Niño is the strongest since modern records began in 1950,
   forecast to peak in December–January with central/eastern Pacific sea
   surface temperatures about +3.7 °C above normal and a near-100%
   chance of persisting through March 2027.
   Sources: UN News / WMO, BusinessDay.
4. **India: 33% women's quota** (Asia · India). India's Parliament passed
   the Constitution (132nd Amendment) Bill 2026 plus the Delimitation and
   Union Territories Laws bills, linking 33% reservation for women in the
   Lok Sabha and state assemblies to a fresh delimitation, aimed at the
   2029 election (Rajya Sabha 177–65, Lok Sabha 363–166).
   Sources: The Hindu BusinessLine, The Daily Jagran.

Ticker and footer:

- **Bitcoin −14% to ~$52K** — crypto crashed to a two-year low after US
  warnings that AI advances threaten current encryption; total crypto
  market cap fell below $2 trillion. Sources: CNN, Decrypt, Barron's.
- **Gaza floods: boy, 5, drowns** — heavy rain flooded 67 displacement
  sites and ~20,000 tents, affecting 4,902 families; five-year-old Samir
  al-Najjar drowned near Khan Younis. Sources: BBC (via asha.news),
  Quds News Network.
- **Turkey M5.5 quake** — a magnitude 5.5 earthquake struck Çorum's
  İskilip district (AFAD), felt in Ankara, with aftershocks into
  4 December. Sources: Reuters, Xinhua, Turkish Minute.
- **Kim home from Beijing** — Kim Jong Un returned home on Friday
  4 December after his first state visit to China, saying ties with Xi
  Jinping had advanced to a new stage. Source: Reuters.
- **Sport** — Erling Haaland's 178th Manchester City goal (his 100th at
  the Etihad) in a 2–0 win over Leeds moved him second on City's
  all-time scoring list. Sources: Reuters (via Stadium Astro), SI.
- **Chess** — Javokhir Sindarov leads defending champion D. Gukesh 4–2
  in the World Chess Championship in Geneva, with Game 9 on 4 December.
  Source: Observer Voice 4 December digest.

## Run

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` draws the image with Pillow when available (supersampled 2×,
downscaled to 1024×1024 for clean edges) and otherwise copies the
bundled `entry.png`; both paths write identical bytes, and two runs
produce the same sha256. The program uses no network.

License: MIT (see LICENSE).
