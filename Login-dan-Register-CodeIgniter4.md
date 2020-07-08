Langkah-langkah dalam membuat Sistem Login

### Mendownload dan Pengecekan CodeIgniter 4. 

1. Membuka alamat https://codeigniter.com/download, kemudian download file CodeIgniter 4

2. Jika sudah kemudian kita cek terlebih dahulu versi php yang ada pada laptop kita masing-masing, karena CodeIgniter 4 ini membutuhkan php minimal 7.2. Maka dari itu dilakukan pengecekkan agar mengetahui php pada laptop kita versi berapa. Kemudian tuliskan perintah seperti di bawah ini

   ![1](https://user-images.githubusercontent.com/62317649/86524710-3cad6080-bea8-11ea-9ac8-f7ccb13d5d66.PNG)

3. Kemudian cek pada web browser dengan menuliskan alamat localhost/namafolder/namafile. Seperti di bawah ini saya tuliskan perintah localhost/test/cek.php

   ![image](https://user-images.githubusercontent.com/62317649/86524778-ea207400-bea8-11ea-8d19-eba5f5056c61.png)
   
   Dengan hal tersebut kita mengetahui bahwa laptop saya memiliki php versi 7.3.9

4. Jika sudah kemudian file tersebut diekstrak dan dipindahkan ke folder C:\xampp\htdcos dan namai folder tersebut **Login**

   ![2](https://user-images.githubusercontent.com/62317649/86524877-39b36f80-beaa-11ea-893a-b3c333f3e602.PNG)
      
5. Lalu setelah diinstal dicek **Login** tersebut versi berapa pada cmd dengan menuliskan perintah C:\xampp\htdcos\Login>C:\xampp\php\php spark serve

   ![image](https://user-images.githubusercontent.com/62317649/86524959-edb4fa80-beaa-11ea-9f24-23c71ac373a0.png)

6. Dengan informasi tersebut berarti CodeIgniter versi 4.0.3 sudah terinstall, maka pada link localhost:8080 akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86246200-cf15e180-bbd4-11ea-83a8-785bed6f0a03.png)

   Bisa juga dicek dengan menuliskan alamat localhost/login/

   ![3](https://user-images.githubusercontent.com/62317649/86525023-b561ec00-beab-11ea-8c74-e70ce7837c26.PNG)

   Kemudian klik public, maka akan menampilkan seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86525038-e17d6d00-beab-11ea-831b-744faf6a0b74.png)

### Menyiapkan file yang dibutuhkan dalam pembuatan Login Form

1. Jika sudah, kita siapkan database. Beri nama database dengan **login_db** dengan isi variabel berupa email(PrimaryKey), password, firstname, lastname, date_created, dan date_update. Dengan isian seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86525385-bd705a80-beb0-11ea-9aad-df232971f744.png)

2. Kemudian kita buka text editor, buka folder **Login** pilih *app*, kemudian pilih *config* dan buka file App.php. Setelah dibuka kemudian isi pada public.$baseURL diubah seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86535445-98103a80-bf0a-11ea-99a9-06f2c30519b8.png)

3. Jika sudah, kemudian ubah juga pada bagian public $indexPage yang diubah pada 'index.php' diubah menjadi seperti di bawah ini dan jangan lupa untuk save.

   ![image](https://user-images.githubusercontent.com/62317649/86535691-449eec00-bf0c-11ea-935c-211cec217192.png)

4. Lalu setelah mengatur di App.php, kita atur lagi pada file Database.php . Masih dalam file *Config*. Yang kita ubah pada bagian public $default yang akan menjadi seperti di bawah ini yang sudah diisikan sesuai dengan pengaturan.

    ![image](https://user-images.githubusercontent.com/62317649/86525361-636f9500-beb0-11ea-8509-6cdd93d758cc.png)

    Pada bagian username kita isikan 'root', dan bagian database kita isikan sesuai dengan nama database yang telah dibuat, kalau saya isikan dengan 'login_db'.

5. Jika sudah, kita beralih pada file env. Pada file tersebut kita akan me-rename dengan menambahkan titik di depannya menjadi **.env**

    ![image](https://user-images.githubusercontent.com/62317649/86525439-48e9eb80-beb1-11ea-8475-b9256fc49222.png)

6. Lalu kita ubah # CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = production dengan kata lain menghapus #-nya. Maka akan menjadi seperti di bawah ini:

    ![image](https://user-images.githubusercontent.com/62317649/86525469-ba299e80-beb1-11ea-9f2b-5df30dd1df6e.png)

7. Kemudian kita mendownload templates terlebih dahulu pada link https://github.com/stisla/stisla. Jika sudah kita ekstrak file tersebut maka akan terdapat isi folder dari folder ekstrak-an tersebut.

    ![4](https://user-images.githubusercontent.com/62317649/86530560-d8a88d80-bee3-11ea-90ac-47d269afd32e.PNG)

8. Setelah sudah kita membuat folder tamplate pada folder *public*
 
    ![5](https://user-images.githubusercontent.com/62317649/86530637-769c5800-bee4-11ea-8f86-245f61b2cf23.PNG)

9. Berikut isi dari folder *tamplate*

    ![image](https://user-images.githubusercontent.com/62317649/86530665-a6e3f680-bee4-11ea-8010-11a1bbfd23ab.png)

10. Jika sudah kemudian pilih app/Views, lalu membuat folder baru di dalam folder View dengan nama **tamplates**

    ![image](https://user-images.githubusercontent.com/62317649/86530748-a0a24a00-bee5-11ea-875a-c851d58b14bb.png)

11. Kemudian di dalam folder *tamplates* membuat 4 buah file dengan nama *content.php*,*footer.php*,*header.php*, dan *wrapper.php*

    ![6](https://user-images.githubusercontent.com/62317649/86530815-2e7e3500-bee6-11ea-83bb-7b2713efed4f.PNG)

12. Lalu kita membuat 2 file baru di dalam folder *Views* yaitu login.php dan register.php

    ![7](https://user-images.githubusercontent.com/62317649/86530920-2d99d300-bee7-11ea-95a3-aa2e4699f0ec.PNG)

### Membuat tampilan Login Form

1. Buka folder login/public/tamplate/pages dan pilih auth-login.html. Pada file ini berisikan code untuk tampilan login form.

   ![image](https://user-images.githubusercontent.com/62317649/86531096-9b92ca00-bee8-11ea-9772-875c5fa314ca.png)

2. Kemudian copy semua isi di dalam file tersebut di paste dalam file app/Views/login.php

   ![image](https://user-images.githubusercontent.com/62317649/86531140-ead8fa80-bee8-11ea-8b5b-e19c63534095.png)

3. Jika sudah kemudian copy dari line 1 - 18 paste di dalam file header.php yang berada dalam Views/tamplates/header.php

   ![image](https://user-images.githubusercontent.com/62317649/86531176-46a38380-bee9-11ea-90e2-aa6f1dccbc04.png)

4. Lalu copy dari line 101 - 117 paste di dalam file footer.php yang berada dalam Views/tamplates/footer.php

   ![image](https://user-images.githubusercontent.com/62317649/86531250-ccbfca00-bee9-11ea-835d-a4a6223956bd.png)

5. Jika semua sudah dicopy pada masing-masing file yang telah diisikan, maka pada file login.php bagian header dan footer dapat di hapus, maka isi code dari login.php hanya berupa body dan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86533726-55943100-befd-11ea-95d8-1c9692b05822.png)

6. Setelah itu kita membuat file User.php pada folder *Controllers*

   ![1](https://user-images.githubusercontent.com/62317649/86532569-52954280-bef5-11ea-946c-9a7e9b19f3ba.PNG)

7. Kemudian buka file *content.php* pada Views/tamplates dan isikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86532605-a3a53680-bef5-11ea-9672-48bab47c415c.png)

8. Jika sudah buka file *wrapper.php* dan isikan code seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86532642-d5b69880-bef5-11ea-910f-c2c018d85b77.png)

9. Lalu buka Controllers/User.php dan isikan code seperti di bawah ini. Nantinya untuk mengatur data yang akan tampil.

   ![image](https://user-images.githubusercontent.com/62317649/86532722-46f64b80-bef6-11ea-85be-ac74f8f89bc6.png)

10. Kemudian buka file Routes.php di App/Config. Lalu ubah menjadi *User* pada line 19 dari $routes->setDefaultController('Home'); menjadi $routes->setDefaultController('User');. Hal ini juga dilakukan pada line 33. Sehingga menjadi seperti ini

    ![image](https://user-images.githubusercontent.com/62317649/86532815-ec112400-bef6-11ea-964a-823f0b8a1b7a.png)

11. Selanjutnya kita buka file header.php untuk membuat link_url agar sesuai dengan file yang berada di folder lain. Yang diberikan link_url di line 16 dan 17 seperti di bawah ini

    ![image](https://user-images.githubusercontent.com/62317649/86532998-37780200-bef8-11ea-8609-821a40e052e6.png)

12. Lalu kita buka file footer.php dan samakan dengan header.php tambahkan link_url yang ada di line 12 dan 13, maka akan menjadi seperti di bawah ini

    ![image](https://user-images.githubusercontent.com/62317649/86533036-82921500-bef8-11ea-9ece-df34d0e5ef69.png)

13. Jika sudah maka akan menjadi seperti di bawah ini. Yang merupakan tampilan Login-Form

    ![image](https://user-images.githubusercontent.com/62317649/86536544-bbd77e80-bf12-11ea-8b2b-37d6a53a0773.png)

### Membuat Tampilan Register

1. Buka file auth-register.html di App/public/tamplate/pages dan copy code yang ada di auth-register.html. 

   ![image](https://user-images.githubusercontent.com/62317649/86534614-c50d1f00-bf03-11ea-9305-326276b6f554.png)

2. Lalu paste di file *register.php* pada App/Views dengan sedikit diubah sesuai dengan pilihan kita masing-masing. Lalu, dihapus bagian header dan footer karena sudah ada pada filenya sendiri.

   ![image](https://user-images.githubusercontent.com/62317649/86534719-c68b1700-bf04-11ea-9e0d-536fb5968251.png)

3. Jika sudah kemudian buka kembali file *User.php* dan tambahkan method di bawah ini untuk menampilkan halaman register.

   ![image](https://user-images.githubusercontent.com/62317649/86534732-f0443e00-bf04-11ea-8d76-44b366c5ccfd.png)

4. Kemudian run alamat localhost:8080/User/register, maka tampilan register akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86535471-c4c45200-bf0a-11ea-9e70-c2fe3c8980aa.png)

5. Selanjutnya, kita akan mengoperasikan fungsi dari *create account* agar terhubung dengan register ketika diklik. Buka file login.php dan tambahkan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86535629-deb26480-bf0b-11ea-93c0-627282b80faf.png)

6. Maka ketika kita membuka halaman login:

   ![image](https://user-images.githubusercontent.com/62317649/86536544-bbd77e80-bf12-11ea-8b2b-37d6a53a0773.png)

   Setelah di klik *create account*, secara otomatis akan berpindah ke halaman register

   ![image](https://user-images.githubusercontent.com/62317649/86535814-31d8e700-bf0d-11ea-9294-91b341f52f84.png)

### Membuat Login - Form terhubung dengan Database

1. Buka file login.php dan ubah coding pada line 48 dengan menambahkan code {name="login"}

   ![image](https://user-images.githubusercontent.com/62317649/86536051-d871b780-bf0e-11ea-8c75-e3c443bd1283.png)

2. Kemudian kita tambahkan code di file login.php seperti di bawah ini yang memiliki fungsi nantinya sebagai code dasar untuk menyambungkan ke database.

   ![image](https://user-images.githubusercontent.com/62317649/86536524-8763c280-bf12-11ea-804f-0a2b44d35c46.png)

3. Jika sudah kemudian kita membuat file *koneksi.php* di dalam folder Login. Jadi tidak di dalam folder manapun. Kemudian isikan code seperti di bawah ini dengan menggunakan perintah **mysqli_connect** dengan fungsi untuk menghubungkan ke sql/database.

   ![image](https://user-images.githubusercontent.com/62317649/86592381-8c318080-bfbd-11ea-9af6-1f33918c7ef8.png)

   Dengan keterangan *"localhost"* karena kita berada di folder xampp/htdocs, *"root"* sebagai user dari database, *""* sebagai kata sandi database, dan *"login_db"* sebagai nama database yang telah dibuat.

4. Kemudian kita buka file login.php ubah code *echo "Ok";* menjadi **include"../koneksi.php";** dengan tujuan agar dapat terhubung dengan fole koneksi.php yang sudah dibuat

   ![image](https://user-images.githubusercontent.com/62317649/86593525-994f6f00-bfbf-11ea-8205-824954d93a3e.png)

5. Selanjutnya kita membuat variabel inputan data dengan code seperti di bawah ini. Code di bawah ini nantinya akan ada proses penyimpanan data maka dari itu menggunakan method $_POST yang melalui kolom email dan password.

   ![image](https://user-images.githubusercontent.com/62317649/86593880-3d391a80-bfc0-11ea-90be-d9a6b32afdb2.png)

6. Jika sudah kita lanjut menambahkan code untuk pengecekan data yang diinput dengan data yang ada di database dengan menggunakan code **$cek_email = mysqli_query($conn, "SELECT * FROM User WHERE email = '$email'");**

   ![image](https://user-images.githubusercontent.com/62317649/86594567-745bfb80-bfc1-11ea-9623-7e282d4033a9.png)

7. Lalu dilanjutkan dengan proses menghitung row, dimana jika email yang diinputkan sama dengan yang ada di database akan diberi nilai = 1, sedangkan email yang diinputkan tidak sesuai maka akan diberi nilai = 0.

   ![image](https://user-images.githubusercontent.com/62317649/86596020-c9007600-bfc3-11ea-8824-4f9ebe9ea696.png)

8. Jika sudah lanjut dalam proses logika pengecekan data di dalam row. Jika data di dalam row == 1 atau ditemukan maka akan lanjut ke dalam proses seleksi password, jika data dalam row != 1 maka akan ada pemberitahuan bahwa email yang diinputkan salah atau tidak terdaftar.

   ![image](https://user-images.githubusercontent.com/62317649/86598050-c2273280-bfc6-11ea-95d6-949ca65b6e61.png)

9. Kemudian isi code yang berada di dalam if($row === 1), sehingga menjadi seperti di bawah ini. Code ini digunakan untuk mengambil password dari database. Lalu juga terdapat code untuk pengecekkan password.

   ![image](https://user-images.githubusercontent.com/62317649/86598623-922c5f00-bfc7-11ea-9570-9b4de01fd040.png)

10. Lalu kita menambahkan code yang akan menunjukkan pemberitahuan bahwa kata sandi salah, jika kata sandi benar maka akan berpindah laman.

     ![image](https://user-images.githubusercontent.com/62317649/86786238-f9144b80-c08d-11ea-8c90-3a38f543a6ab.png)

11. Jika sudah dilanjutkan dengan pengisian database secara komplit, seperti di bawah ini:

    ![image](https://user-images.githubusercontent.com/62317649/86790291-780b8300-c092-11ea-818d-3141118f1ce0.png)

12. Lalu kita masuk ke alamat localhost:8080 untuk mencoba apakah code sudah bisa digunakan

    ![image](https://user-images.githubusercontent.com/62317649/86790460-ab4e1200-c092-11ea-867f-a7af6bfaa74c.png)

    Kemudian jika kita langsung meng-klik tombol login maka akan muncul seperti di bawah ini:

    ![image](https://user-images.githubusercontent.com/62317649/86790614-d2a4df00-c092-11ea-8615-87bdcd5fc475.png)

    Kita cobakan untuk masukkan email yang tidak sesuai tetapi sandi yang benar, kita akan gunakan akun Rosita
    Email : rosita@gmail.com Password : 123456789

    ![image](https://user-images.githubusercontent.com/62317649/86791102-637bba80-c093-11ea-9930-f20998d68ed4.png)

    Kita cobakan untuk masukkan email yang sesuai tetapi sandi yang salah, kita akan gunakan akun Rosita
    Email : rosita@gmail.com Password : 123456789
    
    ![image](https://user-images.githubusercontent.com/62317649/86791260-8ad28780-c093-11ea-8c13-0b548a61ac1c.png)

    Jika kita masukkan email beserta sandi yang benar maka akan menampilkan seperti di bawah ini, dengan menggunakan akun tekweb
    Email : tekweblanjut@gmail.com Password : tekwebci4. Secara otomatis akan terhubung dengan web yang sudah di-link

    ![image](https://user-images.githubusercontent.com/62317649/86794662-f702ba80-c096-11ea-9735-1e1eb36c9822.png)

### Membuat Data Registrasi Tersimpan di Database

1. Buat new file dengan nama my_user.php pada folder *Models* di App/Models dengan mengisikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86926810-b8373800-c15c-11ea-9711-65a08cbd2110.png)

2. Lalu tambahkan sedikit code pada file *User.php* seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86798249-c6248480-c09a-11ea-8b8a-a7db27c9d903.png)

3. Kemudian tambahkan method regis di *User.php* untuk menyimpan data inputan yang baru ke dalam database.

   ![image](https://user-images.githubusercontent.com/62317649/86927074-0e0be000-c15d-11ea-8c83-d21133887aa0.png)

4. Lalu tambahkan code yang bertujuan method regis di Controllers berfungsi pada menu register dengan membuka file *register.php*

  ![image](https://user-images.githubusercontent.com/62317649/86927197-3abff780-c15d-11ea-9fc5-0c1e2f86e60f.png)

### Membuat Flash Data

1. Buka file *User.php* dan tambahkan beberapa code seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86927273-54f9d580-c15d-11ea-8436-6574d5dd6679.png)

2. Kemudian panggil bagian message di file User.php tadi di file *login.php* seperti di bawah ini. Code ini akan menampilkan pemberitahuan bahwa registrasi/pendaftaran telah berhasil.

   ![image](https://user-images.githubusercontent.com/62317649/86920973-a81b5a80-c154-11ea-958d-6ede0567a12b.png)

3. Jika sudah kita langsung masuk url localhost:8080/public/User untuk mencoba melakukan registrasi

   ![image](https://user-images.githubusercontent.com/62317649/86919793-f92a4f00-c152-11ea-9a1b-737017ee8885.png)

   Lalu kita isikan data sesuai dengan yang ada di dalam form registrasi :

   First Name : Salsabila

   Last Name : Aulia

   Email : salsabila123@gmail.com

   Password : salsabila
   
   ![image](https://user-images.githubusercontent.com/62317649/86920230-aac98000-c153-11ea-9253-91158d7c1fc6.png)

4. Jika berhasil akan mendapatkan pemberitahuan dan masuk ke login seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86925415-0fd4a400-c15b-11ea-947a-927c9a2e6bdf.png)

5. Kemudian cek di sql, data yang kita register tadi sudah masuk database *login_db* atau belum dengan melakukan refresh. Jika berhasil maka akan terdapat tambahan data seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86926245-0861ca80-c15c-11ea-881e-81db262f6a91.png)

6. Jika sudah dicek, kemudian mencoba login dengan email dan password yang baru saja register..
   
   ![image](https://user-images.githubusercontent.com/62317649/86926489-537bdd80-c15c-11ea-9578-4fdb089fa9b3.png)

7. Apabila benar maka otomatis akan masuk ke dalam laman creative.php seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86926574-71494280-c15c-11ea-9d0d-973d7f5289ae.png)

   