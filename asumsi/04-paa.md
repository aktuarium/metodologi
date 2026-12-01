# Model Generator PAA

_Ukur kontrak jangka pendek: LRC, LIC, uji kelayakan PAA_

Layar: https://aktuarium.org/paa-generator/

## Asumsi dan aturan model

- G1. Basis bulanan. Satu grup kontrak diterbitkan pada t = 0; proyeksi berlanjut setelah coverage berakhir sampai klaim terakhir dibayar.
- G2. Premi, komisi, dan biaya terjadi di AWAL bulan; polis yang lapse berhenti membayar. Klaim terjadi dan dibayar di AKHIR bulan.
- G3. Pendapatan = premi yang diharapkan dialokasikan menurut pola pengakuan (par. B126): berlalunya waktu atau polis in-force.
- G4. Klaim terjadi = rasio klaim × premi portofolio × porsi pengakuan bulan itu. Biaya penanganan klaim adalah persentase klaim dan diselesaikan bersama klaimnya.
- G5. Klaim terjadi dibayar menurut pola pembayaran: porsi per bulan keterlambatan, dinormalkan menjadi 100%.
- G6. LIC = PV arus kas klaim yang belum dibayar + RA LIC (% dari PV). Tanpa diskonto faktornya 1 (par. 59(b)); dengan diskonto, bunga atas LIC awal bulan menjadi beban keuangan asuransi.
- G7. Biaya akuisisi dibayar pada t = 1: dibebankan langsung atau ditangguhkan dan diamortisasi sebanding pola pengakuan (par. 59(a)).
- G8. LRC tidak didiskonto (par. 56). Uji onerous (par. 57-58): arus kas pemenuhan sisa coverage (klaim × (1 + RA LRC) + pemeliharaan + arus kas akuisisi ditangguhkan yang belum dibayar − premi mendatang) dibanding LRC dasar; kelebihannya adalah loss component sebagai level dan perubahannya masuk beban.
- G9. Liabilitas sebelum pengakuan awal nol, jadi loss component pada pengakuan awal diakui sebagai beban periode 1.
- G10. Klaim aktual periode 1 menggantikan klaim terjadi yang diharapkan pada bulan-bulan periode 1 secara proporsional dan ikut diselesaikan menurut pola pembayaran.
- G11. Basis klaim mortalita (asuransi jiwa berjangka): klaim terjadi = polis meninggal × UP. qx bulanan = 1 − (1 − qx tahunan)^(1/12) pada usia masuk + tahun coverage − 1; kematian mengurangi polis in-force sebelum lapse.
- G12. Komisi = persentase premi, dibayar bersama premi; bersama biaya akuisisi per polis ia adalah arus kas akuisisi. Biaya yang tidak dapat diatribusikan tidak masuk LRC maupun uji onerous dan disajikan sebagai beban lain.
- G13. Kas menerima premi serta membayar komisi dan biaya di awal bulan, memperoleh bunga pada tingkat investasi atas saldo positif itu, lalu membayar klaim di akhir bulan. Pendapatan investasi disajikan terpisah dari beban keuangan asuransi. Cek neraca: kas = liabilitas + laba ditahan.
- G14. Basis klaim frekuensi × severitas (asuransi umum): klaim terjadi = unit risiko in-force × (frekuensi tahunan / 12) × severitas × faktor inflasi severitas. Unit risiko = polis in-force × unit per polis, sehingga lapse mengurangi paparan. Basis ini tidak memakai tabel mortalita maupun uang pertanggungan. Severitas dapat diisi per tahun polis atau per bulan; bila demikian, faktor inflasi severitas bernilai 1.
- G15. Komisi boleh dibayar di muka: komisi atas premi 12 bulan pertama per polis dibayar sekaligus di bulan 1 (tanpa pengembalian bila lapse); bawaannya komisi ikut setiap premi yang dibayar. Sesudah bulan 12 komisi selalu ikut premi.
- G16. Objek pertanggungan asuransi umum (orang, benda berumur, atau lainnya) hanya menentukan atribut polis yang diminta dan tabel per segmen yang dicocokkan; ia tidak masuk rumus klaim.
- G17. Tabel jaminan: satu kolom per jaminan berisi severitas per tahun polis atau per bulan, dengan frekuensi tahunan per jaminan. Mesin memakai frekuensi total Σ fᵢ dan severitas rata-rata tertimbang Σ fᵢ·sᵢ / Σ fᵢ per waktu, sehingga klaim yang diharapkan sama persis dengan jumlah klaim tiap jaminan. Inflasi severitas berlaku atas nilai tabel.
- G18. Premi per tahun polis: premi tahun y dibagi rata atas angsuran yang jatuh di tahun itu dalam masa pembayaran; tahun yang tidak diisi memakai nilai tahun sebelumnya. Di Valuasi Gross bentuk pola ini dipakai dan diskalakan ke premi total tiap polis.
- G19. Komisi, biaya akuisisi, pemeliharaan tidak dapat diatribusikan, biaya penanganan klaim, RA LIC, RA LRC, dan tingkat investasi boleh per tahun polis atau per bulan (F1-F6). Biaya akuisisi per polis per tahun dibayar di awal tahun polis atas polis in-force; satu angka = tahun 1 saja. Komisi dibaca pada bulan premi (di muka: tingkat bulan 1), biaya klaim dan RA LRC pada bulan klaim terjadi, RA LIC dan tingkat investasi pada bulan saldo sejak pengakuan awal grup.
- G20. Basis mortalita: manfaat meninggal per polis dari tabel manfaat (porsi UP atau Rp per 1.000 UP, per tahun/bulan polis atau usia); tanpa tabel = UP tetap. Rider dibayar atas polis in-force awal bulan dengan tingkat kejadian bulanan 1 − (1 − tingkat tahunan)^(1/12), tanpa mengurangi jumlah polis, sama dengan GMA (A22).
- G21. Waktu lapse τ dalam bulan (0 = awal, 1 = akhir, bawaan): kematian = in-force × q × (1 − (1 − τ)·w), lapse = in-force × w × (1 − τ·q); klaim mortalita mengikuti kematian gabungan. τ = 1 sama dengan rumus semula. Sama dengan A26 GMA.
- G22. Angka aktual untuk pengecekan (opsional), sama dengan A27 GMA. Persentase klaim mengalikan klaim yang terjadi pada periode pelaporan yang berakhir di tanggal posisi (tanpa tanggal posisi: periode 1), sehingga ikut masuk LIC dan dibayar menurut pola pembayaran. Selisih premi dan biaya pemeliharaan dicatat sekali di bulan terakhir periode itu: masuk kas, pendapatan, dan beban, sedangkan LRC tidak berubah. Valuasi Gross dan Telusur Polis tidak membaca isian ini.
- E1. Uji kelayakan par. 53(a) hanya dijalankan bila diminta dan tidak mengubah pengukuran PAA.
- E2. Pembanding memakai arus kas yang sama, diukur dengan pendekatan umum: klaim dinilai pada PV saat terjadi memakai pola pembayaran, ditambah pemeliharaan dan arus kas akuisisi. Premi di awal bulan, arus keluar di akhir bulan.
- E3. Kurva pembanding adalah tingkat diskonto layar walau LIC tidak didiskonto; perbedaan diskonto itulah salah satu yang diuji.
- E4. RA pembanding = RA LRC × PV arus keluar sisa. CSM par. 38 = maks(0, −(BEL + RA)), diakresi pada kurva dan dilepas sebanding pola pengakuan yang sama.
- E5. Masa pertanggungan ≤ 12 bulan lolos otomatis (par. 53(b)). Bulan dengan LRC pembanding di bawah lantai materialitas dikecualikan; selisih terhadap puncak dan terhadap LRC keduanya dihitung.

---
Teks ini sama dengan panel Penjelasan di aplikasi dan sheet Catatan pada berkas Excel yang diunduh.
