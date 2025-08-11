# A/B Testing: Evaluasi Desain Halaman Produk
## Latar Belakang
Dalam dunia e-commerce, desain halaman produk sangat memengaruhi keputusan pembelian pengguna. Tim UX merancang versi baru halaman produk dengan harapan meningkatkan tingkat konversi dari 13% ke 15%. Sebelum peluncuran penuh, dilakukan eksperimen A/B untuk menguji efektivitas desain baru secara statistik.

## Tujuan Proyek
Menentukan apakah desain baru memberikan peningkatan konversi yang signifikan secara statistik dibandingkan desain lama.
Dataset

## Sumber: [Kaggle (zhangluyuan/ab-testing)](https://www.kaggle.com/datasets/zhangluyuan/ab-testing/data)

Kolom utama:

- user_id: ID unik pengguna

- timestamp: Waktu sesi

- group: Grup eksperimen (control atau treatment)

- landing_page: Versi halaman (old_page atau new_page)

- converted: Status konversi (1 = berhasil, 0 = tidak)
  
## Menarik Kesimpulan dari Uji A/B

<img width="715" height="582" alt="image" src="https://github.com/user-attachments/assets/0ec9afa1-6743-4374-a28f-bea4da0b9b10" />

### Hasil uji statistik:

- Nilai p-value = 0.732, jauh lebih besar dari ambang batas α = 0.05

- Artinya, tidak ada bukti statistik bahwa desain baru menghasilkan tingkat konversi yang berbeda (apalagi lebih baik) dibanding desain lama

### Interval kepercayaan untuk tingkat konversi treatment: [11.6%, 13.5%]

- Rentang ini mencakup tingkat konversi dasar (13%) → artinya performa desain baru bisa saja sama dengan yang lama

- Tapi tidak mencakup target 15% → artinya sangat kecil kemungkinan desain baru mencapai target peningkatan 2%

### Kesimpulan akhir:

Desain baru tidak menunjukkan peningkatan yang signifikan. Berdasarkan data dan analisis, kita belum bisa merekomendasikan peluncuran desain baru. Tim perlu kembali ke tahap desain dan eksplorasi ide lain.


