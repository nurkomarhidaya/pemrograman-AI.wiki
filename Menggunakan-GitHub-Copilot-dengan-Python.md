GitHub Copilot adalah pemrogram pasangan AI yang menawarkan saran bergaya pelengkapan otomatis saat Anda membuat kode dengan Python.

## Tujuan pembelajaran

Di akhir modul ini, Anda dapat:
* Aktifkan ekstensi GitHub Copilot di Visual Studio Code.
* Buat perintah yang dapat menghasilkan saran berguna dari GitHub Copilot.
* Gunakan GitHub Copilot untuk meningkatkan proyek Python.

## Prasyarat
* Pemahaman dasar tentang Python, seperti variabel dan kondisional
* Kemampuan untuk menggunakan Git dan GitHub untuk kontrol versi
* Layanan GitHub Copilot diaktifkan

# Perkenalan

GitHub Copilot adalah mitra pengkodean AI yang memberikan saran pelengkapan otomatis saat Anda membuat kode. Anda mendapatkan saran dari Copilot dengan mengetik kode atau menjelaskannya dalam bahasa alami.

Copilot menganalisis file Anda dan file terkait, menawarkan saran di editor teks Anda. Ini menggunakan OpenAI Codex, sistem AI baru yang dikembangkan oleh OpenAI, untuk membantu memperoleh konteks dari kode dan komentar tertulis, dan kemudian menyarankan baris baru atau seluruh fungsi.

GitHub Codespaces adalah lingkungan pengembang yang dihosting yang beroperasi di cloud yang dapat dijalankan dengan Visual Studio Code. Anda dapat menyesuaikan pengalaman pengembangan untuk proyek pengembangan apa pun di GitHub, menginstal ketergantungan, pustaka, dan bahkan ekstensi dan pengaturan Visual Studio Code.

# Skenario: Meningkatkan proyek

Sebagai pengembang, Anda ingin menjadi lebih produktif saat mengetik kode untuk proyek baru dan yang sudah ada. Untuk tugas ini, Anda ingin mengetahui apakah asisten AI adalah yang Anda butuhkan untuk meningkatkan alur kerja pengembang Anda dalam penulisan kode, dokumentasi, pengujian, dan banyak lagi.

Dalam modul ini, Anda mempelajari cara menggunakan GitHub Copilot untuk memodifikasi proyek dengan menggunakan prompt untuk menyesuaikan API Python. Anda juga mempelajari cara menggunakan saran langsung setelah mengetik kode awal.

Pada akhir modul ini, Anda memiliki:

* Mengonfigurasi repositori GitHub di Codespaces dan menginstal ekstensi GitHub Copilot.
* Perintah yang dibuat untuk menghasilkan saran dari GitHub Copilot.
* Mempelajari cara menerapkan GitHub Copilot untuk meningkatkan proyek Python Anda.

# Apa tujuan utamanya?
Setelah berhasil menyelesaikan modul ini, Anda dapat menggunakan prompt untuk menyesuaikan proyek Python dengan GitHub Copilot di GitHub Codespaces.

# Prasyarat

Keterampilan
* Pemahaman dasar tentang Python dan editor teks.
* Pemahaman dasar tentang Git dan GitHub Fundamentals. Khususnya, menjalankan perintah dasar seperti dan .gitgit addgit push

# Apa itu GitHub Copilot?

Seringkali, ketika Anda menulis kode, Anda perlu berkonsultasi dengan dokumentasi resmi atau halaman web lain untuk mengingat sintaks atau cara memecahkan masalah. Anda juga dapat menghabiskan waktu berjam-jam untuk mencoba menyelesaikan masalah saat kode tidak berfungsi. Selain itu, Anda juga menghabiskan waktu untuk menulis tes dan dokumentasi. Semua tugas ini memakan waktu. Agar lebih efisien, Anda dapat menggunakan cuplikan kode atau mengandalkan alat di lingkungan pengembangan terintegrasi (IDE) Anda. Tapi apakah ada cara yang lebih baik?

# Bagaimana cara kerjanya?

GitHub Copilot adalah asisten AI yang Anda gunakan dari dalam IDE yang mampu menghasilkan kode dan banyak lagi. GitHub Copilot menggunakan petunjuk. Prompt adalah teks bahasa alami yang Anda ketik. Copilot menggunakan teks untuk memberikan saran berdasarkan apa yang Anda ketik.

Perintah dapat terlihat seperti contoh berikut:

```plaintext

```

```plaintext
# Create a web API using FastAPI with a route to products.
```

Copilot kemudian menggunakan perintah untuk menghasilkan respons yang dapat Anda pilih untuk diterima atau ditolak. Respons terhadap perintah mungkin terlihat seperti kode berikut:

```plaintext
from fastapi import FastAPI
app = FastAPI()

@app.get("/products")
def read_products():
    return []

```

