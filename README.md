<!-- Kelompok 1 -->
<!-- Raditya - 256250128 -->
<!-- Jamal - 256250131 -->
<!-- Moh.Safi'i - 246250092 -->
<!-- Muammar - 236250045 -->

<!-- jamal - Fungsi Diskon & Biaya Varian -->
# Fungsi jamal_hitung_diskon_biaya
Fungsi ini bertugas menghitung besarnya potongan harga yang berhak diterima pelanggan berdasarkan total belanja dan jenis pesanan.
Pada fungsi ini terdapat beberapa aturan perhitungan.
Pertama, jika total belanja mencapai atau melebihi 50.000, pelanggan berhak mendapatkan diskon sebesar 10%.
Kedua, jika pelanggan memesan makanan berjumlah 3 porsi atau lebih, maka diberikan diskon tambahan sebesar 5% dari total setelah diskon pertama diterapkan.
Ketiga, biaya layanan sebesar 5% dari total pesanan tetap dikenakan sebelum diskon dihitung, kecuali jika pelanggan menggunakan voucher yang valid.
Keempat, hasil akhir pembayaran dibulatkan ke bawah ke kelipatan seribu terdekat agar mudah dalam pembayaran tunai.
Untuk melakukan perhitungan tersebut, digunakan operasi aritmatika sederhana dan percabangan if-else untuk mengecek syarat setiap kondisi.
Jika tidak ada syarat yang terpenuhi, maka fungsi akan mengembalikan nilai total belanja apa adanya tanpa pengurangan harga.
Namun, jika salah satu atau lebih syarat terpenuhi, fungsi akan menerapkan diskon secara bertahap dan mengembalikan nilai total yang sudah dikurangi potongan harga.
Apabila pelanggan memenuhi syarat diskon, pesan informasi besarnya diskon yang didapatkan akan ditampilkan pada layar.

<!-- Moh.safi'i - Fungsi Validasi String Voucher -->
# Fungsi Moh_safi_i_cek_voucher.
Fungsi ini bertugas memeriksa apakah kode voucher yang dimasukkan pelanggan valid atau tidak.
Pada fungsi ini terdapat beberapa aturan pemeriksaan.
Pertama, kode voucher harus memiliki panjang delapan karakter.
Kedua, tiga huruf pertama kode voucher harus sesuai dengan tiga huruf pertama nama pelanggan.
Ketiga, tiga karakter berikutnya harus berupa angka nol.
Keempat, dua karakter terakhir harus berupa angka dan jika dijumlahkan hasilnya harus sama dengan delapan.
Untuk melakukan pemeriksaan tersebut, digunakan beberapa perintah seperti len, upper, isdecimal, dan percabangan if elif.
Jika salah satu aturan tidak terpenuhi, fungsi akan mengembalikan nilai False.
Namun, jika seluruh aturan terpenuhi, fungsi akan mengembalikan nilai True.
Apabila voucher dinyatakan valid, pelanggan akan mendapatkan potongan pembayaran sebesar lima ribu rupiah.

<!-- Muammar - Fungsi Struk & File I/O Laporan -->
# muam_mar_laporan_harian
Fungsi ini bertugas untuk membuat struk pembayaran pelanggan, menyimpan riwayat transaksi ke dalam file, serta menghitung total pendapatan harian ketika kasir ditutup.
Pada fungsi ini terdapat dua proses utama yang dijalankan berdasarkan parameter M_mode, yaitu proses pembuatan struk dan proses penutupan kasir.
Pertama, jika nilai M_mode adalah "struk", maka program akan membuat struk pembayaran yang berisi nama pelanggan, daftar menu yang dipesan, jumlah pesanan, harga setiap menu, subtotal, diskon, voucher, biaya layanan, dan total pembayaran.
Kedua, program menggunakan perulangan for untuk memeriksa setiap menu yang dipesan pelanggan. Jika jumlah pesanan lebih dari nol, maka program akan menghitung harga berdasarkan jumlah pesanan dikalikan dengan harga menu. Hasil perhitungan tersebut kemudian dimasukkan ke dalam struk pembayaran.
Ketiga, setelah seluruh rincian pembayaran selesai dibuat, program akan menampilkan struk menggunakan perintah print(). Selanjutnya, struk disimpan ke dalam file laporan_warkop_walikota.txt menggunakan perintah open() dengan mode "a" dan write(). Mode tersebut digunakan agar transaksi baru dapat ditambahkan tanpa menghapus data transaksi sebelumnya.
Keempat, jika nilai M_mode adalah "tutup", maka program akan menjalankan proses perhitungan pendapatan harian. Program membuka file laporan menggunakan mode "r" untuk membaca seluruh riwayat transaksi yang telah tersimpan.
Untuk melakukan perhitungan tersebut, digunakan perulangan for dan kondisi if dengan fungsi startswith() untuk mencari setiap baris yang diawali tulisan "Total Bayar: Rp.". Setelah ditemukan, fungsi split() digunakan untuk mengambil nominal pembayaran, sedangkan strip() digunakan untuk menghilangkan spasi atau karakter baris baru yang tidak diperlukan.
Selanjutnya, nominal pembayaran diubah menjadi bilangan menggunakan fungsi int(), kemudian dijumlahkan ke dalam variabel pendapatan menggunakan operator +=. Setelah seluruh transaksi selesai dihitung, program menampilkan total pendapatan harian dan menutup file menggunakan perintah close().
Dengan adanya fungsi ini, proses pencatatan transaksi menjadi lebih mudah karena setiap pembayaran pelanggan dapat disimpan sebagai riwayat transaksi dan total pendapatan dapat diketahui ketika kasir ditutup.

<!-- Fungsi Raditya – Fungsi Menu & Validasi Stok -->
# raditya_proses_pesanan
saya bertanggung jawab membuat fungsi proses pemesanan dengan nama raditya_proses_pesanan.
Fungsi ini bertugas mengatur proses pemilihan makanan dan minuman oleh pelanggan.
Pertama, saya membuat variabel jumlah yang berisi empat angka nol. Variabel ini digunakan untuk mencatat jumlah pesanan dari masing-masing menu.
Kemudian, saya menggunakan perulangan while true agar menu pemesanan terus ditampilkan sampai pelanggan memilih selesai.
Di dalamnya terdapat perulangan for yang digunakan untuk menampilkan seluruh daftar menu, kategori, harga, dan stok yang tersedia.
Setelah menu ditampilkan, pelanggan diminta memasukkan nomor menu yang ingin dipesan.
Program kemudian memeriksa apakah pilihan tersebut tersedia atau tidak.
Jika pilihan tidak sesuai, program akan menampilkan pesan bahwa menu tidak tersedia.
Jika pilihan benar, pelanggan diminta memasukkan jumlah porsi yang ingin dibeli.
Pada bagian ini, saya menggunakan isdecimal untuk memastikan bahwa jumlah porsi yang dimasukkan berupa angka.
Setelah itu, program juga memeriksa apakah jumlah pesanan melebihi stok yang tersedia.
Jika stok mencukupi, jumlah pesanan akan ditambahkan ke dalam variabel jumlah.
Setelah pelanggan selesai memilih, program meminta konfirmasi pesanan.
Jika pelanggan menyetujui pesanan, stok akan dikurangi sesuai jumlah yang dipesan.
Namun, jika pelanggan membatalkan pesanan, jumlah pesanan akan dikembalikan menjadi nol.
Terakhir, saya menggunakan return untuk mengembalikan data jumlah pesanan ke program utama agar dapat digunakan dalam proses perhitungan pembayaran.
