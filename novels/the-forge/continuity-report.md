# Laporan Kontinuitas: The Forge

Tanggal audit: 2027-01-02
Cakupan: bab 1–16 terhadap `bible.md`, `outline.md`, dan `README.md` novel ini.
Metode: baca penuh 16 bab + bible/outline/README; verifikasi ledger level, hitungan retakan, timeline, siapa-tahu-apa, dan janji kerangka. Laporan sebelumnya (2026-08-10) menyatakan nol masalah — pernyataan itu tidak akurat dan diganti laporan ini.

## Ringkasan jujur

Audit menemukan 10 kelompok masalah kontinuitas, termasuk ledger level yang tidak pernah mencapai angka bible, hitungan retakan mesin yang berubah-ubah (±100 → 23 → 67+1), timeline bab 4 yang tergabung dari dua versi keberangkatan, dan janji outline yang tidak terjadi di prosa. Semua kelompok di bawah sudah diperbaiki dalam commit audit ini tanpa mengubah alur besar. Keputusan kanon dicatat di `bible.md` bagian "Keputusan kanon audit 2027-01-02".

## Temuan dan perbaikan yang diterapkan

1. **Bab 1 — Yara.** Kepala desa menyebut "Silver. Empat belas" padahal Kindling Yara Bronze 14; Torbin dan kepala desa menyebut "anak Yara" padahal Yara sendiri anak 12 tahun yang Kindling. Disamakan: Yara, Bronze 14.
2. **Bab 4 — dua keberangkatan tergabung.** Yara tiba-tiba hadir di longsor desa ketiga padahal ditinggal di Forgehold, lalu Gren+Nira "meninggalkan Forgehold" lagi. Dirapikan: kabar desa lain tiba di Forgehold, longsor menghantam Forgehold sendiri (Yara wajar hadir), Gren naik Silver 24, keputusan final berangkat sesudah longsor, perpisahan Thane, satu perjalanan ke utara.
3. **Ledger Nira.** Bible Bronze 17 → Gold 31 tidak pernah tercapai; kenaikan bab 5 dan bab 9 saling meniadakan (18→19→20 seolah bab 5 tidak terjadi). Dikunci: Bronze 17 (bab 2) → 18 → 19 (bab 5) → Bronze 20 (bab 9) → Gold 31 (bab 11, saat melihat peta jalan mesin — persiapan sistem selesai).
4. **Ledger Gren.** Silver 23 → 24 (bab 4) → 25–27 (bab 10) → langsung Gold 38–40 (bab 13); Emerald 45 bible tidak pernah dicapai. Dijembatani dengan kenaikan dari kerja/pemahaman: Gold 31 (bab 11), Gold 32–37 (bab 12), Gold 38–40 (bab 13), Emerald 41–45 (bab 14). Bible dipertahankan, prosa yang dilengkapi.
5. **Vask dan cap 70.** Bible Vask ~60 tahun, hilang 20 tahun lalu; prosa menyebut merasakan tembok 70 tahun dan belajar dari Thane 50 tahun lalu. Diluruskan: magang Thane 40 tahun lalu (usia ~20), hilang usia ~40, merasakan cap sejak Kindling — hampir 50 tahun. Gren Silver 24 tidak lagi mengaku merasakan tembok cap 70; ia hidup di bawah bayangannya, yang berhenti di tembok adalah Vask. Pita tier dikunci di bible (10 level/tier): cap 70 = ujung Amethyst, bukan di atas Emerald.
6. **Retakan mesin.** Bab 9 ±100, bab 11 23 diselaraskan 7 retak lagi, bab 12 41/53/67 + "satu terakhir", bab 13 masih "satu lagi". Dikunci total **68 sambungan**: bab 9 = 1, bab 10 = 5, bab 11 = 28 lalu 7 kembali retak (bersih 21), bab 12 bersih 41 → 53 → 67, bab 13 sambungan ke-68 tertunda pengepungan, bab 14 ke-68 selesai.
7. **Identitas denyut menyamar.** Bergeser antara benda ditanam, bekas palu, tahanan Vael, pemakan Hearth Chosen, dan alat Hollow King; suara Vael penjaga denyut asli/penulis cap 70 tidak ditegaskan hubungannya. Dikunci di bab 8 dan bible: dua suara adalah dua belahan sisa Vael yang sama — penjaga denyut asli dan tahanan yang menjadi palu. Denyut menyamar bukan Hollow King dan bukan alatnya; Hollow King memanfaatkan retakan dari luar lewat Vask. Benda gelap/bekas palu = wujud fisik tahanan; Chosen yang dimakan = aliran Hearth curian, bukan identitas baru.
8. **Bab 9 — bocor siapa-tahu-apa.** Gren mengutip ucapannya "di Durvahl" soal keberuntungan Hearthkin = persiapan, padahal ia tidak pernah mengatakannya di sana (baru dugaan di Garrison bab 5, kebenaran bab 11). Rujukan diperbaiki ke Garrison bab 5.
9. **Janji bible/outline yang tidak terjadi.** Dihadirkan ringkas, bukan dihapus: Kindling serentak seluruh benua (laporan tiba bab 13), warga selamat karena Nira mengosongkan jembatan (bab 12), surat Thane "batu juga bisa sembuh" (bab 15), penjelasan Thane "batu menyimpan ingatan" + "memahami cara ia dibangun" di bab 2 sebelum Batu Asal. Bible/outline diselaraskan.
10. **Kecil.** Batu Asal: 11 monolit mengelilingi + Batu Asal = 12 batu/12 denyut (sebelumnya 12 mengelilingi + tengah dihitung 12). Fragmen Inggris "Either way" bab 5 diganti. Kutip lolos `\"` bab 12 (3 tempat) dibersihkan. "menggunakanku" → "menggunakanmu/menggunakamu" di bab 7 dan 10 (konteks lawan bicara). Nama Kest bab 10 tanpa perkenalan diganti Rook. Bab 15 rujukan ucapan Rook diperbaiki ke ruang utama Garrison (bab 8), bukan halaman sekolah. Bab 16 paragraf denyut mesin duplikat verbatim dihapus, pengakuan Nira yang diulang dihapus, Gren tidak lagi mengaku datang sendirian ke Heart of the World (ia bersama Nira). README Babak I/II diselaraskan: petunjuk mesin di Batu Asal bab 3, konfirmasi fisik + denyut ganda di Garrison bab 5.

