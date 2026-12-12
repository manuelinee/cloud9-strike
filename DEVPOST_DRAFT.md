# Devpost Draft — Cloud9 Strike (Category 3: Event Mini Game)

**Status: DRAFT — bukan teks final.** Ditulis dari isi repo yang terverifikasi,
bukan copy-paste README. Jangan submit sebelum dicek ulang terhadap halaman
Devpost dan repo terbaru.

**Catatan pilihan entry:** saat draft ini ditulis, ada tiga kandidat game
(Clash = entry utama sejauh ini, Aim Rush = cadangan, Strike = kandidat ketiga).
Draft ini ditulis untuk Strike seandainya Strike yang di-submit — gondalL
memilih Strike untuk video demo (24 Nov 2026 15:09 WIB) dan video Strike
sudah di-upload ke YouTube. Kalau yang di-submit Clash/Aim Rush, draft ini
tidak berlaku. Keputusan final Clash vs Strike belum dibuat.

## Pitch (headline)

**Cloud9 Strike — tactical shooter POV buat booth Cloud9: plant the Charge,
jaga sampai meledak, atau habisi tim lawan. First to 5 rounds.**

> JANGAN jadikan "4 mode", "FRENZY", "Track mode", angka bot "94/71/74",
> ".junie", laporan inspeksi WebStorm, atau leaderboard monitor kedua
> sebagai klaim — semuanya TIDAK ADA di repo (lihat audit 24 Nov 2026
> 09:32 WIB).

## Deskripsi

Cloud9 Strike adalah tactical shooter first-person (raycasting) untuk booth
event Cloud9. Kamu main sebagai **Volt** dari tim penyerang bersama 2 bot
sekutu melawan 3 bot defender. Plant **Charge** di Site A atau B, jaga
sampai meledak — atau habisi seluruh tim lawan. First to **5 rounds**
memenangkan match.

Satu ronde: buy phase 15 detik, lalu combat 120 detik. Plant butuh 3 detik
berdiri di site; setelah plant, fuse 38 detik sampai Charge meledak;
defender bisa defuse dalam 5 detik. Kill bayar ₡200, ronde menang ₡800,
ronde kalah ₡400. Senjata: Pistol (gratis), SMG, Rifle, Sniper, Armor.
Ada smoke (Q, blokir penglihatan bot 8 detik), dash (Space), dan reload (R).

Dibangun dengan vanilla HTML/CSS/JavaScript + Canvas 2D — tanpa framework,
tanpa npm, tanpa aset eksternal. Semua aset 100% original, tanpa IP Riot,
tanpa nama Valorant.

## Fitur → syarat Category 3 (Event Mini Game)

| Syarat / harapan | Cara Strike memenuhinya | Status |
|---|---|---|
| Sesi pendek (< 3 menit) | Satu ronde maks 120 detik + buy phase 15 detik; match first-to-5 tetap bisa ditonton per ronde. | ✅ Terverifikasi di `game.js` / `README.md` |
| POV first-person | Raycasting DDA, mouse look (Pointer Lock), weapon viewmodel + muzzle flash, crosshair + hitmarker. | ✅ Terverifikasi di `game.js` |
| Mudah dipahami pengunjung booth | Tujuan tunggal dan terlihat: plant Charge di Site A/B, jaga sampai meledak. Minimap live + site signs. | ✅ Terverifikasi di `README.md` |
| Reset bersih antar-pemain | Setiap ronde baru mulai dari buy phase bersih; match baru reset skor ronde. | ✅ Terverifikasi (`game.js`, match first to 5) |
| Offline total | Tanpa network, tanpa CDN, tanpa aset eksternal. Buka `index.html` langsung jalan. | ✅ Terverifikasi (tidak ada fetch/import eksternal) |
| Map yang bisa dijelajahi | Map 30×20, tiga lane, 443 walkable cells — flood fill membuktikan semua reachable dari spawn penyerang; Site A, Site B, dan semua spawn reachable. | ✅ Terverifikasi di `README.md` |
| Bot yang terasa hidup | Defender patrol + jaga site, selidiki suara tembakan (baru setelah 8 detik pertama ronde), mundur saat HP rendah, bergerak defuse Charge yang sudah di-plant. Ally maju ke site dan jaga Charge. | ✅ Terverifikasi di `README.md` |
| Aset original | 100% original: tanpa gambar/logo/musik berlisensi, tanpa IP Riot. "Cloud9" hanya teks. Charge adalah bomb — bukan Spike. | ✅ Terverifikasi di `README.md` |
| JetBrains | Konfigurasi proyek WebStorm (`.idea/`, modul `cloud9-strike.iml`) disertakan. | ⚠️ **Jujur: belum pernah dibuka di WebStorm sungguhan; JetBrains Air tidak dipakai.** Lihat section "JetBrains" di `README.md`. |
| Suara | WebAudio saja, tanpa file audio. | ✅ Terverifikasi di `README.md` |

