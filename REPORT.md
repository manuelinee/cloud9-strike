# Cloud9 Strike — REPORT (FPS raycasting pivot)

**Date:** 2026-11-24 ~01:40 WIB
**Status:** Built and verified headless. NOT yet play-tested in a real browser.

## What changed (pivot)

Per gondalL (01:33 WIB): the view MUST be POV first-person, not top-down.
The game was rewritten from top-down 2D to a **first-person raycasting FPS**
(Wolfenstein-style) in the same files (`index.html`, `style.css`, `game.js`).
The tactical structure is unchanged: rounds, buy phase, plant/defuse Charge,
first to 5, player + 2 ally bots vs 3 enemy bots, bot AI, HUD, screens, sounds.

## What was built

- `index.html` (101 lines) — page, HUD, buy panel, start/pause/end screens,
  touch controls, "click to lock mouse" hint.
- `style.css` (289 lines) — Cloud9 blue theme (unchanged from top-down version
  + `#lock-hint` style).
- `game.js` (1,474 lines) — everything else.
- `README.md` — FPS controls, rules, tech, verified / not-verified sections.
- `LICENSE` — MIT, © 2026 Gallagher Satrio.
- `.idea/` — WebStorm module `cloud9-strike.iml` (pattern copied from
  cloud9-aim-rush, module renamed).

### Rendering (new)

- DDA raycasting over a 20×14 grid map, 320 rays (3 px per column).
- Walls shaded per type (concrete blue-gray / crate tan), darker on y-sides,
  distance fog toward dark blue.
- Ceiling + floor gradients; billboard sprites for fighters (body/head/gun/
  name/HP bar, distance-darkened), "SITE A"/"SITE B" floating signs, the
  planted Charge (pulsing gold), smoke clouds (semi-transparent).
- Weapon viewmodel (different silhouette per weapon), bob while moving,
  recoil kick, muzzle flash.
- Crosshair with bloom + white hitmarker on hit; tracers for every shot.
- Live minimap (top-right): walls, sites, player arrow, allies, enemies
  only when visible to the player, planted Charge marker.
- Occlusion: sprites are skipped when a wall is closer (z-buffer check).

### Controls (new)

- WASD move (relative to view), mouse look via **Pointer Lock**
  (click the game to lock; Esc exits the lock and pauses the game),
  click to shoot, R reload, Q smoke, Space dash, Shift walk slow,
  Esc/P pause, M mute.
- Mobile: left virtual joystick to move, drag the right side of the screen
  to look, FIRE (hold, with aim assist), SMOKE / DASH / RLD buttons.

### Kept from the top-down version

- Map layout (20×14 grid, 2 sites, walls + crates, 3 attacker spawns),
  weapons (Pistol/SMG/Rifle/Sniper + armor, credits, prices),
  round/buy/combat flow, plant (3s) / fuse (25s) / defuse (5s),
  bot AI (guard, patrol waypoints, investigate gunshots, retreat <30 HP,
  defuse, heal at base), WebAudio sounds, kill feed, HUD ids.

## Verified (all by machine, no real browser yet)

| Check | Result |
|---|---|
| `node --check game.js` | OK |
| Local HTTP server + curl | index.html / style.css / game.js / README.md / LICENSE — all HTTP 200 |
| `getElementById` cross-check | 34 ids used in game.js, all 34 exist in index.html (48 ids total) |
| Map connectivity (flood fill) | 14 rows × 20 cols, all 181 walkable cells reachable from attacker spawn; Site A, Site B, defender spawn, all 3 attacker spawns reachable |
| Headless smoke test (`/tmp/c9strike-smoke.js`, Node vm + stub DOM/canvas) | **27/27 PASS** |
| — match starts, buy works | rifle bought for ₡1200, credits deducted |
| — raycasting distances | up ~416, down ~352, right ~96, left ~288 (exact wall faces) |
| — LOS | clear in corridor, blocked by wall |
| — shooting (hitscan) | enemy HP drops on a shot down a clear corridor |
| — plant | completes in Site A after 3s standing in it |
| — fuse | explosion wins the round for attackers |
| — defuse | defender defuse wins the round (allies dead, player far away) |
| — elimination | killing all 3 enemies ends the round |
| — smoke / dash | smoke placed, cooldowns set |
| — draw() | runs without throwing |
| — match end | 5th round win → `matchEnd` after the 2.4s banner |
| 45s unattended simulation (`/tmp/c9strike-sim.js`) | 0 errors. Bots move, fight and kill an idle player: Volt + Rook died at spawn, Sage survived at 11 HP retreating; Onyx + Blitz died, Havoc at 33 HP in combat. Round 1 still in combat at 45s (90s timer). |

