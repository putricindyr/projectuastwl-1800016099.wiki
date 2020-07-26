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
    **AplikasiProdukModule** agar komponen-komponen material desain dapat berjalan disemua halaman.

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
  * Bukalah file **aplikasi-produk.component.html** kemudian isi dengan kode berikut. 

    ![13](https://user-images.githubusercontent.com/62317240/88486463-d946b800-cfa7-11ea-930c-20f0112dde99.PNG)

  * Bukalah file **apliaksi-produk.component.css** dan isi dengan kode berikut.

    ![11](https://user-images.githubusercontent.com/62317240/88484873-2f156300-cf9c-11ea-93f0-2afb4076fd83.PNG)

  * Pastikan anda sudah melakukan import variabel **MaterialDesign** dan memasangnya pada **aplikasi-produk.module.ts** seperti pada langkah memasang UI 
    design di **Aplikasi Produk** langkah sebelumnya.

  * Bukalah browser lalu ketikkan **localhost:4200/aplikas-produk** maka akan menghasilkan tampilan seperti berikut dengan penambahan kode di langkah 
    sebelumnya.

    ![64](https://user-images.githubusercontent.com/62317240/88486056-16f61180-cfa5-11ea-8462-9589dd0a5a73.PNG)

  * 

    
    
    
    
* **Memasang Komponen UI Framework ke dalam Aplikasi** 
  * Memasukkan modul suatu komponen material desain kedalam modul **app.module.ts** dengan cara membuka file **app.module.ts** pada **Visual Code** lalu 
    import komponen modul material desain seperti pada script program berikut.

    ![4](https://user-images.githubusercontent.com/62317240/88268430-a4fb9f00-ccfc-11ea-9663-b56dffbd16b8.PNG)

* Modul komponen Toolbar telah di import pada tahap pertama. Selanjutnya adalah men-import komponen material desain kedalam file **app.component.html** 
  (buka melalui **Visual Code**). Hapus semua script pada file tersebut dan ganti dengan komponen toolbar seperti pada script program berikut.

  ![5](https://user-images.githubusercontent.com/62317240/88268787-2fdc9980-ccfd-11ea-8cda-b914e8bd1c15.PNG)

* **Membuat Toolbar**
  * Bukalah file **app.component.css** pada **Visual Code** lalu tambahkan script seperti berikut.

    ![6](https://user-images.githubusercontent.com/62317240/88269182-c3ae6580-ccfd-11ea-8a46-cc29da96bc79.PNG)

  * Menambahkan didalam modul yaitu komponen Button pada file **app.module.ts** seperti gambar berikut. 

    ![7](https://user-images.githubusercontent.com/62317240/88269612-8b5b5700-ccfe-11ea-9445-aa3f70cd0b7a.PNG)

  * Menambahkan komponen Button pada file **app.component.html** didalam Toolbar seperti gambar berikut.

    ![8](https://user-images.githubusercontent.com/62317240/88269927-10467080-ccff-11ea-940c-f254eaa97a29.PNG)

* **Membuat Card Daftar Produk** 
  * Card daftar produk digunakan untuk menampilkan data produk. Komponen yang dugunakan adalah Card, List, Icon, dan Button. Memasukkan komponen 
    **Card**, **List**, dan **Icon** kedalam file **app.module.ts** seperti gambar berikut.

    ![9](https://user-images.githubusercontent.com/62317240/88270265-8e0a7c00-ccff-11ea-94dc-c2b6fe02a4f6.PNG)

  * Membuat desain card pada file **app.component.html**. Gambar pada matListAvatar mengarah pada folder **src/assets**. Oleh sebab itu perlu menambahkan 
    gambar dengan nama **produk.png** agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

    ![10](https://user-images.githubusercontent.com/62317240/88272641-39690000-cd03-11ea-9448-89a54d7b93cd.PNG)

  * Menambahkan CSS pada file **app.component.css.** _CSS .container_ akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px 
    di atas dan bawah seperti gambar berikut.

    ![11](https://user-images.githubusercontent.com/62317240/88272907-9ebcf100-cd03-11ea-9e80-b4a2e9ee3da3.PNG)

* **Membuat List Menu**
  * Menambahkan kode pada file **app.module.ts** seperti berikut.

    ![12](https://user-images.githubusercontent.com/62317240/88273336-3e7a7f00-cd04-11ea-9785-bd2da0c2a783.PNG)

  * Tambahkan kode pada file **app.component.html** seperti berikut.

    ![13](https://user-images.githubusercontent.com/62317240/88275338-6d462480-cd07-11ea-882c-bec284d837dc.PNG)

  * Ketikkan perintah ng serve pada CMD untuk mengecek apakah ada script code yang error, jika muncul seperti gambar berikut maka berhasil di compiling.

    ![20](https://user-images.githubusercontent.com/62317240/88405059-ef624600-cdf8-11ea-8b48-aba968b1efad.PNG)

  * Bukalah browser dan tampilan pada **localhost:4200** seperti gambar berikut.

    ![31](https://user-images.githubusercontent.com/62317240/88405240-27698900-cdf9-11ea-8e55-d25d3d497cd5.PNG)

* **Dialog Penambahan Produk**
  * Tambahkan modul _MatDialog_, _MatFormField_, dan _MatInput_ pada file **app.module.ts**.

    ![17](https://user-images.githubusercontent.com/62317240/88353975-a8893780-cd89-11ea-98eb-89dba6061082.PNG)

  * Membuat component baru untuk membuat desain dialog. Melalui **CMD**, ketikkan perintah **ng generate component tambah-produk** seperti gambar 
    berikut.

    ![14](https://user-images.githubusercontent.com/62317240/88354166-4250e480-cd8a-11ea-91cc-650ef99dd713.PNG)

  * Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada file **app.module.ts**. Lalu tambahkan komponen pada 
    atribut **EntryComponents** yang ada pada file **app.module.ts** seperti gambar berikut.

    ![18](https://user-images.githubusercontent.com/62317240/88354322-b7241e80-cd8a-11ea-87be-c4d888b436a8.PNG)

  * Membuat desain HTML untuk menambahkan produk baru. Pada file **tambah-produk/tambah-produk.component.html** buatlah kode HTML berikut.

    ![19](https://user-images.githubusercontent.com/62317240/88404800-9397bd00-cdf8-11ea-9a03-d1f5bbe7d427.PNG)

  * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**.

    ![21](https://user-images.githubusercontent.com/62317240/88355456-d329bf00-cd8e-11ea-82f9-144d2ef0554e.PNG)

  * Tambahkan perintah **(click)="tambahProduk()"** pada file **app.component.html** untuk memanggil fungsi **buatProduk()** yang sudah dibuat pada 
    langkah sebelumnya.

    ![22](https://user-images.githubusercontent.com/62317240/88355670-a5914580-cd8f-11ea-983b-241e7fe787a5.PNG)

  * Bukalah browser dan tampilan pada **localhost:4200** seperti gambar berikut.

    ![32](https://user-images.githubusercontent.com/62317240/88405387-626bbc80-cdf9-11ea-816d-6e211fbc5be2.PNG)

* Dialog Detail Produk
  * Buatlah komponen baru dengan menuliskan perintah berikut ini **ng generate component detail-produk** pada CMD.

    ![15](https://user-images.githubusercontent.com/62317240/88355992-9bbc1200-cd90-11ea-9e2a-fcba233f58dd.PNG)

  * Tambahkan kode HTML berikut ini pada file **detail-alamat.component.html** seperti gambar berikut.

    ![23](https://user-images.githubusercontent.com/62317240/88402900-f471c600-cdf5-11ea-8ed4-073b32669997.PNG)

  * Tambahkan komponen **DetailProdukComponent** pada **EntryComponents** dalam file **app.module.ts**.

    ![24](https://user-images.githubusercontent.com/62317240/88357829-d628ad80-cd96-11ea-99a6-b572ae864cf5.PNG)

  * Tambahkan juga komponen **DetailProdukComponent** pada file **app.component.ts** dan buat juga fungsi untuk membuka dialog seperti gambar berikut.

    ![25](https://user-images.githubusercontent.com/62317240/88391692-e6677980-cde4-11ea-9802-8a67d12ad3a2.PNG)

  * Kemudian panggil fungsi detailProduk() melalui tombol **DETAIL** pada list menu di file **app.component.html**.

    ![26](https://user-images.githubusercontent.com/62317240/88360366-97e3bc00-cd9f-11ea-8322-02ed003eacae.PNG)

  * Bukalah browser lalu ketikkan **localhost:4200**, setelah itu klik titik tiga di sebelah kanan lalu klik pada **Detail** maka akan muncul tampilan 
    seperti gambar berikut.

    ![33](https://user-images.githubusercontent.com/62317240/88405812-fdfd2d00-cdf9-11ea-8db1-1ef37e8e3cc3.PNG)

* **Membuat Dialog Konfirmasi Hapus Data**
  * Membuat komponen **dialog-konfirmasi** menggunakan perintah **ng g c dialog-konfirmasi**. Perintah ini adalah shortcut untuk membuat komponen baru 
    pada Angular.

    ![16](https://user-images.githubusercontent.com/62317240/88360434-dd07ee00-cd9f-11ea-8ebb-fd5a3df3a219.PNG)

  * Menambahkan **DialogKonfirmasiComponent** pada atribut **entryComponents** pada file **app.module.ts**. Kemudian import komponen 
    **DialogKonfirmasiComponent** pada file **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.

    * Pada file **app.module.ts**

      ![27](https://user-images.githubusercontent.com/62317240/88391227-f9c61500-cde3-11ea-80c9-a95e15c0a6cd.PNG)

    * Pada file **app.component.ts**

      ![28](https://user-images.githubusercontent.com/62317240/88392987-2f203200-cde7-11ea-90bd-948d56fe8c7a.PNG)

  * Tambahkan kode HTML pada file **dialog-konfirmasi.html**.

    ![29](https://user-images.githubusercontent.com/62317240/88393471-df8e3600-cde7-11ea-83ac-561c8e83ae70.PNG)

  * Menambahkan fungsi **konfirmasiHapus()** pada file **app.component.html** untuk memanggil tindakan hapus saat pengguna menekan tombol **Delete** 
    seperti berikut.

    ![34](https://user-images.githubusercontent.com/62317240/88407441-51707a80-cdfc-11ea-892e-467cc09a4c02.PNG)

  * Menambahkan fungsi **konfirmasi()** pada file **dialog-konfirmasi.component.ts** untuk memberikan nilai _true_ saat pengguna menekan tombol **Ya, 
    Hapus!**.

    ![30](https://user-images.githubusercontent.com/62317240/88393859-9a1e3880-cde8-11ea-89e1-745757ebf4d4.PNG)

  * Bukalah browser lalu ketikkan **localhost:4200**, kemudian klik titik tiga disebelah kanan dan klik pada **Delete** maka akan muncul tampilan atau 
    alert seperti gambar berikut.

    ![35](https://user-images.githubusercontent.com/62317240/88407548-749b2a00-cdfc-11ea-9c25-3229485c5cf6.PNG)


    
 
    
    
 

    






