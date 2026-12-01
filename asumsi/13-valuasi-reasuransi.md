# Valuasi Reasuransi

_Aset kontrak reasuransi per treaty atas hasil Valuasi Gross, diukur terpisah_

Layar: https://aktuarium.org/valuasi-reasuransi/

## Asumsi dan aturan model

- R15. Setiap polis: kontrak asal sejak terbit = Model Generator dengan isian polis itu (sama dengan Telusur Polis); treaty diukur pada kurva hasil sumber. Posisi pada tanggal valuasi = keadaan treaty di bulan polis berjalan; dampak kurva tanggal valuasi (X5) tidak diterapkan pada reasuransi.
- R16. Periode berjalan memakai jendela bulan yang sama dengan Valuasi Gross: bulan polis e − H + 1 sampai e dijumlah per bulan kalender. Treaty atas polis yang terbit dalam jendela diakui di bulan terbitnya.
- R17. Grup reasuransi = satu treaty atas satu kode produk (par. 61). Produk model kustom dan data besar (di atas 250 ribu polis) belum didukung; produk bermata uang asing dijabarkan ke rupiah dengan kurs produknya.
- R18. Aset klaim terjadi reasuransi dapat diambil dari hasil layar Klaim Terjadi Reasuransi (recoverable atas LIC hasil IBNR gross, Petunjuk Teknis IBNR 7.2–7.3): nilai kini recoverable sesudah penyesuaian gagal bayar ditambah RA menggantikan perkiraan model untuk kode produknya pada tanggal valuasi. Selisihnya dicatat sebagai jumlah yang dipulihkan (perubahan terkait jasa lalu) di bulan terakhir periode, pada baris grup tersendiri, sehingga identitas aset tetap menutup.

---
Teks ini sama dengan panel Penjelasan di aplikasi dan sheet Catatan pada berkas Excel yang diunduh.
