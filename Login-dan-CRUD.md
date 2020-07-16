### Pada pembuatan kali ini kita menggunakan Bootstrap dan JQuery agar tampilan lebih rapi. Langkah-langkah yang harus dilakukan yaitu:

#### Menyiapkan apa yang dibutuhkan

1. Menyiapkan CodeIgniter 4 yang sudah di download kemarin dan namai folder tersebut dengan nama **Login - CRUD** Di dalam folder tersebut sudah terdapat fungsi-fungsi Login. Jadi jika ingin dicek maka dengan url localhost:8080/user

   ![image](https://user-images.githubusercontent.com/62317649/87430315-3e48f800-c60f-11ea-9c51-8b61a8bf2cd6.png)

2. Menyiapkan JQuery v3.4.1 bisa pakai yang online dengan link https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css . Karena kita akan menggunakan JQuery secara online jadi tidak perlu untuk di download.

3. Menyiapkan Bootstrap v4.4.x. bisa pakai yang online dengan link https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css . Karena kita akan menggunakan JQuery secara online jadi tidak perlu untuk di download.

#### Membuat fungsi untuk menampilkan data dari database

1. Kita akan gunakan project yang kemarin, jadi langkah selanjutnya dengan membuat file baru dengan nama *User_login.php* di App/Controllers

   ![image](https://user-images.githubusercontent.com/62317649/87495657-1f347f80-c67c-11ea-8d37-d30f5358f739.png)

2. Setelah itu kita juga membuat file baru di folder App/Models berikan nama file *User_model.php*

   ![image](https://user-images.githubusercontent.com/62317649/87495788-6cb0ec80-c67c-11ea-8b0f-3e0dfad2a7e1.png)

3. Kemudian buat file baru di folder App/Views berikan nama file tersebut *User_views.php*

   ![image](https://user-images.githubusercontent.com/62317649/87495893-aa157a00-c67c-11ea-9a4e-9276441bfff0.png)

4. Jika sudah kita buka file *User_login.php* di App/Controllers dan diisikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87555452-abc45980-c6df-11ea-9f8c-3de828b86b83.png)

   ![image](https://user-images.githubusercontent.com/62317649/87543347-c8a46100-c6ce-11ea-9fbe-b1b085a1fa7b.png)

   Untuk method $data = array( ...  yang berisikan 'firstname' , 'lastname' , 'email' , 'password' , itu merupakan isi dari database yang sudah dibuat minggu lalu yang sedikit ada perubahan, jadi pada *array(* diisikan sesuai dengan isi database masing-masing.

5. Selanjutnya kita buka file *User_model.php* untuk diisikan code seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87624458-08f8f300-c752-11ea-8b8c-a16514925c6c.png)

   Code di atas terdapat beberapa fungsi untuk melakukan proses CRUD. Seperti **public function getUser()** fungsi untuk mendapatkan data dari sebuah database, **public function saveUser($data)** fungsi untuk menyimpan sebuah data nantinya, **public function updateUser($data, $id)** fungsi untuk memperbarui data yang telah ditambahkan atau dikurangi, dan **public function deleteUser($id)** fungsi untuk menghapus sebuah data.

6.  Lalu kita buka file *User_views.php* untuk diisikan code seperti di bawah ini

    ![image](https://user-images.githubusercontent.com/62317649/87555586-d8787100-c6df-11ea-8be6-c7fb2c48b447.png)

    Untuk tampilan dibagian header, sedangkan di bawah ini tampilan untuk menampilkan isi database

    ![image](https://user-images.githubusercontent.com/62317649/87555663-f5ad3f80-c6df-11ea-9992-737cbb9380d3.png)

    Di bawah ini tampilan untuk *Add User*

    ![image](https://user-images.githubusercontent.com/62317649/87555762-15446800-c6e0-11ea-9652-35b5e1ae6613.png)

    ![6](https://user-images.githubusercontent.com/62317649/87507953-82cca600-c698-11ea-9efc-6fb65c480704.PNG)

    Di bawah ini tampilan untuk *Edit User*

    ![image](https://user-images.githubusercontent.com/62317649/87555965-4c1a7e00-c6e0-11ea-85d7-4062703e47e7.png)

    ![5](https://user-images.githubusercontent.com/62317649/87502523-f320fa80-c68b-11ea-826a-961d666118fa.PNG)

    Di bawah ini tampilan untuk *Delete User*

    ![image](https://user-images.githubusercontent.com/62317649/87556120-79ffc280-c6e0-11ea-9d1e-ac538c94d80f.png)

    Di bawah ini tampilan untuk *get edit* dan *get delete*

    ![image](https://user-images.githubusercontent.com/62317649/87502681-6460ad80-c68c-11ea-8824-7ade80d1de0a.png)

7. Jika sudah maka kita testing dengan menggunakan alamat http://localhost:8080/user_login, maka tampilan user_login akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87508125-e22ab600-c698-11ea-815e-c8e4a2df0c68.png)

   Tombol **Tambah Data**, tampilan akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87509107-130bea80-c69b-11ea-8a59-1fe4f3659523.png)

   Tombol **Edit**, tampilan akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87509156-3040b900-c69b-11ea-9e9b-b9ef13e287db.png)

   Tombol **Delete**, tampilan akan seperti di bawah ini  

   ![image](https://user-images.githubusercontent.com/62317649/87508288-3c2b7b80-c699-11ea-9c01-b8ca393575c2.png)

8. Tampilan sudah rapi, kita lanjutkan untuk menghubungkan antara Login dengan CRUD. Maka kita buka file *login.php* pada bagian code di bawah ini diubah alamat yang sebelumnya *creative.php* menjadi *user_login*

   ![image](https://user-images.githubusercontent.com/62317649/87508726-3d10dd00-c69a-11ea-85f9-1c26974d935c.png)

#### Mencoba masuk dari Login

1. Login terlebih dahulu

   ![image](https://user-images.githubusercontent.com/62317649/87508580-e4d9db00-c699-11ea-9929-b05d89e07642.png)

2. Jika berhasil login maka akan langsung masuk ke link Add User/user_login

   ![image](https://user-images.githubusercontent.com/62317649/87508827-6b8eb800-c69a-11ea-8e7b-308a50e60749.png)

3. Klik **Tambah Data** dan isi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87556328-b6332300-c6e0-11ea-93ba-f087d74d34fe.png)

   Kemudian klik *Save* maka akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87556408-cf3bd400-c6e0-11ea-80df-91e62b09120a.png)

   Jika di cek dalam database akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87557040-a2d48780-c6e1-11ea-9f79-2ba546c40cc0.png)

6. Klik **Edit** seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87624581-507f7f00-c752-11ea-809f-0314b1c77128.png)

   Kemudian klik *Update* maka tampilan akan menjadi seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87624615-642ae580-c752-11ea-96a2-bf805ed5dc22.png)

   Jika di cek dalam database akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87624708-8fadd000-c752-11ea-90fa-e5a9201f00dc.png)

7. Klik **Delete** pada akun yang akan di delete, maka akan langsung muncul sebuah notif seperti di bawah ini dan saya memilih akun mickey yang akan saya hapus

   ![image](https://user-images.githubusercontent.com/62317649/87624785-c2f05f00-c752-11ea-8953-5da1261c5349.png)

   Jika sudah dihapus maka akan menjadi tampilan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87624834-e2878780-c752-11ea-995a-090736f45d3b.png)

   Jika dalam database akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/87624880-fa5f0b80-c752-11ea-834d-d4fb27f18d67.png)


Cukup sekian dari tutorial ini, terima kasih~
