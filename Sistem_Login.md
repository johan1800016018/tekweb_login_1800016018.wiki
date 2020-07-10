Selamat datang, kali ini kita akan membuat sistem login dengan CI (Code Igniter). sebelum mulai membuatnya pastikan anda sudah mempunyai bootstrap, Codeigniter, dan Xampp.

1. download CodeIgniter di www.codeigniter.com kemudian extrac file nya, setelah selesai di extrac pindah ke folder htdocs dan rename sesaui project anda , disini saya mengantinya dengan nama Sistem_login.

![image](https://user-images.githubusercontent.com/62320775/87152741-720ae180-c2e0-11ea-88ad-4de981841725.png)

 setelah itu buat folder baru bernama tempalte di folder public dan copy bootstap yang didownload tadi difolder template.

![image](https://user-images.githubusercontent.com/62320775/87153389-974c1f80-c2e1-11ea-8aae-b39a8a25abef.png)

2. setelah itu aktifkan xampp , klik admin kemudian akan di arahkan ke web broswer phpmyadmin . buatlah database sistem_login kemudian buat tabel user seperti dibawah ini. buat colom firstname, lastname, email, password, datecreate, dateupdate.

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

setelah itu buat file baru bernama login.php simpan di folder views.

![image](https://user-images.githubusercontent.com/62320775/87157535-9d91ca00-c2e8-11ea-80db-f8b2f63a23f7.png)

![image](https://user-images.githubusercontent.com/62320775/87158384-dbdbb900-c2e9-11ea-9ad4-6502d007a722.png)

![image](https://user-images.githubusercontent.com/62320775/87158426-ea29d500-c2e9-11ea-9335-720c24031870.png)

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

7. buat file baru bernama register.php dan simpan di folder views

![image](https://user-images.githubusercontent.com/62320775/87158875-9a97d900-c2ea-11ea-95d8-e15a2d0f4e58.png)

![image](https://user-images.githubusercontent.com/62320775/87158941-b4392080-c2ea-11ea-8bbf-b4d3d3549a65.png)

kemudian buka file login.php buat  method register di fungsi buat akun.

![image](https://user-images.githubusercontent.com/62320775/87158640-40971380-c2ea-11ea-95e7-17aaefd566c5.png)

buka file user.php untuk memangil fungsi method register.

![image](https://user-images.githubusercontent.com/62320775/87159111-024e2400-c2eb-11ea-8aef-c201d1160e6d.png)

kemudian cek apakah url_base di buat akun sudah mengarah ke register.php , jika sudah maka akan muncul form registrasi seperti berikut ini.

![image](https://user-images.githubusercontent.com/62320775/87159251-3f1a1b00-c2eb-11ea-992a-b2caac56b3c3.png)

8. kemudian kita perlu melakukan konfigurasi untuk meghubungkan register.php ke database sistem_login agar data user dapat disimpan didatabase, tambahkan kode di bawah ini

![image](https://user-images.githubusercontent.com/62320775/87159699-f1ea7900-c2eb-11ea-9376-e7071d2a1ec9.png)

kemudian buat fungsi agar setelah user melakukan registrasi user di kembalikan di halaman login dan menampilkan informasi bahwa registrasi berhasil, tambahkan kode berikut

![image](https://user-images.githubusercontent.com/62320775/87160071-8f45ad00-c2ec-11ea-96ef-95bebf9099ff.png)

kemudian lakukan percobaan registrasi email , dan cek apakah data sudah masuk ke dalam database sistem_login

![image](https://user-images.githubusercontent.com/62320775/87160287-f2374400-c2ec-11ea-97eb-b6c9f16158a7.png)

cek apakah data sesuai dengan input yang diberikan user? ternyata database menyimpan data sesuai dengan yang di input oleh user.

![image](https://user-images.githubusercontent.com/62320775/87160400-1e52c500-c2ed-11ea-92f2-b615f414b85e.png)

kemudian cek, apakah fungsi informasi ketika user berhasil melakukan registrasi bisa ditampilkan di form login? ternyata berfungsi 

![image](https://user-images.githubusercontent.com/62320775/87160605-6bcf3200-c2ed-11ea-962a-a4d48e9ad804.png)

9. kemudian buka file login.php tambahkan kode berikut ini , kode ini berfungsi untuk melihat apakah emal yang digunakan user untuk login telah terdaftar atau password yang digunakan adalah password yang benar.

![image](https://user-images.githubusercontent.com/62320775/87160955-029bee80-c2ee-11ea-858d-c5128edb3c69.png)

kemudian buat file baru bernama koneksi.php dan simpan difolder sistem-login , file ini berguna untuk menjembatani database dan form agar saling terhubung atau dengan kata lain agar bisa mengakses database.

![image](https://user-images.githubusercontent.com/62320775/87161202-5e667780-c2ee-11ea-86c0-171cfa9220d2.png)

buat file baru bernama index-isi.html, ini adalah halaman home ketika user berhasil masuk . di index-isi.html ini saya membuat home sederhana link untuk menonton streaming TV

![image](https://user-images.githubusercontent.com/62320775/87161744-2875c300-c2ef-11ea-9247-b5d97414e8b1.png)

![image](https://user-images.githubusercontent.com/62320775/87161805-37f50c00-c2ef-11ea-9f5b-f783e13f9cfd.png)

![image](https://user-images.githubusercontent.com/62320775/87161856-493e1880-c2ef-11ea-9e43-ad8a68c8948e.png) 

11. lakukan uji coba 
- jika pasword dan email tidak ada dalam tabel user maka akan di kembalikan ke menu login.
 contoh: email keyjhon93@gmail.com dan sandi qwerty tidak terdaftar atau tidak ada ditable user. maka user akan dikembalikan lagi ke menu login atau tidak bisa masuk.

![image](https://user-images.githubusercontent.com/62320775/87162076-a3d77480-c2ef-11ea-83aa-93f0acf7bef4.png)

- jika mengunakan email dan password yang terdaftar di tabel user
contoh : email jefendi426@gmail.com dan password qwerty123 terdaftar dalam tabel user maka user akandiarahkan ke menu home yaitu index_isi.html

![image](https://user-images.githubusercontent.com/62320775/87162500-37a94080-c2f0-11ea-9b6a-d5f359f94eca.png)

tampilan home ketika user berhasil masuk

![image](https://user-images.githubusercontent.com/62320775/87162533-43950280-c2f0-11ea-9f7d-e36d275515c5.png)








