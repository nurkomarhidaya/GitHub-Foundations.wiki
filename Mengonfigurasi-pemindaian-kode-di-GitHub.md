Modul ini memperkenalkan Anda pada pemindaian kode dan fitur-fiturnya. Anda akan mempelajari cara menerapkan pemindaian kode menggunakan CodeQL, alat pihak ketiga, dan GitHub Actions.

# Tujuan pembelajaran

* Menjelaskan pemindaian kode.
* Buat daftar langkah-langkah untuk mengaktifkan pemindaian kode di repositori.
* Buat daftar langkah-langkah untuk mengaktifkan pemindaian kode dengan analisis pihak ketiga.
* Bandingkan cara mengimplementasikan analisis CodeQL dalam alur kerja GitHub Actions versus alat integrasi berkelanjutan (CI) pihak ketiga.
* Jelaskan cara mengonfigurasi pemindaian kode pada repositori menggunakan peristiwa pemicu.
* Bandingkan frekuensi alur kerja pemindaian kode (terjadwal vs dipicu oleh peristiwa).

# Perkenalan

Bayangkan Anda adalah administrator GitHub untuk sebuah proyek dan Anda ingin memastikan bahwa kode tersebut tidak menyertakan kerentanan atau kesalahan keamanan apa pun. Ini bisa sangat memakan waktu untuk memeriksa basis kode Anda secara manual, terutama jika besar. Perusahaan Anda baru saja membeli lisensi GitHub Advanced Security yang membantu menghemat waktu dan tenaga dengan memungkinkan Anda menggunakan pemindaian kode. Dengan pemindaian kode, Anda menerima peringatan yang menunjukkan kode bermasalah, kemudian Anda dapat dengan cepat menemukan area yang bermasalah dan membuat perubahan yang diperlukan. Untuk mengaktifkan pemindaian kode, Anda perlu mengetahui alat apa yang tersedia dan apa fiturnya. Anda juga perlu memahami seberapa sering melakukan pemindaian kode dan jenis peristiwa yang dapat Anda gunakan untuk memicu pemindaian.

Modul ini memperkenalkan Anda pada pemindaian kode dan fitur-fiturnya. Anda akan mempelajari cara menerapkan pemindaian kode menggunakan CodeQL, alat pihak ketiga, dan GitHub Actions. Anda juga akan mempelajari berbagai cara mengonfigurasi pemindaian kode untuk mengoptimalkan pengalaman Anda.

# Prasyarat
* Akun GitHub
* Keakraban dengan mengelola pengaturan administratif GitHub
* Pengetahuan dasar tentang GitHub Actions


# Apa itu pemindaian kode?

Pemindaian kode menggunakan CodeQL untuk menganalisis kode di repositori GitHub untuk menemukan kerentanan keamanan dan kesalahan pengkodean. Pemindaian kode tersedia untuk semua repositori publik, dan untuk repositori privat yang dimiliki oleh organisasi tempat GitHub Advanced Security diaktifkan. Jika pemindaian kode menemukan potensi kerentanan atau kesalahan dalam kode Anda, GitHub menampilkan pemberitahuan di tab Keamanan repositori. Setelah Anda memperbaiki kode yang memicu pemberitahuan, GitHub menutup pemberitahuan.

Anda dapat menggunakan pemindaian kode untuk menemukan, memilah, dan memprioritaskan perbaikan untuk masalah yang ada dalam kode Anda. Pemindaian kode juga mencegah pengembang memperkenalkan masalah baru. Anda dapat menjadwalkan pemindaian untuk hari dan waktu tertentu, atau memicu pemindaian ketika peristiwa tertentu terjadi di repositori, seperti push.

Dalam unit ini, Anda akan mempelajari tentang CodeQL, tiga opsi untuk menyiapkan pemindaian kode, dan cara menambahkan alur kerja CodeQL ke repositori Anda.

# Tentang pemindaian kode dengan CodeQL

CodeQL adalah mesin analisis kode yang dikembangkan GitHub untuk mengotomatiskan pemeriksaan keamanan. Anda dapat menganalisis kode Anda menggunakan CodeQL dan menampilkan hasilnya sebagai pemberitahuan pemindaian kode. Ada tiga cara utama untuk menyiapkan analisis CodeQL untuk pemindaian kode:

