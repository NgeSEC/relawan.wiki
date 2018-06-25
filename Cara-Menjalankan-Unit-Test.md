Unit testing pada aplikasi Relawan menggunakan in memory sqlite. 
Maka dari itu pastikan di konfigurasi ```php.ini```, uncomment (dengan cara menghapus karakter ```;``` pada awal baris) bagian :
* extension=pdo_sqlite
* extension=sqlite3

kemudian pada command prompt, jalankan perintah berikut:

```php ./vendor/phpunit/phpunit/phpunit```

Tips

1. Pastikan ```composer install``` dan ```php artisan migrate``` sudah dijalankan