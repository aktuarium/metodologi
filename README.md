# Metodologi Aktuarium

Repositori ini memuat metodologi [Aktuarium](https://aktuarium.org), platform alat aktuaria yang gratis dan metodologinya terbuka untuk ditelaah. Isinya adalah asumsi dan aturan model setiap alat, serta contoh berkas Excel berformula yang dihasilkan aplikasi.

Saat ini tersedia ruang Valuasi Kontrak Asuransi dengan acuan PSAK 117 (IFRS 17): asumsi dan produk, model per produk, valuasi gross, reasuransi yang dimiliki, laporan keuangan, sampai verifikasi. Ruang Valuasi Imbalan Kerja (PSAK 219) dan Valuasi Asuransi Syariah (PSAK 408) menyusul.

## Isi

| Alat | Fungsi | Jumlah aturan | Contoh |
|---|---|---|---|
| [Discount Rate Lab](asumsi/01-discount-rate-lab.md) | Bentuk kurva diskonto current & locked-in dari data pasar | 12 | [Excel](contoh-excel/Aktuarium_DiscountRateLab.xlsx) |
| [Tabel Mortalita, Morbiditas & Frekuensi](asumsi/02-tabel-mortalita.md) | qx, morbiditas, dan frekuensi klaim dari acuan/pengalaman | 17 | [Excel](contoh-excel/Aktuarium_TabelMortalita.xlsx) |
| [Model Generator GMA](asumsi/03-gma.md) | Ukur satu kontrak jangka panjang: BEL, RA, CSM, laporan | 28 | [Excel](contoh-excel/Aktuarium_GMA.xlsx) |
| [Model Generator PAA](asumsi/04-paa.md) | Ukur kontrak jangka pendek: LRC, LIC, uji kelayakan PAA | 27 | [Excel](contoh-excel/Aktuarium_PAA-Generator.xlsx) |
| [Model Generator VFA](asumsi/05-vfa.md) | Ukur unit-link & partisipasi: fee variabel dan CSM | 30 | [Excel](contoh-excel/Aktuarium_VFA.xlsx) |
| [Request Model](asumsi/06-model-kustom.md) | Ajukan model produk, pasang berkas modelnya, lalu jalankan seperti Model Generator | 15 | — |
| [IBNR & LIC](asumsi/07-ibnr-lic.md) | Liabilitas klaim gross (IBNR, LIC) dari segitiga klaim, sebelum reasuransi | 19 | [Excel](contoh-excel/Aktuarium_IBNR-LIC.xlsx) |
| [Valuasi Gross](asumsi/08-valuasi-gross.md) | Liabilitas kontrak asuransi seluruh polis sebelum reasuransi (gross) | 41 | [Excel](contoh-excel/Aktuarium_ValuasiPolis.xlsx) |
| [Telusur Polis](asumsi/09-telusur-polis.md) | Panggil satu polis dari hasil valuasi dan ukur seperti Model Generator | 9 | [Excel](contoh-excel/Aktuarium_TelusurPolis.xlsx) |
| [Skenario & Sensitivitas](asumsi/10-skenario.md) | Uji dampak perubahan asumsi pada BEL, RA, dan CSM | 13 | [Excel](contoh-excel/Aktuarium_Skenario.xlsx) |
| [Model Generator Reasuransi](asumsi/11-reasuransi.md) | Satu treaty atas hasil produk asal, diukur terpisah: quota share, surplus, XL, stop loss | 14 | — |
| [Klaim Terjadi Reasuransi](asumsi/12-klaim-terjadi-reasuransi.md) | Recoverable atas liabilitas klaim hasil IBNR gross: aset klaim terjadi reasuransi | 4 | — |
| [Valuasi Reasuransi](asumsi/13-valuasi-reasuransi.md) | Aset kontrak reasuransi per treaty atas hasil Valuasi Gross, diukur terpisah | 4 | — |
| [Laporan Keuangan PSAK 117](asumsi/14-laporan-keuangan.md) | Laporan gross; reasuransi yang dimiliki ditambahkan terpisah bila ada hasilnya: posisi, laba rugi, jurnal, pengungkapan, tutup periode | 15 | [Excel](contoh-excel/Aktuarium_LaporanKeuangan.xlsx) |
| [Quick Tools](asumsi/15-quick-tools.md) | Hitung cepat nilai kini, konversi bunga, usia, CU, dan qx | 7 | [Excel](contoh-excel/Aktuarium_QuickTools.xlsx) |

Folder [`contoh-excel/`](contoh-excel) berisi contoh berkas Excel keluaran aplikasi dengan nilai berlabel ILUSTRASI. Perhitungannya ditulis sebagai rumus yang dapat ditelusuri; bagian yang memang nilai keluaran mesin ditandai di sheet Catatan, dan sheet Ringkasan memuat pemeriksa (tie-out) yang wajib bernilai nol. `Aktuarium_DataPolis_GMA_ILUSTRASI.xlsx` adalah contoh data polis untuk Valuasi Gross, dan `Aktuarium_DaftarKlaim_ILUSTRASI.xlsx` contoh daftar klaim untuk IBNR & LIC.

## Baca di Aktuarium

Alat yang dijelaskan di repositori ini dapat dibuka langsung di browser, dan konsepnya dibahas di halaman materi berikut.

| Topik | Alat | Materi | Istilah |
|---|---|---|---|
| Model umum PSAK 117 | [GMA](https://aktuarium.org/gma/) | [Modul GMA](https://aktuarium.org/belajar/gma/) | [CSM](https://aktuarium.org/glosarium/csm/), [BEL](https://aktuarium.org/glosarium/bel/), [risk adjustment](https://aktuarium.org/glosarium/risk-adjustment/) |
| Pendekatan alokasi premi | [PAA](https://aktuarium.org/paa-generator/) | [Modul PAA](https://aktuarium.org/belajar/paa/) | [PAA](https://aktuarium.org/glosarium/paa/), [LRC](https://aktuarium.org/glosarium/lrc/), [LIC](https://aktuarium.org/glosarium/lic/) |
| Pendekatan fee variabel | [VFA](https://aktuarium.org/vfa/) | [Modul VFA](https://aktuarium.org/belajar/vfa/) | [VFA](https://aktuarium.org/glosarium/vfa/) |
| Tingkat diskonto | [Discount Rate Lab](https://aktuarium.org/discount/) | [Modul tingkat diskonto](https://aktuarium.org/belajar/diskonto/) | [Smith-Wilson](https://aktuarium.org/glosarium/smith-wilson/), [LLP](https://aktuarium.org/glosarium/llp/), [premi ilikuiditas](https://aktuarium.org/glosarium/premi-ilikuiditas/) |
| Liabilitas klaim | [IBNR & LIC](https://aktuarium.org/ibnr/) | [Modul IBNR](https://aktuarium.org/belajar/ibnr/) | [IBNR](https://aktuarium.org/glosarium/ibnr/), [chain ladder](https://aktuarium.org/glosarium/chain-ladder/) |
| Valuasi dan laporan | [Valuasi Gross](https://aktuarium.org/valuasi-polis/), [Laporan Keuangan](https://aktuarium.org/laporan-keuangan/) | [Alur kerja valuasi](https://aktuarium.org/belajar/alur/) | [Loss component](https://aktuarium.org/glosarium/loss-component/) |

Referensi lengkap: [Belajar PSAK 117](https://aktuarium.org/belajar/), [Glosarium aktuaria](https://aktuarium.org/glosarium/), [Ringkasan PSAK 117](https://aktuarium.org/regulasi/psak-117/) dan [SEOJK 23 Tahun 2024](https://aktuarium.org/regulasi/seojk-23-2024/).

## Prinsip kerja

- Seluruh perhitungan dijalankan di browser pada perangkat pengguna. Tidak ada akun, basis data, atau layanan Aktuarium yang menerima data input.
- Hasil dapat diunduh sebagai berkas Excel yang memuat rumus.
- Setiap perhitungan memuat tie-out yang wajib bernilai nol, dan setiap keluaran diuji dengan test otomatis serta perhitungan ulang independen.
- Asumsi yang tertulis di sini sama dengan panel Penjelasan di aplikasi dan sheet Catatan pada berkas Excel.

## Riwayat

- 1 Desember 2026: isi disesuaikan dengan aplikasi (15 dokumen aturan, contoh Excel dibangun ulang). Layar CSM Roll-Forward dihapus dari aplikasi; pergerakan CSM kini ada di Laporan Keuangan PSAK 117.
- September 2026: rilis pertama.

## Masukan

Temuan pada perhitungan, usulan penyempurnaan, dan diskusi metodologi dapat disampaikan melalui [Issues](https://github.com/aktuarium/metodologi/issues) atau [formulir Masukan](https://aktuarium.org/masukan/). Mohon tidak melampirkan data polis atau data perusahaan; contoh angka cukup memakai data ilustrasi.

Para aktuaris yang menelaah metodologi tercantum di [halaman Kontributor](https://aktuarium.org/kontributor/).

## Kode sumber

Kode aplikasi dikelola secara privat oleh pengembang. Yang dibuka di sini adalah metodologinya, sehingga setiap angka dapat ditelaah dan direproduksi di Excel.

## Lisensi dan batas tanggung jawab

Dokumentasi dan contoh berkas di repositori ini dilisensikan di bawah [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Anda boleh menyalin dan mengadaptasinya dengan menyebutkan sumber: *Aktuarium (aktuarium.org)*.

Aktuarium adalah alat bantu perhitungan. Hasilnya bergantung pada asumsi, data, dan pertimbangan yang dimasukkan pengguna, dan bukan merupakan opini aktuaria, nasihat profesional, atau pernyataan kepatuhan. Tanggung jawab atas penggunaan hasil berada pada pengguna.

---

Dikembangkan oleh Fadhil Muhammad Hafizd · [aktuarium.org](https://aktuarium.org) · [YouTube](https://www.youtube.com/@aktuarium_org)