## Not verified / known gaps

- **No full match has been played in a real browser.** Pointer Lock,
  mouse look, shooting feel, and the render loop at 60 fps are untested
  on real hardware.
- **Balance with an active human player is untested.** The sim only proves
  bots can beat an *idle* player. Defenders pushed all the way to the
  attacker spawn against a player who never moved or shot — that may be
  too aggressive, or fine once the player fights back. Needs a human round.
- **Mobile touch look untested** on a real phone (joystick + drag-look
  + fire buttons exist in code only).
- **Performance untested**: 320 DDA rays + sprites per frame is cheap on
  paper, but no real frame-time measurement was done.
- Sprite occlusion uses only the center column's z-buffer value, so a
  fighter half-hidden behind a wall edge may pop in/out instead of being
  clipped. Acceptable for a mini game, visible if you look for it.
- No demo video, no GitHub repo, no deploy (per instructions).

## Smoothness pass (2026-11-24 ~01:50 WIB)

Per gondalL: "Bagus, cuma bikin lebih smooth lagi coba". Fokus hanya feel/
kelancaran — gameplay, map, senjata, ronde, bot AI, dan HUD **tidak diubah**
(hanya cara nilainya dihaluskan). Semua di `game.js` (1.474 → 1.559 baris);
`index.html` / `style.css` tidak perlu diubah.

### Yang diubah

1. **Mouse look** — delta Pointer Lock mentah tidak lagi langsung memutar
   angle. Delta di-clamp (±150 px/event, ±60 px/event untuk touch) dan
   masuk ke `targetAngle`; angle mengejar target dengan exponential
   smoothing (`dt * 18`, lag ~50ms, tanpa overshoot, tanpa input hilang).
   Sensitivitas jadi pengaturan: `SENS` (default 0.0022 rad/px) + hook
   `C9Strike.setSensitivity(v)` / `getSensitivity()` (range 0.0005–0.01).
2. **Gerakan pemain** — velocity (`vx`/`vy`) di-lerp menuju kecepatan target
   (`moveSmooth`, rate 14/s pemain, 9/s bot): akselerasi dan deselerasi
   halus, tidak ada start/stop instan. Dash tetap memberi velocity penuh
   secara langsung, lalu melambat halus setelahnya. Collision sliding tetap
   pakai `tryMove` yang sama (sumbu terpisah).
3. **Frame pacing** — `loop()` memakai `dtSmooth` (exponential smoothing
   dt mentah, faktor 0.35) lalu clamp 0.004–0.05 dtk; satu frame hitch
   disebar ke beberapa frame, bukan satu lompatan. `update(dt)` sendiri
   tidak diubah (smoke test memanggilnya dengan dt besar).
4. **Rendering** — ray naik 320 → 480 (kolom 2 px, dinding lebih halus);
   gradient langit-langit/lantai di-cache sekali (`ensureGradients`);
   warna dinding + fog jadi tabel precomputed (`WALL_FILL`, 16-step
   `FOG_FILL`) — tidak ada lagi string `rgb(...)` / `toFixed()` per kolom;
   daftar sprite di-reuse tiap frame (`spriteList`, `length = 0`);
   weapon bob pakai amplitudo yang ease in/out (`bobAmp`), recoil pakai
   nilai yang decay halus (`recoil`, bukan rasio `fireCd`), sway senjata
   mengikuti kecepatan look yang dihaluskan (`swayX`), muzzle flash
   mengecil halus seiring `flashT` (bukan `Math.random()`), screen shake
   pakai sine wander (bukan `rand()` tiap frame).