## Angka yang terverifikasi (boleh dikutip)

- Smoke test headless: **31/31 PASS** (match mulai, spawn, buy, raycasting,
  LOS, tembak kurangi HP musuh, kill credits, armor, charge drop saat mati,
  planting selesai, fuse 38 detik menangkan ronde, defuse 5 detik menangkan
  defender, eliminasi akhiri ronde, bot mundur, grace investigasi awal ronde,
  smoke/dash, `draw()` jalan, match berakhir di 5 ronde).
- Smoothness test: **12/12 PASS** (RAYS 480, velocity ramps, look convergence
  tanpa overshoot, sensitivity hook, bot turning/velocity easing, HUD
  steady-state, raycasting 360° finite).
- Simulasi 45 detik tanpa pengawasan: **0 errors**.
- `node --check game.js` lolos; semua file return 200 di HTTP server lokal.

## Angka playtest manusia

- gondalL mencoba Strike ~01:50 WIB, 24 Nov 2026: **"Bagus"** — lalu minta
  map diperluas dan ronde dipanjangkan; map 20×14 → 30×20 (tiga lane),
  timer ronde 90 → 120 detik, fuse Charge 25 → 38 detik. 09:26 WIB dia
  setuju: "Dah bagus itu, tinggal improve tipis tipis aja".
- **JANGAN klaim skor/akurasi/kill dari playtest manusia** — tidak ada angka
  itu yang tercatat. Yang ada hanya verdict di atas.

## Demo video (SUDAH JADI + SUDAH DI-UPLOAD)

- Video: `docs/demo-final.mp4` — **68,10 detik, 1280×720, H.264+AAC, 3,4 MB**.
- YouTube (Public, channel **Gallagher Satrio**):
  **https://www.youtube.com/watch?v=p3JxFRVN7PI**
  — judul "Cloud9 Strike — Cloud9 x JetBrains Hackathon Demo", kategori
  Science & Technology, di-upload 24 Nov 2026 18:04 WIB.
- Footage dari SATU match nyata (session 4, 24 Nov 2026, auto-played di
  headless Chromium, 0 console error): Round 1 beli SMG → plant Site A →
  di-defuse (kalah 0–1); Round 2 beli Armor → plant Site B →
  **CHARGE DETONATED (menang 1–1)**. Skor akhir 1–1, **kills 0, deaths 0,
  plants 2**. Ceritanya objektif, bukan kill.
- **Jangan klaim di Devpost:** video tidak mengklaim match menang, tidak
  mengklaim kill apa pun, dan tidak mengklaim footage mouse-look
  (mouse look Pointer Lock tidak jalan di headless; look di video pakai
  touch-drag game sendiri). Hook ROUND WON ada di 5 detik pertama.
  VO Inggris, 12 scene. Tema Oline (pastel pink/lavender/putih/emas,
  sparkle, pita balet, serif elegan, end card "Gas gas gas Oline!").

## AI Showcase (bonus $1.000)

- `AI_SHOWCASE.md` ada di repo (cerita workflow manusia + AI).
- Entri bonus **"Best AI-Powered Workflow Story"** harus dipilih/di-submit
  di kolom bonus prize saat submit di Devpost — file di repo saja tidak
  kehitung.

## Yang masih kurang sebelum submit

- [ ] Keputusan final: game mana yang di-submit (Clash / Aim Rush / Strike)
- [ ] Repo GitHub publik + LICENSE (MIT sudah ada di folder) + folder `.idea/` — **repo belum di-push** (per `README.md`: "No demo video, no GitHub repo, no deploy yet" — video sekarang sudah ada, repo + deploy masih belum)
- [ ] Demo link (deploy / Pages) — belum ada
- [ ] Inspeksi WebStorm sungguhan (saat WebStorm terpasang) — kalau sempat,
      perbarui section JetBrains di README dari "belum pernah dibuka" menjadi
      hasil inspeksi yang sebenarnya
- [ ] Full match end-to-end di browser sungguhan belum pernah dimainkan
      (per `README.md` "Not yet verified"); balance dengan pemain manusia
      aktif belum teruji
