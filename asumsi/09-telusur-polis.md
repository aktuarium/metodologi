# Telusur Polis

_Panggil satu polis dari hasil valuasi dan ukur seperti Model Generator_

Layar: https://aktuarium.org/telusur-polis/

## Asumsi dan aturan model

- X1. Polis dibaca dengan pembaca data polis yang sama dengan Valuasi Gross, dan input mesinnya diambil dari mesin portofolio: asumsi hasil sumber, tabel per segmen, dan kolom penimpa polis ikut semuanya. Tanggal pengakuan awal = tanggal terbit polis; posisi yang disorot = tanggal valuasi.
- X2. Jumlah polis saat terbit disetarakan supaya polis yang masih bertahan pada tanggal valuasi sama dengan jumlah polis di data (M4). Seluruh deret mesin linear terhadap jumlah polis, jadi penyetaraan itu eksak.
- X3. Posisi pada tanggal valuasi dibandingkan dengan polis yang sama diukur mesin valuasi sebagai grupnya sendiri. Selisihnya wajib nol untuk GMA dan PAA, sesudah BEL (GMA) atau LIC (PAA) dibawa ke kurva tanggal valuasi (X5). Di valuasi yang sebenarnya CSM dan loss component diukur per grup kontrak.
- X4. Kontrak VFA yang sudah berjalan dimulai ulang oleh valuasi pada tanggal valuasi (nilai dana, sisa masa, usia yang dicapai — M14), sedangkan telusur memproyeksikannya sejak terbit. Selisihnya ditampilkan apa adanya dan tidak dianggap galat.
- X5. Kurva diskonto. Model Generator memakai satu kurva sejak tanggal terbit, sehingga nilai kininya pada tanggal valuasi memakai tingkat forward kurva itu. Valuasi mengukur polis yang sudah berjalan dengan kurva yang dimulai dari tanggal valuasi (M7): arus kas masa depan untuk GMA, klaim yang belum dibayar (LIC) untuk PAA. Dengan tingkat datar keduanya sama; dengan kurva per tenor BEL (GMA) atau LIC dan RA LIC (PAA) berbeda sebesar dampak kurva, yang dihitung dari arus kas Model Generator yang sama dan ditampilkan tersendiri. RA, CSM, dan loss component GMA digulirkan pada tingkat sejak terbit di kedua tempat dan tidak terpengaruh; LRC PAA tidak didiskonto.
- P2. Satu baris = satu polis. Usia masuk dihitung dari tanggal lahir pada tanggal terbit menurut aturan usia yang dipilih; bila tanggal lahir kosong, kolom usia masuk dipakai.
- P5. Kolom asumsi per polis — biaya pemeliharaan, komisi, akuisisi, tingkat lapse, pengali mortalita, rasio klaim, frekuensi dan severitas klaim — menggantikan asumsi hasil sumber untuk polis itu saja, termasuk vektor per tahunnya dan tabel per segmen, lalu ikut digeser guncangan skenario. Asumsi pasar (diskonto, inflasi) dan RA tetap satu untuk seluruh polis.
- P14. Hasil per polis. Setiap polis dicatat dua kali. (a) Berdiri sendiri: polis diukur sebagai grupnya sendiri pada tanggal valuasi (BEL atau LRC dasar + loss component + PV LIC, RA yang digulirkan sejak terbit, CSM, loss component); angkanya sama dengan kolom Valuasi di Telusur Polis dan, sesudah dampak kurva, dengan Model Generator. (b) Porsi grup: RA, CSM, dan loss component grup dibagi ke polisnya sebanding nilai berdiri sendiri (bila jumlahnya nol, sebanding jumlah polis); BEL tidak dibagi karena jumlahnya sudah sama dengan BEL grup. Jumlah porsi per grup sama dengan grup; selisih antara keduanya adalah efek pengelompokan (par. 16). Penyesuaian LIC dari hasil IBNR dicatat pada tingkat produk dan tidak dibagi ke polis.
- P26. Bulan terbit = bulan proyeksi 1. Kontrak dihitung mulai awal bulan terbitnya: polis yang terbit di bulan valuasi sudah membayar premi pertama dan menjalani satu bulan cakupan pada akhir bulan itu, sehingga kas, pendapatan, dan liabilitas bulan valuasi memuatnya. Di Telusur Polis, tanggal pengakuan Model Generator (t = 0) adalah akhir bulan sebelum bulan terbit.

---
Teks ini sama dengan panel Penjelasan di aplikasi dan sheet Catatan pada berkas Excel yang diunduh.
