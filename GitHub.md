Jalur Pembelajaran GitHub Foundations adalah perjalanan singkat dan ramah pemula yang dirancang untuk memperkenalkan Anda pada konsep dan produk dasar GitHub. Anda akan menemukan manfaat menggunakan GitHub sebagai platform kolaboratif dan menjelajahi fitur intinya, seperti manajemen repositori, komit, cabang, dan penggabungan.

Dalam jalur pembelajaran ini, Anda akan:
* Dapatkan pemahaman tentang alat penting GitHub
* Kenali Git
* Pelajari tentang GitHub Copilot

Prasyarat
* Sebuah [GitHub](https://github.com/?azure-portal=true)

# Perkenalan

Bayangkan Anda adalah pengembang perangkat lunak baru di sebuah perusahaan yang menulis perangkat lunak avionik untuk pesawat komersial. Kontrol kualitas sangat penting, dan pengembang bekerja dalam tim kecil menggunakan Git untuk kontrol versi. Anda pernah mendengar tentang kontrol versi, tetapi Anda belum pernah menggunakan Git, jadi Anda ingin mengejar ketinggalan!

Anda memutuskan untuk membangun situs web yang memungkinkan Anda dan teman-teman Anda berbagi gambar kucing Anda, sehingga Anda dapat belajar Git di lingkungan yang menyenangkan sebelum membawa pengetahuan itu ke tempat kerja. Anda mulai membangun situs dengan menggunakan Git untuk melacak perubahan dan menyimpan semua file kode sumber yang dicadangkan jika server mati. Tetapi sebelum terjun langsung ke Git, Anda harus membahas dasar-dasarnya

Dalam modul ini, Anda akan mendapatkan pengantar kontrol versi, dan Git. Git mungkin tampak sedikit samar pada awalnya, dan bahkan terkadang membuat frustrasi. Tetapi jika Anda mempelajarinya selangkah demi selangkah, Anda akan menemukan bahwa ada alasan mengapa Git dengan cepat menjadi sistem kontrol versi paling populer di dunia—tidak hanya untuk pengembang perangkat lunak, tetapi juga untuk tim yang menulis dokumentasi dan berkolaborasi dalam pekerjaan lain.

# Tonton video
Untuk gambaran umum latihan dalam modul ini, lihat video [Pengantar Rekap Git](https://www.youtube.com/watch?v=9uGS1ak_FGg%3Fazure-portal%3Dtrue).

# Tujuan pembelajaran
Dalam modul ini, Anda akan:

* Pelajari apa itu kontrol versi
* Memahami sistem kontrol versi terdistribusi, seperti Git
* Kenali perbedaan antara Git dan GitHub dan peran yang mereka mainkan dalam siklus hidup pengembangan perangkat lunak

# Apa itu kontrol versi?

Sistem kontrol versi (VCS) adalah program atau sekumpulan program yang melacak perubahan pada kumpulan file. Salah satu tujuan VCS adalah untuk dengan mudah mengingat versi sebelumnya dari file individu atau seluruh proyek. Tujuan lainnya adalah untuk memungkinkan beberapa anggota tim mengerjakan sebuah proyek, bahkan pada file yang sama, pada saat yang sama tanpa memengaruhi pekerjaan satu sama lain.

Nama lain untuk VCS adalah sistem manajemen konfigurasi perangkat lunak (SCM). Kedua istilah ini sering digunakan secara bergantian—pada kenyataannya, dokumentasi resmi Git terletak di [git-scm.com](https://git-scm.com/). Secara teknis, kontrol versi hanyalah salah satu praktik yang terlibat dalam SCM. VCS dapat digunakan untuk proyek selain perangkat lunak, termasuk buku dan tutorial online.

Dengan VCS, Anda dapat:

* Lihat semua perubahan yang dibuat pada proyek Anda, kapan perubahan dibuat, dan siapa yang membuatnya.
* Sertakan pesan dengan setiap perubahan untuk menjelaskan alasan di baliknya.
* Ambil versi sebelumnya dari seluruh proyek atau file individual.
* Buat cabang, di mana perubahan dapat dilakukan secara eksperimental. Fitur ini memungkinkan beberapa set perubahan yang berbeda (misalnya, fitur atau perbaikan bug) untuk dikerjakan pada saat yang sama, mungkin oleh orang yang berbeda, tanpa memengaruhi cabang utama. Nantinya, Anda dapat menggabungkan perubahan yang ingin Anda simpan kembali ke cabang utama.
* Lampirkan tag ke versi—misalnya, untuk menandai rilis baru.

Git adalah VCS sumber terbuka yang cepat, serbaguna, sangat terukur, gratis. Penulis utamanya adalah Linus Torvalds, pencipta Linux.

# Kontrol versi terdistribusi

Contoh VCS sebelumnya, termasuk CVS, Subversion (SVN), dan Perforce, menggunakan server terpusat untuk menyimpan riwayat proyek. Sentralisasi ini berarti bahwa satu server juga berpotensi menjadi titik kegagalan tunggal.

Git didistribusikan, yang berarti bahwa riwayat lengkap proyek disimpan baik di klien maupun di server. Anda dapat mengedit file tanpa koneksi jaringan, memecakuinya secara lokal, dan menyinkronkan dengan server saat koneksi tersedia. Jika server mati, Anda masih memiliki salinan lokal proyek. Secara teknis, Anda bahkan tidak harus memiliki server. Perubahan dapat diteruskan dalam email atau dibagikan dengan menggunakan media yang dapat dilepas, tetapi tidak ada yang menggunakan Git dengan cara ini dalam praktiknya.

# Terminologi Git

Untuk memahami Git, Anda harus memahami terminologinya. Berikut adalah daftar singkat istilah yang sering digunakan pengguna Git. Jangan khawatir tentang detailnya untuk saat ini; Semua istilah ini akan menjadi akrab saat Anda mengerjakan latihan dalam modul ini.

* Pohon kerja (Working tree): Kumpulan direktori dan file berlapis yang berisi proyek yang sedang dikerjakan.
* Repositori (repo): Direktori, yang terletak di tingkat atas pohon kerja, tempat Git menyimpan semua riwayat dan metadata untuk proyek. Repositori hampir selalu disebut sebagai repo. Repositori telanjang adalah repositori yang bukan bagian dari pohon yang berfungsi; Ini digunakan untuk berbagi atau mencadangkan. Repositori kosong biasanya berupa direktori dengan nama yang diakhiri dengan .git—misalnya, project.git.
* Hash: Angka yang dihasilkan oleh fungsi hash yang mewakili konten file atau objek lain sebagai jumlah digit tetap. Git menggunakan hash yang panjangnya 160 bit. Salah satu keuntungan menggunakan hash adalah Git dapat mengetahui apakah file telah berubah dengan melakukan hash isinya dan membandingkan hasilnya dengan hash sebelumnya. Jika stempel waktu dan tanggal file diubah, tetapi hash file tidak diubah, Git tahu konten file tidak diubah.
* Objek: Repositori Git berisi empat jenis objek, masing-masing diidentifikasi secara unik oleh hash SHA-1. Objek blob berisi file biasa. Objek pohon mewakili direktori; Ini berisi nama, hash, dan izin. Objek penerapan mewakili versi tertentu dari pohon kerja. Tag adalah nama yang dilampirkan pada komit.
* Komitmen (Commit): Ketika digunakan sebagai kata kerja, komit berarti membuat objek komit. Tindakan ini mengambil namanya dari penerapan ke database. Ini berarti Anda melakukan perubahan yang telah Anda buat sehingga orang lain pada akhirnya dapat melihatnya juga.
* Cabang (Branch): Cabang adalah serangkaian penerapan tertaut yang ditautkan. Komit terbaru pada cabang disebut kepala. Cabang default, yang dibuat saat Anda menginisialisasi repositori, disebut , sering dinamai dalam Git. Kepala cabang saat ini bernama . Cabang adalah fitur Git yang sangat berguna karena memungkinkan pengembang untuk bekerja secara independen (atau bersama-sama) di cabang dan kemudian menggabungkan perubahan mereka ke cabang default.mainmasterHEAD
* Jarak jauh (Remote): Remote adalah referensi bernama ke repositori Git lain. Saat Anda membuat repositori, Git membuat jarak jauh bernama yang merupakan jarak jauh default untuk operasi dorong dan tarik.origin
* Perintah, subperintah, dan opsi (Commands, subcommands, and options): Operasi Git dilakukan dengan menggunakan perintah seperti dan . adalah perintah, dan atau adalah subperintah. Subperintah menentukan operasi yang Anda inginkan untuk dilakukan Git. Perintah sering disertai dengan opsi, yang menggunakan tanda hubung (-) atau tanda hubung ganda (--). Misalnya.> git pushgit pullgitpushpullgit reset --hard


Istilah-istilah ini dan lainnya, seperti dan , akan lebih masuk akal dalam waktu dekat. Tetapi Anda harus memulai dari suatu tempat, dan Anda mungkin merasa terbantu untuk kembali dan meninjau glosarium istilah ini setelah Anda menyelesaikan modul.pushpull

# Baris perintah Git

Beberapa GUI berbeda tersedia untuk Git, termasuk GitHub Desktop. Banyak editor pemrograman, seperti Microsoft [Visual Studio Code](https://code.visualstudio.com/), juga memiliki antarmuka ke Git. Mereka semua bekerja secara berbeda dan mereka memiliki keterbatasan yang berbeda. Tak satu pun dari mereka mengimplementasikan semua fungsionalitas Git.

Latihan dalam modul ini menggunakan baris perintah Git—khususnya, perintah Git yang dijalankan di Azure Cloud Shell. Namun, antarmuka baris perintah Git bekerja sama, apa pun sistem operasi yang Anda gunakan. Plus, baris perintah memungkinkan Anda memanfaatkan semua fungsionalitas Git. Pengembang yang melihat Git hanya melalui GUI kadang-kadang menemukan diri mereka dihadapkan dengan pesan kesalahan yang tidak dapat mereka selesaikan, dan mereka harus menggunakan baris perintah untuk memulai lagi.

# Git dan GitHub

Saat Anda bekerja dengan Git, Anda mungkin bertanya-tanya tentang perbedaan antara fitur yang ditawarkannya dan fitur yang ditawarkan di [GitHub](https://github.com/).

Seperti disebutkan sebelumnya, Git adalah sistem kontrol versi terdistribusi (DVCS) yang dapat digunakan oleh beberapa pengembang dan kontributor lainnya untuk mengerjakan sebuah proyek. Ini menyediakan cara untuk bekerja dengan satu atau lebih cabang lokal dan kemudian mendorongnya ke repositori jarak jauh.

GitHub adalah platform cloud yang menggunakan Git sebagai teknologi intinya. GitHub menyederhanakan proses berkolaborasi dalam proyek dan menyediakan situs web, lebih banyak alat baris perintah, dan alur keseluruhan yang dapat digunakan pengembang dan pengguna untuk bekerja sama. GitHub bertindak sebagai repositori jarak jauh yang disebutkan sebelumnya.

Fitur utama yang disediakan oleh GitHub meliputi:
* Issues
* Discussions
* Pull requests
* Notifications
* Labels
* Actions
* Forks
* Projects

Untuk mempelajari selengkapnya tentang GitHub, lihat modul [Pengantar GitHub](https://learn.microsoft.com/en-us/training/modules/introduction-to-github) Microsoft Learn atau dokumentasi bantuan [Memulai dengan GitHub](https://docs.github.com/free-pro-team@latest/github/getting-started-with-github).

Langkah selanjutnya adalah mencoba Git sendiri!

# Latihan - Coba Git

Sebelum Anda dapat membuat repositori pertama Anda, Anda harus memastikan bahwa Git diinstal dan dikonfigurasi. Git sudah diinstal sebelumnya dengan Azure Cloud Shell, sehingga kita dapat menggunakan Git di Cloud Shell di sebelah kanan.

## Mengonfigurasi Git
1. Di Cloud Shell, untuk memeriksa ulang apakah Git telah diinstal, ketik :git --version
```Bash
> git --version
```

Anda dapat menggunakan tombol Salin untuk menyalin perintah ke clipboard. Untuk menempel, klik kanan pada baris baru di terminal Cloud Shell dan pilih Tempel, atau gunakan pintasan keyboard Shift+Sisipkan (⌘+V di macOS).

2. Anda akan melihat output yang terlihat seperti contoh ini:

```Bash
> git version 2.7.4
```


3. Untuk mengonfigurasi Git, Anda harus menentukan beberapa variabel global: dan . Keduanya diperlukan bagi Anda untuk melakukan komitmen.user.nameuser.email

4. Tetapkan nama Anda di Cloud Shell dengan perintah berikut. Ganti dengan nama pengguna yang ingin Anda gunakan.<USER_NAME>
```Bash
git config --global user.name "<USER_NAME>"
```

5. Sekarang, gunakan perintah ini untuk membuat variabel konfigurasi, ganti dengan alamat email Anda:user.email<USER_EMAIL>

```Bash
git config --global user.email "<USER_EMAIL>"
```


6. Jalankan perintah berikut untuk memeriksa apakah perubahan Anda berhasil:

```Bash
git config --list
```


7. Konfirmasikan bahwa output menyertakan dua baris yang mirip dengan contoh berikut. Nama dan alamat email Anda akan berbeda dari yang ditampilkan dalam contoh.

```Bash
user.name=User Name

user.email=user-name@contoso.com
```

## Menyiapkan repositori Git Anda

Git bekerja dengan memeriksa perubahan pada file dalam folder tertentu. Kita akan membuat folder untuk berfungsi sebagai pohon kerja kita (direktori proyek) dan memberi tahu Git tentang hal itu, sehingga dapat mulai melacak perubahan. Kami memberi tahu Git untuk mulai melacak perubahan dengan menginisialisasi repositori Git ke folder itu.

Mulailah dengan membuat folder kosong untuk proyek Anda, lalu inisialisasi repositori Git di dalamnya.

1. Buat folder bernama Cats. Folder ini akan menjadi direktori proyek, juga disebut pohon kerja. Direktori proyek adalah tempat semua file yang terkait dengan proyek Anda disimpan. Dalam latihan ini, di sinilah situs web Anda dan file yang membuat situs web dan kontennya disimpan.

```Bash
mkdir Cats
```

2. Ubah ke direktori proyek dengan menggunakan perintah:cd

```Bash
cd Cats
```

3. Sekarang, inisialisasi repositori baru Anda dan atur nama cabang default ke :main
Jika Anda menjalankan Git versi 2.28.0 atau yang lebih baru, gunakan perintah berikut:


```Bash
git init --initial-branch=main
```

Atau gunakan perintah berikut:

```Bash
git init -b main
```

Untuk versi Git yang lebih lama, gunakan perintah berikut:

```Bash
git init
git checkout -b main
```

Setelah menjalankan perintah initialize, Anda akan melihat output yang mirip dengan contoh ini:

```Bash
Initialized empty Git repository in /home/<user>/Cats/.git/

Switched to a new branch 'main'
```

4. Sekarang, gunakan perintah untuk menunjukkan status pohon yang berfungsi:git status

```Bash
git status
```

Git merespons dengan output ini, yang menunjukkan bahwa itu adalah cabang saat ini. (Ini juga satu-satunya cabang.) Sejauh ini baik-baik saja.main

```Bash
On branch main

 No commits yet

 nothing to commit (create/copy files and use "git add" to track)
```

5. Gunakan perintah untuk menampilkan konten pohon yang berfungsi:ls

```Bash
ls -a
```

Konfirmasikan bahwa direktori berisi subdirektori bernama .git. (Menggunakan opsi dengan penting karena Linux biasanya menyembunyikan nama file dan direktori yang dimulai dengan titik.) Folder ini adalah repositori Git—direktori tempat Git menyimpan metadata dan riwayat untuk pohon kerja.-als

Anda biasanya tidak melakukan apa pun dengan direktori .git secara langsung. Git memperbarui metadata di sana saat status pohon kerja berubah untuk melacak apa yang berubah dalam file Anda. Direktori ini lepas tangan untuk Anda, tetapi sangat penting bagi Git.

# Dapatkan bantuan dari Git

Git, seperti kebanyakan alat baris perintah, memiliki fungsi bantuan bawaan yang dapat Anda gunakan untuk mencari perintah dan kata kunci.

1. Ketik perintah berikut untuk mendapatkan bantuan tentang apa yang dapat Anda lakukan dengan Git:
```Bash
git --help
```

2. Perintah menampilkan output berikut:

```Bash
usage: git [--version] [--help] [-C <path>] [-c name=value]
       [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
       [-p | --paginate | --no-pager] [--no-replace-objects] [--bare]
       [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
       <command> [<args>]

These are common Git commands used in various situations:

start a working area (see also: git help tutorial)
   clone      Clone a repository into a new directory
   init       Create an empty Git repository or reinitialize an existing one

work on the current change (see also: git help everyday)
   add        Add file contents to the index
   mv         Move or rename a file, a directory, or a symlink
   reset      Reset current HEAD to the specified state
   rm         Remove files from the working tree and from the index

examine the history and state (see also: git help revisions)
   bisect     Use binary search to find the commit that introduced a bug
   grep       Print lines matching a pattern
   log        Show commit logs
   show       Show various types of objects
   status     Show the working tree status

grow, mark and tweak your common history
   branch     List, create, or delete branches
   checkout   Switch branches or restore working tree files
   commit     Record changes to the repository
   diff       Show changes between commits, commit and working tree, etc
   merge      Join two or more development histories together
   rebase     Forward-port local commits to the updated upstream head
   tag        Create, list, delete or verify a tag object signed with GPG

collaborate (see also: git help workflows)
   fetch      Download objects and refs from another repository
   pull       Fetch from and integrate with another repository or a local branch
   push       Update remote refs along with associated objects

'git help -a' and 'git help -g' list available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
```

Baca berbagai opsi yang tersedia dengan Git dan perhatikan bahwa setiap perintah dilengkapi dengan halaman bantuannya sendiri, ketika Anda mulai menggali lebih dalam. Tidak semua perintah ini masuk akal, tetapi beberapa mungkin terlihat akrab jika Anda memiliki pengalaman menggunakan VCS.

Dalam pelajaran berikutnya, Anda mempelajari lebih lanjut tentang perintah yang baru saja Anda coba dan dasar-dasar Git.

# Perintah Git dasar

Git bekerja dengan mengingat perubahan pada file Anda seolah-olah mengambil snapshot dari sistem file Anda.

Kami akan membahas beberapa perintah dasar untuk mulai melacak file di repositori Anda. Kemudian, Anda akan menyimpan "snapshot" pertama Anda untuk Git untuk dibandingkan.

## Status git
Perintah Git pertama dan paling umum digunakan adalah . Anda telah menggunakannya sekali, dalam latihan sebelumnya, untuk melihat bahwa Anda telah menginisialisasi repositori Git Anda dengan benar.git status

git status menampilkan status pohon yang bekerja (dan area pementasan—kita akan segera berbicara lebih lanjut tentang area pementasan). Ini memungkinkan Anda melihat perubahan mana yang saat ini sedang dilacak oleh Git, sehingga Anda dapat memutuskan apakah Anda ingin meminta Git untuk mengambil snapshot lain.

## git tambah
git add adalah perintah yang Anda gunakan untuk memberi tahu Git agar mulai melacak perubahan dalam file tertentu.

Istilah teknis adalah mementaskan perubahan ini. Anda akan menggunakan untuk mementaskan perubahan untuk mempersiapkan komit. Semua perubahan dalam file yang telah ditambahkan tetapi belum dilakukan disimpan di area pementasan.git add

## Komitmen Git
Setelah Anda mementingkan beberapa perubahan untuk komit, Anda dapat menyimpan pekerjaan Anda ke rekam jepret dengan memanggil perintah.git commit

Komit adalah kata kerja dan kata benda. Ini pada dasarnya memiliki arti yang sama seperti ketika Anda berkomitmen pada rencana atau melakukan perubahan pada database. Sebagai kata kerja, melakukan perubahan berarti Anda menempatkan salinan (dari file, direktori, atau "barang" lainnya) di repositori sebagai versi baru. Sebagai kata benda, penerapan adalah potongan kecil data yang memberikan identitas unik pada perubahan yang Anda terapkan. Data yang disimpan dalam komit mencakup nama penulis dan alamat email, tanggal, komentar tentang apa yang Anda lakukan (dan alasannya), tanda tangan digital opsional, dan pengidentifikasi unik dari penerapan sebelumnya.

## log git

Perintah ini memungkinkan Anda untuk melihat informasi tentang penerapan sebelumnya. Setiap penerapan memiliki pesan yang dilampirkan padanya (pesan komitmen), dan perintah mencetak informasi tentang komit terbaru, seperti stempel waktu, penulis, dan pesan komitmen. Perintah ini membantu Anda melacak apa yang telah Anda lakukan dan perubahan apa yang telah disimpan.git loggit log

## Bantuan Git
Anda sudah mencoba perintah tersebut, tetapi perlu diingatkan oleh Anda. Gunakan perintah ini untuk mendapatkan informasi tentang semua perintah yang telah Anda pelajari sejauh ini dengan mudah, dan banyak lagi.git help

Ingat, setiap perintah juga dilengkapi dengan halaman bantuannya sendiri. Anda dapat menemukan halaman bantuan ini dengan mengetik . Misalnya, memunculkan halaman yang memberi tahu Anda lebih banyak tentang perintah dan cara menggunakannya.git <command> --helpgit commit --helpgit commit

![image](https://github.com/user-attachments/assets/e4ba5af7-4488-44ba-975b-dd18a1517037)

## Ringkasan
Selamat! Dalam modul ini, Anda mempelajari dasar-dasar penggunaan Git.

Anda mempelajari:

* Gambaran umum tentang Sistem Kontrol Versi (VCS)
* Terminologi Git yang penting.
* Perbedaan antara Git dan GitHub.
* Cara mengonfigurasi Git.
* Beberapa perintah Git dasar.

Pada titik ini, Anda cukup tahu tentang Git untuk menggunakan kontrol versi sendiri pada proyek dasar. Kolaborasi dengan pengembang lain adalah tempat kontrol versi bersinar. Lihat modul lain dalam jalur pembelajaran ini untuk lebih lanjut tentang menggunakan Git dengan orang lain!

## Sumber daya
Jika Anda ingin menggali lebih dalam, berikut adalah sumber daya lainnya:

* Jalankan perintah dan.git help tutorialgit help tutorial-2
* Kunjungi situs [Git Sehari-hari](https://git-scm.com/docs/everyday) atau gunakan perintah.git help everyday
* Tinjau [sumber belajar Git dan GitHub](https://help.github.com/en/articles/git-and-github-learning-resources).
* Tonton video [Pengantar Git Rekap.](https://www.youtube.com/watch?v=9uGS1ak_FGg%3Fazure-portal%3Dtrue)
* Lihat [bagian dokumentasi](https://git-scm.com/doc) dari [situs web resmi Git](https://git-scm.com/).
