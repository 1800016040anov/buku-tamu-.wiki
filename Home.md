# Praktikum membuat buku alamat
untuk membuat sebuah alamat pada praktikum kali ini dibutuhkan beberapa tools diantaranya 
1. angular <br>
2. node.js<br>
3. npm<br>
4. text editor<br>
5. xampp<br>
6. mysql<br>
7. cmd bagi penganut os windows <br>
## langkah langkah praktikum 
1. kita akan memulai praktikum dengan membuat project baru dengan pering ng new nama project <br>
terdapat beberapa kali percobaan dan berakhir dengan erorr pada perintah ini karena kesalah nama project dengan syarat  tidak bisa menggunakan  spasi  dan hanya menggunakan alphanumeric charater dashes <br>
https://user-images.githubusercontent.com/62321882/79083749-4ec0ac80-7d5a-11ea-856e-6ac0f58bcda1.png <br>
note : pict diambil dari reka ulang pembuatan karena pada saat buat yang asli penulis tidak melakukan screenshoot <br>
2. setelah membuat repository baru kita akan mendownload template melalui cmd dengan perintah ng add angular/material<br>
setelah perintah ini dijalankan maka terdapat beberapa pilihan template  warna yang bisa dipilih mulai dari purple hingga pink. <br>
3. kemudian setelah repository downloaded maka tahap selanjutnya adalah import template ke module ts pada project yang dibuat tadi. <br>
https://user-images.githubusercontent.com/62321882/79084118-45d0da80-7d5c-11ea-9f3a-7ba0da0cc184.png <br>
    ## berikutnya kita akan membuat UI design dengan komponent-komponent tadi <br>
