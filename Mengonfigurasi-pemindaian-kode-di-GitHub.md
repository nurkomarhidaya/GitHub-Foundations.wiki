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

Menjalankan pemindaian kode dengan GitHub Actions memengaruhi menit penagihan bulanan Anda. Jika Anda ingin menggunakan GitHub Actions di luar penyimpanan atau menit yang disertakan dalam akun Anda, Anda akan ditagih untuk lebih banyak penggunaan.

# Tentang Penagihan untuk Tindakan

Pemindaian kode menggunakan GitHub Actions, dan setiap eksekusi alur kerja pemindaian kode menghabiskan menit untuk GitHub Actions. Penggunaan GitHub Actions gratis untuk repositori publik dan runner yang dihosting sendiri. Untuk repositori privat, setiap akun GitHub menerima sejumlah menit dan penyimpanan gratis, tergantung pada produk yang digunakan dengan akun tersebut. Setiap penggunaan di luar jumlah yang disertakan dikendalikan oleh batas pengeluaran. Jika Anda adalah pelanggan yang ditagih bulanan, akun Anda memiliki batas pembelanjaan default sebesar 0 dolar AS (USD), yang mencegah penggunaan menit atau penyimpanan tambahan untuk repositori privat di luar jumlah yang disertakan dengan akun Anda. Jika Anda membayar akun Anda dengan faktur, akun Anda akan memiliki batas pembelanjaan default yang tidak terbatas. Menit diatur ulang setiap bulan, sedangkan penggunaan penyimpanan tidak.


# Aktifkan pemindaian kode dengan alat pihak ketiga

Alih-alih menjalankan pemindaian kode di GitHub, Anda dapat melakukan analisis di tempat lain dan kemudian mengunggah hasilnya. Pemberitahuan untuk pemindaian kode yang Anda jalankan secara eksternal ditampilkan dengan cara yang sama seperti yang Anda jalankan di dalam GitHub. Anda dapat mengunggah file Format Pertukaran Hasil Analisis Statis (SARIF) yang dihasilkan di luar GitHub atau dengan GitHub Actions untuk melihat pemberitahuan pemindaian kode dari alat pihak ketiga di repositori Anda.

Dalam unit ini, Anda akan mempelajari cara mengaktifkan pemindaian kode dengan alat pihak ketiga dan cara menggunakan dan mengunggah file SARIF.

## Tentang upload file SARIF untuk pemindaian kode

GitHub membuat pemberitahuan pemindaian kode di repositori menggunakan informasi dari file SARIF. Anda dapat membuat file SARIF menggunakan banyak alat pengujian keamanan analisis statis, termasuk CodeQL. Hasilnya harus menggunakan SARIF versi 2.1.0.

Anda dapat mengunggah hasilnya menggunakan API pemindaian kode, CodeQL CLI, atau GitHub Actions. Metode upload terbaik akan bergantung pada cara Anda membuat file SARIF.

## API pemindaian kode

API pemindaian kode memungkinkan Anda mengambil informasi tentang pemberitahuan pemindaian kode, analisis, database, dan konfigurasi penyiapan default dari repositori. Selain itu, Anda dapat memperbarui pemberitahuan pemindaian kode dan konfigurasi penyiapan default. Anda dapat menggunakan titik akhir untuk membuat laporan otomatis untuk pemberitahuan pemindaian kode di organisasi atau mengunggah hasil analisis yang dihasilkan menggunakan alat pemindaian kode offline.

Anda dapat mengakses API GitHub melalui HTTPS dari . Semua data dikirim dan diterima sebagai JSON. API menggunakan jenis media kustom untuk memungkinkan konsumen memilih format data yang ingin mereka terima. Jenis media khusus untuk resource, memungkinkan mereka untuk berubah secara independen dan mendukung format yang tidak dimiliki resource lain.https://api.github.com

Ada satu jenis media kustom yang didukung untuk pemindaian kode REST API, .application/sarif+json

