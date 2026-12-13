# Obsidian Tower Roguelike

Game roguelike tower-defense **mobile-only** (potret 9:16) berbasis HTML5 Canvas, tanpa bundler. Estetika obsidian gelap + emas antik, seluruh sprite piksel dimuat dari `assets/manifest.json` milik asset pack (PNG `*_3x.png`, `imageSmoothingEnabled = false`). Aset pack dipakai apa adanya, tanpa dibuat ulang.

## Jalankan lokal

```bash
python3 -m http.server 8080   # lalu buka http://localhost:8080 (mode ponsel / emulasi sentuh)
```

## Deploy GitHub Pages

Push ke branch `main`, lalu **Settings > Pages > Source: GitHub Actions**. Workflow ada di `.github/workflows/pages.yml`.

## Kontrol

- Seret jari: lingkaran serangan mengikuti dengan offset `-36px` di atas jari (tidak berlaku untuk mouse).
- Double-tap (`<= 320ms`, geser `<= 28px`): **Double-Tap Burst** (buka di skill tree cabang E, node E5).
- `SLOTS (7)`: 7 prajurit, resonansi elemen, tukar/simpan/jual drop baru. `SKILLS`: skill tree 6 cabang. `SIEGE`: mulai/ulang run. Game dijeda saat laci terbuka.

## Aturan inti

- Tower diam di tengah, musuh datang 360 derajat, lingkaran kursor menyerang otomatis saat cooldown selesai.
- Level berikutnya hanya terbuka jika **bos level aktif dikalahkan**; level aktif bisa diulang untuk farming.
- Resonansi elemen (`light`, `fire`, `dark`, `tree`, `rock`): `1` dasar, `3` dasar+, `5` skill elemen, `7` skill+ dan buff tower.
- Mekanik level: L1 `candle_snuffer` + bos `ashen_deacon` (gelap, 2 halo menyusut); L2 `frost_bell` + `bell_keeper` (cincin es membekukan cooldown); L3 `mason_golem` + `vault_sovereign` (4 pilar pelindung).

## Struktur

```
index.html  manifest.webmanifest  package.json
src/styles.css  src/game.js
assets/
  manifest.json  atlas.png  atlas.json  preview_sheet.png
  soldiers/ cards/ enemies/ bosses/ tower/ cursor/ props/ ui/
  skill_tree/ (skill_tree.json = data pohon skill, skill_tree_1x/3x.png = referensi)
.github/workflows/pages.yml
```

Format aset: `nama.png` (1x) dan `nama_3x.png` (3x, nearest). Animasi berupa strip horizontal, frame ke-i mulai di `x = i * lebar_frame`. Tower 96x96 punya 7 socket 24x24 tempat kartu prajurit dipasang; kursor 64x64.

Aset: 138 model dasar + 240 kartu prajurit berelemen = 378 aset unik (756 ekspor kanonis 1x/3x).
