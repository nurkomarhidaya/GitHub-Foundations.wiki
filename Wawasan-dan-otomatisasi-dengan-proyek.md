Sekarang mari kita bicara tentang bagaimana Projects dapat memberi Anda wawasan dan cara membuat hidup sedikit lebih mudah dengan otomatisasi.

## Wawasan dengan Proyek

Di bagian ini, Anda mempelajari tentang:

* Wawasan dan bagaimana mereka dapat berguna.
* Grafik saat ini dan grafik historis.
* Membuat dan menyesuaikan bagan.

## Wawasan dan bagaimana mereka dapat berguna
Insights dengan Projects memungkinkan Anda untuk melihat, membuat, dan menyesuaikan bagan yang menggunakan item yang ditambahkan ke Project Anda sebagai data sumber. Saat Anda membuat bagan, Anda mengatur filter, jenis bagan, dan informasi yang ditampilkan. Bagan tersedia untuk siapa saja yang dapat melihat Proyek. Anda dapat membuat dua jenis bagan: bagan saat ini dan bagan historis. Mari selami perbedaan antara keduanya.

## Grafik saat ini
Anda dapat membuat bagan saat ini untuk memvisualisasikan item Proyek Anda. Misalnya, Anda dapat membuat bagan untuk memperlihatkan jumlah item yang ditetapkan untuk setiap individu, atau jumlah masalah yang ditetapkan untuk setiap iterasi yang akan datang.

Anda dapat menggunakan filter untuk memanipulasi data yang digunakan untuk membuat bagan Anda. Misalnya, Anda dapat membuat bagan yang menunjukkan berapa banyak pekerjaan yang akan datang yang Anda miliki, tetapi membatasi hasil tersebut pada label atau penerima tugas tertentu.

![image](https://github.com/user-attachments/assets/115f24ff-d1f1-4e1a-bc92-29cc276eafee)

## Grafik historis

Bagan historis tersedia dengan GitHub Team dan GitHub Enterprise Cloud untuk organisasi. Bagan historis adalah bagan berbasis waktu yang memungkinkan Anda melihat tren dan kemajuan Proyek Anda. Anda dapat melihat jumlah item dari waktu ke waktu yang dikelompokkan berdasarkan status dan bidang lainnya. Bagan Burn up default menunjukkan status item dari waktu ke waktu, memungkinkan Anda untuk memvisualisasikan kemajuan dan melihat pola.

![image](https://github.com/user-attachments/assets/f9546326-87cd-4791-b1ed-938e0ed66901)

## Membuat dan menyesuaikan bagan
Ikuti langkah-langkah berikut untuk membuat bagan baru:

1. Arahkan ke Proyek Anda.
2. Di kanan atas, pilih tombol grafik garis. Saat Anda mengarahkan kursor ke tombol, label Insight muncul.
3. Di menu di sebelah kiri, pilih Bagan baru.
4. Filter menurut kata kunci atau bidang untuk mengubah data yang digunakan untuk membuat bagan.
5. Di sebelah kanan kotak teks filter, pilih Simpan.

Sekarang setelah Anda membuat bagan baru, mari sesuaikan bagan baru Anda agar sesuai dengan kebutuhan Anda.

1. Di menu di sebelah kiri, pilih bagan yang ingin Anda konfigurasikan.
2. Di sisi kanan halaman, pilih Konfigurasikan, dan panel terbuka.
3. Pilih menu pilihan Tata Letak untuk mengubah jenis bagan yang ingin Anda gunakan.
4. Pilih dropdown sumbu X dan pilih bidang yang ingin Anda gunakan.
5. Secara opsional, pilih Kelompokkan menurut untuk mengelompokkan item pada sumbu X Anda. Pilih bidang yang ingin Anda gunakan atau Tidak Ada untuk menonaktifkan pengelompokan.

## Otomatisasi dengan Proyek
Biarkan GitHub melakukan beberapa pekerjaan untuk Anda dengan mengotomatiskan Proyek Anda. Ada tiga cara berbeda yang dapat Anda lakukan:

* Alur kerja otomatis bawaan
* GraphQL API
* GitHub Actions dengan alur kerja

Cara termudah untuk mengotomatiskan Project Anda adalah alur kerja bawaan. GraphQL dan Tindakan memberikan kontrol lebih besar atas penyesuaian otomatisasi. Di bagian berikut, Anda mempelajari cara memanfaatkan otomatisasi bawaan Project dan secara singkat membahas otomatisasi API GraphQL dan GitHub Actions.

## Mengonfigurasi alur kerja bawaan

Alur kerja bawaan membantu Anda tetap mengetahui semua pekerjaan Anda. Proyek Anda mengambil masalah atau permintaan pull yang baru dibuat dan secara otomatis memasukkannya ke dalam Proyek Anda dengan status Todo. Berikut cara mengaktifkan:

1. Di sudut kanan atas Proyek Anda, pilih menu tiga titik dan pilih Alur Kerja.
2. Di kolom kiri, di bawah Alur kerja default, pilih Item ditambahkan ke proyek.
![image](https://github.com/user-attachments/assets/beec2085-8837-48b9-bb46-8be0c9b22eef)

3. Pilih tombol Edit untuk membuat perubahan pada alur kerja.
4. Di bagian Saat item ditambahkan ke proyek, pastikan bahwa masalah dan permintaan pull dipilih.
5. Di bagian Atur Nilai, pilih Status:Todo.
6. Pilih Simpan dan aktifkan alur kerja.

## GitHub Actions dengan alur kerja

GitHub Actions memungkinkan penyesuaian paling banyak untuk otomatisasi Proyek Anda. Anda dapat menggunakan GitHub Actions untuk mengotomatiskan tugas manajemen proyek Anda dengan membuat alur kerja. Setiap alur kerja berisi serangkaian tugas yang dilakukan secara otomatis setiap kali alur kerja berjalan. Contoh alur kerja dipicu saat pembuatan masalah yang menambahkan label, meninggalkan komentar, dan memindahkan masalah ke papan proyek.

Pembuatan masalah memicu alur kerja yang menambahkan label, meninggalkan komentar, dan memindahkan masalah ke papan proyek.

Pelajari selengkapnya tentang mengotomatiskan alur kerja untuk Proyek Anda di artikel Mengotomatiskan Proyek menggunakan Tindakan di akhir modul ini.

## GraphQL API

Jika Anda menggunakan GraphQL di GitHub, Anda dapat menggunakan API untuk membantu mengotomatiskan Proyek Anda. Untuk informasi selengkapnya tentang menggunakan API GraphQL, lihat artikel, Menggunakan API untuk Mengelola Proyek di akhir modul ini.








