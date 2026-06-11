# Penjelasan Diagram Sistem Manajemen Proyek Game Indie

Sistem Manajemen Proyek Game Indie adalah sistem berbasis web yang digunakan untuk membantu tim game kecil dalam mengelola proyek, task, asset, bug, dan laporan progress. Sistem ini melibatkan beberapa aktor, yaitu Admin, Project Lead, Developer, Artist, dan QA Tester.

## 1. DFD Level 0

DFD Level 0 menggambarkan aliran data utama antara pengguna, sistem, dan database.

Pada diagram ini, semua proses masih digambarkan secara umum dalam satu sistem besar, yaitu **Sistem Manajemen Proyek Game Indie**. Setiap aktor mengirimkan data ke sistem sesuai perannya.

Admin mengirim data akun user dan menerima informasi akun user. Project Lead mengirim data proyek, task, dan laporan, lalu menerima progress proyek. Developer mengirim update task dan status bug, lalu menerima daftar task dan bug. Artist mengunggah asset game dan menerima status asset. QA Tester mengirim laporan bug dan menerima status perbaikan bug.

Semua data tersebut disimpan ke dalam database sistem, seperti data user, proyek, task, asset, bug, dan laporan.

## 2. DFD Level 1

DFD Level 1 menjelaskan proses sistem secara lebih detail dibandingkan DFD Level 0.

Pada diagram ini, sistem dibagi menjadi beberapa proses utama, yaitu Kelola User, Kelola Proyek, Kelola Task, Kelola Asset, Kelola Bug, dan Kelola Laporan Progress.

Admin mengelola data user yang kemudian disimpan ke Data User. Project Lead mengelola data proyek dan task. Developer dan Artist dapat menerima task serta mengubah status task. Artist juga dapat mengunggah asset game. QA Tester membuat laporan bug, lalu Developer memperbaiki bug tersebut.

Project Lead dapat meminta laporan progress. Sistem akan mengambil data dari proyek, task, dan bug untuk menghasilkan laporan progress proyek.

## 3. ERD

ERD digunakan untuk menggambarkan struktur database pada sistem.

Database sistem memiliki beberapa tabel utama, yaitu `users`, `projects`, `tasks`, `assets`, `bugs`, dan `reports`.

Tabel `users` menyimpan data pengguna seperti nama, email, password, role, dan status. Tabel `projects` menyimpan data proyek game. Tabel `tasks` menyimpan pekerjaan yang diberikan kepada anggota tim. Tabel `assets` menyimpan data asset game yang diunggah oleh artist. Tabel `bugs` menyimpan laporan bug dari QA Tester. Tabel `reports` menyimpan laporan progress proyek.

Relasi utama pada ERD ini adalah satu user dapat membuat banyak proyek, satu proyek dapat memiliki banyak task, asset, bug, dan laporan. Selain itu, user juga dapat ditugaskan ke task, mengunggah asset, menangani bug, dan membuat laporan.

## 4. Activity Diagram Pengelolaan Task

Activity diagram ini menjelaskan alur pengelolaan task dari Project Lead ke Developer.

Alur dimulai dari Project Lead yang login ke sistem, membuka halaman proyek, membuat task baru, mengisi detail task, menentukan developer yang bertugas, lalu menyimpan task.

Setelah itu, sistem melakukan validasi data task. Jika data lengkap, sistem akan menyimpan task dan mengirim notifikasi ke Developer. Jika data belum lengkap, sistem menampilkan pesan kesalahan.

Developer kemudian menerima task, membuka detail task, mengerjakan task, lalu mengubah status menjadi In Progress dan Done. Sistem menyimpan perubahan status dan memperbarui progress proyek.

Project Lead akan melihat hasil task. Jika task sudah sesuai, maka task disetujui. Jika belum sesuai, task dikembalikan untuk revisi sampai Developer memperbaikinya.

## 5. Activity Diagram Pelaporan Bug

Activity diagram ini menjelaskan alur pelaporan bug dari QA Tester ke Developer.

Alur dimulai dari QA Tester yang login, membuka proyek game, lalu melakukan pengujian. Jika ditemukan bug, QA Tester membuat laporan bug, mengisi detail bug, menentukan tingkat severity, lalu menyimpan bug.

Sistem kemudian memvalidasi data bug. Jika data lengkap, sistem menyimpan laporan bug dengan status Open dan mengirim notifikasi ke Developer. Jika data belum lengkap, sistem menampilkan pesan kesalahan.

Developer menerima bug, membuka detail bug, mengubah status menjadi In Progress, memperbaiki bug, lalu mengubah status menjadi Fixed.

