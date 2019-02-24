## 1. Server does not allow request for unadvertised object
![photo_2019-01-12_23-03-09](https://user-images.githubusercontent.com/21161847/51075965-1ba9ec00-16c5-11e9-9ab1-bd19c0bfac5f.jpg)

error ini pertama kali ditemukan oleh @djenova tanggal 12 januari 2019.
 
Ketika melakukan langkah HOW TO RUN, bagian 2 pada readme, yaitu menjalankan perintah ```git submodule update --init --recursive```

Setelah mencoba beberapa cara, akhirnya ditemukan solusinya adalah:
* ```git submodule init```
* ```git submodule sync```
* ```git submodule foreach "(git checkout master; git pull)"```

sumber referensi dari [sini](https://github.com/zyra/ionic2-super-tabs/issues/170) 

## 2. SSL certificate problem: unable to get local issuer certificate
pada [PR95](https://github.com/NgeSEC/relawan/pull/95) ditambahkan library SmartNotify. Fungsi library ini adalah mengirimkan pesan error pada console ke server, kemudian dikirimkan melalui bot telegram ke grup telegram Posko.Id, sehingga error tersebut dapat diperiksa juga oleh developer lain.

akan tetapi pada sistem operasi windows 10 tidak berhasil mengirimkan error message yang muncul di console.

setelah di troubleshoot, penyebabnya adalah library curl membutuhkan sertifikat .pem 

untuk mengatasinya:
* download sertifikat tersebut di [sini](https://curl.haxx.se/ca/cacert.pem)
* kemudian taruh file cacert.pem tersebut, misalnya di C:\Windows\
* buka php.ini, dan uncomment baris **curl.cainfo=**
* ubah menjadi curl.cainfo = "C:/Windows/cacert.pem"
* simpan file php.ini 

referensi:
https://stackoverflow.com/questions/21114371/php-curl-error-code-60

nb: masalah ini tidak ditemukan pada sistem operasi macOS
