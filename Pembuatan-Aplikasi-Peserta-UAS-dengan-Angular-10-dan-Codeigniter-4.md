Pada progres kali ini saya akan membuat aplikasi peserta UAS yang menunjukan alamat peserta uas agar bisa melakukan ujian secara Take Home dan dapat di ketahui alamat para peserta untuk di konfirmasi secara langsung. 

![image](https://user-images.githubusercontent.com/62318730/88675140-d1f0ed00-d114-11ea-9b8b-1af26482126a.png)

Dengan menggunakan Aangular versi 10 dan Codeigniter versi 4 aplikasi ini di harapkan dapat membantu seseorang dalam pemantauan alamat peserta UAS. untuk langkah pembuatan aplikasi ini saya akan buat secara rinci untuk mengetahui proses pembuatan aplikasi peserta UAS ini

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


### **Membuat Dialog Edit Data dengan rest API dari Codeigniter**
Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

Instalasi Codeigniter
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

![image](https://user-images.githubusercontent.com/62318730/88664641-91d73d80-d107-11ea-8898-47f594d7ead7.png)

Pastikan isi folder rest-api adalah seperti berikut ini:

![image](https://user-images.githubusercontent.com/62318730/88675379-141a2e80-d115-11ea-847d-8c552b278703.png)


***


# **Mengatur Koneksi HTTP Angular**
### **Menambahkan Data Baru, Menampilkan Data, Memperbarui Data, & Menghapus Data**

Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts untuk kondisi saya sudah terpasang sebelum koneksian CI ini, yaitu seperti berikut:

![image](https://user-images.githubusercontent.com/62318730/88664987-1924b100-d108-11ea-8726-dd6f29a165b2.png)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![image](https://user-images.githubusercontent.com/62318730/88665102-4c674000-d108-11ea-8193-6487f20731d1.png)

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.

![image](https://user-images.githubusercontent.com/62318730/88677558-a28faf80-d117-11ea-8d07-07770ebd0c53.png)

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts

![image](https://user-images.githubusercontent.com/62318730/88679905-23e84180-d11a-11ea-959d-f98724264487.png)

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian **Network** dan perhatikan gambar berikut:

![image](https://user-images.githubusercontent.com/62318730/88680059-4bd7a500-d11a-11ea-84ac-45b2ae93b90c.png)

***

### **Menyediakan Data pada API**
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

![image](https://user-images.githubusercontent.com/62318730/88675454-298f5880-d115-11ea-9a62-aada11aec63c.png)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![image](https://user-images.githubusercontent.com/62318730/88680859-26976680-d11b-11ea-9d06-043482fec616.png)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![image](https://user-images.githubusercontent.com/62318730/88681237-8db51b00-d11b-11ea-9168-5c575119c0c9.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Update file app.component.html sehingga seperti pada kode berikut:

![image](https://user-images.githubusercontent.com/62318730/88681419-c0f7aa00-d11b-11ea-86fa-c65f0946bd53.png)

***

### **Mendistribusikan Aplikasi ke Website**

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

![image](https://user-images.githubusercontent.com/62318730/88676933-e1713580-d116-11ea-8e48-2e0cf55ac034.png)

File hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
![image](https://user-images.githubusercontent.com/62318730/88677374-63f9f500-d117-11ea-82c0-af35a9a7aa92.png)





***

                         Aplikasi ini di buat oleh 

----------------------------------![image](https://user-images.githubusercontent.com/62318730/88663018-0eb4e800-d105-11ea-89fd-7d0ff34d15ad.png)----------------------------------------------

.................................................................[Ahmad Rofi](https://www.instagram.com/ahmad_rofi04/?hl=id)................................................................................