Setelah itu, QA Tester melakukan retest. Jika bug sudah hilang, status bug diubah menjadi Closed. Jika bug masih muncul, status diubah menjadi Reopened dan Developer harus memperbaikinya kembali.

## 6. Class Diagram

Class diagram menggambarkan struktur class yang digunakan dalam sistem.

Class utama dalam sistem ini terdiri dari `User`, `Project`, `Task`, `Asset`, `Bug`, dan `Report`.

Class `User` digunakan untuk menyimpan data pengguna dan proses login/logout. Class `Project` digunakan untuk mengelola proyek game. Class `Task` digunakan untuk mengelola pekerjaan tim. Class `Asset` digunakan untuk menyimpan asset game. Class `Bug` digunakan untuk mencatat dan memperbaiki bug. Class `Report` digunakan untuk membuat laporan progress.

Relasi pada class diagram menunjukkan bahwa satu Project dapat memiliki banyak Task, Asset, Bug, dan Report. Satu User juga dapat membuat proyek, menerima task, mengunggah asset, menangani bug, dan membuat laporan.

## 7. Object Diagram

Object diagram menunjukkan contoh data nyata dari class diagram.

Pada diagram ini terdapat contoh objek seperti `user1`, `user2`, `user3`, `project1`, `task1`, `asset1`, `bug1`, dan `report1`.

Contohnya, `user1` bernama Randi memiliki role Project Lead dan membuat proyek bernama Pixel Adventure. `user2` bernama Budi berperan sebagai Developer yang mengerjakan task membuat sistem movement dan memperbaiki bug player tembus lantai. `user3` bernama Sinta berperan sebagai Artist yang mengunggah asset Main Character Sprite.

Diagram ini membantu memperjelas bagaimana data asli akan terlihat ketika sistem digunakan.

## 8. Sequence Diagram Pengelolaan Task

Sequence diagram pengelolaan task menjelaskan urutan interaksi ketika Project Lead membuat task baru.

Alur dimulai dari Project Lead yang login melalui dashboard. Dashboard mengirim data login ke Task Controller untuk divalidasi. Controller mengecek email dan password ke database. Jika data valid, dashboard ditampilkan.

Setelah itu, Project Lead memilih proyek, lalu sistem mengambil data proyek dari database. Project Lead kemudian membuat task baru. Data task dikirim ke controller dan disimpan ke database. Setelah task berhasil disimpan, sistem mengirim notifikasi task baru kepada Developer.

## 9. Sequence Diagram Pelaporan Bug

Sequence diagram pelaporan bug menjelaskan urutan interaksi ketika QA Tester melaporkan bug.

QA Tester login melalui dashboard, lalu sistem melakukan validasi akun ke database. Setelah akun valid, QA Tester menginput laporan bug. Data bug dikirim ke Bug Controller dan disimpan ke database.

Setelah bug berhasil disimpan, sistem mengirim notifikasi bug baru kepada Developer. Developer kemudian mengubah status bug menjadi In Progress saat mulai memperbaiki bug. Setelah bug selesai diperbaiki, status diubah menjadi Fixed.

QA Tester melakukan retest. Jika bug sudah selesai, status bug diubah menjadi Closed. Jika bug masih error, status bug diubah menjadi Reopened agar Developer memperbaikinya lagi.

## 10. Use Case Diagram

Use Case Diagram menggambarkan fitur yang dapat dilakukan oleh setiap aktor dalam sistem.

Aktor dalam sistem terdiri dari Admin, Project Lead, Developer, Artist, dan QA Tester.

Admin dapat login dan mengelola akun user. Project Lead dapat login, mengelola proyek game, mengelola task, melakukan assign task, melihat progress proyek, dan membuat laporan progress. Developer dapat login, update status task, dan memperbaiki bug. Artist dapat login, update status task, dan mengunggah asset game. QA Tester dapat login, melaporkan bug, dan melakukan retest bug.

Use case ini menunjukkan bahwa setiap aktor memiliki hak akses dan tugas masing-masing sesuai perannya dalam pengembangan game indie.

## Kesimpulan

Berdasarkan diagram yang dibuat, Sistem Manajemen Proyek Game Indie memiliki alur yang cukup jelas dan sederhana. Sistem ini berfokus pada pengelolaan proyek, pembagian task, upload asset, pelaporan bug, dan laporan progress. Dengan sistem ini, tim game indie dapat bekerja lebih teratur karena setiap pekerjaan, asset, dan bug tercatat di dalam satu sistem.
