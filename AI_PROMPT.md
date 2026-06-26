# Chain Reactor — AI Fejlesztői Prompt

> **Tagline:** One tap. Massive reactions. Pure satisfaction.
> **Műfajok:** PHYSICS / ARCADE / PUZZLE / HYPER-CASUAL

Chain Reactor egy single-tap physics puzzle, ahol egy érintés expanding shockwave-et indít, ami chain-reaction-be hozza a gömböket. React + PixiJS particle, Edge Function anti-cheat, AI Gateway procgen szintekhez.

---

## 1. Vízió, célközönség, design

- **Vízió:** „Egy tap. Maximum cascade. ASMR-szatisfaction minden szinten."
- **Célközönség:** 10–55 év, balansz, hyper-casual + casual.
- **Top piacok:** USA, BR, IN, ID, MX, DE.
- **Design pillérek:** 5 sec learning curve, max replay, high juice (particle + screen-shake + bass-thump), one-finger.
- **Brand:** Volt `#EFFF00`, Crimson `#FF2D55`, Bone `#F2EDE4`, Ink `#0B0B0B`. Font: Fraunces (display) + Inter Tight + JetBrains Mono.
- **KPI cél:** D1 ≥ 44%, D7 ≥ 18%, D30 ≥ 6%, ARPDAU ≥ 0.08, session 60s × 7/nap.

---

## 2. Core gameplay mechanika

### 2.1 Pálya

- Portrait 720×1280 (game-world).
- N gömb, color-coded (5 szín), Brownian + boundary-bounce.
- Player-tap → 1 shockwave-orb a tap-pontnál.

### 2.2 Shockwave

- Expand: 0 → R_max in `T_expand` (alapérték 1.2s).
- Egy gömb, amit elér → felrobban → új shockwave belőle.
- Cascade `combo = count` → score = `combo² · 10`.

### 2.3 Speciális gömbök

| Gömb | Hatás | Bejön |
|------|-------|------|
| Standard | normál | szint 1 |
| Ice | befagy 1s → várni kell | szint 8 |
| Magnet | körülötte 100 px gömböket beszív | szint 18 |
| Time-bomb | felrobban + 3s múlva újra robban | szint 32 |
| Multi-blast | 4 mini shockwave | szint 55 |
| Anchor | nem mozog | szint 75 |
| Boss | 5 phase HP | level 10, 20, …, 100 |

### 2.4 Score & stars

- Target pop %: `T(n) = 0.50 + 0.002·n` cap 0.85.
- ★★★ T+, ★★ T-10%, ★ T-25%.

### 2.5 Endless mode

- Random seed per nap, top-100 leaderboard.
- Score = lifetime cascade.
- Cap 60s tap, 3 tap/run.

### 2.6 World map

- 120 szint, 3 world (Volt/Crimson/Void).
- Boss-node 10-enként.

---

## 3. Frontend — React + PixiJS

- **Stack:** React 19 + TS + Vite + Pixi v8 + @pixi/react + custom collider + Howler + Zustand + framer-motion + TanStack Query.
- **Render:** particle pool 2000, screen-shake 200ms, post-processing (CRT-light shader endless mode).

```
src/games/chain-reactor/app/
├── engine/
│   ├── Simulation.ts
│   ├── Shockwave.ts
│   ├── Collider.ts
│   ├── ScoreCalc.ts
│   ├── ReplayRecorder.ts        # for anti-cheat
│   └── Audio.ts
├── components/
│   ├── BallSprite.tsx
│   ├── ShockwaveRing.tsx
│   ├── ComboBadge.tsx
│   ├── LevelCompleteModal.tsx
│   ├── WorldMap.tsx
│   └── EndlessHUD.tsx
├── screens/{Title,Gameplay,LevelComplete,WorldMap,Endless,DailyLeaderboard,Settings}.tsx
├── data/levels.json
├── store/gameStore.ts
└── lib/{ads,iap,analytics,i18n,haptics}.ts
```

