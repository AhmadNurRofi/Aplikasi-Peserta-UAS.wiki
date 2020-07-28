Pada progres kali ini saya akan membuat aplikasi peserta UAS yang menunjukan alamat peserta uas agar bisa melakukan ujian secara Take Home dan dapat di ketahui alamat para peserta untuk di konfirmasi secara langsung. 

                                                 Aplikasi ini di buat oleh 

/////////////////////////////////////////////////////////////////![image](https://user-images.githubusercontent.com/62318730/88663018-0eb4e800-d105-11ea-89fd-7d0ff34d15ad.png)\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
.................................................................................................................... [Ahmad Rofi](https://www.instagram.com/ahmad_rofi04/?hl=id)👍..............................................................................................................

dengan menggunakan Aangular versi 10 dan Codeigniter versi 4 aplikasi ini di harapkan dapat membantu seseorang dalam pemantauan alamat peserta UAS

![image](https://user-images.githubusercontent.com/62318730/88662719-90f0dc80-d104-11ea-9a9c-8e02fa1fc8c6.png)

untuk langkah pembuatan aplikasi ini saya akan buat secara rinci untuk mengetahui proses pembuatan aplikasi peserta UAS ini

### **Memulai Angular**

Untuk pembuatan aplikasi Peserta UAS ini di perlukan framework Angular. Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Untuk instalasi Angular Tulislah perintah berikut:

**npm install -g @angular/cli**

Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:

![image](https://user-images.githubusercontent.com/62318730/88586230-53e20700-d07e-11ea-8b9c-31168d1044bf.png)

**ng new peserta-UAS**

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

![tekweb_UAS](https://user-images.githubusercontent.com/62318730/88584105-5db63b00-d07b-11ea-8333-ef597bd8e39b.png)

Gambar diatas adalah aplikasi Angular yang berhasil Anda buat. Sekarang kita akan mulai membangun aplikasi Buku Alamat.

***

Struktur File Angular
Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:

Perintah ng new peserta-UAS akan menghasilkan folder baru bernama peserta-UAS. Arahkan terminal kedalam folder yang baru saja dibuat. Jika Anda menggunakan linux cukup dengan membuka file explorer kemudian klik kanan dan pilih Terminal. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah cd /path/to/folder.
***
Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:


Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![image](https://user-images.githubusercontent.com/62318730/88584919-960a4900-d07c-11ea-8df5-54afaeda36a4.png)
Gambar diatas adalah aplikasi Angular yang berhasil Anda buat. Sekarang kita akan mulai membangun aplikasi Buku Alamat.

***

### **Struktur File Angular**

Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
![image](https://user-images.githubusercontent.com/62318730/88585810-b981c380-d07d-11ea-96b0-8ba20c6b2fbe.png)

File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:

* app-routing-module.ts untuk mengatur navigasi.
* app.component.css untuk membuat style desain user interface
* app.component.html untuk membuat desain user interface.
* app.component.spec.ts
* app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
* app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

***
### **Memasang Template**

Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

**ng add @angular/material**

Pastikan terminal Anda sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.

![tekweb_UAS2](https://user-images.githubusercontent.com/62318730/88583507-8be74b00-d07a-11ea-8f18-590beeb40a73.png)

MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.
***
### **Menerapkan Template dalam Aplikasi, Membuat Toolbar, dan Membuat Card Daftar Peserta**
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

Memasukkan modul komponen Material Desain kedalam modul **app.module.ts**,
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

![image](https://user-images.githubusercontent.com/62318730/88610572-38dcba80-d0b1-11ea-80c6-5e4d7e894c35.png)

Memasukkan komponen desain pada **app.component.html**, Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file **app.component.html**. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![image](https://user-images.githubusercontent.com/62318730/88610743-a688e680-d0b1-11ea-9ae1-1845e293ea18.png)

Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

Tambahkan CSS pada file app.component.css dengan kode berikut ini:

![image](https://user-images.githubusercontent.com/62318730/88617331-93c9de00-d0c0-11ea-9179-03be9d6fb87c.png)

Setelah selesai mengedit beberapa file tadi,tulislah perintah ng serve maka tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200. Hasilnya akan seperti ini:

![image](https://user-images.githubusercontent.com/62318730/88643962-92160f80-d0ec-11ea-870e-73167d947b0e.png)


***

### **Dialog Penambahan Peserta**

Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

**ng generate component tambah-peserta**

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:

![image](https://user-images.githubusercontent.com/62318730/88616882-7b0cf880-d0bf-11ea-8d1c-b05f9da1cd88.png)

Pada saat komponen baru dibuat, **secara otomatis** sistem Angular juga menambahkan kode baru pada **app.module.ts**. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada **app.module.ts**.

![image](https://user-images.githubusercontent.com/62318730/88617959-13a47800-d0c2-11ea-844a-f4dbcff174df.png)

Membuat desain HTML untuk menambahkan Peserta baru. Pada file tambah-peserta/tambah-peserta.component.html buatlah kode HTML berikut:

![image](https://user-images.githubusercontent.com/62318730/88659569-75cf9e00-d0ff-11ea-9a12-d399ac0845f3.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**

![image](https://user-images.githubusercontent.com/62318730/88636325-f0d68b80-d0e2-11ea-8e26-0572ddb421ef.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH PESERTA yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi tambahPeserta() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahPeserta()" pada file **app.component.html**

![image](https://user-images.githubusercontent.com/62318730/88636818-9be74500-d0e3-11ea-9908-905b7a370349.png)

Pada browser yang telah menjalankan Angular dengan alamat domain localhost dengan port 4200. Hasilnya akan seperti ini:

![image](https://user-images.githubusercontent.com/62318730/88659022-92b7a180-d0fe-11ea-86ce-febe737dc52b.png)



***

### **Dialog Detail Peserta**

Dialog detail peserta digunakan untuk menampilkan data peserta secara detail. Proses untuk membuat dialog detail peserta ini sama seperti saat membuat dialog tambah peserta. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

 **ng generate component detail-peserta**

![image](https://user-images.githubusercontent.com/62318730/88640789-89bbd580-d0e8-11ea-9a73-cd3405f76f3e.png)

Tambahkan kode HTML berikut ini pada **detail-peserta.component.html**:

![image](https://user-images.githubusercontent.com/62318730/88658761-22a91b80-d0fe-11ea-972c-d8bfed35d1d3.png)

Tambahkan komponen DetailPesertaComponent pada EntryComponents dalam file **app.module.ts**. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailPesertaComponent pada **app.component.ts** dan buat juga fungsi untuk membuka dialog.

![image](https://user-images.githubusercontent.com/62318730/88660167-6d2b9780-d100-11ea-94d6-f41717018d8c.png)

Kemudian panggil fungsi detailPeserta() melalui tombol DETAIL pada list menu.

![image](https://user-images.githubusercontent.com/62318730/88660224-8896a280-d100-11ea-9e3a-295f67e7d37d.png)

### **Membuat Dialog Konfirmasi Hapus Data**

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

**ng g c dialog-konfirmasi**

![image](https://user-images.githubusercontent.com/62318730/88660440-e925df80-d100-11ea-9492-cdd1faf8fa19.png)

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file **app.module.ts**.Import komponen DialogKonfirmasiComponent pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.

![image](https://user-images.githubusercontent.com/62318730/88661349-92210a00-d102-11ea-87c3-fbad821d2e7d.png)

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/**dialog-konfirmasi.html**.

![image](https://user-images.githubusercontent.com/62318730/88661284-76b5ff00-d102-11ea-8ddc-68840e823236.png)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/**dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![image](https://user-images.githubusercontent.com/62318730/88661404-a7963400-d102-11ea-8110-cc7e16633745.png)

### **Mengubah Warna Background (Dark Mode)** 

dengan menambahkan code pada css, code yang di tambahkan pada file **app.component.css** adalah sebagai berikut :

![image](https://user-images.githubusercontent.com/62318730/88661696-225f4f00-d103-11ea-82c9-8ed34b431cf4.png)

Maka Tampilan pada website local 4200 akan seperti di bawah ini :

![image](https://user-images.githubusercontent.com/62318730/88661456-bd0b5e00-d102-11ea-8edf-8539873eb105.png)

### **Membuat Dialog Edit Data**
Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.