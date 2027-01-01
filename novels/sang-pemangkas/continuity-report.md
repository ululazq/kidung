# Continuity Report: Sang Pemangkas

Terakhir diperbarui: audit kontinuitas 16 bab. Ini catatan internal untuk menjaga kanon — tidak untuk dibaca pembaca.

Laporan ini menggantikan laporan lama. Laporan lama mengklaim kanon yang sebagian tidak cocok dengan prosa (Darma mati bab 2, timeline hari 1–131, rumah anyaman dibakar bab 8, pisau dilepas bab 16). Audit ini membaca ulang seluruh 16 bab, memverifikasi tiap temuan ke teks, dan menerapkan perbaikan dalam satu commit. Keputusan kanon dicatat juga di `bible.md` bagian "Keputusan kanon audit kontinuitas".

## Status kanon lintas novel

- **sang-pemangkas** (novel ini): **prequel** — Pemangkasan Besar ~120 tahun sebelum era trilogi. POV Kala, penjalin yang menjadi pemangkas pertama. Prosa novel ini tidak menyebut nama tokoh trilogi (belum lahir); prolepsis bab 13/16 generik.
- Novel era kini (sang-penjalin, pangkal, sang-penganyam, sang-penghubung) tidak diubah oleh audit ini; fakta lintas novel di bawah tetap dipatok ke kanon ter-commit mereka.

## Keputusan kanon audit ini

1. **Skala waktu prosa menang.** Timeline bible hari 1–131 ditulis ulang mengikuti penanda musim/bulan prosa: bab 1–15 kira-kira setahun lebih (tiga minggu ke pemangkasan pertama, tiga bulan pelatihan Gana, satu musim perburuan, musim berikutnya karat kembali dengan Pulau Karang delapan bulan sesudah dipotong), bab 16 bertahun-tahun sesudahnya.
2. **Darma hidup.** Ia tinggal di Pulau Selatan menjaga Titiknya (bab 2). Tangan hitamnya kerusakan kontak lama dengan akar mati, bukan infeksi — karat menyebar antar-akar dan tidak menular ke manusia. Bible/README/continuity lama dikoreksi.
3. **Nama Juru Pangkas lahir bab 6.** Sebutan Juru Pangkas/nama terbuang/ordo di bab 5 dibersihkan. Gana satu garis: peserta pelatihan pemangkasan Dewan sejak bab 4, anggota ordo sejak bab 6.
4. **Rakyat Karang Tua + Werdi ikut hanyut, hidup** di atas pulaunya (bab 13). Kala, Gana, pemangkas, dan utusan menyeberang ke pulau tetangga sebelum akar terakhir lepas dan menonton dari sana.
5. **Rumah anyaman tidak dibakar.** Prosa: gubuk Selasih ditinggalkan kosong (bab 5), catatan sitaannya dibakar bersama catatan penganyam lain (bab 15). Bible/README disesuaikan ke prosa.
6. **Pisau resmi diambil Gana bab 15**; Kala tidak memegang pisau lagi (bab 16 tanpa pisau). Bible lama "dilepas bab 16" disamakan.
7. **Arsip dan catatan Selasih berjejak:** arsip lama Dewan dilewati Kala bab 3; catatan Selasih disita pemangkas dari gubuk kosongnya (bab 5) ke arsip, lalu disembunyikan Kala di balik panel arsip bab 15.

## Fakta yang dipatok ke kanon ter-commit

1. **Pemangkasan Besar ~120 th lalu**: Pulau Karang Tua dipotong dari Jalinan dan hanyut bersama rakyatnya; tidak mati, Jalinan masih mengingatnya (sang-penganyam bab 5). Di prosa novel ini: hari pertama Kala memotong pelan, dua hari berikutnya Gana menyelesaikan, Selasih mati pagi hari ketiga, pulau lepas malamnya (bab 12–13).
2. **"Potong, disambung"** (sang-penganyam bab 4): menganyam menyambung akar yang dipotong; Dewan lama memburu penganyam karena itu. Kebijakan perburuan bergeser di prosa: dijanjikan mengumpulkan-mengajarkan tanpa membunuh (bab 5), menjadi memotong jemari (bab 7) — pergeseran kini ditandai eksplisit sebagai eskalasi tanpa sidang.
3. **"Yang terakhir dipotong, ilmunya dibawa mati"** (sang-penganyam bab 4): Selasih mati menganyam di Titik Karang Tua (bab 13); ilmunya tidak terwariskan utuh, hanya catatan tersembunyi di arsip.
4. **Pemangkas tanpa nama pribadi** lahir di novel ini: Kala membuang namanya menjadi Juru Pangkas (bab 6); Gana melanjutkan ordo (bab 15–16).
5. **"Pemangkasan adalah belas kasih"**: dicetuskan Kisma, diucapkan Kala ke Gana (bab 6), dihidupkan Gana; Kala sendiri menolaknya di akhir.
6. **Hitungan pulau dipatok:** 17 pulau melapor sakit (bab 3); Selatan + Karang + tujuh lain disebut terbukti (bab 5); ordo total telah memotong 17 pulau dan Kala memeriksa 8 sendiri saat karat kembali di semuanya (bab 8). Akar hitam sporadis pertama dilaporkan di Timur ~5 tahun sebelum bab 1.
7. **Karat akar** berbeda dari racun Pangkal Layu dan dari luka pisau; tidak menular ke manusia.

