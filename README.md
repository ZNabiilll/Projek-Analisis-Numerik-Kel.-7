# Analisis Numerik Penghematan dan Kelayakan Investasi PLTS Berdasarkan Segmen Pelanggan

Proyek Analisis Numerik yang mengolah 10.000 catatan operasional harian Pembangkit Listrik Tenaga Surya (PLTS) di Indonesia, periode 2 Januari sampai 21 Oktober 2026.

## Tujuan

- Mengisi tanggal yang kosong pada deret waktu tiap segmen pelanggan.
- Menghitung akumulasi produksi surya, impor listrik PLN, dan penghematan biaya.
- Melihat hubungan antara kapasitas panel dan waktu balik modal (*Break-Even Point*/BEP).

## Segmen Pelanggan

- Residensial Rumah Tangga (R-1/R-2)
- Komersial Bisnis (B-2/B-3)
- Industri Manufaktur (I-3/I-4)
- Sosial / Fasilitas Publik (S-2)

## Metode

| Tahap | Metode | Kegunaan |
|---|---|---|
| 1 | Pembersihan data | Membuang kolom kosong, menghitung BEP, merata-ratakan data harian per segmen |
| 2 | Interpolasi *Cubic Spline* | Mengisi tanggal yang kosong |
| 3 | Integrasi numerik (Trapesium dan Simpson) | Menghitung akumulasi mingguan dan total periode |
| 4 | Regresi *Least Squares* | Memodelkan BEP terhadap kapasitas terpasang (kWp) |

BEP dihitung sebagai `biaya investasi / (penghematan harian × 365)`.

## Hasil Utama

Angka akumulasi berlaku untuk **satu instalasi rata-rata** di tiap segmen (aturan Trapesium), bukan total seluruh instalasi.

| Segmen | Produksi surya (kWh) | Penghematan | Porsi listrik dari PLTS | Median BEP |
|---|---|---|---|---|
| Industri | ± 237.176 | ± Rp293 juta | 37,1% | ± 8,8 tahun |
| Komersial | ± 54.945 | ± Rp76 juta | 39,7% | ± 9,3 tahun |
| Sosial | ± 19.938 | ± Rp19,8 juta | 45,4% | ± 13,6 tahun |
| Residensial | ± 3.234 | ± Rp3,4 juta | 42,8% | ± 15,3 tahun |

## Kesimpulan

- Tanggal kosong hanya ada di segmen Sosial (22 dari 293 hari) dan Industri (2 hari).
- Selisih hasil Trapesium dan Simpson untuk produksi surya di bawah 1%.
- Di semua segmen, lebih dari separuh kebutuhan listrik masih dipasok PLN.
- Kemiringan regresi negatif, tetapi R² di bawah 0,02. Kapasitas panel saja tidak cukup untuk menjelaskan lama balik modal.
- Berdasarkan median BEP, PLTS paling cepat balik modal pada segmen Industri dan Komersial.

#
