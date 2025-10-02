1.Pada layout profile instagram tadi, digunakan grid-cols-1 sm:grid-cols-2 md:grid-cols-3.
grid-cols-1 → default untuk mobile, supaya foto ditampilkan satu per baris (lebih mudah dibaca di layar kecil).
sm:grid-cols-2 → mulai layar kecil ke atas, dua kolom, sehingga lebih efisien memanfaatkan space layar.
md:grid-cols-3 → di layar lebih besar (tablet/laptop), tiga kolom seperti layout Instagram asli.
Gap kecil (gap-1) dipilih supaya jarak antar gambar tidak terlalu besar dan mirip tampilan Instagram grid. Jadi keputusan ini didasari pada mobile-first serta meniru UX Instagram yang padat tapi tetap rapi.

2.Dengan utility responsive seperti sm:, md:, lg: kita bisa menyesuaikan layout tanpa menulis media query manual.
Prinsipnya: start dari layout paling sederhana di mobile, lalu tambah kompleksitas di layar lebih besar dengan breakpoint utility.

3.tility classes (Tailwind):
Cepat dipakai, konsisten, langsung terlihat hasilnya.
Memudahkan responsive design tanpa bikin file CSS tambahan.
Tidak bisa membuat HTML tampak panjang dan banyak class.

Component CSS tersendiri (custom class / extract di @apply):
HTML jadi lebih bersih, class lebih sedikit.
Cocok untuk styling yang sering dipakai ulang (misalnya button, card).
Tidak Butuh file CSS tambahan dan sedikit lebih banyak setup.
Jadi trade-off nya antara kecepatan & fleksibilitas vs kebersihan & reusability (component CSS). Biasanya dipakai kombinasi: utility untuk layout, component CSS untuk elemen yang sering dipakai berulang.