## Temuan audit yang diterapkan

- **Timeline/skala:** penanda prosa dipertahankan; "lima tahun lalu" bab 10 dan "bertahun-tahun" pisau/tali bab 14–15 disesuaikan ke skala ±setahun; prolepsis ~120 tahun dihitung dari Pemangkasan Besar, bukan kematian Kala.
- **Geografi:** Darma menatap selatan ke Pulau Selatan (bab 1); Selasih membawa Kala ke Pulau Karang, bukan tepi Sarang (bab 4); Kisma tidak tiba-tiba di Karang — utusan Dewan yang mencatat; Kala menyimak Karang Tua dari jauh, bukan pulang darinya (bab 8); hanyut ditonton dari pulau tetangga (bab 13); luka Karang Tua disimak ke utara dari tepi Sarang, bukan akar fisik di Sarang (bab 14).
- **Hitungan/hari:** surat tujuh hari bab 10 dihitung mundur enam hari sampai "besok"; Gana + 20 pemangkas tiba sekali (sore hari keenam, berkemah bab 11); bab 12 satu hari + bab 13 dua hari, tuduhan "memotong tiga hari" dan penomoran akar kedua/ketiga diperbaiki; urutan hari perayaan bab 14 diluruskan (ketiga Gana, keempat keluar, kelima menyimak, ketujuh Kisma).
- **Siapa-tahu-apa:** Selasih tahu Pemangkasan Besar dari penghubung yang singgah (bab 9); Werdi tahu perintah dari pengumuman utusan Dewan, bukan isi surat pribadi (bab 10); Kala jujur soal sidang — pernah menyebut penganyam bab 3, diam saat perburuan diputuskan (bab 7); Kisma konsisten soal penganyam (klaim "dongeng" yang bertabrakan dihapus) dan karat lima tahun dijelaskan sporadis (bab 3); "Pulau Selatan sudah lewat" dilunakkan agar sambungan diam-diam bab 4 masuk akal.
- **Duplikat/varian dibersihkan:** kedatangan Selasih bab 1; perkenalan ulang Gana bab 4–6; pengulangan menatap murid bab 6–7; atribusi "Aku tahu" bab 7; tanya-jawab ulang bab 10 dan 11; kutip rusak pidato Selasih bab 11; pidato Gana bab 12; dua varian "Aku tidak harus apa-apa" dan baris Kisma duplikat bab 14; perpisahan Gana dua kali dan paragraf cermin rangkap bab 15; setuju-lalu-"Aku tidak bisa" bab 8 digabung.
- **POV:** omniscient bab 5 (Selasih menunggu) menjadi bayangan/kabar Kala; bisikan Jalinan bab 13 dibingkai simakan Kala; prolepsis bab 16 generik tanpa nama tokoh trilogi dan dibingkai ketidaktahuan Kala.

## Sisa dan risiko yang diawasi

- Bab 16 tetap memakai prolepsis narator terbatas (generik, tanpa nama) — disengaja sebagai penutup prequel; jangan ditambah nama/peristiwa spesifik era trilogi ke prosa novel ini.
- Nasib jangka panjang rakyat Karang Tua yang hanyut tidak diceritakan sesudah bab 13 selain hidup dan menunggu bersama pulaunya; jangan ada novel yang memulangkan mereka sebelum waktunya.
- Darma tidak muncul lagi sesudah bab 2; ia hidup di Pulau Selatan — jangan tulis ia mati di era ini tanpa peristiwa di prosa.
- Jangan samakan karat akar dengan racun Pangkal Layu; jangan tulis penganyam "tidak pernah ada" — mereka ada, diburu, ilmunya yang hilang.
- "Pemangkasan = belas kasih" doktrin ordo dari ketakutan Kisma, ditolak Kala di akhir.
