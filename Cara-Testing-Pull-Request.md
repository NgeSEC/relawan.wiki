untuk melakukan testing di local terhadap pull request:

1. Perhatikan nomer pull request
2. git fetch upstream pull/```{nomer-pull-request}```/head:```{nama-branch-di-lokal}```
3. git checkout ```{nama-branch-di-lokal}```
4. git pull --rebase upstream master
5. pada terminal, jalankan:
   >1.  ```php artisan migrate``` apabila ada perubahan pada model
   >1. ```npm run dev``` untuk mengkompile ulang asset 
   >1. ```composer install``` apabila di file composer.json ada perubahan
6. jalankan unit test sesuai pada [Wiki](Cara-Menjalankan-Unit-Test)
7. ```php artisan serve``` untuk menjalankan aplikasi laravel
8. Buka web browser dengan alamat http://127.0.0.1:8000 
9. Buka developer console, kemudian tes fungsionalitas pada web, pastikan tidak ada error pada developer console