## Konsistensi terkonfirmasi setelah perbaikan

- **Ledger level**: Gren Silver 23 → Emerald 45; Nira Bronze 17 → Gold 31; Vask Emerald 42; Thane Sapphire 55; Yara Bronze 14. Semua kombinasi tier+level valid terhadap pita tier bible.
- **Retakan**: satu total 68, hitungan bersih konsisten bab 9–14.
- **Timeline**: Durvahl bab 1–4 (longsor dan keputusan di bab 4) → Garrison bab 5 → Vask bab 6–7 → twist bekas palu bab 8 → keputusan + retakan pertama bab 9 → bentrok bab 10 → kebenaran Hearthkin + Gold 31 bab 11 → Harmonize + jembatan bab 12 → pengepungan + Kindling serentak bab 13 → klimaks Emerald 45 bab 14 → aftermath + surat Thane bab 15 → epilog + ketukan luar bab 16.
- **Siapa tahu apa**: Gren mendengar gema bab 1, petunjuk mesin bab 3, konfirmasi bab 5, kebenaran cap 70 bab 9; Nira merasakan sejak bab 2, mengerti bab 11; Vask berbalik bab 14. Tidak ada lagi rujukan ke ucapan yang belum terjadi.
- **Panjang bab**: 16/16 dalam band 1.800–2.200 kata bible. Nol H1 di body; frontmatter tiga baris utuh.

## Sisa keputusan penulis

1. **Lonjakan level klimaks** — Gren Emerald 41–45 dalam satu pekerjaan bab 14 dan Nira Bronze 20 → Gold 31 bab 11 adalah lonjakan besar; keduanya diberi dasar deeds/persiapan di teks dan sesuai angka bible/outline, tetapi penulis boleh melunakkannya dengan menurunkan angka bible bila terasa terlalu cepat.
2. **Dua belahan Vael** — hubungan suara penjaga dan tahanan dikunci sebagai satu pengorbanan; bila universe bible Auren mengunci hal lain soal Vael, samakan di sana.
3. **Vask bab 15–16** — kepulangan ke Durvahl tetap sebagian dilaporkan (surat Thane membuka pintu, bab 16 menyebutnya bekerja di Forgehold timur); adegan kepulangan penuh belum ditulis.
4. **Kebenaran Hearthkin** — bab 11 mengunci "persiapan bahaya/peta"; lapisan lanjutan di novel universe berikutnya (antena kedatangan) tidak kontradiktif, tetapi perlu dijaga agar tidak dibaca sebagai drift.
