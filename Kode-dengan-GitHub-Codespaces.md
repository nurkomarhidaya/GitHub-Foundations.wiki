GitHub Codespaces adalah lingkungan pengembangan yang dikonfigurasi sepenuhnya yang dihosting di cloud. Dengan menggunakan GitHub Codespaces, ruang kerja Anda, bersama dengan semua lingkungan pengembangan yang dikonfigurasi, tersedia dari komputer mana pun dengan akses ke internet.

# Tujuan pembelajaran
Di akhir modul ini, Anda dapat:

* Jelaskan GitHub Codespaces.
* Jelaskan siklus hidup GitHub Codespace dan cara melakukan setiap langkah.
* Tentukan berbagai penyesuaian yang dapat Anda personalisasi dengan GitHub Codespaces.
* Pahami perbedaan antara GitHub.dev dan GitHub Codespaces.

GitHub Codespaces adalah lingkungan pengembangan berbasis cloud instan yang menggunakan kontainer untuk memberi Anda bahasa, alat, dan utilitas umum untuk pengembangan.

Dalam modul ini, kami:

* Jelajahi siklus hidup dan proses Codespaces.
* Tinjau cara Anda dapat menyesuaikan penyiapan Codespace Anda.
* Bandingkan perbedaan antara GitHub Codespaces dan GitHub.dev.
* Selesaikan latihan untuk berlatih pengkodean di Codespaces.

# Siklus hidup Codespace

GitHub Codespaces dapat dikonfigurasi, memungkinkan Anda membuat lingkungan pengembangan yang disesuaikan untuk proyek Anda. Dengan mengonfigurasi lingkungan pengembangan kustom untuk proyek Anda, Anda dapat memiliki konfigurasi Codespace yang dapat diulang untuk semua pengguna proyek Anda.

Siklus hidup Codespace dimulai saat Anda membuat Codespace dan berakhir saat Anda menghapusnya. Anda dapat memutuskan dan menyambungkan kembali ke Codespace aktif tanpa memengaruhi proses yang sedang berjalan. Anda dapat menghentikan dan memulai ulang Codespace tanpa kehilangan perubahan yang Anda buat pada proyek Anda.

