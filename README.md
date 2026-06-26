# Chain Reactor

> **One tap. Massive reactions. Pure satisfaction.** — physics puzzle, egy érintés cluster-robbanást indít.

![Cover](./images/cover.jpg)

## Koncepció

A pályán **lebegő színes gömbök** mozognak Brownian-szerűen. A játékosnak **egyetlen tap-je van** — bárhol elhelyezhet egy „shockwave" robbanót. Az robbanó kitágul → ami beleér, az is felrobban → láncreakció. Cél: minél több gömböt elérni egy tap-pel. Combo multiplikátor minden találatra. ★★★ ha ≥ 75% pop. Egyre több, egyre kevesebb space, speciális gömbök (jégcsapda, mágnes, time-bomb, multi-blast).

## Hogyan kell játszani

1. **Várj** — figyeld a gömbök mozgását.
2. **Tap** a legforróbb klaszterre → expanding ring.
3. **Nézd a láncreakciót** — particle, screen-shake, sound.
4. **Stars** alapján szint vége.
5. Speciálisak: jég lefagyaszt 1s-ig, mágnes közelebb húz, time-bomb 3 másodperc múlva újra robban.

## Kulcs jellemzők

- 120 kézi szint + 3 world (Volt / Crimson / Void).
- 6 speciális gömb típus.
- **Endless mode**: leaderboard szintű combo-vadászat.
- Daily challenge: random seed, top 100 reward.
- Boss-szintek 10-enként (óriás gömb 5 phase-zel).
- ProcGen kiegészítő levels Edge Function-ből.

## Core loop

`Observe → Tap → Cascade → Score → Next → Endless`

30–90 sec / szint.

## Képernyő-tervek (5 mockup)

| # | Képernyő | Tartalom |
|---|----------|----------|
| 1 | **Title** | Sárga shockwave-orb, „CHAIN REACTOR" hand-written cap. |
| 2 | **Gameplay** | 80+ gömb, expanding ring, combo x47. |
| 3 | **Level Complete** | 63/80 popped, x47 best combo, 3 stars. |
| 4 | **World Map** | 120 nodes, current 42, boss ahead. |
| 5 | **Endless Leaderboard** | Daily seed top-10. |

## Progresszió és nehézség

- **Gömb-szám:** `N(level) = 30 + 2·level`.
- **Target pop %:** `T = 0.50 + 0.002·level` (cap 0.85).
- **Speciálisok bejönnek:** level 8 (jég), 18 (mágnes), 32 (time-bomb), 55 (multi-blast).
- **DDA:** ha 4× fail, target -5%.

## Monetizáció

- **Rewarded:** extra tap (+1 másodszori robbantás), 2× coin, hint (legjobb tap-pont 1s-re), skip-level, daily double.
- **IAP:** Coin packs 0.99–19.99, Theme packs 2.99 (Neon, Galactic), Power-up bundle 4.99 (10× extra-tap), No-ads 2.99, Battle Pass 9.99/szezon.
- **Interstitial:** level-complete után, capping 90s.

## Tech specs (MVP)

- React + Pixi v8 particle-heavy.
- 2D physics: matter.js vagy egyszerű custom collider (gömb-gömb).
- Score validation: Edge Function (anti-cheat).
- ProcGen: AI Gateway generál szint-seedeket.
- App méret: < 30 MB.
- Dev idő: 4–6 hét.

## Miért fog sikerülni

- Egyetlen-tap mechanika = ASO „easy to learn".
- Cascade ASMR = TikTok-friendly.
- Endless + daily = retention.
- Low dev cost, gyors A/B szintek.
- ProcGen = végtelen tartalom UA spending nélkül.

## Célközönség és piakok

- 10–55 év, balansz, casual + hyper-casual.
- Top: USA, BR, IN, ID, MX, DE.
- ASO: `chain`, `reactor`, `physics`, `tap`, `puzzle`, `satisfying`, `pop`.

## Brand

Volt `#EFFF00`, Crimson `#FF2D55`, Bone `#F2EDE4`, Ink `#0B0B0B`. Font: Fraunces + Inter Tight + mono.

## KPI cél

D1 ≥ 44%, D7 ≥ 18%, D30 ≥ 6%, ARPDAU ≥ 0.08, session 60s × 7/nap.