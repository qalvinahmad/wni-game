# WNI Simulator Web

Versi web dari board game satir **WNI Simulator**, dikerjakan sebagai proyek freelance untuk **Hecticholic**, pembuat board game aslinya. Main bersama 2–6 orang di satu layar: beli tanah, bangun rumah saat gajian, tarik kartu Takdir dan Musibah, dan bertahan selama mungkin. Juara 1 selalu negara, pemain berebut juara 2.

**Demo:** https://wni-game.vercel.app

![Promo](assets/promo.gif)

> Repositori ini hanya etalase. Kode sumber ada di repositori privat milik pengembang dan klien.

## Fitur

- 2–6 pemain bergantian di satu perangkat (hotseat), di laptop maupun ponsel, dengan foto wajah opsional dari webcam.
- Papan segi lima 40 petak: kota yang bisa dibeli, pungli, tilang, tol, lapas, dan petak gajian.
- Kartu Takdir dan Musibah, termasuk dek kartu berat yang terbuka setelah beberapa putaran.
- Gajian tiap putaran, membangun rumah, sewa, tol, dan alur bangkrut yang langsung lanjut ke giliran berikutnya.
- Tombol "Akhiri & hitung poin" untuk menutup permainan lebih awal dan menentukan juara dari poin.
- Papan peringkat (poin, kekayaan, winrate) tersimpan di Supabase, atau di browser bila tanpa koneksi.
- Mesin permainan diuji dengan simulasi ribuan permainan acak: tidak ada giliran macet, saldo negatif, atau posisi di luar papan.

## Preview

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshot

| Beranda | Papan | Beli tanah |
|---|---|---|
| ![](assets/screenshots/d-1-home.png) | ![](assets/screenshots/d-2-board.png) | ![](assets/screenshots/d-3-buy.png) |
| **Musibah** | **Gajian** | **Pertengahan** |
| ![](assets/screenshots/d-4-musibah.png) | ![](assets/screenshots/d-5-payday.png) | ![](assets/screenshots/d-6-mid.png) |
| **Akhir permainan** | **Papan peringkat** | |
| ![](assets/screenshots/d-7-gameover.png) | ![](assets/screenshots/d-8-leaderboard.png) | |

| Ponsel: beranda | Ponsel: papan | Ponsel: kontrol |
|---|---|---|
| ![](assets/screenshots/m-1-home.png) | ![](assets/screenshots/m-2-board.png) | ![](assets/screenshots/m-3-controls.png) |

Nama pemain dan skor pada screenshot berasal dari permainan uji, bukan data pengguna.

## Teknologi

React 19, TypeScript, TanStack Start (Vite + Nitro), Tailwind CSS 4, Supabase (papan peringkat dan foto pemain), Vercel.

## Status

Versi 1.0, sudah dideploy dan masih dikembangkan bersama klien. Multiplayer daring antarperangkat direncanakan.

## Kredit

Konsep, aturan, dan nama WNI Simulator milik Hecticholic. Versi web dibuat oleh Alvin Ahmad.
