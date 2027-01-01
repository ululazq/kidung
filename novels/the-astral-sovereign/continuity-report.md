# Laporan Kontinuitas — The Astral Sovereign

Audit kontinuitas menyeluruh bab 1–24 (metode continuity-check) setelah rekonstruksi dari 70 bab rusak. Tanggal audit: 2026-08-09.

---

## Ringkasan

**Pindai mekanis bersih.** 24/24 bab dalam target 1.500–2.500 kata (1.502–1.767), frontmatter valid (4 baris, `title` + `chapter`), tanpa H1 di body, F1 (kalimat duplikat dalam bab) = 0, F1b (paragraf duplikat lintas bab) = 0, dialog hadir di semua bab (13–44 baris kutip). Build Astro sukses: **509 halaman**, semua 24 bab + halaman novel terdaftar di sitemap.

**Temuan yang dituntaskan:**

| # | Temuan | Perbaikan |
|---|---|---|
| 1 | 70 bab stub (364–398 kata, H1 dobel, judul Inggris, boilerplate 2 paragraf di 69 bab) | Digantikan 24 bab baru hasil konsolidasi 70 beat; semua judul Indonesia, tanpa boilerplate |
| 2 | F1 dalam bab: kalimat kembar di ch2, 4, 6, 8, 19 | Divariasikan (tag dialog, "Suara itu nyaris tertawa") |
| 3 | F1b lintas bab: `"Apa?"` ×4, "Garudaya tidak menjawab. Ia menyerang." ×2, mantra `*Bara. Bara Pratama...*` ×2, ending ch18 yang mengulang ending ch17 | Divariasikan; ending ch18 ditulis ulang fokus pengepungan |
| 4 | Timeline purnama: ch13/14 memperlihatkan purnama naik padahal ch15 "malam sebelum purnama" | Ditetapkan: bab 15–20 = **satu malam purnama** (H-0); ch13/14 = H-1 (bulan nyaris bulat); ch16 Respati "malam ini"; ch17 purnama naik |
| 5 | Masa tugas: Wardaya & Sancaka "seangkatan" tapi Wardaya 30 tahun vs Sancaka 50 tahun | Diseragamkan ke 50 tahun (ch2, 6, 10, 11); perpecahan Respati tetap 30 tahun (dicatat di bible: Respati ~20 tahun lebih muda) |
| 6 | "Empu Respati" (ch22) | → "Penasihat Respati" (Respati anggota Dewan, bukan Empu) |
| 7 | Istilah lama naskah 70-bab (pencak silat, Void Blade, peretas) | Nol sisa di bab; "Godframe", "peretas" (Maya), "Sanjaya Syndicate" = kanon baru yang dicatat di bible |
| 8 | Lore lama README (peretas silat, Void-Godframe, Inti Kidungverse, 70 bab) | README ditulis ulang ke kanon 24 bab; cover-prompt diselaraskan (keris emas) |

**Keputusan sadar (dicatat di bible §7):** dua nada cincin+Wali; cincin hancur → sirkuit kota; erosi berhenti di bab 15 (teknik memilih); Bara bisa kembali dari gerbang (transendensi ≠ kematian, harga: terikat kota, ingatan hilang tak kembali); Ki Sancaka wafat tenang di bab 24; bookend "Akhirnya, kau datang" (bab 1 ↔ 24) dan "kota yang tidak pernah tahu" (bab 1 ↔ 23–24) sengaja.

## Bookend bab 1 ↔ 24

- **Bab 1:** kurir yang tidak pernah bertanya menerima kotak; cincin berbisik *"Akhirnya. Kau datang."*; lari ke utara.
- **Bab 24:** Penjaga yang memilih jawabannya; bisikan leluhur berbisik *"Akhirnya. Kau datang."* kepada kurir baru di bawah; Bara tersenyum.
- **Motif "kota yang tidak pernah tahu":** bab 1 (kota yang tidak memberi siapa pun apa-apa) → bab 23–24 (kota yang tidak pernah tahu nama penjaganya, tetapi merasakan iramanya).

## Status

- Kanon: `bible.md` (nama, timeline, chekhov, siapa-tahu-apa, mekanik, peta bab, keputusan sadar).
- Struktur: `outline.md` (24 bab, 3 babak, catatan revisi).
- Naskah: 24 bab, `status: "Complete"`, target 24 bab di README.
- Perbaikan audit lanjutan 2027-01-01 diterapkan dan di-commit bersama laporan ini.

## Audit lanjutan dan perbaikan (2027-01-01)

