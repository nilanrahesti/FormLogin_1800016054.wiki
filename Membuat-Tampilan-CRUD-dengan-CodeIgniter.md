Langkah-langkah Membuat Tampilan CRUD dengan CodeIgniter:

1. Untuk membuat CRUD dengan CodeIgniter kita membutuhkan Codeigniter 4, JQuery, dan Bootstrap.
2. Seanjutnya adalah Instalasi CodeIgniter yaitu menggunakan folder project form login yang sudah pernah dibuat, dengan membuat file Model baru, file Controller baru, dan file View baru.

<img width="960" alt="1" src="https://user-images.githubusercontent.com/62325707/87795381-26bd7980-c872-11ea-93fd-855f48e151ae.png">

3. Selanjutnya buat file model bernama “User_model.php” pada folder “app/Models”, kemudian ketikan kode berikut: 'user' merupakan nama tabel yang ada di database.

<img width="960" alt="2" src="https://user-images.githubusercontent.com/62325707/87795392-291fd380-c872-11ea-8dd2-45bee876ea19.png">

4. Selanjutnya buat file controller baru bernama “User_login.php” pada folder “app/controller”, kemudian ketikan kode berikut: pada public function index terdapat /user_view merupakan file view yang akan di tampilkan.

<img width="960" alt="3" src="https://user-images.githubusercontent.com/62325707/87795240-f970cb80-c871-11ea-9af9-74b446802f50.png">

<img width="960" alt="4" src="https://user-images.githubusercontent.com/62325707/87795250-fd9ce900-c871-11ea-86de-89c1ce9e6c21.png">

5. Selanjutnya membuat file view bernama “User_view.php” pada folder “app/Views”, kemudian ketikan kode berikut:
<img width="960" alt="5" src="https://user-images.githubusercontent.com/62325707/87795257-ffff4300-c871-11ea-8fbb-d3b1d4d74dfe.png">

<img width="960" alt="6" src="https://user-images.githubusercontent.com/62325707/87795265-02619d00-c872-11ea-9cc4-5710fb619d09.png">

<img width="960" alt="7" src="https://user-images.githubusercontent.com/62325707/87795275-05f52400-c872-11ea-9762-cea40dab40c1.png">

<img width="960" alt="8" src="https://user-images.githubusercontent.com/62325707/87795287-0988ab00-c872-11ea-84f5-c0d1537a5c1d.png">

<img width="960" alt="9" src="https://user-images.githubusercontent.com/62325707/87795296-0db4c880-c872-11ea-863d-d95686424c3d.png">

<img width="960" alt="10" src="https://user-images.githubusercontent.com/62325707/87795311-13121300-c872-11ea-8ff7-3f3ff0e50f86.png">

<img width="960" alt="11" src="https://user-images.githubusercontent.com/62325707/87795325-16a59a00-c872-11ea-9c97-fb3b12ef4633.png">

6. Selanjutnya adalah melakukan pengujian, maka tampilan akan seperti berikut, yang di tampilkan berikut adalah table database login yang sudah pernah dibuat.
<img width="896" alt="12" src="https://user-images.githubusercontent.com/62325707/87795341-1c02e480-c872-11ea-8573-de78848bc1a4.png">

Apabila di klik Data Baru maka:
<img width="886" alt="13" src="https://user-images.githubusercontent.com/62325707/87795353-1e653e80-c872-11ea-89fd-30391171b582.png">

Apabila di klik edit:
<img width="901" alt="14" src="https://user-images.githubusercontent.com/62325707/87795364-202f0200-c872-11ea-9ecf-8c23f8ca1b02.png">

Apa bila di klik hapus:
<img width="927" alt="15" src="https://user-images.githubusercontent.com/62325707/87795367-21f8c580-c872-11ea-96e2-399c34a7ab1c.png">

7. Tahap selanjutnya adalah menghubungkan dengan Login.
Agar saat kita klik login lalu bisa masuk ke dalam tampilan CRUD maka Buka bagian view login.php lalu cari kodingan:
<img width="422" alt="16" src="https://user-images.githubusercontent.com/62325707/87795371-23c28900-c872-11ea-9c9d-f0051435f6cd.png">

Di bagian user_login/index user_login merupakan nama controller, sedangkan index merupakan nama functionnya, jadi apabila kita login dengan email yang terdaftar dia akan otomatis masuk ke halaman CRUD.
<img width="897" alt="17" src="https://user-images.githubusercontent.com/62325707/87795375-245b1f80-c872-11ea-8148-2143451cb429.png">

<img width="902" alt="18" src="https://user-images.githubusercontent.com/62325707/87795379-258c4c80-c872-11ea-885a-7341a02f24d1.png">


