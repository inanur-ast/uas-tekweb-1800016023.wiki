### ### MEMASANG APLIKASI PADA ANGULAR

1.Install angular dengan perintah npm install -g @angular/cli.

2.Melalui terminal, dengan perintah ng new apl-buku

3.Setelah selesai pembuatan aplikasi jalankan perintah cd apl-buku untuk masuk ke project aplikasi.

4.Untuk memastikan bahwa aplikasi Angular sudah berhasil dibuat, jalankan: ng serve digunakan untuk membuka browser localhost:4200.

5.Setelah itu memasang material design dengan perintah ng add @angular/material pada lokasi projek


### MEMBUAT HALAMAN BARU

1.Membuat halaman login, dengan perintah ng g c login, yang aka menciptakan sebuah struktur file component baru.

2.Membuat halaman home, dengan perintah ng g c home, yang aka menciptakan sebuah struktur file component baru.

3.Membuat halaman untuk aplikasi Crud, untuk tampilan tambah-buku dengan perintah ng g c tambah-buku, yang aka menciptakan sebuah struktur file component baru.

4.Untuk tampilan Crud Rinci-buku yang menampilkan detail dari buku dengan perintah ng g c rinci-buku, yang aka menciptakan sebuah struktur file component baru.

5.untuk tampilan konfirmasi penghapusan dengan perintah ng g c konfirmasi, yang aka menciptakan sebuah struktur file component baru.