Audit lanjutan atas teks 24 bab menemukan inkonsistensi timeline, benda/tempat, siapa-tahu-apa, istilah, dan typo. Semua temuan diverifikasi di teks sebelum diubah; alur besar tidak diubah. Perbaikan diterapkan dalam commit yang sama dengan pembaruan laporan ini:

- **Timeline:** bab 11 (H-2) Vance menyebut tanggal purnama "dua malam lagi"; bab 12–14 disamakan sebagai H-1 (bab 13 menjelang siang, siaran bab 14 mengumumkan gerbang dibuka "besok malam", purnama bab 15 = H-0). Roni tetap 16 tahun di bab 21 dan 17 tahun di bab 23; frasa "pertama kali dalam tiga tahun" di bab 23 dihapus. Bab 24: Ki Sancaka wafat tiga tahun setelah gerbang ditutup, lalu adegan atap terjadi "beberapa waktu setelah itu" (bukan tiga tahun lagi).
- **Benda/tempat:** bab 1 kotak kayu belum berada di saku Bara sebelum Dermaga 7; bilah perak bab 2 ditegaskan sama dengan bilah di tungku bab 8; bab 4 Maya dinyatakan membawa manuskrip lontar keluar arsip; Segel Pamungkas berada di bawah Menara Sangha (Monas Sub-Drive hanya simpul sirkuit, bab 9); reaktor di lantai minus 12 bawah tanah dan lantai 99 Menara Sanjaya adalah ruang rapat Syndicate (bab 11, bible, README); prasasti Wali — nadanya menyatu di dada Bara, prasasti fisik tertinggal di ambang pintu obsidian (bab 19), diambil dan disimpan Ki Sancaka (bab 22), diserahkan kembali bab 23; bilah emas ditinggalkan di tungku jiwa (bab 23); bab 20 Vance diberi transisi masuk ke Godframe; bab 23 gerbang dinyatakan berada di bawah menara.
- **Siapa tahu apa:** bab 3 Maya tidak lagi mengutip Ki Sancaka sebelum bertemu dengannya; tanda tangan berkas 1920–1945 dijelaskan sebagai Respati memalsukan tanda tangan pendahulu pada berkas baru di kotak lama (bab 4, terungkap bab 8); bab 15 Respati menyambut Bara pada malam purnama itu sendiri; bab 16 "tiga kali" berasal dari catatan Dewan yang dibaca Respati; nama Pandu sudah didengar Bara dari Empu Wardaya di bab 11; kepergian Maya ke ruang kontrol Sektor 4 lalu reaktor diceritakan di bab 17–18, dan pesan "Sampai jumpa di sisi lain" dikirim Bara di bab 17 (dibaca bab 18, bergema/dibalas bab 20); bab 21 kabar Respati disampaikan Maya kepada Mak Tini dan Roni yang ada bersamanya.
- **Istilah/kanon:** baris Penasihat Respati yang dobel di bible dihapus dan digabung; Ki Sancaka menjaga tungku 50 tahun saat peristiwa utama dan wafat tiga tahun kemudian setelah total 53 tahun; erosi berhenti bab 15, merambat lagi bab 17 karena kedekatan dengan gerbang, menjadi emas bab 19; sirkuit hitam bermuara ke gerbang Sangha sedangkan reaktor Sanjaya adalah penyedotnya (satu kalimat pembeda di bab 6, bible, README).
- **Typo/fragmen:** "Astra Astrakan", "bilah plamanya", "ku ingat", "ku bawa", fragmen kutip rusak bab 15, fragmen yatim "Ia tidak bisa." dan rencana minggu depan bab 4, serta README "Di kejar" → "dikejar", "dual udara" → "duel udara", "termurah 1.502" → "tersingkat 1.502" diperbaiki/dihapus.
- **Pemeriksaan ulang:** hitungan kata kasar per bab setelah perbaikan 1.507–1.775 kata (termasuk frontmatter), tetap dalam target 1.500–2.500.

**Keputusan kanon yang dicatat dari audit ini** (juga di bible §7): prasasti fisik vs nada yang menyatu; bilah emas tinggal di tungku; Segel Pamungkas di bawah Menara Sangha, Monas hanya simpul; reaktor minus 12 vs ruang rapat lantai 99; sirkuit hitam bermuara ke gerbang Sangha dan reaktor Sanjaya menyedot energi ke sirkuit itu; masa jaga Ki Sancaka 50 tahun saat peristiwa, 53 tahun saat wafat.
