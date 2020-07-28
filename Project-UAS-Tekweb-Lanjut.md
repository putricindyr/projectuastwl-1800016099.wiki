# Langkah-Langkah

## 1. Membuat Aplikasi Angular

* Pastikan PC/Komputer sudah terinstall **NodeJS** dan **Angular**.

* Membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan **ng new project-uas**. Pada saat akan proses pembuatan project akan muncul 
  pertanyaan **Would you like to add Angular routing? (y/N)** maka ketik **y** lalu **enter**, untuk membuat Angular Routing yang berfungsi untuk 
  mengatur navigasi halaman.

* Kemudian akan muncul pertanyaan **Which stylesheet format would you like to use?** maka pilihlah **CSS** untuk membuat pengaturan style desain 
  menggunakan **CSS**.

  ![1](https://user-images.githubusercontent.com/62317240/88475697-8eec1980-cf5c-11ea-937e-cfd3bc630078.PNG)

* Setelah itu masuk kedalam folder aplikasi Angular dengan menuliskan perintah **cd project-uas** dan untuk menjalankan project maka ketiklah perintah 
  **ng s --open** atau bisa juga **ng serve** lalu ketik **y** seperti pada gambar berikut.

  ![2](https://user-images.githubusercontent.com/62317240/88475800-631d6380-cf5d-11ea-8e00-aa5a4bde3b72.PNG)

*  Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. Struktur file pada Angular adalah 
   sebagai berikut.
   * **app-routing-module.ts** untuk mengatur navigasi.
   * **app.component.css** untuk membuat style desain user interface
   * **app.component.html** untuk membuat desain user interface.
   * **app.component.spec.ts**
   * **app.component.ts** untuk menuliskan perintah-perintah program termasuk algoritma.
   * **app.module.ts** adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

* **Memasang Template**
  * Menambahkan material desain ke dalam project Angular dengan perintah **ng add @angular/material**, untuk material desain dapat diakses melalui 
    **http://material.angular.io**. Jika server sebelumnya masih berjalan, tekan **Ctrl+C** untuk menghentikan server Angular yang berjalan dan prosesnya 
    seperti gambar berikut ini.

    ![42](https://user-images.githubusercontent.com/62317240/88475835-b8f20b80-cf5d-11ea-8f13-f6f9f9b25cbe.PNG)

* **Membuat Modul**
  * Sesuai dengan desain aplikasi yang akan dibuat maka akan terdapat dua modul yaitu :
    * AppModule (sudah dibuat secara default)
    * AplikasiProdukModule

  * Untuk membuat module tersebut jalankan perintah berikut **ng g module aplikasi-produk**.

    ![37](https://user-images.githubusercontent.com/62317240/88475952-bd6af400-cf5e-11ea-9fae-3d4491da2c47.PNG)

  * File-file yang dibuat setelah menjalankan perintah diatas adalah sebagai berikut.

    ![38](https://user-images.githubusercontent.com/62317240/88475997-f7d49100-cf5e-11ea-81e3-503270eebcf6.PNG)

* **Membuat Halaman Baru**
  * Pertama buatlah halaman login dimana ini berfungsi untuk mengatur ke halaman mana pengguna akan diarahkan. Halaman login ter-registrasi dalam modul 
    **AppModule**. Jalankan perintah **ng g c login** sebagai berikut.

    ![39](https://user-images.githubusercontent.com/62317240/88476103-d6c07000-cf5f-11ea-910c-93601ea012a5.PNG)

  * Perintah diatas menghasilkan struktur file sebagai berikut.

    ![40](https://user-images.githubusercontent.com/62317240/88476113-f788c580-cf5f-11ea-8324-8d7dc1dd07be.PNG)

  * Selanjutnya kita akan membuat halaman baru untuk halaman utama **aplikasi-produk**. Jalankan perintah **ng g c aplikasi-produk** sebagai berikut.

    ![41](https://user-images.githubusercontent.com/62317240/88476144-4c2c4080-cf60-11ea-9d57-ac45c472f113.PNG)

  * Perintah diatas akan membuat komponen baru yang secara otomatis akan masuk kedalam modul **AplikasiProdukModule**. Sesuai dengan desain yang akan 
    dibuat, terdapat dua halaman untuk aplikasi-produk yaitu tambah-produk dan detail-produk. Jalankan perintah sebagai berikut.

    * Untuk tambah-produk ketikkan perintah **ng g c aplikasi-produk/tambah-produk**.

      ![14](https://user-images.githubusercontent.com/62317240/88476198-cbba0f80-cf60-11ea-8ef9-c4dac067c384.PNG)

    * Untuk detail-produk ketikkan perintah **ng g c aplikasi-produk/detail-produk**.

      ![15](https://user-images.githubusercontent.com/62317240/88476196-c9f04c00-cf60-11ea-8da5-1c60d602fbea.PNG)

    * File yang dihasilkan oleh dua perintah diatas adalah sebagai berikut.

      ![43](https://user-images.githubusercontent.com/62317240/88476258-408d4980-cf61-11ea-9dcf-d7b0e6948f2e.PNG)

* Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di 
  masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyisipkan perintah import yang terlalu banyak dan berulang-ulang.
  * Buatlah folder dalam **app** dengan nama **material** lalu didalamnya buatlah file bernama **material.ts** dan isi dengan kode berikut.

    ![44](https://user-images.githubusercontent.com/62317240/88476353-f0fb4d80-cf61-11ea-8d76-b3b8cd3b4353.PNG)  

    ![45](https://user-images.githubusercontent.com/62317240/88476348-e8a31280-cf61-11ea-915e-c9818c832cc2.PNG)

  * Berikutnya buka file **app.module.ts** dan import modul-modul material design.

    ![46](https://user-images.githubusercontent.com/62317240/88476452-a201e800-cf62-11ea-993a-d9382ce96bfe.PNG)

  * Baris tambahan pada kode diatas adalah memasukkan variabel **MaterialDesign** kedalam **AppModule**. Lakukan hal serupa untuk modul 
    **AplikasiProdukModule** agar komponen-komponen material desain dapat berjalan disemua halaman. Tambahkan **entryComponents** dengan 
    **TambahProdukComponent** dan **DetailProdukComponent**.

      ![59](https://user-images.githubusercontent.com/62317240/88477076-4c7c0a00-cf67-11ea-909b-8449eec458ca.PNG)

* **Mengatur Router**
  * Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman 
    **app.component.ts**. Oleh sebab itu, file HTML terkait yakni **app.component.html** akan menjadi kontainer utama aplikasi. Sehingga dalam file 
    tersebut harus dimasukkan **<router-outlet>** yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.

    ![48](https://user-images.githubusercontent.com/62317240/88479031-a7692d80-cf76-11ea-8b50-c2f4f0c3cb9b.PNG)

  * Kemudian buka file **app.routing-module.ts** dan sesuaikan kode menjadi seperti berikut.

    ![49](https://user-images.githubusercontent.com/62317240/88479069-ed25f600-cf76-11ea-86f1-ae748f7e1f3a.PNG)

  * Halaman akan diarahkan ke path **login** jika tidak ada path yang terdeteksi. Sementara itu, path **login** akan mengarah ke komponen 
    **LoginComponent**. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module **AppModule** maka 
    itu artinya halaman **login.component.html** akan ditampilkan didalam **<router-outlet>** yang berada didalam **app.component.ts**. Jalankan aplikasi 
    maka muncul tampilan berikut.

    ![50](https://user-images.githubusercontent.com/62317240/88479333-8a355e80-cf78-11ea-8a4e-c90290d8ae34.PNG)

* **Mengatur Router Aplikasi Produk**
  * Buka file **app-routing.module.ts** dan sesuaikan kode menjadi seperti berikut.

    ![51](https://user-images.githubusercontent.com/62317240/88479534-f2387480-cf79-11ea-9596-c004bb6688fd.PNG)

    Terdapat tambahan **loadChildren** yang berfungsi untuk menghubungkan sebuah path dengan modul lain yakni **AplikasiProdukModule**. Artinya, jika 
    path **/aplikasi-produk** aktif maka modul **AplikasiProdukModule** juga akan aktif.

  * Berikutnya kita perlu untuk menambahkan router pada **AplikasiProdukModule**. Buka file **aplikasi-produk/aplikasi-produk.module.ts** dan sesuaikan 
    kode seperti berikut.

    ![60](https://user-images.githubusercontent.com/62317240/88479752-a2f34380-cf7b-11ea-9839-a4cb0c52478c.PNG)

    Path diatas tidak didefinisikan khusus sehingga path untuk mengaktifkan **AplikasiProdukModule** adalah /aplikasi-produk. 

  * Berikutnya adalah mengarahkan halaman default untuk aplikasi Produk dengan halaman Tambah Produk dan Detail Produk. Update file **aplikasi- 
    produk.module.ts** menjadi seperti berikut.

    ![61](https://user-images.githubusercontent.com/62317240/88480230-f3b86b80-cf7e-11ea-9737-c21425946239.PNG)
 
  * Update file **aplikasi-produksi.component.html** dengan kode berikut.

    ![5](https://user-images.githubusercontent.com/62317240/88481446-c0c5a600-cf85-11ea-88ab-6f720225ad27.PNG)

  * Jalankan aplikasi dengan mengakses path **localhost:4200/aplikasi-produk** maka akan muncul tampilan berikut.

    ![62](https://user-images.githubusercontent.com/62317240/88481799-bdcbb500-cf87-11ea-8a1a-4aa8eab64c4d.PNG)

* **Membuat Desain UI Login**
  * Bagian ini membahas tentang teknik impelentasi desain UI menggunakan material design. Bukalah file **login.component.ts** dan sesuaikan kode menjadi 
    seperti berikut.

    ![53](https://user-images.githubusercontent.com/62317240/88483601-13598f00-cf93-11ea-8778-82aad1463497.PNG)

  * Berikutnya bukalah file **login.component.html** lalu isilah dengan kode seperti berikut.

    ![54](https://user-images.githubusercontent.com/62317240/88483655-71867200-cf93-11ea-9b67-3e6ab189e4b3.PNG)

  * Jangan lupa untuk menambahkan modul **FormsModule** pada **app.module.ts** agar **[(ngModel)]** dapat berjalan.

    ![55](https://user-images.githubusercontent.com/62317240/88483675-a72b5b00-cf93-11ea-9796-a7e2ac9da88c.PNG)

  * Hasil perubahan kode diatas adalah sebagai berikut.

    ![57](https://user-images.githubusercontent.com/62317240/88483799-739d0080-cf94-11ea-94c2-f00a49c2e073.PNG)

  * Coba ketikkan **admin** pada kolom **username** dan password sembarang lalu klik **MASUK**. Maka akan otomatis diarahkan ke halaman **Aplikasi 
    Produk**.

    ![63](https://user-images.githubusercontent.com/62317240/88484114-94665580-cf96-11ea-85c2-a8e6351d96f9.PNG)

* **Desain UI Aplikasi Produk**
  * Bukalah file **apliaksi-produk.component.css** dan isi dengan kode berikut.

    ![11](https://user-images.githubusercontent.com/62317240/88484873-2f156300-cf9c-11ea-93f0-2afb4076fd83.PNG)

  * Membuat desain card pada file **aplikasi-produk.component.html**. Gambar pada matListAvatar mengarah pada folder **src/assets**. Oleh sebab itu perlu 
    menambahkan gambar dengan nama **produk.png** agar gambar tersebut muncul sebagai avatar pada list yang dibuat. Setalah itu tambahkan menu 
    **Detail**, **Edit** dan **Delete** dengan kode seperti berikut.

    ![13](https://user-images.githubusercontent.com/62317240/88486463-d946b800-cfa7-11ea-930c-20f0112dde99.PNG)    

  * Pastikan anda sudah melakukan import variabel **MaterialDesign** dan memasangnya pada **aplikasi-produk.module.ts** seperti pada langkah memasang UI 
    design di **Aplikasi Produk** langkah sebelumnya.

  * Ketikkan perintah **ng serve** pada **CMD** untuk mengecek apakah ada script code yang error, jika muncul seperti gambar berikut maka berhasil di 
    compiling.

    ![20](https://user-images.githubusercontent.com/62317240/88405059-ef624600-cdf8-11ea-8b48-aba968b1efad.PNG)

  * Bukalah browser lalu ketikkan **localhost:4200/aplikasi-produk** maka akan menghasilkan tampilan seperti berikut dengan penambahan kode di langkah 
    sebelumnya.

    ![64](https://user-images.githubusercontent.com/62317240/88486886-31cb8480-cfab-11ea-8bb6-5c1dac189379.PNG)
    
* **Dialog Penambahan Produk**
  * Membuat desain HTML untuk menambahkan produk baru. Pada file **tambah-produk/tambah-produk.component.html** buatlah kode HTML berikut.

    ![18](https://user-images.githubusercontent.com/62317240/88487280-d77ff300-cfad-11ea-9edd-dfef8075d361.PNG)

  * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **aplikasi-produk.component.ts**.

    ![20](https://user-images.githubusercontent.com/62317240/88487302-14e48080-cfae-11ea-8f6c-87689c0c24da.PNG)

  * Tambahkan perintah **(click)="tambahProduk()"** pada file **aplikasi-produk.component.html** untuk memanggil fungsi **buatProduk()** yang sudah 
    dibuat pada langkah sebelumnya.

    ![21](https://user-images.githubusercontent.com/62317240/88487324-4e1cf080-cfae-11ea-899e-610988db4a03.PNG)

  * Bukalah browser dan tampilan pada **localhost:4200/aplikasi-produk** lalu klik pada **Tambah Produk** maka akan muncul seperti gambar berikut.

    ![32](https://user-images.githubusercontent.com/62317240/88487387-cdaabf80-cfae-11ea-90c4-6d3fd829ec6f.PNG)

* Dialog Detail Produk
  * Tambahkan kode HTML berikut ini pada file **detail-alamat.component.html** seperti gambar berikut.

    ![22](https://user-images.githubusercontent.com/62317240/88487401-ee731500-cfae-11ea-9acd-ea60e3bac842.PNG)

  * Tambahkan juga komponen **DetailProdukComponent** pada file **aplikasi-produk.component.ts** dan buat juga fungsi untuk membuka dialog seperti gambar 
    berikut.

    ![24](https://user-images.githubusercontent.com/62317240/88487418-1c585980-cfaf-11ea-93a6-e5531820c5a2.PNG)

  * Kemudian panggil fungsi detailProduk() melalui tombol **DETAIL** pada list menu di file **aplikasi-produk.component.html**.

    ![25](https://user-images.githubusercontent.com/62317240/88487424-385bfb00-cfaf-11ea-856d-2db2cdf29d8c.PNG)

  * Bukalah browser lalu ketikkan **localhost:4200/aplikasi-produk**, setelah itu klik titik tiga di sebelah kanan lalu klik pada **Detail** maka akan 
    muncul tampilan seperti gambar berikut.

    ![33](https://user-images.githubusercontent.com/62317240/88487450-66d9d600-cfaf-11ea-8fb0-c1aaff524a43.PNG)

* **Membuat Dialog Konfirmasi Hapus Data**
  * Membuat komponen **dialog-konfirmasi** menggunakan perintah **ng g c aplikasi-produk/dialog-konfirmasi**. Perintah ini adalah shortcut untuk membuat 
    komponen baru pada Angular.

    ![16](https://user-images.githubusercontent.com/62317240/88487469-8c66df80-cfaf-11ea-9648-f5e783968917.PNG)

  * Menambahkan **DialogKonfirmasiComponent** pada atribut **entryComponents** pada file **aplikasi-produk.module.ts**. Kemudian import komponen 
    **DialogKonfirmasiComponent** pada file **aplikasi-produk.component.ts** dan tambahkan fungsi untuk menampilkan dialog.

    * Pada file **aplikasi-produk.module.ts**.

      ![26](https://user-images.githubusercontent.com/62317240/88487501-c801a980-cfaf-11ea-9532-307e9fa36189.PNG)

    * Pada file **aplikasi-produk.component.ts**.

      ![27](https://user-images.githubusercontent.com/62317240/88487500-c637e600-cfaf-11ea-8351-98b37737952d.PNG)

    * Kode untuk fungsi untuk menampilkan dialog pada file **aplikasi-produk.component.ts**.

      ![28](https://user-images.githubusercontent.com/62317240/88487566-858c9c80-cfb0-11ea-8b3c-e2e378b912aa.PNG)

  * Tambahkan kode HTML pada file **dialog-konfirmasi.html**.

    ![29](https://user-images.githubusercontent.com/62317240/88487576-b240b400-cfb0-11ea-9662-ba89d4956516.PNG)

  * Menambahkan fungsi **konfirmasiHapus()** pada file **aplikasi-produk.component.html** untuk memanggil tindakan hapus saat pengguna menekan tombol 
    **Delete** seperti berikut.

    ![65](https://user-images.githubusercontent.com/62317240/88487630-1cf1ef80-cfb1-11ea-862e-4acbcd575713.PNG)

  * Menambahkan fungsi **konfirmasi()** pada file **dialog-konfirmasi.component.ts** untuk memberikan nilai _true_ saat pengguna menekan tombol **Ya, 
    Hapus!**.

    ![30](https://user-images.githubusercontent.com/62317240/88487640-33984680-cfb1-11ea-9811-a5a8ad456f29.PNG)

  * Bukalah browser lalu ketikkan **localhost:4200/aplikasi-produk**, kemudian klik titik tiga disebelah kanan dan klik pada **Delete** maka akan muncul 
    tampilan atau alert seperti gambar berikut.

    ![31](https://user-images.githubusercontent.com/62317240/88487692-840fa400-cfb1-11ea-8f87-98cbacf224b8.PNG)

## Membuat Rest-Api Menggunakan CodeIgniter 4
   * Membuat **API** menggunakan **Codeigniter 4** Pada tahap ini pastikan PC/Komputer memiliki Apache web service dengan menggunakan aplikasi XAMPP yang 
     dapat membantu membuat web service dengan mudah.

   * Untuk menampilkan data server buatlah database. Untuk melakukan hal ini, buatlah data dummy pada MySQL database. Buka aplikasi **phpMyAdmin** 
     melalui browser dengan alamat **localhost/phpmyadmin**. Buatlah database baru dengan nama **aplikasi_produk** dan buatlah tabel dengan nama 
     **admin**.

     ![66](https://user-images.githubusercontent.com/62317240/88489131-aa870c80-cfbc-11ea-8d5d-aa0a6a4af1fe.PNG)

   * Buatlah data sample dengan mengeksekusi kode **SQL** berikut **INSERT INTO aplikasi_produk.admin (id, nama, merek, kode_produk, harga, 
     tgl_kadaluarsa, deskripsi) VALUES (NULL, 'Ristra Med Soap', 'Ristra', 'SKR4189', '45000', '2022-12-22', 'Sabun pembersih wajah dengan formula pH 
     balanced');**.

     ![67](https://user-images.githubusercontent.com/62317240/88489183-06519580-cfbd-11ea-8ad5-2ff045ea5a87.PNG)

   * Downloadlah Codeigniter 4 jika belum memilikinya, karena saya sudah mendownloadnya maka langsung esktrak folder yang sudah di download dan ganti 
     nama folder dengan **restapi** dan pindahkan ke dalam folder **xampp/htdocs**.

     ![68](https://user-images.githubusercontent.com/62317240/88488658-eae48b80-cfb8-11ea-8e09-7e18cd64908f.PNG)

   * Aturlah terlebih dahulu koneksi ke databasenya, pada file **app/config/database.php**. Pada database tersebut sesuaikan dengan nama database yang 
     telah dibuat tadi yaitu **aplikasi_produk**.

     ![69](https://user-images.githubusercontent.com/62317240/88488779-ae655f80-cfb9-11ea-9e9c-66e53ee67620.PNG)

   * Kemudian ubah nama file **env** menjadi **.env** dan ubah juga pada bagian **CI_ENVIRONMENT = production** menjadi **CI_ENVIRONMENT = development** 
     untuk mengetahui error pada saat proses koneksi.

     ![70](https://user-images.githubusercontent.com/62317240/88488830-33e90f80-cfba-11ea-87c2-7636429b99a7.PNG)

   * Kemudian buatlah file dengan nama **aplikasiprodukModel.php** pada folder **app/Models** seperti di bawah ini sesuaikan dengan isi tabel yang telah 
     dibuat sebelumnya.

     ![71](https://user-images.githubusercontent.com/62317240/88490698-95fc4180-cfc7-11ea-854b-6843c19af65c.PNG)

   * Selanjutnya membuat file pada folder **Controller** dengan nama file **produk.php**. Pada restful api ini memuat fungsi **get/produk**, 
     **get/produk/{id}**, **post/produk**, **put/produk/{id}**, dan **delete/produk/{id}**.

     ![72](https://user-images.githubusercontent.com/62317240/88490084-3a2fb980-cfc3-11ea-8fc2-3bb088c679e2.PNG)
     
     ![73](https://user-images.githubusercontent.com/62317240/88490087-3c921380-cfc3-11ea-9b78-f90a218a77f1.PNG)

     ![74](https://user-images.githubusercontent.com/62317240/88490090-3d2aaa00-cfc3-11ea-93bf-0b6bc32acc5f.PNG)

     ![75](https://user-images.githubusercontent.com/62317240/88490091-3e5bd700-cfc3-11ea-8669-4fda6096e98e.PNG)

   * Kemudian kita akan melakukan konfigurasi file **app/Config/Routes.php** menjadi seperti berikut.

     * Sebelum

       ![76](https://user-images.githubusercontent.com/62317240/88490199-0a34e600-cfc4-11ea-982e-57f72dee24a8.PNG)

     * Sesudah

       ![77](https://user-images.githubusercontent.com/62317240/88490247-6bf55000-cfc4-11ea-996c-5e1916780fe0.PNG)

   * Sebelum melakukan testing bukalah **CMD** terlebih dahulu, lalu masuk ke dalam folder **xampp\htdocs\restapi** kemudian ketikkan perintah **php 
     spark serve** untuk menjalankan CI4 dan mendeteksi error pada isi kodingan di **restapi**.

     ![78](https://user-images.githubusercontent.com/62317240/88490844-86c9c380-cfc8-11ea-92f5-b9ec55cc38d9.PNG)

   * Lalu cek pada browser dengan mengetikkan **localhost:8080/produk** jika muncul seperti berikut maka koneksi berhasil.

     ![79](https://user-images.githubusercontent.com/62317240/88490860-b5479e80-cfc8-11ea-88e9-0b7a8cf928d3.PNG)

   * Selanjutnya kita akan melakukan testing melalui aplikasi **POSTMAN**, jika belum mempunyai maka downloadlah terlebih dahulu pada link 
     **https://www.postman.com** dan sesuaikan dengan versi PC.

     * Pertama kita akan menampilkan seluruh isi database dengan menggunakan **GET**. Ketikan URL berikut pada kolom URL Postman 
       **https://localhost:8080/produk**, pilih **method GET**, kemudian klik tombol **Send**. Apabila muncul tampilan seperti berikut maka status 
       berhasil.

       ![80](https://user-images.githubusercontent.com/62317240/88490995-8c73d900-cfc9-11ea-9736-b794df5c63df.PNG)

     * Kedua kita akan menampilkan data dari database sesuai **id** yang dipilih, karena di langkah sebelumnya isi table databasenya hanya satu data maka 
       bisa menambahkan 1-2 data baru lagi guna untuk mengetes koneksi. Ketikan URL berikut pada kolom URL Postman 
       **https://localhost:8080/produk/3**, pilih **method POST**, kemudian klik tombol **Send**Apabila muncul tampilan seperti berikut maka status 
       berhasil.

       ![81](https://user-images.githubusercontent.com/62317240/88491644-846a6800-cfce-11ea-8956-a95304f4260e.PNG)

     * Ketiga kita akan menampilkan seluruh isi database dengan menggunakan **POST**. Ketikan URL berikut pada kolom URL Postman 
       **https://localhost:8080/produk** lalu pilih method **POST => Body => form-urlencoded => Masukan KEY dan VALUE =>** dan klik **Send**.Apabila 
       muncul tampilan seperti berikut maka status berhasil.

       ![82](https://user-images.githubusercontent.com/62317240/88492643-5f79f300-cfd6-11ea-8b5e-30e23544729b.PNG)

     * Kemudian di cek dalam database apakah berhasil terjadi penambahan data. Jika berhasil maka akan bertambah seperti berikut pada baris ke empat.

       ![83](https://user-images.githubusercontent.com/62317240/88492898-4ffba980-cfd8-11ea-8326-11d2f2476c5a.PNG)

     * Selanjutnya akan menampilkan data setelah di update dengan **method PUT**. Ketikan URL berikut pada kolom URL Postman 
       **https://localhost:8080/produk/1** lalu pilih method **PUT => Body => form-urlencoded => Masukan KEY dan VALUE =>** dan klik **Send**. Maka akan 
       muncul tampilan seperti berikut dengan mengupdate data yang ber id = 1.

       ![84](https://user-images.githubusercontent.com/62317240/88496836-93f6aa80-cfe8-11ea-8600-24a468016df0.PNG)

     * Kemudian di cek dalam database apakah berhasil terjadi pengubahan data. Jika berhasil maka akan bertambah seperti berikut pada baris ke satu.

       ![85](https://user-images.githubusercontent.com/62317240/88497004-239c5900-cfe9-11ea-9ec8-63368f23ac40.PNG)

     * Terakhir kita akan menampilkan data setelah di hapus dengan **method DELETE**. Ketikan URL berikut pada kolom URL Postman 
       **https://localhost:8080/produk/3** lalu pilih method **DELETE**, kemudian klik **Send**.

       ![86](https://user-images.githubusercontent.com/62317240/88497423-80e4da00-cfea-11ea-9d2d-ff73cb4a64b5.PNG)

     * Kemudian di cek dalam database apakah berhasil terjadi penghapusan data. Jika berhasil maka akan berkurang satu data dimana data yang dihapus 
       adalah data yang ber id = 3.

       ![87](https://user-images.githubusercontent.com/62317240/88497517-ce614700-cfea-11ea-997c-81803eb7b57c.PNG)

## Mengatur Koneksi HTTP Angular

   * Pertama, kita perlu untuk memasang modul HTTP pada file **app.module.ts** seperti tampak pada kode berikut.

     ![88](https://user-images.githubusercontent.com/62317240/88636688-75c1a500-d0e3-11ea-941f-77f3c030fa8f.PNG)

   * Berikutnya adalah membuat file **api.service.ts** dengan menjalankan perintah **ng g service api** melalui **CMD**.

     ![89](https://user-images.githubusercontent.com/62317240/88636967-c46f3f00-d0e3-11ea-947a-3fe6dd917eae.PNG)

   * Perintah **ng g service api** akan menciptakan dua file yaitu **api.service.spec.ts** dan **api.service.ts**. Ketikkan kode berikut ini pada file 
     **api.service.ts**.

     ![90](https://user-images.githubusercontent.com/62317240/88637123-f54f7400-d0e3-11ea-986a-4d5269517535.PNG)

   * Membuat fungsi pada file **api.service.ts**. Perhatikan kode berikut.

     ![91](https://user-images.githubusercontent.com/62317240/88637231-1b751400-d0e4-11ea-94b2-ddf8c2042e58.PNG)

   * Setelah itu, memanggil data pada server melalui komponen file **aplikasi-produk.component.ts**. Tambahkan kode berikut ini pada file 
     **aplikasi-produk.component.ts**.

    ![92](https://user-images.githubusercontent.com/62317240/88637443-5bd49200-d0e4-11ea-9180-92abce5221b4.PNG)

   * Jalankan aplikasi Angular dan periksa halaman console pada browser, pastikan XAMPP sudah di start dan ketikkan **Ctrl+Shift+I** untuk membuka 
     console. Fokus pada bagian Network dan ketika **Ctrl+R** lalu klik pada bagian status jika sukses maka akan muncul tulisan **OK** dan perhatikan 
     gambar berikut.

     ![93](https://user-images.githubusercontent.com/62317240/88638647-f7b2cd80-d0e5-11ea-822e-cbc78e048cc4.png)

* **Menampilkan Data pada Aplikasi Angular**
  * Update file **api.service.ts** sehingga menjadi seperti kode berikut.

    ![94](https://user-images.githubusercontent.com/62317240/88641079-e9b27c00-d0e8-11ea-94eb-c0500b17f3cb.PNG)

  * Update file **aplikasi-produk.component.ts** seperti berikut.

    ![95](https://user-images.githubusercontent.com/62317240/88639489-0c439580-d0e7-11ea-98ff-04d94e3a2c62.PNG)

  * Jalankan aplikasi Angular dan periksa apakah data produk yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser 
    seperti langkah sebelumnya. Karena pada database data sementara saya hapus dan disisakan satu data maka yang muncul hanya satu data seperti berikut.

    ![96](https://user-images.githubusercontent.com/62317240/88650665-21262600-d0f3-11ea-996a-af05ef43b8db.PNG)

  * Update file **aplikasi-produk.component.html** sehingga seperti pada kode berikut.

    ![97](https://user-images.githubusercontent.com/62317240/88653045-bfb38680-d0f5-11ea-9a8c-a44f0f5d651f.PNG)

  * Bukalah browser lalu ketikkan **localhost:4200/aplikasi-produk**, pastikan project sudah di ng serve di CMD untuk menjalankannya maka akan muncul 
    tampilan seperti gambar berikut.
 
    ![98](https://user-images.githubusercontent.com/62317240/88655054-66008b80-d0f8-11ea-88fe-645ab8716007.PNG)

* **Menambahkan Data Baru**
  * Buka kembali file **api.service.ts** dan sesuaikan kode sehingga menjadi seperti dibawah ini.

    ![99](https://user-images.githubusercontent.com/62317240/88674044-8427b500-d113-11ea-8b58-cce4f0ec6c6a.PNG)

  * Buka file **tambah-produk.component.ts**. Sesuaikan kode terhadap penambahan kode berikut.

    ![100](https://user-images.githubusercontent.com/62317240/88656297-45d1cc00-d0fa-11ea-8bc1-7c932ad24210.PNG)

  * Buka file **tambah-produk.component.html** dan sesuaikan sehigga kode menjadi seperti berikut.
    
    ![101](https://user-images.githubusercontent.com/62317240/88656855-26876e80-d0fb-11ea-90ef-8b5ac87f9e00.PNG)

* **Membuat List Daftar Alamat Otomatis Diperbarui**
  * Buka file **aplikasi-produk.component.ts** dan sesuaikan kode menjadi seperti dibawah ini.

    ![102](https://user-images.githubusercontent.com/62317240/88657814-abbf5300-d0fc-11ea-9dc8-30e262109a71.PNG)

* **Menampilkan dan Memperbarui Data**
  * Sesuaikan trigger pada tombol yang membuka dialog detail data pada file **aplikasi-produk.component.html**.

    ![103](https://user-images.githubusercontent.com/62317240/88658943-7d427780-d0fe-11ea-97f5-6d04e12066e0.PNG)

  * Buka file **aplikasi-produk.component.ts** dan sesuaikan kode dengan kode berikut.
    
    ![104](https://user-images.githubusercontent.com/62317240/88659480-50429480-d0ff-11ea-8938-a0a24342caec.PNG)

  * Buka file **detail-produk.component.ts** dan sesuaikan kode menjadi seperti berikut.
     
    ![105](https://user-images.githubusercontent.com/62317240/88661453-baa90400-d102-11ea-859c-6606623eb85b.PNG)

  * Buka file **detail-produk.component.html**dan sesuaikan kode menjadi seperti berikut ini.

    ![106](https://user-images.githubusercontent.com/62317240/88661529-d9a79600-d102-11ea-9e06-d2777baf9f41.PNG)

  * Sesuaikan file **tambah-produk.component.ts** menjadi seperti di bawah ini.

    ![108](https://user-images.githubusercontent.com/62317240/88672875-2a72bb00-d112-11ea-8b77-317a4f186c2a.PNG)

  * Sesuaikan kode pada file **aplikasi-produk.component.ts** menjadi seperti berikut ini.

    ![109](https://user-images.githubusercontent.com/62317240/88664279-0d84ba80-d107-11ea-8730-99e0aaa215e7.PNG)

* **Menghapus Data**
  * Untuk menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada file **aplikasi-produk.component.ts**. Sesuaikan kode sehigga 
    menjadi seperti berikut.

    ![110](https://user-images.githubusercontent.com/62317240/88665223-820c2900-d108-11ea-9250-714464df362d.PNG)

  * Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data dengan kode berikut.

    <mat-menu #menu="matMenu"> 
    <button mat-menu-item (click)="detailProduk(item)">Detail</button>
    <button mat-menu-item (click)="editProduk(item)">Edit</button>
    <button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete</button>

    ![111](https://user-images.githubusercontent.com/62317240/88665921-8e44b600-d109-11ea-82a7-e764a48b717a.PNG)


       

       


       
       

       

     


     

     
     
     

     




    
 
    
    
 

    






