# Model Generator Reasuransi

_Satu treaty atas hasil produk asal, diukur terpisah: quota share, surplus, XL, stop loss_

Layar: https://aktuarium.org/reasuransi/

## Asumsi dan aturan model

- R1. Satu treaty menutup seluruh kontrak produk asal sejak terbit (risks attaching); masa treaty sama dengan masa kontrak asal.
- R2. Arus kas reasuransi diturunkan bulan demi bulan dari proyeksi kontrak asal (keluaran Model Generator GMA, PAA, atau VFA); mesin kontrak asal tidak dihitung ulang dengan cara lain.
- R3. Quota share: porsi tetap atas premi dan klaim. Surplus: porsi per risiko = min(UP − retensi, lini × retensi) ÷ UP. Excess of loss per risiko: bagian manfaat per kejadian di atas retensi sampai batas lapisan. Stop loss: bagian klaim agregat setahun di atas titik lekat (persen premi) sampai batas.
- R4. Manfaat jiwa per kejadian diketahui pasti (UP); klaim asuransi umum per kejadian dan klaim agregat setahun berdistribusi lognormal dengan rata-rata = harapan model dan koefisien variasi isian, sehingga pemulihan non-proporsional adalah nilai harapan tertimbang probabilitas (par. 33).
- R5. Premi reasuransi: porsi premi asli, tarif setahun per 1.000 UP yang direasuransikan (YRT), atau persen premi asli, dibayar di awal bulan bersama premi asli. Komisi reasuradur yang tidak bergantung klaim mengurangi premi (par. 86(a)). Untuk produk VFA, premi asli adalah biaya asuransi (COI) yang dipungut dari dana.
- R6. Pemulihan diterima di akhir bulan klaim (diukur GMA) atau mengikuti pola pembayaran klaim kontrak asal (diukur PAA).
- R7. Risiko gagal bayar reasuradur (par. 63): pemulihan harapan dikalikan peluang reasuradur masih membayar, (1 − tingkat gagal bayar setahun)^(t/12).
- R8. Model ukur mengikuti produk asal: GMA untuk produk GMA dan VFA (VFA tidak boleh untuk reasuransi yang dimiliki, par. B109), PAA untuk produk PAA bermasa ≤ 1 tahun; produk PAA bermasa lebih panjang diukur GMA.
- R9. RA reasuransi = risiko yang dialihkan (par. 64): RA kontrak asal × PV pemulihan ÷ PV klaim kontrak asal, pada setiap tanggal.
- R10. CSM pada pengakuan awal = −(FCF + RA): biaya atau keuntungan neto pembelian ditangguhkan (par. 65), diakresi pada kurva kontrak asal dan dilepas menurut unit cakupan = pemulihan harapan bulan itu.
- R11. Loss-recovery component (par. 66A–66B): bila kontrak asal onerous saat diakui, pendapatan = kerugian × PV pemulihan ÷ PV klaim kontrak asal dan CSM disesuaikan sebesar itu. Komponen ini dibalik mengikuti loss component kontrak asal; pembalikannya mengurangi pemulihan dan dikeluarkan dari alokasi premi.
- R12. Penyajian (par. 86): alokasi premi reasuransi (beban) = pemulihan harapan + pelepasan RA + pelepasan CSM; jumlah dipulihkan (pendapatan) = pemulihan harapan; keduanya disajikan terpisah dari hasil jasa asuransi. Pendapatan keuangan reasuransi = efek nilai waktu atas FCF, RA, dan CSM.
- R13. PAA: aset sisa cakupan = premi dibayar − premi dialokasikan menurut pola pengakuan kontrak asal; aset klaim terjadi = pemulihan belum diterima (didiskonto bila LIC kontrak asal didiskonto) + RA sebanding RA LIC kontrak asal.
- R14. Tie-out: Δ aset reasuransi = premi dibayar − pemulihan diterima + pendapatan keuangan + (jumlah dipulihkan − alokasi premi); wajib nol setiap bulan.

---
Teks ini sama dengan panel Penjelasan di aplikasi dan sheet Catatan pada berkas Excel yang diunduh.
