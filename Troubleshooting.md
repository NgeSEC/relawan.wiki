## 1. Server does not allow request for unadvertised object
![photo_2019-01-12_23-03-09](https://user-images.githubusercontent.com/21161847/51075965-1ba9ec00-16c5-11e9-9ab1-bd19c0bfac5f.jpg)

error ini pertama kali ditemukan oleh @djenova tanggal 12 januari 2019.
 
Ketika melakukan langkah HOW TO RUN, bagian 2 pada readme, yaitu menjalankan perintah ```git submodule update --init --recursive```

Setelah mencoba beberapa cara, akhirnya ditemukan solusinya adalah:
* ```git submodule init```
* ```git submodule sync```
* ```git submodule foreach "(git checkout master; git pull)"```

sumber referensi dari [sini](https://github.com/zyra/ionic2-super-tabs/issues/170) 