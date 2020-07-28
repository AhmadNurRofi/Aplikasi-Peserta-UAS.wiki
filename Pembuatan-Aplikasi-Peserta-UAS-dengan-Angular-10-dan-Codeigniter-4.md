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
### **Menerapkan Template dalam Aplikasi, Membuat Toolbar, dan Membuat Card Daftar Alamat**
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

![image](https://user-images.githubusercontent.com/62318730/88610333-90c6f180-d0b0-11ea-8d7d-202df9bd36ea.png)

![image](https://user-images.githubusercontent.com/62318730/88616882-7b0cf880-d0bf-11ea-8d1c-b05f9da1cd88.png)



