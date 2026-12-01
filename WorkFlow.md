<h1 align="center">Network Traffic Analysis Workflow</h1>
<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/237bc753-f09a-4c0a-b729-ec9c32d8a99a" />
</p>

## Ingest Traffic (Mengambil data Lalu Lintas)
Setelah kita menentukan lokasi penempatan, mulailah menangkap trafik. Gunakan filter penangkapan jika kita sudah memiliki gambaran tentang apa yang kita cari.

## Reduce Noise by Filtering (mengurangi data yang tidak perlu menggunakan Filter)
Merekam lalu lintas suatu tautan, terutama yang berada di lingkungan produksi, dapat sangat berisik. Setelah kita menyelesaikan perekaman awal, upaya untuk menyaring lalu lintas yang tidak perlu dari tampilan kita dapat mempermudah analisis.

## Analyze & Explore (jelajahi dan analisa data)
Sekaranglah saatnya untuk mulai mengumpulkan data yang relevan dengan masalah yang sedang kita selidiki. Perhatikan host tertentu, protokol, bahkan hal-hal spesifik seperti flag yang diatur dalam header TCP. Pertanyaan-pertanyaan berikut akan membantu kita:
- Apakah lalu lintas data dienkripsi atau berupa teks biasa? Haruskah dienkripsi?
- Apakah kita dapat melihat pengguna mencoba mengakses sumber daya yang seharusnya tidak dapat mereka akses?
- Apakah berbagai host saling berkomunikasi yang biasanya tidak mereka lakukan?

## Detect & Alert (Mendeteksi dan Peringatan)
- Apakah kita melihat kesalahan apa pun? Apakah ada perangkat yang tidak merespons padahal seharusnya merespons?
- Gunakan analisis kami untuk memutuskan apakah yang kita lihat bersifat jinak atau berpotensi berbahaya.
- Alat lain seperti IDS dan IPS dapat berguna pada tahap ini. Alat-alat ini dapat menjalankan heuristik dan tanda tangan terhadap lalu lintas untuk menentukan apakah ada sesuatu di dalamnya yang berpotensi berbahaya.

## Fix & Monitor (Perbaiki dan Pantau)
Perbaikan dan pemantauan bukanlah bagian dari siklus, tetapi harus disertakan dalam setiap alur kerja yang kita lakukan. Jika kita melakukan perubahan atau memperbaiki masalah, kita harus terus memantau sumber masalah tersebut untuk beberapa waktu guna menentukan apakah masalah tersebut telah teratasi.
