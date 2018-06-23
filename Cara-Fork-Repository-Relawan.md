## Gambaran Umum Proses Fork
Fork adalah membuat copy dari sebuah repository. Dengan membuat copy dari sebuah repository, maka kita bisa bereksperimen tanpa mempengaruhi repository utama. 

Secara umum, fork digunakan ketika anda ingin mengusulkan perubahan (entah itu menambah fitur atau memperbaiki bug) pada repository Relawan. Caranya adalah sebagai berikut:
* Fork repository Relawan ke akun github anda
* Lakukan perubahan atau perbaikan
* Submit pull request ke pemilik proyek (atau proyek maintainer)

Apabila perubahan tersebut (sesuai yang ada pada pull request anda) sudah kami verifikasi dan sesuai dengan tujuan aplikasi Relawan, maka akan kami setujui perubahan tersebut (dengan cara pull dan merge ke repository Relawan).

***

## Cara Fork Repository Relawan
1. Gunakan web browser (Chrome, Firefox, atau Edge) untuk mengunjungi repository [Relawan](https://github.com/ngesec/relawan)
2. Pada bagian kanan atas, klik pada tombol bertuliskan Fork seperti pada gambar berikut:
![fork1](https://user-images.githubusercontent.com/21161847/41435238-62693692-7048-11e8-97d1-03ca6c68fe72.png)

maka proses fork sudah selesai. Untuk melakukan verifikasi, silahkan kunjungi akun github anda, repository Relawan akan tampak. Sebagai contoh, apabila username github anda adalah XXXX, maka repository Relawan dapat diakses secara langsung menggunakan url https://github.com/XXXX/relawan

Sebagai catatan, ketika baru melakukan Fork, maka repository Relawan baru tersedia pada akun github anda saja. File-file yang ada pada repository tersebut belum tersedia pada komputer/laptop.

## Langkah Update Fork Relawan Ketika Terjadi Conflict
1. git pull --rebase upstream master
2. jika ada conflict:
   1. benerin file yang conflict
   1. git add nama_file_conflict
   1. git rebase --continue
   1. jika masih nemu conflict:
       1. ulangi 2.i sampai 2.iii 
       1. hingga tidak ada error conflict
3. pastikan kodingan jalan
4. git push origin ```branch-yang-di-PR-biasanya-master``` -f
