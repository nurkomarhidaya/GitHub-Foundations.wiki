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
```




