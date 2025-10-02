1.Mengapa memilih konfigurasi col di tiap breakpoint?
Supaya layout tetap nyaman:
Mobile → 1 kolom (mudah dibaca).
Tablet → 2 kolom (lebih efisien).
Desktop → 3 kolom (seperti Instagram asli, tampil banyak konten sekaligus).

2.Bagaimana memastikan tombol Follow/Edit mudah di mobile?
Pendekatan mobile-first:
Tombol diletakkan dekat username jadi tidak perlu di scroll.
Ukuran klik cukup besar yaitu ±44px.
Styling sederhana dan jelas.

3.Jika postingan bertambah jadi 50, apa potensi masalah & solusinya?
loading lambat, scroll terlalu panjang.
Solusinya pakai lazy loading gambar.
Grid tetap responsif, layout tidak pecah.
Bisa tambahkan pagination / infinite scroll untuk skala besar.