# Cara mengenali perintah
Copilot dapat mengetahui bahwa sesuatu adalah prompt atau instruksi jika Anda:

* Ketikkan sebagai komentar dalam file kode dengan file yang diakhiri seperti .py atau .js.
* Ketik teks dalam file markdown dan tunggu beberapa detik hingga Copilot mengembalikan tanggapan.

# Menerima saran

Apa yang Anda dapatkan dari Copilot adalah saran, atau teks yang menampilkan dirinya sebagai kode abu-abu, jika Anda menggunakan warna hitam sebagai warna teks. Untuk menerima saran tersebut, Anda perlu menekan tombol.Tab

Copilot mungkin menyarankan lebih dari satu hal. Dalam hal ini, Anda dapat beralih di antara saran dengan menggunakan , dan memilih yang paling tepat.Ctrl + Enter


# Latihan - Menyiapkan GitHub Copilot untuk bekerja dengan Visual Studio Code

Dalam latihan ini, kami membuat repositori baru menggunakan templat GitHub untuk aplikasi web frontend portofolio pribadi Python.

# Mengakses GitHub Copilot

Untuk menggunakan GitHub Copilot, Anda harus menyelesaikan langkah-langkah berikut:

1. Akun GitHub:
* Jika perlu, buat akun GitHub.
* Copilot adalah layanan GitHub, jadi Anda memerlukan akun GitHub untuk menggunakannya.

2. Periksa Akses Copilot:
* Periksa [paket harga Copilot](https://github.com/features/copilot/plans) untuk situasi Anda.
* Untuk pembelajaran, opsi Copilot Free dengan batas penggunaan sudah cukup. Ini termasuk:
1. Akses ke penyelesaian kode sebaris
2. Pengeditan multi-file
3. Obrolan Copilot
4. Memilih model multitple
5. Dukungan di semua editor dan di github.com

```plaintext
Pendidik, Pelajar, dan pengelola sumber terbuka terpilih dapat menerima Copilot Pro secara gratis, pelajari caranya di: https://aka.ms/Copilot4Students
```

3. Verifikasi Akses Copilot Diaktifkan:
* Di GitHub, buka profil Anda, lalu buka Pengaturan.
* Di navigasi kiri, pilih Copilot.
* Pastikan Copilot aktif dan Obrolan Copilot di IDE diaktifkan.

4. Instal ekstensi:
* Ekstensi tersedia untuk IDE utama seperti Visual Studio, Visual Studio Code, JetBrains IDE, VIM, dan XCode.
* Cukup cari di pasar ekstensi IDE Anda dan instal.GitHub Copilot


# Penyiapan lingkungan
Pertama, Anda perlu meluncurkan lingkungan Codespaces, yang telah dikonfigurasi sebelumnya dengan ekstensi GitHub Copilot.

1. Buka [Codespace dengan lingkungan yang telah dikonfigurasi sebelumnya](https://codespaces.new/MicrosoftDocs/mslearn-copilot-codespaces-python) di browser Anda.
2. Pada halaman Buat codespace, tinjau pengaturan konfigurasi codespace, lalu pilih Buat codespace baru.
3. Tunggu hingga ruang kode dimulai. Proses startup ini bisa memakan waktu beberapa menit.
4. Latihan yang tersisa dalam proyek ini berlangsung dalam konteks wadah pengembangan ini.

```plaintext
Penting
Semua akun GitHub dapat menggunakan Codespaces hingga 60 jam gratis setiap bulan dengan 2 instans inti. Untuk informasi selengkapnya, lihat [GitHub Codespaces bulanan termasuk penyimpanan dan jam inti](https://docs.github.com/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces#monthly-included-storage-and-core-hours-for-personal-accounts).
```

# Python Web API
Setelah selesai, Codespaces dimuat dengan bagian terminal di bagian bawah. Codespaces menginstal semua ekstensi yang diperlukan di kontainer Anda. Setelah penginstalan paket selesai, Codespaces menjalankan perintah untuk memulai aplikasi web Anda berjalan di dalam Codespace Anda.uvicorn

Ketika aplikasi web berhasil dimulai, pesan di terminal menunjukkan bahwa server berjalan pada port 8000 dalam Codespace Anda.

# Menguji API

Di tab Browser Sederhana Codespace Anda, pada halaman API Python dalam Kontainer, pilih tombol Coba. Halaman FastAPI terbuka di tab Browser Sederhana yang memungkinkan Anda berinteraksi dengan API dengan mengirim permintaan menggunakan halaman yang didokumentasikan sendiri.

Untuk menguji API, pilih tombol POST lalu tombol Coba. Gulir ke bawah tab dan pilih Jalankan. Jika Anda menggulir tab ke bawah lebih jauh, Anda dapat melihat respons terhadap permintaan sampel Anda.