yang pertama adalah membuat fitur tambah alamat yang nanti apabila diklik maka  sistem akan membuka dialog yang berisi formulir data <br>
yang kedua, setiap alamat akan berisis fitur detaile, edit , delete, pada fitur detail akan menampilkan detail dialog, dan edit akan menampilkan dialog edit, serta hapus kan menampilkan dialog konfirmasi untuk penghapusan <br>
<br>
point pertama kita akan membuat fitur tambah alamat <br>
point tambah alamat akan  di bentuk pada tool bar , dengan memanfaatkan template yang sudah di add tadi, pertama menambahkan atribut spacer pada app component.css<br>
setelah itu meng-import module toolbar dan button module pada app.module.ts <br>
dan menambahkan tampilan pada component html hingga terbentuklah toolbar seperti dibawah ini. <br>
https://user-images.githubusercontent.com/62321882/79116118-d38ae500-7db1-11ea-97f6-6465c6cc0822.png <br>
berikutnya adalah membuat card pada alamat sebagai salah satu output apabila tambah alamat di simpan. langkah langkahnya tidak jauh berbeda dengan tambah alamat tadi hanya tinggal meng-import card ,icon ,dan list , kemudian membuat tampilan di htaml serta style padding pada css sehingga hasilnya sebagai berikut.
https://user-images.githubusercontent.com/62321882/79116644-3d57be80-7db3-11ea-9ef5-53ae0ba56860.png<br>
note! :untuk pada percobaan awal karena belum di rasuki oleh database, sebenernya format card di isi secara manual pada component html, sebagai contoh gitu <br>
langkah yang sama untuk pembuatan list menu , pertama import module nya di app.module.ts setelah itu tambahkan component list seperti detail,edit, hapus <br>
https://user-images.githubusercontent.com/62321882/79116940-f0c0b300-7db3-11ea-8e73-06fec74d05cf.png <br>
the next step adalah kita akan membuat  dialog tambah alamat <br> 
seperti biasanya untuk dialaog ini pada app.component.html kita bisa import modul dialog,form dan input.<br>
tambahkan component tambah alamat dengan membunuh sementara server angular dengan control c kemudian menuliskan perintah ng generate component tambah alamat <br>
setelah itu agar kedua component bersatu import tambah alamat component ke app.component ts janagan lupa di masukkan entry, ng modul dan deklarasinnya.<br>
setelah itu membuat design untuk menambahkan dialog formulir pada tambah alamat component html 
dan tidak lupa menambahkan import mat dialog pada app.compponent.ts serta menambahkan fungsi untuk untuk menampilkan dialog tersebut<br> 
dan pada button tambah alamat tambahkan click(nama fungsinya ) agar dialog bisa terpanggil pada button<br>
sehingga hasilnya seperti berikut <br> 
https://user-images.githubusercontent.com/62321882/79118511-5020c200-7db8-11ea-9a19-8fccfc38498e.png<br>
berikutnya adalah membuat isian list pada menu yang sudah kita buat pada card <br>
yang pertama adalah membuat isian detail 
<br>
dengan algoritma yang sama dengan apa yang telah di buat pada button tambah alamat tadi. pertama kita bisa memulai dengan ng generate component detail , setelah itu menambahkan html pada component detail. html lalu menyatukan dengan meng-import component tadi pada app.component.html, serta menambahkan fungsi. begitu juga dengan menu hapus algoritma yang sama dengan fungsi yang hampir sama tentunya hanya saja pada component hapus.ts kita perlu juga menambahkan nya fungsi. hingga hasilnya seperti dibawah : <br> 
untuk detail : <br> 
https://user-images.githubusercontent.com/62321882/79121182-e7891380-7dbe-11ea-9e22-44b8c11d9154.png <br>
dan untuk hapus : <br>
https://user-images.githubusercontent.com/62321882/79121298-2b7c1880-7dbf-11ea-8b05-ad426f11deeb.png <br>
selanjutnya untuk komponent edit ini sudah masuk kaitannya dengan database, kita akan membauat sebuah database <br>
asusmsikan bahwa setiap tools telah tersedia karena sudah dipakai pada semester kemarin. langkah pertama adalah kita akan mendowload sebbuah repository dari github , kemudian taruh pada htdoc pada xampp saudara saudara. setelah semuanya terjadi maka  kita akan membuat silaturrahmi hubungan http angular dengan cara meng-import http client module pada app.module.ts<br> kemudian membuat apiservice.ts dengan perintah ng g service api dan import inject dan http clien serta buat fungsi untuk mengambil data pada export class <br> 
setelah itu buka console pada browser lalu preview status apabila ok berarti sudah berjalan dengan baik. setelah itu membuat database serta kolom pada my sql <br>
https://user-images.githubusercontent.com/62321882/79122487-f4f3cd00-7dc1-11ea-93a1-04b6a471fe95.png<br>
note: kesalahan eror yang terjadi spengalaman saya adalah awalnya saya mebuat pada phpmyadmin dan luput unutk mebuat primary key sehingga hasilnya apabila 1 id dihapus maka semuanya ikut kehapus karena id semua data sama. kemudia saya mencoba untuk auto increment pada phpmyadmin namun terkendala eror yang sampai saat ini saya tidak tahu maksud erornya seperti apa, lalu saya mencoba membuat table melalui mysql serta menggatur perimary key dan auto increment pada id , dan ternyata work. <br>
kemudian berikutnya kita akan mengatur pada api--rest nya  <br>
Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeignite setelah itu kita akan menampilkan data pada aplikasi angular. dengan cara update api service dan app.component sesuai dengan yang dijelaskan di modul. <br>
selanjutnya meng-update fungsi fungsi tadi agar dapat trhubung dengan database<br>
pertama buka api service dan sesuaikan dengan fungsi yang terdapat pada app.component.ts tidak lupa juga update fungsi lain dan sesuikan dengan modul praktikum  dan tidak lupa pula menambahkan click pada ketiga menulis tadi agar bisa di klik.
dan jadilah seperti dibawah ini : <br>
https://user-images.githubusercontent.com/62321882/79123751-05f20d80-7dc5-11ea-9e72-f9634fd0e48a.png