5. **Bot** — heading dihaluskan (`turnToward`, rate 8–10/s, bukan snap
   instan); gerakan pakai `moveSmooth` + arrival easing (melambat saat
   mendekati target, tanpa overshoot); strafe pakai nilai sine kontinu
   dari `phase` per-fighter (bukan flip `> 0 ? 1 : -1`); scan idle pakai
   `phase` juga (bukan `Date.now()` per frame).
6. **Minimap & HUD** — `updateHUD()` kini memakai cache (`setText` /
   `setWidth`): DOM hanya ditulis saat nilainya benar-benar berubah;
   semua penulisan `charge-status` / `buy-timer` di luar `updateHUD`
   diarahkan lewat `setText` agar cache tetap sinkron. Minimap tetap
   digambar tiap frame di canvas (tidak ada flicker DOM).

### Verifikasi (semua lolos)

| Check | Result |
|---|---|
| `node --check game.js` | OK |
| Local HTTP server + curl | index.html / style.css / game.js / README.md / LICENSE — all HTTP 200 |
| `getElementById` cross-check | 18 unique ids used in JS, all present in index.html (48 ids total) |
| Headless smoke test (`/tmp/c9strike-smoke.js`) | **27/27 PASS** (tidak berubah) |
| Smoothness test baru (`/tmp/c9strike-smooth-test.js`) | **12/12 PASS** — velocity ramp up/down bertahap, look konvergen tanpa overshoot, bot belok bertahap, strafe tanpa flip kasar, hook sensitivitas jalan, HUD steady-state hampir tanpa DOM write, `draw()` 2× tanpa throw, RAYS = 480 |
| Simulasi 45 detik (`/tmp/c9strike-sim.js`) | 0 errors. (Pemain idle kalah ronde 1, 0–1, lalu ronde 2 jalan — sama seperti sebelum pass ini; bot tetap bisa mengalahkan pemain yang diam.) |

### Masih belum terverifikasi

- **Feel mouse look + FPS di hardware nyata tetap butuh gondalL main
  satu ronde** — smoothing di atas diverifikasi headless (matematika
  lerp/konvergensi), tapi "terasa halus" hanya bisa dinilai manusia di
  browser sungguhan. Nilai smoothing (`dt*18` look, rate 14/9 gerak)
  bisa disetel lagi kalau terasa terlalu lambat/cepat.
- **Artifact web `cloud9-strike` belum di-rebuild** — artifact yang
  dimainkan gondalL masih berisi `game.js` versi sebelum pass ini;
  parent perlu rebuild artifact agar perubahan smoothness ini ikut
  terasa.

## Next steps (for the parent agent)

1. Playable web artifact for Strike (probe a real round: lock mouse,
   shoot, plant, check FPS feel).
2. Pick the final Category 3 entry (Clash = main, Aim Rush = backup,
   Strike = third candidate).
3. GitHub repo + push, deploy a demo link, demo video ≤3 min,
   Devpost submission before 12 Jan 2027 14:00 EST (13 Jan 2027 02:00 WIB).

## Map expansion (2026-11-24 ~08:15 WIB)

Per gondalL: "Kamu bisa perluas map nya ngga? Soalnya itu kayak langsung
cepet banget menang/kalahnya, bikin biar lamaan". Ronde berakhir terlalu
cepat di map lama (20×14, timer 90 dtk, fuse 25 dtk). Fokus hanya map +
pacing ronde — senjata, ability, buy phase, bot AI dasar, dan HUD
**tidak diubah**. Semua di `game.js` (+ 1 baris di `index.html`:
timer default `1:30` → `2:00`); `style.css` tidak perlu diubah.

### Yang diubah

1. **Map 20×14 → 30×20** (600 sel, 443 walkable). Tiga lane (kiri / mid /
   kanan), lebih banyak crate/cover, jalur rotasi lebih panjang. Site A
   tetap kiri-atas (kol 1–2, baris 1–3), Site B kanan-atas (kol 26–27,
   baris 1–3); jarak keduanya dari spawn seimbang. Attacker spawn bawah
   (kol 4 / 12 / 20, baris 18), defender spawn tengah-atas (kol 13–15,
   baris 1). Waypoint patrol bot disesuaikan: B → (26,2), mid → (14,9).
