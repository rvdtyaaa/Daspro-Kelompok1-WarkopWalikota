
Selanjutnya, fungsi ketiga dikerjakan oleh Moh. Safi'i, yaitu fungsi Moh_safi_i_cek_voucher.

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