* Gunakan penyiapan default untuk mengonfigurasi analisis CodeQL dengan cepat untuk pemindaian kode di repositori Anda. Penyiapan default menangani pemilihan bahasa yang akan dianalisis, rangkaian kueri yang akan dijalankan, dan peristiwa yang memicu pemindaian dengan opsi untuk mengonfigurasi bahasa dan rangkaian kueri secara manual. Opsi penyiapan ini menjalankan pemindaian kode sebagai Tindakan GitHub.
* Gunakan penyiapan lanjutan untuk menambahkan alur kerja CodeQL langsung ke repositori Anda. Menambahkan alur kerja CodeQL langsung ke repositori Anda menghasilkan file alur kerja yang dapat disesuaikan, yang menggunakan [github/codeql-action](https://github.com/github/codeql-action/) untuk menjalankan CodeQL CLI sebagai Tindakan GitHub.
* Jalankan CodeQL CLI langsung di sistem CI eksternal dan unggah hasilnya ke GitHub.

CodeQL memperlakukan kode seperti data, memungkinkan Anda menemukan potensi kerentanan dalam kode Anda dengan lebih percaya diri daripada penganalisis statis tradisional. Anda membuat database CodeQL untuk mewakili basis kode Anda, lalu menjalankan kueri CodeQL pada database tersebut untuk mengidentifikasi masalah dalam basis kode. Hasil kueri ditampilkan sebagai pemberitahuan pemindaian kode di GitHub saat Anda menggunakan CodeQL dengan pemindaian kode.

CodeQL mendukung bahasa yang dikompilasi dan ditafsirkan, dan dapat menemukan kerentanan dan kesalahan dalam kode yang ditulis dalam bahasa yang didukung berikut:
* C atau C++
* C#
* Pergi
* Java/Kotlin
* JavaScript/TypeScript
* Ular sawah
* Ruby
* Cepat

Bagian berikutnya menjelaskan cara menambahkan alur kerja CodeQL ke repositori Anda. Anda akan mempelajari cara menyiapkan CodeQL menggunakan alat eksternal di unit Aktifkan pemindaian kode dengan alat pihak ketiga.

# Aktifkan CodeQL di repositori Anda dengan Pengaturan Default

Jika Anda memiliki izin tulis ke repositori, Anda dapat menyiapkan atau mengonfigurasi pemindaian kode untuk repositori tersebut.
Ikuti langkah-langkah ini untuk menyiapkan pemindaian kode menggunakan alur kerja CodeQL GitHub Actions:

1. Di GitHub.com, navigasikan ke halaman utama repositori.
2. Di bawah nama repositori Anda, pilih Keamanan.

![image](https://github.com/user-attachments/assets/cd0667ad-5e21-4325-b554-ea2f2dc9925c)

3. Pilih Siapkan pemindaian kode. Jika opsi ini tidak tersedia, minta pemilik organisasi atau administrator repositori untuk mengaktifkan GitHub Advanced Security.

![image](https://github.com/user-attachments/assets/a7d08553-452f-49ad-902e-9e0377682f39)

4. Di menu menurun Siapkan, pilih Default.
5. Tinjau opsi default. Jika perlu, pilih tombol Edit di sudut kiri bawah jendela baru untuk menyesuaikan cara CodeQL berjalan.

   Pemicu dan adalah default untuk pemindaian kode yang masing-masing berguna untuk tujuan yang berbeda. Anda akan mempelajari lebih lanjut tentang pemicu ini di unit Konfigurasi Pemindaian Kode.on:pull_requeston:push

6. Pilih Aktifkan CodeQL setelah Anda siap mengaktifkan pemindaian kode.

Dalam alur kerja analisis CodeQL default, pemindaian kode dikonfigurasi untuk menganalisis kode Anda setiap kali Anda mendorong perubahan ke cabang yang dilindungi atau mengajukan permintaan pull terhadap cabang default. Setelah push dilakukan, pemindaian kode berjalan secara otomatis.





