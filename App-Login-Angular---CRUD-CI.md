MEMASANG APLIKASI PADA ANGULAR
1.Install angular dengan perintah npm install -g @angular/cli.
2.Melalui terminal, dengan perintah ng new apl-buku
3.Setelah selesai pembuatan aplikasi jalankan perintah cd apl-buku untuk masuk ke project aplikasi.
4.Untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat, jalankan: ng serve digunakan untuk membuka browser localhost:4200.
5.Setelah itu memasang material design dengan perintah ng add @angular/material pada lokasi projek


MEMBUAT HALAMAN BARU
1.Membuat halaman login, dengan perintah ng g c login, yang aka menciptakan sebuah struktur file component baru.
2.Membuat halaman home, dengan perintah ng g c home, yang aka menciptakan sebuah struktur file component baru.
3.Membuat halaman untuk aplikasi Crud, untuk tampilan tambah-buku dengan perintah ng g c tambah-buku, yang aka menciptakan sebuah struktur file component baru.
4.Untuk tampilan Crud Rinci-buku yang menampilkan detail dari buku dengan perintah ng g c rinci-buku, yang aka menciptakan sebuah struktur file component baru.
5.untuk tampilan konfirmasi penghapusan dengan perintah ng g c konfirmasi, yang aka menciptakan sebuah struktur file component baru.
6.Membuat file service dengan perintah ng g service api.



MEMBUAT HALAMAN LOGIN PADA ANGULAR
1.Membuka file app.module.ts kemudian import material design yang dibutuhkan dan import component yang sudah dibuat login, home, tambah-buku, rinci-buku, dan konfirmasi.


Kemudian tambahkan pada bagian routerModule isikan path yang dituju yaitu login dan home lalu tambhkan entryComponent file yang dibuat untuk tampilan home yaitu tambah buku, detail, konfirmasi.
in


2.Membuat tampilan halaman login dengan membuka file aplikasi home.component.html dan isikan kode seperti dibawah ini.
Function [(Ngmodel)] digunakan untuk mengambil data dari field di form.
Function routerlink pada button login digunakan untuk mengarahkan ke halaman lain yaitu ke halaman home sehingga saat klik login dengan username dan password yang benar akan menuju halaman home. Validasi username dan passwor tersbut pada function (click)=”masuk(data) yang disetting pada file login.component.ts.


3.Kemudian buka file login.component.ts, isikan kode seperti dibawah ini. Setting validasi username dan password jika username dan password yang dimasukkan sesuai dengan data ini maka akan menuju halaman home dan apalabila salah akan mendapat pesan alert sehingga akan berada dihalaman login.



4.Selanjutnya, mengatur style tampilan pada login.component.css. Sesuaikan dengan kode dibawah ini.


MENGATUR ROUTING

1.Mengatur routing untuk semua halaman, untuk halaman utama adalah app.comonent.ts maka membuat tampilannya dengan kode dibawah ini yang berisi tampilan untuk masuk ke halaman login terlebih dahulu.
App.component.html

Hasilnya :



2.Kemudian setting file app-routing.module.ts yang digunakan untuk mengatur halaman, untuk aplikasi ini isikan bagian path dan component sesuai dengan halaman yang akan dituju. Halaman yang dituju ini adalah login dan home. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman login.component.html akan ditampilkan didalam <router-outlet> yang berada didalam app.component.ts


Tampilan apabila halaman utama tombol login diklik maka akan diredirect ke halaman login yang berisi username dan password.


Apabila data yang diisi sesuai dengan function yang telah dibuat yaitu
Username = ina@is.uad.ac.id
Password = inanur123
Maka akan diredirect kehalaman login, tetapi apabali salah akan muncul alert seperti dibawah ini sehingga akan tetap dihalaman login.

MEMBUAT CRUD APLIKASI TEMPAT-BUKU SEBAGAI HALAMAN HOME
1.Membuat kode pada file home.component.html seperti dibawah ini.


Function {{item.judul}}, {{item.penulis}},{{item.penerbit}} akan menampilkan variabel tersebut yang diperoleh dari list item. Nama atribut pada objek item merupakan nama atribut yang ada pada database. 
Kode *ngFor="let item of dataBuku" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataBuku yang merupakan hasil dari pembacaan data pada server. Apabila melakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

Kemudian function (click) pada button detail, edit, delete ketika button diklik maka akan muncul tampilan dari detail, edit, dan delete tesebut, perintah tersebut berada di file login.component.ts.

2.Kemudian, membuat tampilan css pada home.component.css


3.Kemudian setting home.component.ts. Import file tambah-buku, rinci-buku, konfirmasi, dan juga api service.




MENGATUR TAMBAH-BUKU PADA APLIKASI ANGULAR
1.Melakukan setting pada file tambah-buku.component.ts


Pada function simpan () digunakan untuk menyimpan data apablia melalukan penambahan buku dan data tersebut juga akan masuk kedatabase. Function simpan() tersebut beradapada tambah-buku.component.ts




MEMBUAT CRUD APLIKASI RINCI-BUKU  SEBAGAI HALAMAN HOME
1.Membuat tampilan pada file rinci.buku.component.html.


2.Mengupdate tampilan rinci.buku.component.ts



MEMBUAT CRUD APLIKASI DELETE SEBAGAI HALAMAN HOME
1.Membuat tampilan pada file konfirmasi.component.html.
Pada saat klik button Hapus akan muncul alert terlebih dahulu yaitu mengkonfirmasi apakah yakin akan menghapus data apabila klik ok maka data akan kehapus.



2.Kemudian membuat function konfirmasi penghapusan pada file konfrimasi.compoennt.ts.




MEMBUAT API MENGGUNAKAN ANGULAR DAN CODEIGNITER
1.Memasang httpclient pada appp.module.ts

2.Setelah itu, menambahkan kodingan function pada api.service.ts yang digunakan untuk menambahkan data baru, membaca data, melakukan edit data, menghapus, dan menyimpan.


3.Membuat database di mysql atau php.



4.Setelah itu, menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.


5. Selanjutnya, membuka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.



Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/ci/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE. Lalu, samakan nama tabel di database yang telah dibuat yaitu tabel buku