## Activity Diagram Sistem Manajemen Studio Game

Activity Diagram ini menggambarkan alur kerja dalam sistem manajemen studio game, mulai dari proses login hingga pelaporan progres proyek.

Proses diawali ketika pengguna melakukan login ke dalam sistem. Sistem akan melakukan validasi data login. Jika login gagal, sistem menampilkan pesan kesalahan dan proses berakhir. Jika login berhasil, pengguna akan masuk ke dashboard.

Setelah berhasil masuk, Project Lead membuat proyek game yang akan dikerjakan. Selanjutnya Project Lead membuat daftar task dan membagikannya kepada anggota tim sesuai dengan peran masing-masing.

Setiap anggota tim kemudian menjalankan tugasnya. Developer bertanggung jawab mengerjakan fitur game, Artist membuat serta mengunggah aset yang dibutuhkan, sedangkan QA Tester melakukan pengujian terhadap hasil pekerjaan yang telah dibuat.

Setelah pekerjaan dilakukan, anggota tim memperbarui status task pada sistem. QA Tester kemudian melakukan pengecekan untuk menentukan apakah masih terdapat bug pada hasil pekerjaan tersebut.

Apabila ditemukan bug, QA Tester membuat laporan bug yang kemudian diteruskan kepada Developer untuk diperbaiki. Setelah perbaikan selesai, QA Tester melakukan pengujian ulang untuk memastikan bug telah berhasil diselesaikan.

Jika tidak ditemukan bug, atau bug yang ditemukan telah berhasil diperbaiki, sistem akan memeriksa apakah task sudah selesai. Jika task telah selesai, status task diubah menjadi **Done**. Jika belum selesai, status task tetap **In Progress** dan pekerjaan dapat dilanjutkan kembali.

Pada tahap akhir, Project Lead dapat melihat perkembangan proyek berdasarkan status task yang tersedia dalam sistem. Data tersebut kemudian digunakan untuk membuat laporan progres proyek sebagai bahan pemantauan dan evaluasi perkembangan proyek game.