2. **Ronde lebih lama** — timer ronde 90 → **120 dtk**, fuse Charge
   25 → **38 dtk** (lebih banyak waktu defend/retake). First to 5 tetap;
   plant 3 dtk, defuse 5 dtk, buy phase 15 dtk tidak berubah.
3. **Early-round grace** — bot tidak menyelidiki suara tembakan selama
   8 dtk pertama ronde (`G.combatElapsed`, dihitung di `update()`):
   mereka menahan posisi guard dulu, jadi ronde tidak snowball sebelum
   pemain sempat rotasi di map yang lebih besar. Combat langsung (LOS)
   dan defuse tetap jalan normal sejak detik pertama.
4. **Minimap** — skala 8 → 7 (map 30×20 jadi 210×140 px, tetap muat di
   canvas 960×600). Raycasting tetap RAYS 480 + warna precomputed.

### Verifikasi (semua lolos)

| Check | Result |
|---|---|
| `node --check game.js` | OK |
| Local HTTP server + curl | index.html / style.css / game.js / README.md / LICENSE — semua HTTP 200 |
| `getElementById` cross-check | 18 unique id dipakai JS, semua ada di `index.html` (48 id total) |
| Map connectivity (flood fill) | 30×20, **443 walkable cells, semuanya reachable** dari attacker spawn; Site A, Site B, defender spawn, semua attacker spawn reachable |
| Headless smoke test (`/tmp/c9strike-smoke.js`, dibuat ulang — file lama di /tmp sudah hilang) | **31/31 PASS** — termasuk raycasting baru (up 352 / down 608 / left 288 / right 1504 dari sel (5,9)), plant, fuse 38 dtk, defuse, early-round grace, match end 5 ronde |
| Smoothness test (`/tmp/c9strike-smooth-test.js`, dibuat ulang) | **12/12 PASS** — RAYS 480, velocity ramp, look konvergen, sensitivitas, bot turning/velocity, HUD steady-state, draw, ray 360° finite |
| Simulasi 45 detik (`/tmp/c9strike-sim.js`, dibuat ulang) | **0 errors**. Ronde 1 masih jalan di 45 dtk (timer 120 dtk) — ronde memang lebih lama sekarang. Catatan: sim non-deterministik (waypoint bot acak): sekali pemain idle selamat 100 HP, sekali mati — keduanya 0 error. |

### Catatan selama pengerjaan

- Dua kegagalan awal ternyata salah test, bukan salah game: (1) bot yang
  sudah berada di home langsung kembali ke `guard` saat dites retreat
  (dist < 40) — benar secara perilaku, test diperbaiki dengan teleport
  bot menjauh dari home dulu; (2) test turning bot awalnya menaruh bot
  dan pemain dengan tembok di antaranya (tanpa LOS) lalu memakai bound
  yang salah — turnToward dipanggil dua kali per frame di jalur combat
  (rate 10 + rate 8 di moveToward), jadi bound yang benar 0.2675×diff.
- **Artifact web `cloud9-strike` belum di-rebuild** — artifact yang
  dimainkan gondalL masih berisi map lama 20×14; parent perlu rebuild
  artifact agar map besar + ronde lebih lama ini ikut terasa.

### Masih belum terverifikasi

- **Feel map besar + durasi ronde vs pemain aktif tetap butuh gondalL
  main satu ronde** — semua di atas diverifikasi headless. Apakah 120
  dtk + fuse 38 dtk terasa pas (tidak terlalu lama), dan apakah rotasi di
  map 30×20 enak, hanya bisa dinilai manusia di browser sungguhan.
- Performa di hardware nyata (480 ray di map lebih besar) belum diukur;
  DDA per-ray dibatasi guard 100 langkah, jadi biayanya tidak naik
  sebanding dengan ukuran map, tapi tetap belum ada pengukuran frame-time.
