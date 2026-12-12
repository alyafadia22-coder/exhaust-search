# EXHAUST-SEARCH — Travelling Salesperson Problem

Media pembelajaran interaktif untuk memahami **Exhaustive Search** dalam menyelesaikan **Travelling Salesperson Problem (TSP)**.

## Fitur
- Animasi pemeriksaan rute satu per satu.
- Pilihan 4 sampai 8 kota.
- Visualisasi posisi kota dan garis rute.
- Pilihan kecepatan: pelan, normal, dan cepat.
- Tombol mulai, jeda, lanjut, dan buat ulang.
- Penghitung rute yang sudah diperiksa.
- Pembaruan rute terbaik sementara dan jarak minimum.
- Riwayat pemeriksaan rute.
- Penjelasan langkah algoritma dan pertumbuhan kompleksitas.

## Cara kerja
Kota A ditetapkan sebagai titik awal. Program membangkitkan seluruh permutasi kota lainnya, menghitung jarak perjalanan termasuk kembali ke A, lalu membandingkan seluruh total jarak. Jumlah rute yang diperiksa adalah `(n - 1)!`.

Contoh:
- 4 kota: 3! = 6 rute.
- 5 kota: 4! = 24 rute.
- 6 kota: 5! = 120 rute.
- 7 kota: 6! = 720 rute.
- 8 kota: 7! = 5.040 rute.

Jarak antarkota dibuat otomatis dan simetris untuk keperluan demonstrasi. Angka jarak merupakan satuan ilustratif, bukan jarak geografis sebenarnya.

## Menjalankan
Buka `index.html` di browser, pilih jumlah kota dan kecepatan, kemudian klik **Mulai pencarian**. Seluruh simulasi berjalan lokal di browser tanpa server atau API eksternal.

## GitHub Pages
Untuk menerbitkan website:
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`, lalu **Save**.
4. Tunggu deployment selesai. Jika repository memakai GitHub Actions, pastikan workflow Pages sudah aktif.

---
**EXHAUST-SEARCH** · Exhaustive Search Visualization for TSP
