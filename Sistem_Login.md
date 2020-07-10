Selamat datang, kali ini kita akan membuat sistem login dengan CI (Code Igniter). sebelum mulai membuatnya pastikan anda sudah mempunyai bootstrap, Codeigniter, dan Xampp.

1. download CodeIgniter di www.codeigniter.com kemudian extrac file nya, setelah selesai di extrac pindah ke folder htdocs dan rename sesaui project anda , disini saya mengantinya dengan nama Sistem_login.

![image](https://user-images.githubusercontent.com/62320775/87152741-720ae180-c2e0-11ea-88ad-4de981841725.png)

 setelah itu buat folder baru bernama tempalte di folder public dan copy bootstap yang didownload tadi difolder template.

![image](https://user-images.githubusercontent.com/62320775/87153389-974c1f80-c2e1-11ea-8aae-b39a8a25abef.png)

2. setelah itu aktifkan xampp , klik admin kemudian akan di arahkan ke web broswer phpmyadmin . buatlah database sistem_login kemudian buat tabel user seperti dibawah ini.

![image](https://user-images.githubusercontent.com/62320775/87153090-168d2380-c2e1-11ea-85fd-a11d0a9b3d00.png)

3. kemudian buka code editor disini saya mengunakan sublime text , kemudian buka file database.php ( htdocs -> namaproject -> app -> config -> database.php) , disini akan di sesuaikan dengan database yang dibuat tadi yaitu database sistem_login.

![image](https://user-images.githubusercontent.com/62320775/87153689-10e40d80-c2e2-11ea-873d-1e50b1098301.png)

4. buat folder baru di views dengan nama templates , kemudian buat file baru bernama footer.php dan simpan di folder templates ketiklah source code berikut ini

![image](https://user-images.githubusercontent.com/62320775/87154198-024a2600-c2e3-11ea-9047-3b7b87a7ab85.png)

kemudian buat file baru bernama header.php dan simpan di folder templates dan ketik source code berikut ini.

![image](https://user-images.githubusercontent.com/62320775/87154435-68cf4400-c2e3-11ea-891e-8d5a66badbdd.png)

buat file baru lagi bernama content.php dan simpan di folder templates , ketik source code berikut ini.

![image](https://user-images.githubusercontent.com/62320775/87154558-a7fd9500-c2e3-11ea-84db-1f55453e94b5.png)

kemudian buat folder wrapper.php dan simpan di folder templates.

[image](https://user-images.githubusercontent.com/62320775/87154816-0fb3e000-c2e4-11ea-8fe8-d0eb29ac2d33.png)

5. kemudian buat file baru bernama user.php dan simpan di controller, ketik code dibawah ini
, fugsi variabel tampil diambil dari fungsi di file content.php jadi pastikan kedua variabel itu sama.

![image](https://user-images.githubusercontent.com/62320775/87155226-c748f200-c2e4-11ea-985a-519bb7664ebf.png)

setelah itu lakukan konfiguarsi di file routes.php (htdocs -> sistem_login -> app -> config -> routes.php ) sesuaikan seperti dibawah ini

![image](https://user-images.githubusercontent.com/62320775/87155612-6f5ebb00-c2e5-11ea-8357-79352f80a8fb.png)

6. buka file header.php dan arahkan url_base ke css bootstrap, seperti dibawah ini.

 ![image](https://user-images.githubusercontent.com/62320775/87155863-ed22c680-c2e5-11ea-9aff-8c17c56ae91e.png)

lakukan langkah serupa dengan file footer.php untuk mengarahkan url_base ke css .

![image](https://user-images.githubusercontent.com/62320775/87156199-80f49280-c2e6-11ea-96be-9fbd746c20a8.png)

kemudian akses localhost/sistem-login , terus pilih public maka akan muncul form seperti dibawah ini

![image](https://user-images.githubusercontent.com/62320775/87156500-f5c7cc80-c2e6-11ea-9162-e669d60ae748.png)




