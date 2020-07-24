# Langkah-Langkah

## 1. Membuat Aplikasi Buku Produk

* Pastikan PC/Komputer sudah terinstall **NodeJS** dan **Angular**.

* Membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan **ng new project-uas**. Pada saat akan proses pembuatan project akan muncul 
  pertanyaan **Would you like to add Angular routing? (y/N)** maka ketik **y** lalu **enter**, untuk membuat Angular Routing yang berfungsi untuk 
  mengatur navigasi halaman.

* Kemudian akan muncul pertanyaan **Which stylesheet format would you like to use?** maka pilihlah CSS untuk membuat pengaturan style desain menggunakan 
  CSS.

  ![1](https://user-images.githubusercontent.com/62317240/88265992-a1feaf80-ccf8-11ea-929f-627b924f8505.PNG)

* Setelah itu masuk kedalam folder aplikasi Angular dengan menuliskan perintah **cd project-uas** dan untuk menjalankan project maka ketiklah perintah 
  **ng serve** lalu ketik **y** seperti pada gambar berikut.

  ![2](https://user-images.githubusercontent.com/62317240/88266670-c60ec080-ccf9-11ea-8935-8d4362145bf5.PNG)

*  Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. Struktur file pada Angular adalah 
   sebagai berikut.
   * app-routing-module.ts untuk mengatur navigasi.
   * app.component.css untuk membuat style desain user interface
   * app.component.html untuk membuat desain user interface.
   * app.component.spec.ts
   * app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
   * app.module.ts adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

* **Memasang Template**
  * Menambahkan material desain ke dalam project Angular dengan perintah **ng add @angular/material**, untuk material desain dapat diakses melalui 
    **http://material.angular.io**. Jika server sebelumnya masih berjalan, tekan **Ctrl+C** untuk menghentikan server Angular yang berjalan dan prosesnya 
    seperti gambar berikut ini.

    ![3](https://user-images.githubusercontent.com/62317240/88267439-0ae72700-ccfb-11ea-9c33-7f25a0116ee3.PNG)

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

  * Bukalah browser dan tampilan pada **localhost:4200** seperti gambar berikut.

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

    ![19](https://user-images.githubusercontent.com/62317240/88354996-09fed580-cd8d-11ea-8a9b-2d00662392a3.PNG)
   
    ![20](https://user-images.githubusercontent.com/62317240/88355000-0d925c80-cd8d-11ea-9500-f7aa06428106.PNG)

  * Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**.

    ![21](https://user-images.githubusercontent.com/62317240/88355456-d329bf00-cd8e-11ea-82f9-144d2ef0554e.PNG)

  * Tambahkan perintah **(click)="tambahProduk()"** pada file **app.component.html** untuk memanggil fungsi **buatProduk()** yang sudah dibuat pada 
    langkah sebelumnya.

    ![22](https://user-images.githubusercontent.com/62317240/88355670-a5914580-cd8f-11ea-983b-241e7fe787a5.PNG)

  * Bukalah browser dan tampilan pada **localhost:4200** seperti gambar berikut.

* Dialog Detail Produk
  * Buatlah komponen baru dengan menuliskan perintah berikut ini **ng generate component detail-produk** pada CMD.

    ![15](https://user-images.githubusercontent.com/62317240/88355992-9bbc1200-cd90-11ea-9e2a-fcba233f58dd.PNG)

  * Tambahkan kode HTML berikut ini pada file **detail-alamat.component.html** seperti gambar berikut.

    ![23](https://user-images.githubusercontent.com/62317240/88357679-5864a200-cd96-11ea-90f3-9c00114b322f.PNG)

  * Tambahkan komponen **DetailProdukComponent** pada **EntryComponents** dalam file **app.module.ts**.

    ![24](https://user-images.githubusercontent.com/62317240/88357829-d628ad80-cd96-11ea-99a6-b572ae864cf5.PNG)

  * Tambahkan juga komponen **DetailProdukComponent** pada file **app.component.ts** dan buat juga fungsi untuk membuka dialog seperti gambar berikut.

    ![25](https://user-images.githubusercontent.com/62317240/88359743-00319e00-cd9e-11ea-9f3e-35d7b7bc0145.PNG)

  * Kemudian panggil fungsi detailProduk() melalui tombol **DETAIL** pada list menu di file **app.component.html**.

    ![26](https://user-images.githubusercontent.com/62317240/88360366-97e3bc00-cd9f-11ea-8322-02ed003eacae.PNG)

* **Membuat Dialog Konfirmasi Hapus Data**
  * Membuat komponen **dialog-konfirmasi** menggunakan perintah **ng g c dialog-konfirmasi**. Perintah ini adalah shortcut untuk membuat komponen baru 
    pada Angular.

    ![16](https://user-images.githubusercontent.com/62317240/88360434-dd07ee00-cd9f-11ea-8ebb-fd5a3df3a219.PNG)

  * Menambahkan **DialogKonfirmasiComponent** pada atribut **entryComponents** pada file **app.module.ts**. Kemudian import komponen 
    **DialogKonfirmasiComponent** pada file **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.

    * Pada file **app.module.ts**

      
 

    






