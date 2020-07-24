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


    
 
    
    
 

    






