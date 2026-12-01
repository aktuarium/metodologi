# Request Model

_Ajukan model produk, pasang berkas modelnya, lalu jalankan seperti Model Generator_

Layar: https://aktuarium.org/model-kustom/

## Asumsi dan aturan model

- K1. Bulan t = 1..n; nilai indeks 0 adalah nilai awal langkah.
- K2. Langkah dihitung berurutan setiap bulan; rumus hanya merujuk isian, t, tahun, bulan, langkah sebelumnya, PREV(langkah), dan tabel.
- K3. Peran memetakan langkah ke deret proyeksi mesin ukur; beberapa langkah berperan sama dijumlahkan.
- K4. Deret tanpa peran dihitung dengan aturan mesin ukur (arus keluar awal/akhir bulan dan komisi tahun 1 sebagai arus kas akuisisi GMA; alokasi premi, ACF, dan klaim dibayar PAA; total potongan, pembayaran senilai dana, dan arus tidak bervariasi VFA).
- K5. Pengukuran memakai isian Model Generator model itu dengan fitur yang sama: metode RA termasuk PAD, angka aktual periode 1, perubahan estimasi, uji kelayakan PAA, dan imbal hasil aktual VFA.
- K6. Rekonsiliasi per deret: selisih relatif ≤ 1e-9 per bulan, atau perbedaan metodologi yang dikonfirmasi; angka hasil Excel ≤ Rp0,5.
- K7. Hasil tak hingga atau bukan angka adalah galat model, tidak pernah diganti nol.
- K8. Model hanya tersimpan sesudah Anda menyetujuinya; setiap simpan menjadi versi baru.
- K9. Di Valuasi Gross, proyeksi satu kontrak dari terbit diskalakan ke jumlah polis pada tanggal valuasi, jadi setiap deret wajib linear terhadap jumlah polis.
- K10. Isian yang diberi kolom data polis (termasuk kolom bebas x_…) diisi per polis; panjang proyeksi dihitung ulang per polis. VFA diproyeksikan dari terbit; kolom Nilai dana dipakai bila model bisa menilai ulang dana (K15).
- K11. Skenario hanya menggeser isian dan tabel yang diberi jenis guncangan; tingkat diskonto dan RA digeser mesin ukur seperti produk biasa.
- K12. Isian boleh berupa deret per tahun polis atau per bulan proyeksi (nilai terakhir diteruskan, sama dengan Model Generator); isian yang diisi data polis memakai nilai polis itu.
- K13. Nilai awal (bulan 0) boleh berumus dan merujuk isian serta nilai awal langkah sebelumnya.
- K14. RA metode PAD = proyeksi ulang dengan isian dan tabel bertanda mortalita, lapse, dan biaya dikali (1 + margin PAD); tanpa tanda, RA PAD nol.
- K15. Penilaian ulang dana VFA (imbal hasil aktual, kolom Nilai dana): pada bulan penilaian ulang langkah berperan dana dikali faktornya, lalu bulan berikutnya membaca PREV dari nilai itu.

---
Teks ini sama dengan panel Penjelasan di aplikasi dan sheet Catatan pada berkas Excel yang diunduh.