- **Performance:** 60 FPS mid-Android @ 100 ball; low-Android cap 60 ball @ 30 FPS.
- **Haptics:** vibrate on every cascade tier (light → medium → heavy).
- **Accessibility:** color-blind shapes (square/triangle/circle), reduce-motion screen-shake off.

---

## 4. Backend (Lovable Cloud)

### 4.1 Adattáblák

```sql
create table public.profiles ( /* standard */ );

create table public.user_progress (
  user_id uuid primary key references auth.users(id) on delete cascade,
  level_stars jsonb not null default '{}'::jsonb,
  coins int not null default 0,
  power_ups jsonb not null default '{}'::jsonb,
  unlocked_themes text[] not null default array['default'],
  active_theme text not null default 'default',
  updated_at timestamptz not null default now()
);
grant select, insert, update on public.user_progress to authenticated;
grant all on public.user_progress to service_role;
alter table public.user_progress enable row level security;
create policy "self" on public.user_progress for all to authenticated
  using (auth.uid() = user_id) with check (auth.uid() = user_id);

create table public.daily_seeds (
  date date primary key,
  seed bigint not null,
  config jsonb not null
);
grant select on public.daily_seeds to authenticated, anon;
grant all on public.daily_seeds to service_role;

create table public.daily_leaderboard (
  id bigserial primary key,
  date date not null,
  user_id uuid not null,
  display_name text not null,
  score bigint not null,
  best_combo int not null,
  submitted_at timestamptz not null default now()
);
grant select, insert on public.daily_leaderboard to authenticated;
grant all on public.daily_leaderboard to service_role;
create index on public.daily_leaderboard (date, score desc);

create table public.iap_receipts ( /* standard */ );
create table public.ad_events ( /* standard */ );
```

### 4.2 Edge Functions

- `POST /functions/v1/submit-score` — kap seed + tap-coord + replay → re-simulate → írja a leaderboardra (anti-cheat).
- `GET  /functions/v1/daily-seed` — mai seed + config.
- `POST /functions/v1/grant-ad-reward` — rewarded SSV.
- `POST /functions/v1/validate-iap`.
- `POST /functions/v1/procgen-level` — AI Gateway generate.

### 4.3 ProcGen szintek

```ts
const prompt = `Generate a level config for Chain Reactor.
Input: difficulty 1-100, allowed_specials ['ice','magnet','time-bomb'].
Output: {ball_count, ball_distribution:{color:%}, specials:[{type,count}],
target_pct, max_taps, time_limit_s}`;
```

---

## 5. AI & intelligencia

### 5.1 Procgen

- Heti +50 új szint AI Gateway-vel. Server-side balance-check (target_pct lehetséges-e adott config-gal Monte-Carlo szimulációval).

### 5.2 DDA

- 4× fail same level → target-pct -5% (silently).
- Boss 2× fail → power-up grant ingyenes (rewarded ad option).

### 5.3 Smart hint

- 3 sec post-load tooltip „Look for clusters of 5+".
- Boss intro animation 2 sec, mutatja a weak-spotot.

### 5.4 Anti-cheat

- Replay = [{t_ms, tap_x, tap_y}] kliens küld.
- Edge re-simulate deterministically (seed-based RNG, fix dt 16ms).
- Score-mismatch > 5% → reject.

### 5.5 Recommendation

- 3× failed boss → push „Try Multi-Blast power-up — 50% off!"

---

## 6. Monetizáció

### 6.1 Rewarded

| Key | Trigger | Reward |
|-----|---------|--------|
| `extra_tap` | gameplay | +1 másodszori robbantás |
| `2x_coin` | level-end | dupla |
| `hint` | level | best-tap-point 1s |
| `skip_level` | post-fail | once/day |
| `daily_double` | daily | 2× score leaderboard-bónusz |