![image](https://github.com/user-attachments/assets/0e77d476-63a9-443a-aba5-a07c2861989e)

# Membuat Codespace

Anda dapat membuat Codespace di GitHub.com, di Visual Studio Code, atau dengan GitHub CLI. Ada empat cara untuk membuat Codespace:

* Dari templat GitHub atau repositori templat apa pun di GitHub.com untuk memulai proyek baru.
* Dari cabang di repositori Anda, untuk pekerjaan fitur baru.
* Dari permintaan pull terbuka, untuk menjelajahi pekerjaan yang sedang berlangsung.
* Dari penerapan dalam riwayat repositori untuk menyelidiki bug pada titik waktu tertentu.

Anda dapat menggunakan Codespace untuk sementara waktu untuk menguji kode atau Anda dapat kembali ke Codespace yang sama untuk mengerjakan pekerjaan fitur yang berjalan lama.

Anda dapat membuat lebih dari satu Codespace per repositori atau bahkan per cabang. Namun, ada batasan jumlah Codespaces yang dapat Anda buat dan jalankan secara bersamaan. Saat Anda mencapai jumlah maksimum Codespaces dan mencoba membuat yang lain, pesan akan ditampilkan. Pesan tersebut memberi tahu Anda bahwa Codespace yang ada perlu dihapus/dihapus sebelum Codespace baru dapat dibuat.

Anda dapat membuat Codespace baru setiap kali Anda mengembangkan di GitHub Codespaces atau menyimpan Codespace yang berjalan lama untuk suatu fitur. Jika memulai proyek baru, buat Codespace dari templat dan terbitkan ke repositori di GitHub nanti.

Saat membuat Codespace baru setiap kali Anda mengerjakan proyek, Anda harus secara teratur mendorong perubahan Anda untuk memastikan bahwa setiap penerapan baru ada di GitHub. Saat menggunakan Codespace yang berjalan lama untuk proyek baru, tarik dari cabang default repositori setiap kali Anda mulai bekerja di Codespace untuk memungkinkan lingkungan Anda mendapatkan penerapan terbaru. Alur kerjanya mirip dengan bekerja dengan proyek di komputer lokal.

Administrator repositori dapat mengaktifkan pra-build GitHub Codespaces untuk repositori untuk mempercepat pembuatan Codespace.

Untuk panduan mendalam dan panduan langkah demi langkah, lihat sumber daya berjudul Panduan pemula untuk belajar membuat kode dengan GitHub Codespaces dan Mengembangkan di Codespace yang terletak di unit Ringkasan di akhir modul ini.

## Proses pembuatan codespace

![image](https://github.com/user-attachments/assets/e5a55b39-a18c-4d46-8106-55b4a039abc8)

Saat Anda membuat GitHub Codespace, empat proses terjadi:

1. Komputer virtual dan penyimpanan ditetapkan ke Codespace Anda.
2. Sebuah kontainer dibuat.
3. Koneksi ke Codespace dibuat.
4. Pengaturan pasca-pembuatan dibuat.

## Menyimpan perubahan di Codespace

Saat Anda tersambung ke Codespace melalui web, Simpan Otomatis secara otomatis diaktifkan untuk menyimpan perubahan setelah jangka waktu tertentu berlalu. Saat Anda tersambung ke Codespace melalui Visual Studio Code yang berjalan di desktop Anda, Anda harus mengaktifkan Simpan Otomatis.

Pekerjaan Anda disimpan ke komputer virtual di cloud. Anda dapat menutup dan menghentikan Codespace dan kembali ke pekerjaan yang disimpan di lain waktu. Jika Anda memiliki perubahan yang belum disimpan, Anda akan menerima perintah untuk menyimpannya sebelum keluar. Namun, jika Codespace Anda dihapus, maka pekerjaan Anda akan hilang. Untuk menyimpan pekerjaan Anda, Anda harus menerapkan perubahan Anda dan mendorongnya ke repositori jarak jauh Anda atau menerbitkan pekerjaan Anda ke yang baru jika Anda membuat Codespace dari template.

## Buka Codespace yang ada

Anda dapat membuka kembali salah satu Codespaces yang aktif atau dihentikan di GitHub.com, di IDE JetBrains, di Visual Studio Code, atau dengan menggunakan GitHub CLI.

Untuk melanjutkan Codespace yang ada, Anda dapat pergi ke repositori tempat Codespace ada, pilih kunci, lalu pilih Lanjutkan codespace ini. Atau, Anda dapat membuka https://github.com/codespaces di browser, pilih repositori, lalu pilih Codespace yang ada.,

## Batas waktu untuk ruang kode

Jika Codespace tidak aktif, atau jika Anda keluar dari Codespace tanpa berhenti secara eksplisit, waktu aplikasi habis setelah periode tidak aktif dan berhenti berjalan. Batas waktu default adalah setelah 30 menit tidak aktif. Saat waktu Codespace habis, data Anda disimpan dari terakhir kali perubahan Anda disimpan.

## Koneksi internet saat menggunakan GitHub Codespaces

Codespace memerlukan koneksi internet. Jika koneksi ke internet terputus saat bekerja di Codespace, Anda tidak dapat mengakses Codespace Anda. Namun, setiap perubahan yang tidak dilakukan akan disimpan. Saat Anda membangun kembali koneksi internet, Anda dapat mengakses Codespace dalam keadaan yang sama seperti yang dibiarkan saat koneksi terputus.

Jika Anda memiliki koneksi internet yang tidak stabil, Anda harus sering melakukan dan mendorong perubahan Anda.

## Menutup atau menghentikan Codespace

Jika Anda keluar dari Codespace tanpa menjalankan perintah stop atau membiarkan Codespace berjalan tanpa interaksi, Codespace dan proses yang sedang berjalan berlanjut selama periode batas waktu tidak aktif. Periode batas waktu tidak aktif default adalah 30 menit. Anda dapat menentukan pengaturan batas waktu pribadi Anda untuk Codespaces yang Anda buat, tetapi kebijakan batas waktu organisasi dapat mengesampingkan pengaturan tersebut.

Hanya Codespaces yang menjalankan yang dikenakan biaya CPU. Codespace yang dihentikan hanya menimbulkan biaya penyimpanan.

Anda dapat menghentikan dan memulai ulang Codespace untuk menerapkan perubahan. Misalnya, jika Anda mengubah jenis mesin yang digunakan untuk Codespace Anda, Anda harus menghentikan dan memulai ulang agar perubahan diterapkan. Saat Anda menutup atau menghentikan Codespace, semua perubahan yang tidak dilakukan dipertahankan hingga Anda terhubung ke Codespace lagi.

Anda juga dapat menghentikan Codespace dan memilih untuk memulai ulang atau menghapusnya jika Anda mengalami kesalahan atau sesuatu yang tidak terduga.

## Membangun kembali ruang kode

Anda dapat membangun kembali Codespace Anda untuk mengimplementasikan perubahan pada konfigurasi kontainer dev Anda. Untuk sebagian besar penggunaan, Anda dapat membuat Codespace baru sebagai alternatif untuk membangun kembali Codespace. Saat Anda membangun kembali Codespace, gambar dari cache mempercepat proses pembangunan kembali. Anda juga dapat melakukan rebuild penuh untuk menghapus cache dan membangun kembali kontainer dengan gambar baru.

Saat Anda membangun kembali kontainer di Codespace, perubahan yang Anda buat di luar direktori akan dihapus. Perubahan yang Anda buat di dalam direktori, termasuk kloning repositori atau templat tempat Anda membuat Codespace, dipertahankan selama membangun ulang./workspaces/workspaces

## Menghapus Ruang Kode

Anda dapat membuat Codespace untuk tugas tertentu. Setelah Anda mendorong perubahan Anda ke cabang jarak jauh, maka Anda dapat menghapus Codespace tersebut dengan aman.

Jika Anda mencoba menghapus Codespace dengan commit git yang tidak didorong, editor memberi tahu Anda bahwa Anda memiliki perubahan yang belum didorong ke cabang jarak jauh. Anda dapat mendorong perubahan yang diinginkan dan kemudian menghapus Codespace Anda. Anda juga dapat terus menghapus Codespace Anda dan perubahan apa pun yang tidak dilakukan atau mengekspor kode ke cabang baru tanpa membuat Codespace baru.

Ruang Kode yang dihentikan yang tetap tidak aktif selama jangka waktu tertentu dihapus secara otomatis. Codespaces tidak aktif dihapus setelah 30 hari, tetapi Anda dapat menyesuaikan interval retensi Codespace Anda.

# Personalisasi Codespace Anda

GitHub Codespaces adalah lingkungan khusus untuk Anda. Anda dapat mengonfigurasi repositori Anda dengan kontainer pengembang untuk menentukan lingkungan GitHub Codespaces default mereka dan mempersonalisasi pengalaman pengembangan Anda di semua Codespaces Anda dengan dotfiles dan Sinkronisasi Pengaturan.

## Apa yang dapat Anda sesuaikan
Ada banyak cara untuk menyesuaikan Codespace Anda. Mari kita tinjau masing-masing.

* Sinkronisasi Pengaturan: Anda dapat menyinkronkan pengaturan Visual Studio Code (VS Code) antara aplikasi desktop dan klien web VS Code.
* File titik: Anda dapat menggunakan repositori dotfiles untuk menentukan skrip, preferensi shell, dan konfigurasi lainnya.
* Mengganti nama Codespace: Saat Anda membuat Codespace, nama tampilan yang dibuat secara otomatis ditetapkan untuk itu. Jika Anda memiliki beberapa Codespaces, nama tampilan membantu Anda membedakan antara Codespaces. Anda dapat mengubah nama tampilan untuk Codespace Anda.
* Ubah cangkang Anda: Anda dapat mengubah shell Anda di Codespace untuk mempertahankan penyiapan yang biasa Anda lakukan. Saat Anda bekerja di Codespace, Anda dapat membuka jendela terminal baru dengan shell pilihan Anda, mengubah shell default Anda untuk jendela terminal baru, atau menginstal shell baru. Anda juga dapat menggunakan dotfile untuk mengonfigurasi shell Anda.
* Ubah jenis mesin: Anda dapat mengubah jenis mesin yang menjalankan Codespace Anda, sehingga Anda menggunakan sumber daya yang sesuai untuk pekerjaan yang Anda lakukan.

* Tetapkan editor default: Anda dapat mengatur editor default untuk Codespaces di halaman pengaturan pribadi Anda. Atur preferensi editor Anda sehingga ketika Anda membuat Codespace atau membuka Codespace yang ada, itu terbuka ke editor default Anda.
  * Visual Studio Code (aplikasi desktop)
  * Visual Studio Code (aplikasi klien web)
  * JetBrains Gateway - untuk membuka Codespaces di IDE JetBrains
  * JupyterLab - antarmuka web untuk Project Jupyter

* Atur wilayah default: Anda dapat mengatur wilayah default Anda di halaman pengaturan profil GitHub Codespaces untuk mempersonalisasi tempat data Anda disimpan.
* Atur batas waktu: Codespace akan berhenti berjalan setelah periode tidak aktif. Secara default periode ini adalah 30 menit, tetapi Anda dapat menentukan periode batas waktu default yang lebih lama atau lebih pendek di pengaturan pribadi Anda di GitHub. Pengaturan yang diperbarui berlaku untuk Codespaces baru yang Anda buat, atau ke Codespaces yang ada saat Anda memulainya lagi.
* Konfigurasikan penghapusan otomatis: Ruang Kode Tidak Aktif secara otomatis dihapus. Anda dapat memilih berapa lama Codespaces Anda yang dihentikan dipertahankan, hingga maksimum 30 hari.

Informasi tambahan dan petunjuk langkah demi langkah mengenai penyesuaian terdapat di unit Ringkasan di akhir modul ini.

## Tambahkan ke Codespace Anda dengan ekstensi atau plugin

Anda dapat menambahkan plugin dan ekstensi dalam Codespace untuk mempersonalisasi pengalaman Anda di JetBrains dan VS Code.

## Ekstensi VS Code

Jika Anda mengerjakan Codespaces di aplikasi desktop VS Code atau klien web, Anda dapat menambahkan ekstensi apa pun yang Anda perlukan dari Visual Studio Code Marketplace. Lihat [Mendukung Pengembangan Jarak Jauh dan GitHub Codespaces](https://code.visualstudio.com/api/advanced-topics/remote-extensions) di dokumentasi VS Code untuk informasi tentang bagaimana ekstensi berjalan di GitHub Codespaces.

Jika sudah menggunakan VS Code, Anda dapat menggunakan Sinkronisasi Pengaturan untuk menyinkronkan ekstensi, pengaturan, tema, dan pintasan keyboard secara otomatis antara instans lokal Anda dan Codespaces apa pun yang Anda buat.

## Plugin JetBrains

Jika Anda mengerjakan Codespaces di IDE JetBrains, Anda dapat menambahkan plugin dari JetBrains Marketplace.

# Codespaces versus editor GitHub.dev

Anda mungkin bertanya pada diri sendiri, kapan saya harus menggunakan GitHub Codespaces dan kapan saya harus menggunakan GitHub.dev?

Anda dapat menggunakan GitHub.dev untuk menavigasi file dan repositori kode sumber dari GitHub, serta membuat dan menerapkan perubahan kode. Anda dapat membuka repositori, fork, atau pull request apa pun di editor GitHub.dev.

Jika Anda ingin melakukan pekerjaan yang lebih berat seperti menguji kode Anda, gunakan GitHub Codespaces. Ini memiliki komputasi yang terkait dengannya sehingga Anda dapat membangun kode, menjalankan kode, dan memiliki akses terminal. GitHub.dev tidak memiliki komputasi di dalamnya. Dengan GitHub Codespaces, Anda mendapatkan kekuatan Mesin Virtual (VM) pribadi dengan akses terminal, dengan cara yang sama Anda dapat menggunakan lingkungan lokal Anda, hanya di cloud.

## Perbandingan Codespaces dan GitHub.dev

Tabel berikut mencantumkan perbedaan utama antara Codespaces dan GitHub.dev:

![image](https://github.com/user-attachments/assets/9faf9464-aa4a-4561-a324-f69458093093)

## Lanjutkan mengerjakan Codespaces

Anda dapat memulai alur kerja Anda di GitHub.dev dan terus mengerjakan Codespace. Jika Anda mencoba mengakses Tampilan Jalankan dan Debug atau Terminal, Anda akan melihat pemberitahuan bahwa mereka tidak tersedia di GitHub.dev.

Untuk melanjutkan pekerjaan Anda di Codespace, pilih Lanjutkan Bekerja pada.... Pilih Buat Codespace Baru untuk membuat Codespace di cabang Anda saat ini. Sebelum memilih opsi ini, Anda harus melakukan perubahan apa pun.

# Latihan - Kode dengan Codespaces dan Visual Studio Code

Sekarang setelah Anda memahami siklus hidup dan proses Codespaces, saatnya untuk berlatih pengkodean di Codespaces dan Visual Studio Code (VS Code). Gunakan petunjuk berikut untuk menyelesaikan latihan ini.

## Peraturan

1. Klik kanan tautan [latihan GitHub](https://github.com/skills/code-with-codespaces) untuk membukanya di tab baru.
2. Pada halaman Selamat Datang Latihan GitHub, klik kanan tombol Mulai kursus untuk membukanya di tab baru
  * Di tab baru, sebagian besar perintah secara otomatis diisi untuk Anda.
  * Untuk pemilik, pilih akun pribadi Anda atau organisasi untuk menghosting repositori.
  * Sebaiknya buat repositori publik, karena repositori privat menggunakan menit Tindakan

3. Gulir ke bawah dan pilih tombol Buat repositori di bagian bawah formulir.
4. Setelah repositori baru Anda dibuat, tunggu sekitar 20 detik, lalu segarkan halaman. Ikuti petunjuk langkah demi langkah di README repositori baru.

Saat Anda menyelesaikan latihan di GitHub, kembali ke sini ke:
* Selesaikan pemeriksaan pengetahuan.
* Tinjau ringkasan dari apa yang Anda pelajari dalam modul ini.
* Dapatkan lencana untuk menyelesaikan modul ini.

![image](https://github.com/user-attachments/assets/995ac16f-571c-4619-bcd5-31ad73048497)

## Ringkasan

Dalam modul ini, Anda belajar tentang GitHub Codespaces, lingkungan pengembangan yang dikonfigurasi sepenuhnya yang dihosting di cloud.

Anda sekarang seharusnya dapat:
* Jelaskan GitHub Codespaces.
* Jelaskan siklus hidup GitHub Codespace dan cara melakukan setiap langkah.
* Tentukan berbagai penyesuaian yang dapat Anda personalisasi dengan GitHub Codespaces.
* Pahami perbedaan antara GitHub.dev dan GitHub Codespaces.

## Sumber daya
Berikut adalah tautan ke informasi lebih lanjut tentang subjek yang kita bahas dalam modul ini:

* [Panduan pemula untuk belajar coding dengan GitHub Codespaces](https://github.blog/2023-02-22-a-beginners-guide-to-learning-to-code-with-github-codespaces/)
* [Berkembang di Ruang Kode](https://docs.github.com/en/codespaces/developing-in-codespaces/developing-in-a-codespace)
* [Menyesuaikan Codespace Anda](https://docs.github.com/en/codespaces/customizing-your-codespace)

## Memberikan umpan balik

Gunakan [formulir masalah](https://github.com/githubpartners/microsoft-learn/issues/new/choose) ini untuk memberikan umpan balik konten atau perubahan yang disarankan untuk modul Microsoft Learn ini. GitHub memelihara konten ini dan anggota tim akan melakukan triase permintaan. Terima kasih telah meluangkan waktu untuk meningkatkan konten kami!