Anda dapat menggunakan jenis media ini dengan permintaan GET yang dikirim ke titik akhir. Saat Anda menggunakan jenis media ini dengan operasi ini, respons menyertakan subset data aktual yang diunggah untuk analisis yang ditentukan, bukan ringkasan analisis yang dikembalikan saat Anda menggunakan jenis media default. Respons juga menyertakan data tambahan seperti properti dan . Data diformat sebagai SARIF versi 2.1.0./analyses/{analysis_id}github/alertNumbergithub/alertUrl

Berikut ini adalah contoh perintah cURL yang menggunakan API untuk mencantumkan pemberitahuan pemindaian kode untuk organisasi:

```

curl -L \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <YOUR-TOKEN>" \
  -H "X-GitHub-Api-Version: 2022-11-28" \
  https://api.github.com/orgs/ORG/code-scanning/alerts

```

Tinjau [dokumen GitHub REST API](https://docs.github.com/rest/reference/code-scanning) untuk informasi selengkapnya tentang penggunaan API pemindaian kode.


## Kode QL CLI

CodeQL CLI adalah produk mandiri yang dapat Anda gunakan untuk menganalisis kode. Tujuan utamanya adalah untuk menghasilkan representasi basis data dari basis kode, basis data CodeQL. Setelah database siap, Anda dapat mengkuerinya secara interaktif, atau menjalankan serangkaian kueri untuk menghasilkan serangkaian hasil dalam format SARIF dan mengunggah hasilnya ke GitHub.com. CodeQL CLI gratis untuk digunakan pada repositori publik yang dikelola di GitHub.com, dan tersedia untuk digunakan pada repositori privat yang dimiliki oleh pelanggan dengan lisensi Keamanan Tingkat Lanjut. Unduh bundel CodeQL dari https://github.com/github/codeql-action/releases.

Bundel tersebut berisi:

* Produk CodeQL CLI
* Versi kueri dan pustaka yang kompatibel dari https://github.com/github/codeql
* Versi prakompilasi dari semua kueri yang disertakan dalam bundel

Anda harus selalu menggunakan bundel CodeQL, karena ini memastikan kompatibilitas dan juga memberikan kinerja yang jauh lebih baik daripada unduhan terpisah dari CodeQL CLI dan checkout kueri CodeQL.


## Analisis pemindaian kode dengan GitHub Actions
Untuk menggunakan GitHub Actions untuk mengunggah file SARIF pihak ketiga ke repositori, Anda memerlukan alur kerja GitHub Actions. Alur kerja GitHub Actions adalah proses otomatis, terdiri dari satu atau beberapa pekerjaan, dikonfigurasi sebagai file. Alur kerja disimpan di direktori untuk repositori Anda..yml.github/workflows

Alur kerja Anda menggunakan tindakan, yang merupakan bagian dari repositori. Alur kerja ini mencakup parameter input yang dapat Anda gunakan untuk mengonfigurasi unggahan.upload-sarifgithub/codeql-action

Parameter input utama adalah , yang mengonfigurasi file atau direktori file SARIF yang akan diunggah. Direktori atau jalur file relatif terhadap akar repositori.sarif-file

Tindakan dapat dikonfigurasi untuk berjalan saat peristiwa dan terjadi.upload-sarifpushscheduled

Contoh ini menguraikan elemen file action yml:upload-sarif

```
name: 'Code Scanning : Upload SARIF'
description: 'Upload the analysis results'
author: 'GitHub'
inputs:
  sarif_file:
    description: |
      The SARIF file or directory of SARIF files to be uploaded to GitHub code scanning.
      See https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/
      uploading-a-sarif-file-to-github#uploading-a-code-scanning-analysis-with-github-actions
      for information on the maximum number of results and maximum file size supported by code scanning.
    required: false
    default: '../results'
  checkout_path:
    description: "The path at which the analyzed repository was checked out. 
    Used to relativize any absolute paths in the uploaded SARIF file."
    required: false
    default: ${{ github.workspace }}
  token:
    default: ${{ github.token }}
  matrix:
    default: ${{ toJson(matrix) }}
  category:
    description: String used by Code Scanning for matching the analyses
    required: false
  wait-for-processing:
    description: If true, the Action will wait for the uploaded SARIF to be processed before completing.
    required: true
    default: "false"
runs:
  using: 'node12'
  main: '../lib/upload-sarif-action.js'
```

Setiap kali hasil pemindaian kode baru diunggah, hasilnya diproses dan pemberitahuan ditambahkan ke repositori. GitHub menggunakan properti dalam file SARIF untuk menampilkan pemberitahuan. Misalnya, untuk mencegah pemberitahuan duplikat untuk masalah yang sama, pemindaian kode menggunakan sidik jari untuk mencocokkan hasil di berbagai eksekusi sehingga hanya muncul sekali dalam eksekusi terbaru untuk cabang yang dipilih. File SARIF yang dibuat oleh alur kerja analisis CodeQL menyertakan data sidik jari ini di lapangan. Jika Anda mengunggah file SARIF menggunakan tindakan dan data ini hilang, GitHub mencoba mengisi bidang dari file sumber.partialFingerprintsupload-sarifpartialFingerprints

Jika file SARIF Anda tidak menyertakan , tindakan akan menghitung bidang untuk Anda dan mencoba mencegah peringatan duplikat. GitHub hanya dapat membuat ketika repositori berisi file SARIF dan kode sumber yang digunakan dalam analisis statis.partialFingerprintsupload-sarifpartialFingerprintspartialFingerprints

Upload SARIF mendukung maksimal 5000 hasil per upload. Hasil apa pun yang melebihi batas ini akan diabaikan. Jika alat menghasilkan terlalu banyak hasil, Anda harus memperbarui konfigurasi untuk berfokus pada hasil untuk aturan atau kueri yang paling penting.

Untuk setiap upload, upload SARIF mendukung ukuran maksimum 10 MB untuk file SARIF yang dikompresi gzip. Setiap upload yang melebihi batas ini akan ditolak. Jika file SARIF Anda terlalu besar karena berisi terlalu banyak hasil, Anda harus memperbarui konfigurasi untuk fokus pada hasil untuk aturan atau kueri yang paling penting.

## Unggah file SARIF yang dihasilkan di luar repositori Anda

Anda juga dapat membuat alur kerja baru yang mengunggah file SARIF setelah Anda menerapkannya ke repositori Anda. Ini berguna ketika file SARIF dibuat sebagai artefak di luar repositori Anda.

Dalam contoh berikut, alur kerja berjalan setiap kali penerapan didorong ke repositori. Tindakan menggunakan properti untuk menentukan apakah perubahan telah terjadi.partialFingerprints

Selain berjalan saat penerapan didorong, alur kerja dijadwalkan untuk berjalan sekali seminggu. Alur kerja ini mengunggah file yang terletak di akar repositori. Anda juga dapat memodifikasi alur kerja ini untuk mengunggah direktori file SARIF. Misalnya, Anda dapat menempatkan semua file SARIF di direktori di akar repositori Anda yang dipanggil dan mengatur parameter input tindakan ke .results.sarifsarif-outputsarif_filesarif-output

```
name: "Upload SARIF"

// Run workflow each time code is pushed to your repository and on a schedule. 
//The scheduled workflow runs every Thursday at 15:45 UTC.

on:
  push:
  schedule:
    - cron: '45 15 * * 4'

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
  steps:
    # This step checks out a copy of your repository.
    - name: Checkout repository
      uses: actions/checkout@v2
    - name: Upload SARIF file
      uses: github/codeql-action/upload-sarif@v1
      with:
        # Path to SARIF file relative to the root of the repository
        sarif_file: results.sarif

```
## Mengunggah file SARIF yang dihasilkan sebagai bagian dari alur kerja CI

Jika Anda membuat file SARIF pihak ketiga sebagai bagian dari alur kerja integrasi berkelanjutan (CI), Anda dapat menambahkan tindakan sebagai langkah setelah menjalankan pengujian CI. Jika Anda belum memiliki alur kerja CI, Anda dapat membuatnya menggunakan alur kerja awal di repositori https://github.com/actions/starter-workflows.upload-sarif

Dalam contoh ini, alur kerja berjalan setiap kali penerapan didorong ke repositori. Tindakan menggunakan properti untuk menentukan apakah perubahan telah terjadi. Selain berjalan saat penerapan didorong, alur kerja dijadwalkan untuk berjalan sekali seminggu.partialFingerprints

Contoh ini menunjukkan alat analisis statis ESLint sebagai langkah dalam alur kerja. Langkah ini menjalankan alat ESLint dan mengeluarkan file. Alur kerja kemudian mengunggah file ke GitHub menggunakan tindakan.Run ESLintresults.sarifresults.sarifupload-sarif

```
  name: "ESLint analysis"

// Run workflow each time code is pushed to your repository and on a schedule.
// The scheduled workflow runs every Wednesday at 15:45 UTC.
on:
  push:
  schedule:
    - cron: '45 15 * * 3'

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v2
      - name: Run npm install
        run: npm install
      // Runs the ESlint code analysis
      - name: Run ESLint
        // eslint exits 1 if it finds anything to report
        run: node_modules/.bin/eslint build docs lib script spec-main -f node_modules/@microsoft/eslint-formatter-sarif/sarif.js -o results.sarif || true
      // Uploads results.sarif to GitHub repository using the upload-sarif action
      - uses: github/codeql-action/upload-sarif@v1
        with:
          // Path to SARIF file relative to the root of the repository
          sarif_file: results.sarif
```

# Mengonfigurasi pemindaian kode

Anda dapat mengonfigurasi cara GitHub memindai kode dalam proyek Anda untuk kerentanan dan kesalahan. Saat Anda memilih konfigurasi Anda sendiri, Anda menghemat waktu dan memutuskan frekuensi pemindaian kode terbaik untuk proyek Anda. Dalam unit ini, Anda akan mempelajari dasar-dasar konfigurasi pemindaian kode. Anda juga akan mempelajari cara mengonfigurasi frekuensi pemindaian dan menjadwalkannya agar paling sesuai dengan kebutuhan repositori dan pengembangan Anda.

Seperti yang telah kita bahas di unit sebelumnya, Anda dapat menjalankan pemindaian kode di GitHub, menggunakan GitHub Actions, atau dari sistem integrasi berkelanjutan (CI) Anda. Memilih opsi Penyiapan lanjutan di GitHub menghasilkan file alur kerja yang dapat disesuaikan yang kemudian dapat Anda terapkan langsung ke repositori Anda. Anda biasanya tidak perlu mengedit alur kerja ini. Namun, jika perlu, Anda dapat menyesuaikan beberapa pengaturan.

Misalnya, Anda dapat mengedit alur kerja analisis CodeQL GitHub untuk menentukan frekuensi pemindaian, bahasa atau direktori yang akan dipindai, dan apa yang dicari oleh pemindaian kode CodeQL dalam kode Anda. Anda mungkin juga perlu mengedit alur kerja analisis CodeQL jika Anda menggunakan serangkaian perintah tertentu untuk mengkompilasi kode Anda. Analisis CodeQL hanyalah salah satu jenis pemindaian kode yang dapat Anda lakukan di GitHub. GitHub Marketplace berisi beberapa alur kerja pemindaian kode lainnya.

## Beralih dari Default ke Pengaturan Pemindaian Kode Lanjutan

Jika Anda sudah memiliki repositori yang disiapkan untuk menggunakan pemindaian kode menggunakan metode penyiapan default, Anda dapat beralih ke menggunakan Penyiapan lanjutan di pengaturan. Arahkan ke bagian Pemindaian kode di bawah Pengaturan > Keamanan dan analisis kode, lalu pilih ikon luapan tiga titik (...). Di menu drop-down, pilih Beralih ke lanjutan, lalu ikuti petunjuk untuk menonaktifkan CodeQL dan aktifkan kembali dengan file alur kerja yang dihasilkan penyiapan lanjutan.

# Mengedit alur kerja pemindaian kode

GitHub menyimpan file alur kerja di direktori .github/workflows repositori Anda. Anda dapat menemukan alur kerja yang telah Anda tambahkan dengan mencari nama filenya. Misalnya, secara default, file alur kerja untuk pemindaian kode CodeQL disebut codeql-analysis.yml.

Ikuti langkah-langkah berikut untuk mengedit file alur kerja:

1. Untuk membuka editor alur kerja, pilih ikon Edit di sudut kanan atas tampilan file.

![image](https://github.com/user-attachments/assets/94550bc1-02a6-449f-aa30-4f3869f40a6b)


2. Lakukan pengeditan Anda.
3. Setelah Anda mengedit file, pilih Terapkan perubahan dan lengkapi formulir Terapkan perubahan. Anda dapat memilih untuk melakukan commit langsung ke cabang saat ini, atau membuat cabang baru dan memulai pull request.

![image](https://github.com/user-attachments/assets/7cb5e73c-7718-4952-9b5c-ae260933e120)

Tinjau bagian berikut untuk beberapa opsi konfigurasi pemindaian kode umum.

# Mengonfigurasi frekuensi

Pengeditan umum pada file alur kerja adalah menyesuaikan frekuensi pemindaian kode terjadi. Anda dapat mengonfigurasi alur kerja analisis CodeQL untuk memindai kode sesuai jadwal atau ketika peristiwa tertentu terjadi di repositori. Anda juga dapat mengedit file alur kerja untuk memindai kode saat seseorang mendorong perubahan, dan setiap kali permintaan pull dibuat. Menyesuaikan frekuensi ini mencegah pengembang memasukkan kerentanan dan kesalahan baru ke dalam kode. Memindai kode sesuai jadwal memberi tahu Anda tentang kerentanan dan kesalahan terbaru yang ditemukan GitHub, peneliti keamanan, dan komunitas. Bahkan ketika pengembang tidak secara aktif memelihara repositori.

## Pindai saat Push
Secara default, alur kerja analisis CodeQL menggunakan peristiwa untuk memicu pemindaian kode pada setiap dorongan ke cabang default repositori dan cabang yang dilindungi. Agar pemindaian kode dipicu pada cabang tertentu, alur kerja harus ada di cabang tersebut. Jika Anda memindai push, hasilnya muncul di tab Keamanan untuk repositori Anda.on:push

Selain itu, ketika pemindaian mengembalikan hasil yang dapat dipetakan ke permintaan pull terbuka, pemberitahuan ini secara otomatis muncul pada permintaan pull di tempat yang sama dengan pemberitahuan permintaan pull lainnya. Pemberitahuan diidentifikasi dengan membandingkan analisis kepala cabang yang ada dengan analisis untuk cabang target.on:push

## Pindai di PR

Alur kerja analisis CodeQL default menggunakan peristiwa untuk memicu pemindaian kode pada permintaan pull yang ditargetkan terhadap cabang default. Jika permintaan pull berasal dari fork privat, peristiwa hanya dipicu jika Anda telah memilih opsi "Jalankan alur kerja dari permintaan pull fork" di pengaturan repositori. Jika Anda memindai permintaan pull, hasilnya muncul sebagai pemberitahuan dalam pemeriksaan permintaan tarik.pull_requestpull_request

Jika Anda menggunakan pemicu, yang dikonfigurasi untuk memindai penerapan penggabungan permintaan pull daripada penerapan kepala, ini menghasilkan hasil yang lebih efisien dan akurat daripada memindai kepala cabang pada setiap push. Namun, jika Anda menggunakan sistem CI/CD yang tidak dapat dikonfigurasi untuk memicu permintaan pull, Anda masih dapat menggunakan pemicu sehingga pemindaian kode memetakan hasilnya untuk membuka permintaan pull di cabang dan menambahkan pemberitahuan sebagai anotasi pada permintaan pull.pull_requeston:push

# Tentukan tingkat keparahan yang menyebabkan kegagalan pemeriksaan permintaan pull

Secara default, hanya pemberitahuan dengan tingkat keparahan atau tingkat keparahan keamanan atau menyebabkan kegagalan pemeriksaan permintaan tarik. Kegagalan permintaan tarik tidak menghentikan pemindaian kode, tetapi mewakili pemblokir saat mencoba menggabungkan kode. Anda dapat menemukan daftar kegagalan permintaan pull di tab Pemberitahuan pemindaian kode di bawah Keamanan repositori Anda. Dalam pengaturan repositori Anda, Anda dapat mengubah tingkat keparahan pemberitahuan dan tingkat keparahan keamanan yang menyebabkan kegagalan pemeriksaan permintaan pull.ErrorCriticalHigh

1. Di GitHub.com, navigasikan ke halaman utama repositori. Di bawah nama repositori Anda, pilih Pengaturan.

![image](https://github.com/user-attachments/assets/07429a5d-d88c-46ac-9fcd-af8f7d613528)

2. Di bilah sisi kiri, pilih Keamanan dan analisis kode.

![image](https://github.com/user-attachments/assets/8772bf1b-b4f2-4a6b-97a8-a97f0357a691)

3. Di bagian Pemindaian kode di bawah Aturan perlindungan, gunakan menu drop-down untuk memilih tingkat keparahan yang ingin Anda picu kegagalan pemeriksaan permintaan pull.

![image](https://github.com/user-attachments/assets/372e7eec-fc4f-4344-9cc4-283e608d7e96)

# Hindari pemindaian permintaan pull yang tidak perlu

Anda mungkin ingin menghindari pemindaian kode yang dipicu pada permintaan pull tertentu yang ditargetkan terhadap cabang default, terlepas dari file mana yang telah diubah. Anda dapat mengonfigurasi pengaturan ini dengan menentukan atau dalam alur kerja pemindaian kode. Misalnya, jika satu-satunya perubahan dalam permintaan pull adalah pada file dengan ekstensi file atau Anda dapat menggunakan array berikut.on:pull_request:paths-ignoreon:pull_request:paths.md.txtpaths-ignore

```
on:
   push:
      branches: [main, protected]
   pull_request:
      branches: [main]
      paths-ignore:
         - '**/*.md'
         - '**/*.txt'
```

# Sesuaikan jadwal pemindaian

Jika Anda menggunakan alur kerja analisis CodeQL default, alur kerja memindai kode di repositori Anda seminggu sekali pada hari dan waktu yang dibuat secara acak, selain pemindaian yang dipicu oleh peristiwa. Untuk menyesuaikan jadwal ini, edit nilai dalam alur kerja.cron

Contoh berikut menunjukkan alur kerja analisis CodeQL untuk repositori dengan cabang default yang disebut dan satu cabang yang dilindungi yang disebut :mainprotected

```
on:
   push:
      branches: [main, protected]
   pull_request:
      branches: [main]
   schedule:
      - cron: '20 14 * * 1'
```

Alur kerja ini memindai:
* Setiap dorongan ke cabang default dan cabang yang dilindungi
* Setiap permintaan pull ke cabang default
* Cabang default setiap hari Senin pukul 14:20 UTC


# Mengonfigurasi latihan pemindaian kode

Latihan ini memeriksa pengetahuan Anda tentang mengonfigurasi pemindaian kode untuk repositori Anda.Latihan GitHub ini dinilai secara otomatis setelah Anda mencoba solusi untuk tantangan tersebut. Hasil tindakan Anda, serta umpan balik yang bermanfaat, disediakan secara real-time dalam log alur kerja.Berikut adalah beberapa tips bermanfaat sebelum Anda memulai latihan:grade-learner

* Baca bagian Tentang latihan ini di README repositori latihan untuk memahami cara kerja latihan.
* Ikuti langkah-langkah yang disediakan di bagian Instruksi untuk berhasil menyelesaikan latihan.
* Untuk melihat hasil latihan Anda, navigasikan ke tab Tindakan repositori kloning Anda dan klik eksekusi terbaru pada alur kerja Penilaian.
* Terjebak pada apa yang harus dilakukan? Kunjungi kembali konten di unit terakhir atau lihat bagian Sumber daya yang berguna di README repositori latihan untuk beberapa sumber daya tambahan.​

Skrip penilaian ada di bawah . Anda tidak perlu memodifikasi alur kerja ini untuk menyelesaikan latihan ini. Mengubah konten dalam alur kerja ini dapat merusak kemampuan latihan untuk memvalidasi tindakan Anda, memberikan umpan balik, atau menilai hasil..github/workflows/grading.yml

Latihan ini merupakan tantangan berdasarkan konten yang tercakup dalam modul ini. Mungkin perlu beberapa upaya untuk menyelesaikan latihan. Anda dapat mengunjungi kembali konten sebelumnya dalam modul ini, atau menavigasi ke beberapa sumber daya tambahan yang disediakan sebanyak yang Anda inginkan untuk menemukan solusinya.​Setelah Anda menyelesaikan latihan di GitHub, kembali ke sini untuk:

* Pemeriksaan pengetahuan cepat
* Ringkasan dari apa yang telah Anda pelajari
* Lencana untuk menyelesaikan modul ini

# Aktifkan CodeQL untuk mengamankan kode sumber Anda

Memastikan keamanan kode sumber aplikasi adalah langkah penting dalam pengembangan perangkat lunak modern. Dalam kursus Keterampilan GitHub ini, Anda akan belajar menggunakan pemindaian kode GitHub untuk mengidentifikasi, menyelesaikan, dan mencegah pola pengkodean yang tidak aman.

## Selamat datang

Selamat datang di "Pengantar CodeQL"! 👋

Dalam kursus ini, kita akan mengeksplorasi menggunakan pemindaian kode GitHub, yang didukung oleh [CodeQL,](https://codeql.github.com/) untuk mengidentifikasi praktik pengkodean umum yang dapat menyebabkan kerentanan keamanan. Selama kursus ini, kami akan mengaktifkan pemindaian kode di repositori Anda untuk mengidentifikasi, memperbaiki, dan mencegah kerentanan.

Pemindaian kode adalah bagian dari rangkaian produk [GitHub Advanced Security (GHAS).](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security) Semua fitur Advanced Security 100% gratis untuk repositori publik open source.

* Untuk siapa ini: Pengembang, insinyur keamanan, pengelola sumber terbuka.
* Yang akan Anda pelajari: Kami akan menunjukkan kepada Anda cara mengaktifkan pemindaian kode dan mengidentifikasi kerentanan injeksi SQL dengan CodeQL.
* Apa yang akan Anda buat: Alur pengembangan perangkat lunak aman yang memungkinkan Anda mengidentifikasi dan mencegah kerentanan keamanan baru diperkenalkan ke dalam kode produksi Anda.
* Prasyarat: Dalam kursus ini, Anda memerlukan pengetahuan dasar tentang konsep GitHub seperti permintaan pull, GitHub Actions, dan kode sumber. Anda juga harus terbiasa dengan konsep Pengujian Keamanan Aplikasi Statis (SAST). Jangan khawatir, kami akan mendemistifikasi bagian-bagian yang kompleks untuk Anda 🙂.
* Berapa lama: Kursus ini terdiri dari empat langkah dan membutuhkan waktu kurang dari 30 menit untuk menyelesaikannya.

## Ringkasan

Dalam modul ini, Anda mempelajari cara mengaktifkan dan mengonfigurasi pemindaian kode untuk repositori Anda. Pemindaian kode bekerja dengan tindakan GitHub CodeQL terintegrasi atau dengan alat pihak ketiga. Anda dapat menjadwalkan atau memicunya berdasarkan peristiwa tertentu, menghemat waktu dan memastikan kode Anda tetap bebas dari kesalahan dan kerentanan keamanan. Tanpa pemindaian kode, Anda perlu memverifikasi basis kode secara manual, yang dapat memakan banyak waktu dan memiliki potensi kesalahan yang lebih tinggi. Pemindaian kode memperingatkan Anda tentang masalah apa pun dan memungkinkan Anda meninjau masalah ini di satu lokasi.

## Pelajari lebih lanjut
Berikut adalah beberapa tautan ke informasi selengkapnya tentang pemindaian kode:

* [Pelajari selengkapnya tentang Keamanan Tingkat Lanjut GitHub](https://docs.github.com/get-started/learning-about-github/about-github-advanced-security)
* [Pelajari selengkapnya tentang GitHub Actions](https://docs.github.com/actions/learn-github-actions/understanding-github-actions)
* [Pelajari lebih lanjut cara menggunakan file SARIF dengan Pemindaian Kode](https://docs.github.com/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning)
* [Pemecahan masalah pemindaian kode](https://docs.github.com//code-security/code-scanning/troubleshooting-code-scanning)
* [Titik akhir REST API untuk pemindaian kode](https://docs.github.com/rest/code-scanning/code-scanning)
