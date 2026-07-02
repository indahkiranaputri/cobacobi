# 🌟 Indah's Beauté Atelier

> **Proyek Akhir Mata Kuliah:** KAIT II (Administrasi Bisnis)
> **Program Studi:** Administrasi Bisnis
> **Semester:** Genap 2025/2026
> **Identitas:** Indah Kirana Putri NIM 209250134 Kelas ABI 6
> ### 🌐 Live Website Links
* **Halaman Utama (Customer):** [Klik di Sini](https://indahkiranaputri.github.io/IndahBeauteAtalier-OnlineStore/)
* **Halaman Login Admin:** [Klik di Sini](https://indahkiranaputri.github.io/IndahBeauteAtalier-OnlineStore/admin_login.html)

---

📌 Deskripsi Proyek
Indah's Beauté Atelier adalah sebuah *prototype platform e-commerce* fungsional, responsif, dan profesional yang dikembangkan khusus untuk memenuhi tugas akhir mata kuliah KAIT II. Platform ini mengintegrasikan aspek teknis *front-end development* modern dengan strategi manajemen bisnis kosmetik, kecantikan, dan *skincare* premium di era digital.

---

## 🛠️ Fitur Utama & Spesifikasi Teknis

### 1. Fitur Website (Client & Admin)
* **Responsive Layout:** Mengoptimalkan tampilan antarmuka di perangkat Mobile, Tablet, dan Desktop menggunakan CSS Media Queries, Flexbox, dan Grid.
* **Katalog & Detail Produk:** Menyajikan produk kecantikan pilihan dengan visual yang estetis dan modal detail produk.
* **Sistem Keranjang Belanja:** Fitur *Add to Cart, Update Quantity*, dan *Remove* yang terintegrasi secara *real-time*.
* **Persistent Data Storage:** Penyimpanan keranjang belanja menggunakan `localStorage` browser sehingga data tidak hilang saat halaman dimuat ulang.
* **Sistem Checkout Mandiri:** Form pengisian data pengiriman lengkap dengan simulasi perhitungan total belanja otomatis.
* **Dashboard Admin Terintegrasi:** Halaman khusus bagi manajemen untuk mengelola daftar produk, memantau perubahan stok, dan melihat ringkasan pesanan masuk.

### 2. Struktur Folder Proyek
```text
📁 UAS INDAH/
├── 📁 css/          -> Seluruh berkas styling (.css) termasuk admin_style.css
├── 📁 js/           -> Logika fungsional interaktif (.js) untuk keranjang & checkout
├── 📁 images/       -> Dokumentasi visual produk dan aset gambar pendukung
├── index.html       -> Halaman Utama / Katalog Produk
├── keranjang.html   -> Manajemen Keranjang Pengguna
├── checkout.html    -> Form Data Pengiriman & Simulasi Pembayaran
├── login.html       -> Pintu Masuk Autentikasi Admin
├── admin_dashboard.html -> Ringkasan Utama Panel Admin
├── admin_produk.html    -> Manajemen Katalog & Stok Produk
└── admin_pesanan.html   -> Laporan Riwayat Transaksi Masuk

3. Teknologi & Library yang Digunakan
HTML5 & CSS3 (Struktur & Desain Modern)

Vanilla JavaScript ES6+ (Logika Keranjang & LocalStorage)

Google Analytics Script (Dummy Integration): Tersemat di seluruh file HTML untuk simulasi pelacakan metrik bisnis.

💼 Dokumentasi Strategi Bisnis (Business Overview)
A. Value Proposition
"Empowering Your Natural Glow with Clean & Conscious Beauty."

Kami memposisikan diri sebagai kurator produk kecantikan premium yang mengutamakan keamanan bahan (organik & cruelty-free) guna memberikan pengalaman belanja yang eksklusif bagi setiap individu.

B. Segmentasi Pasar & Target Konsumen
Geografis: Masyarakat urban kelas menengah ke atas yang berdomisili di kota-kota besar Indonesia.

Demografis: Wanita (fokus utama Wanita usia 18–35 tahun), mahasiswa, pekerja kantoran, serta profesional muda.

Psikografis: Individu dengan gaya hidup modern yang menaruh perhatian tinggi pada kesehatan kulit, estetika visual, serta kenyamanan berbelanja online.

C. Analisis Pasar & Keunggulan Kompetitif
Analisis Pasar: Sektor beauty & personal care di Indonesia mengalami pertumbuhan masif. Konsumen kini jauh lebih selektif dalam memilih platform belanja yang tepercaya dan transparan mengenai informasi produk.

Keunggulan Kompetitif: Berbeda dari marketplace massal, konsep "Atelier" kami menawarkan kurasi produk yang lebih personal, alur belanja yang ringkas, serta performa website yang sangat cepat tanpa loading yang berat.

D. Revenue Stream & Strategi Harga
Revenue Stream: Penjualan langsung produk ritel (direct sales revenue) serta penyediaan paket bundel eksklusif di hari-hari besar (bundling package margins).
Strategi Harga: Menerapkan value-based pricing yang mencerminkan kualitas bahan produk premium namun tetap bersaing dengan harga ritel pasar resmi.

F. Rencana Optimasi Data (Web Analytics)
Melalui skrip Google Analytics yang disematkan (G-DUMMY123), metrik utama yang akan dipantau secara berkala untuk keputusan bisnis adalah:

Conversion Rate (CR): Tolok ukur efektivitas halaman checkout dalam mengubah pengunjung menjadi pembeli resmi.

Bounce Rate: Mengidentifikasi tingkat ketertarikan visual konsumen terhadap halaman katalog utama.
Cart Abandonment Rate: Menilai hambatan psikologis konsumen (misal: kendala form atau ongkos kirim) yang membuat mereka batal membeli produk setelah memasukkannya ke keranjang.

🚀 Panduan Instalasi Lokal
Unduh repositori ini dalam bentuk file ZIP atau jalankan perintah git clone.

Pastikan susunan folder css/, js/, dan images/ berada dalam direktori yang sama.

Klik dua kali pada file index.html untuk menjalankan platform di Google Chrome atau browser pilihan Anda.

Selesai.
