**Langkah-langkah membuat Form Login menggunakan CodeIgniter**

1. Langkah pertama adalah mendownload CodeIgniter versi 4 melalui browser, kemudian exstract file lalu pindahkan ke dalam folder kita "form_login" di dalam htdocs.Kemudian untuk menjalankan gunakan perintah **php spark serve** pada terminal/cmd.

<img width="960" alt="5" src="https://user-images.githubusercontent.com/62325707/87146358-0a9b6480-c2d5-11ea-85a1-70f649408fdc.png">

<img width="960" alt="1" src="https://user-images.githubusercontent.com/62325707/87147439-dde84c80-c2d6-11ea-992e-f01a4d2b8a13.png">


2. Selanjutnya kita mengetikan localhost:8080 pada browser untuk memastikan bahwa CodeIgniter sudah terinstal atau berjalan.

<img width="960" alt="2" src="https://user-images.githubusercontent.com/62325707/87146436-269f0600-c2d5-11ea-80b0-1d45781be085.png">


3. Langkah berikutnya adalah membuat database dengan tabel **user** pada sqlyog yang terdiri dari id, email, dan password.

<img width="960" alt="3" src="https://user-images.githubusercontent.com/62325707/87146444-2868c980-c2d5-11ea-8eab-8acc98ed732d.png">

<img width="960" alt="4" src="https://user-images.githubusercontent.com/62325707/87146451-2acb2380-c2d5-11ea-81ef-f821036d2e44.png">

4. Kemudian tarik folder form_login ke **Visual Studio Code** untuk mendesain form login yang akan kita buat.


<img width="960" alt="5" src="https://user-images.githubusercontent.com/62325707/87146358-0a9b6480-c2d5-11ea-85a1-70f649408fdc.png">

<img width="960" alt="6" src="https://user-images.githubusercontent.com/62325707/87146369-0d965500-c2d5-11ea-8985-1e1c667346b4.png">

5. Selanjutnya bila sudah kita membuka browser dan mengetikan URL login form kita **'http://localhost/form_login/public/**, lalu tampilannya sebagai berikut :


<img width="960" alt="7" src="https://user-images.githubusercontent.com/62325707/87146378-0ff8af00-c2d5-11ea-9d6d-4c29a451f164.png">

6. Untuk menjalankan form login terdapat beberapa fitur yaitu **Login** dan **Buat Akun** apabila belum memiliki akun untuk masuk dengan melakukan register terlebuh dahulu.


7. Apabila kita memasukan password/kata sandi salah, maka tampilannya akan sebagai berikut :

<img width="960" alt="8" src="https://user-images.githubusercontent.com/62325707/87146383-1129dc00-c2d5-11ea-86fd-1c0a05c99072.png">


8. Selanjutnya apabila kita belum memiliki akun, kita bisa register untuk membuat akun dengan mengisi data yang terdiri dari Nama Depan, Nama Belakang, Email, dan Password.

<img width="960" alt="9" src="https://user-images.githubusercontent.com/62325707/87146388-12f39f80-c2d5-11ea-9f9a-19b71ddd3fd0.png">

<img width="960" alt="10" src="https://user-images.githubusercontent.com/62325707/87146392-1424cc80-c2d5-11ea-97e3-8244e47de49d.png">


9. Kemudian apabila login berhasil, maka tampilannya sebagai berikut :

<img width="960" alt="11" src="https://user-images.githubusercontent.com/62325707/87146397-15ee9000-c2d5-11ea-9748-fb5c18d8b248.png">


10. Jika kita melakukan register untuk membuat akun maka otomatis akun akan terdaftar ke dalam database sebagai berikut :

<img width="960" alt="12" src="https://user-images.githubusercontent.com/62325707/87146425-21da5200-c2d5-11ea-9389-08298da69e41.png">


