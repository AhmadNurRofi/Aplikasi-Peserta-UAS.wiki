Untuk pembuatan aplikasi Peserta UAS ini di perlukan framework Angular. Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Untuk instalasi Angular Tulislah perintah berikut:

**npm install -g @angular/cli**

Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:

**ng new peserta-UAS**

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
![tekweb_UAS2](https://user-images.githubusercontent.com/62318730/88583507-8be74b00-d07a-11ea-8f18-590beeb40a73.png)

Perintah ng new peserta-UAS akan menghasilkan folder baru bernama peserta-UAS. Arahkan terminal kedalam folder yang baru saja dibuat. Jika Anda menggunakan linux cukup dengan membuka file explorer kemudian klik kanan dan pilih Terminal. Jika menggunakan Windows dapat dilakukan dengan cara menuliskan perintah cd /path/to/folder.
***
Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:
![tekweb_UAS](https://user-images.githubusercontent.com/62318730/88584105-5db63b00-d07b-11ea-8333-ef597bd8e39b.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![image](https://user-images.githubusercontent.com/62318730/88584919-960a4900-d07c-11ea-8df5-54afaeda36a4.png)
