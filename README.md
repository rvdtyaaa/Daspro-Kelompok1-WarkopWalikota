#jamal
Selanjutnya, fungsi kedua dikerjakan oleh Jamal, yaitu fungsi jamal_hitung_diskon.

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

#moh.safi'i
fungsi ketiga dikerjakan oleh Moh. Safi'i, yaitu fungsi Moh_safi_i_cek_voucher.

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