### 6.2 Interstitial

- Level-complete után, capping 90s.

### 6.3 IAP

| Product | Tier | Ár | Tartalom |
|---------|------|----|---------|
| `coin.small` | cons | 0.99 | 500 coin |
| `coin.medium` | cons | 4.99 | 3000 coin |
| `theme.neon` | non-cons | 2.99 | neon ball-set |
| `theme.galactic` | non-cons | 2.99 | galaxy bg + ball |
| `powerup.bundle` | cons | 4.99 | 10× extra-tap |
| `noads` | non-cons | 2.99 | nincs interstitial |
| `battlepass.s1` | non-cons | 9.99/szezon | 30 step |

### 6.4 FTUE

| Step | Target |
|------|--------|
| app_open | 100% |
| first_tap | ≥ 98% |
| first_3star | ≥ 65% |
| first_endless | ≥ 30% |
| first_iap | ≥ 2% |

### 6.5 LTV

`LTV(30) ≥ 0.7 USD T1`, `≥ 0.20 T3`.

---

## 7. ASO, lokalizáció, performance, launch

### 7.1 Kulcsszavak

| Piac | Primary | Secondary |
|------|---------|-----------|
| US | `chain reaction`, `tap puzzle`, `physics` | `satisfying`, `pop` |
| BR | `reação`, `tap`, `puzzle` | `físico` |
| IN | `chain reaction game`, `puzzle`, `tap` | `pop balls` |
| DE | `kettenreaktion`, `physik`, `tap puzzle` | `befriedigend` |

### 7.2 Store-listing

- Title: Chain Reactor — Tap & Pop
- Subtitle: One tap. Massive chain reactions.
- Screenshots: title → 80 balls → cascade x47 → world map → boss intro.
- Video: 30s ASMR cascade.

### 7.3 Lokalizáció: EN, PT-BR, ES, HI, ID, DE, JA, RU.

### 7.4 Viralitás

- Cascade replay export .mp4 → TikTok.
- „I hit x80 combo!" share-card.

### 7.5 Push

- Daily leaderboard ending in 2h → local trigger.
- Streak about to break → local 20:00.

### 7.6 Soft launch

- BR, MX, ID 3 hét, 100 USD/nap. Gate: D1 ≥ 40%, ARPDAU ≥ 0.05.

### 7.7 Global launch checklist

- Privacy, age 4+, photosensitive epilepsy warning (flash-reduce setting), GDPR, Sentry.

### 7.8 KPI

| Metrika | T1 | T3 |
|---------|----|----|
| D1 | 44% | 36% |
| D7 | 18% | 11% |
| D30 | 6% | 3% |
| ARPDAU | 0.08 | 0.03 |

### 7.9 Performance budget

- Android low: 220 MB, 30 FPS @ 60 ball.
- Android mid: 320 MB, 60 FPS @ 100 ball.
- iPhone 11+: 360 MB, 60 FPS @ 150 ball.

### 7.10 QA

- Replay-determinizmus 100% (fix-dt sim).
- Photo-sensitive mode dimming.
- Boss-stack stress.

### 7.11 GDPR / COPPA: kid-safe friendly (no chat).

### 7.12 Post-launch roadmap

- +4h: Galaxy theme.
- +8h: Battle Pass S1.
- +12h: Multi-blast power-up gameplay.
- +16h: Co-op endless (2-tap turn-based asszinkron).

---

Sprintek:
1. Pixi + 30 ball Brownian + 1 shockwave + score.
2. Cascade + combo + star scoring.
3. World map + 30 szint.
4. Specials (ice, magnet, time-bomb).
5. Endless + daily seed + leaderboard + Edge anti-cheat.
6. IAP + rewarded + themes + lokalizáció + Capacitor.

Siker: soft D1 ≥ 40%, ARPDAU ≥ 0.05, crash-free ≥ 99.5%, replay-determinizmus 100%.