![1](https://user-images.githubusercontent.com/62318055/88699540-b2b48880-d131-11ea-8b6c-056dd67ef9cd.png)

### MEMBUAT HALAMAN LOGIN PADA ANGULAR

1.Membuka file app.module.ts kemudian import material design yang dibutuhkan dan import component yang sudah dibuat login, home, tambah-buku, rinci-buku, dan konfirmasi.

![2](https://user-images.githubusercontent.com/62318055/88699541-b34d1f00-d131-11ea-984d-0717318224e5.png)

Kemudian tambahkan pada bagian routerModule isikan path yang dituju yaitu login dan home lalu tambhkan entryComponent file yang dibuat untuk tampilan home yaitu tambah buku, detail, konfirmasi.

![3](https://user-images.githubusercontent.com/62318055/88699546-b5af7900-d131-11ea-98cc-558ef353a6f7.png)


![4](https://user-images.githubusercontent.com/62318055/88699552-b6480f80-d131-11ea-9206-67cec9aaaacf.png)

2.Membuat tampilan halaman login dengan membuka file aplikasi home.component.html dan isikan kode seperti dibawah ini. Function [(Ngmodel)] digunakan untuk mengambil data dari field di form. Function routerlink pada button login digunakan untuk mengarahkan ke halaman lain yaitu ke halaman home sehingga saat klik login dengan username dan password yang benar akan menuju halaman home. Validasi username dan passwor tersbut pada function (click)=”masuk(data) yang disetting pada file login.component.ts.

![5](https://user-images.githubusercontent.com/62318055/88699556-b7793c80-d131-11ea-9808-b4c8cba99d8a.png)

3.Kemudian buka file login.component.ts, isikan kode seperti dibawah ini. Setting validasi username dan password jika username dan password yang dimasukkan sesuai dengan data ini maka akan menuju halaman home dan apalabila salah akan mendapat pesan alert sehingga akan berada dihalaman login.


![6](https://user-images.githubusercontent.com/62318055/88699560-b811d300-d131-11ea-9c49-cd20924b47a7.png)

4.Selanjutnya, mengatur style tampilan pada login.component.css. Sesuaikan dengan kode dibawah ini.

![7](https://user-images.githubusercontent.com/62318055/88699566-b9430000-d131-11ea-9798-d06ee04f9798.png)


### MENGATUR ROUTING

1.Mengatur routing untuk semua halaman, untuk halaman utama adalah app.comonent.ts maka membuat tampilannya dengan kode dibawah ini yang berisi tampilan untuk masuk ke halaman login terlebih dahulu.

App.component.html

![8](https://user-images.githubusercontent.com/62318055/88699570-b9db9680-d131-11ea-8a9f-119ec2a16c7e.png)

Hasilnya

![utama](https://user-images.githubusercontent.com/62318055/88702690-dc6fae80-d135-11ea-9568-816b0a43abde.PNG)

2.Kemudian setting file app-routing.module.ts yang digunakan untuk mengatur halaman, untuk aplikasi ini isikan bagian path dan component sesuai dengan halaman yang akan dituju. Halaman yang dituju ini adalah login dan home. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman login.component.html akan ditampilkan didalam <router-outlet> yang berada didalam app.component.ts

![9](https://user-images.githubusercontent.com/62318055/88699572-ba742d00-d131-11ea-97e5-3a107b6d2c75.png)

Tampilan apabila halaman utama tombol login diklik maka akan diredirect ke halaman login yang berisi username dan password.

![login](https://user-images.githubusercontent.com/62318055/88702676-d8dc2780-d135-11ea-969a-ec409a21807a.PNG)

Apabila data yang diisi sesuai dengan function yang telah dibuat yaitu
Username = ina@is.uad.ac.id
Password = inanur123
Maka akan diredirect kehalaman login, tetapi apabali salah akan muncul alert seperti dibawah ini sehingga akan tetap dihalaman login.

![alert](https://user-images.githubusercontent.com/62318055/88702698-ded20880-d135-11ea-9218-eac7c642cc22.PNG)

### MEMBUAT CRUD APLIKASI TEMPAT-BUKU SEBAGAI HALAMAN HOME

1.Membuat kode pada file home.component.html seperti dibawah ini.

![11](https://user-images.githubusercontent.com/62318055/88699575-bb0cc380-d131-11ea-8beb-a45d932d46ff.png)

Function {{item.judul}}, {{item.penulis}},{{item.penerbit}} akan menampilkan variabel tersebut yang diperoleh dari list item. Nama atribut pada objek item merupakan nama atribut yang ada pada database.
 
Kode *ngFor="let item of dataBuku" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataBuku yang merupakan hasil dari pembacaan data pada server. Apabila melakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

Kemudian function (click) pada button detail, edit, delete ketika button diklik maka akan muncul tampilan dari detail, edit, dan delete tesebut, perintah tersebut berada di file login.component.ts.

2.Kemudian, membuat tampilan css pada home.component.css

![12](https://user-images.githubusercontent.com/62318055/88699580-bc3df080-d131-11ea-9f92-ab712d324905.png)

3.Kemudian setting home.component.ts. Import file tambah-buku, rinci-buku, konfirmasi, dan juga api service.

![13](https://user-images.githubusercontent.com/62318055/88699582-bcd68700-d131-11ea-90d3-69c6bf7fe1c3.png)

![14](https://user-images.githubusercontent.com/62318055/88699590-be07b400-d131-11ea-87bb-4da8cbb00c11.png)

### MENGATUR TAMBAH-BUKU PADA APLIKASI ANGULAR

1.Melakukan setting pada file tambah-buku.component.ts

![15](https://user-images.githubusercontent.com/62318055/88699592-bea04a80-d131-11ea-9196-d22bd41a5587.png)

ada function simpan () digunakan untuk menyimpan data apablia melalukan penambahan buku dan data tersebut juga akan masuk kedatabase. Function simpan() tersebut beradapada tambah-buku.component.ts

![16](https://user-images.githubusercontent.com/62318055/88699598-bfd17780-d131-11ea-9078-3b57c039a17b.png)

Hasilnya.

![tambah1](https://user-images.githubusercontent.com/62318055/88702682-daa5eb00-d135-11ea-90f5-8c3aad557f4b.PNG)

![tambah2](https://user-images.githubusercontent.com/62318055/88702684-db3e8180-d135-11ea-92de-dc7c2372b01b.PNG)

Ketika di klik tambah alamat maka tampilannya seperti dibawah ini kemudian isikan datanya lalu klik simpan. Maka data yang di tambah akan muncul ditampilan.

![tambah3](https://user-images.githubusercontent.com/62318055/88702688-dbd71800-d135-11ea-8506-67f9c784e4ba.PNG)

### MEMPERBAHARUI DATA

function dari [click]="edit.buku{item}", ketika klik edit maka akan muncul tampilan yang sama dengan tampilan tambah data setelah data diperbaharui kemudian klik simpan. maka, data yang diperbaharui akan berubah sama dengan database di mysql apabila terdapat perintah edit maka data akan ikut berubah.


![home](https://user-images.githubusercontent.com/62318055/88702674-d8439100-d135-11ea-9e9a-6cabff16f07c.PNG)

![edit](https://user-images.githubusercontent.com/62318055/88702662-d4b00a00-d135-11ea-8739-47e45a58dc68.PNG)

![edit2](https://user-images.githubusercontent.com/62318055/88702664-d548a080-d135-11ea-918e-8881b307ee27.PNG)

![edit3](https://user-images.githubusercontent.com/62318055/88702667-d679cd80-d135-11ea-82dd-c83adea0be83.PNG)


### MEMBUAT CRUD APLIKASI RINCI-BUKU  SEBAGAI HALAMAN HOME

1.Membuat tampilan pada file rinci.buku.component.html.

![17](https://user-images.githubusercontent.com/62318055/88699601-c06a0e00-d131-11ea-82da-ee5c2b23e7a1.png)

2.Mengupdate tampilan rinci.buku.component.ts

![19](https://user-images.githubusercontent.com/62318055/88699603-c102a480-d131-11ea-8728-4702ba7be8a7.png)

hasilnya.

![home](https://user-images.githubusercontent.com/62318055/88702674-d8439100-d135-11ea-9e9a-6cabff16f07c.PNG)

![detail](https://user-images.githubusercontent.com/62318055/88702656-d24db000-d135-11ea-835b-07852989cc34.PNG)

### MEMBUAT CRUD APLIKASI DELETE SEBAGAI HALAMAN HOME

1.Membuat tampilan pada file konfirmasi.component.html. Pada saat klik button Hapus akan muncul alert terlebih dahulu yaitu mengkonfirmasi apakah yakin akan menghapus data apabila klik ok maka data akan kehapus.

![20](https://user-images.githubusercontent.com/62318055/88699607-c19b3b00-d131-11ea-9e88-7de00d5a399c.png)

2.Kemudian membuat function konfirmasi penghapusan pada file konfrimasi.compoennt.ts.

![21](https://user-images.githubusercontent.com/62318055/88699609-c2cc6800-d131-11ea-91c4-45ea49437347.png)

hasilnya.
ketika klik hapus akan ada alert "apakah anda yakin akan menghapusnya !" maka jika dipilih "ya, hapus" data yang dipilih untuk dihapus akan terhapus.ini adalah function dari konfirmasihapus() pada file konfirmasi.conponent.ts.

![home](https://user-images.githubusercontent.com/62318055/88702674-d8439100-d135-11ea-9e9a-6cabff16f07c.PNG)

![hapus](https://user-images.githubusercontent.com/62318055/88702669-d7126400-d135-11ea-9c17-8aa026881d96.PNG)

![hapus1](https://user-images.githubusercontent.com/62318055/88702672-d7aafa80-d135-11ea-9459-c0f853e4cbb2.PNG)

### MEMBUAT API MENGGUNAKAN ANGULAR DAN CODEIGNITER

1.Memasang httpclient pada appp.module.ts

2.Setelah itu, menambahkan kodingan function pada api.service.ts yang digunakan untuk menambahkan data baru, membaca data, melakukan edit data, menghapus, dan menyimpan.

![22](https://user-images.githubusercontent.com/62318055/88699610-c364fe80-d131-11ea-8185-1ea2ebe5d1d1.png)

3.Membuat database di mysql atau php.

![5](https://user-images.githubusercontent.com/62318055/88702691-dd084500-d135-11ea-9470-9465c3145a5b.PNG)

![6](https://user-images.githubusercontent.com/62318055/88702695-dda0db80-d135-11ea-897e-45d688101db0.PNG)

4.Setelah itu, menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![7](https://user-images.githubusercontent.com/62318055/88702697-de397200-d135-11ea-9d58-f2d5de0d3723.PNG)

5. Selanjutnya, membuka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![23](https://user-images.githubusercontent.com/62318055/88699667-d24bb100-d131-11ea-9d67-7816cf4327dd.png)

Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/ci/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE. Lalu, samakan nama tabel di database yang telah dibuat yaitu tabel buku.


![ok](https://user-images.githubusercontent.com/62318055/88702678-d974be00-d135-11ea-8467-cd415c78f1d3.PNG)
![sql](https://user-images.githubusercontent.com/62318055/88702680-d974be00-d135-11ea-89b5-523fbbcc1c49.PNG)





