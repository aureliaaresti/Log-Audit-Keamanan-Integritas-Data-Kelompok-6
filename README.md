# Sistem Log Audit Keuangan Berbasis Kriptografi

## Deskripsi Proyek
Proyek ini mengimplementasikan sistem log audit keuangan untuk menjaga integritas dan autentikasi data transaksi menggunakan mekanisme kriptografi.

## Teknologi dan Algoritma
- Python
- SHA-256 (Hash Chain)
- HMAC-SHA256
- Merkle Tree
- Ed25519 (Digital Signature)

## Fitur Sistem
1. Pencatatan transaksi dengan hash chain.
2. Autentikasi setiap entri menggunakan HMAC.
3. Pembentukan Merkle Tree dan Merkle Root.
4. Penandatanganan checkpoint menggunakan Ed25519.
5. Verifikasi integritas dan autentikasi log.
6. Pengujian tujuh skenario serangan (A1–A7).
7. Pengukuran waktu verifikasi dan overhead penyimpanan.

## Cara Menjalankan
1. Clone repository.
2. Instal library yang dibutuhkan.
3. Buka notebook menggunakan Jupyter Notebook atau Google Colab.
4. Jalankan seluruh cell secara berurutan.

## Anggota Kelompok
Theresia Anugraheni Novena W (25031554090)
Aurelia Resti Mardhani (25031554255)
Firda Ayla Mutiahadi (25031554256)
Daanya Kirana Arifa (25031554272)


## Hasil Proyek
Hasil pengujian menunjukkan kemampuan masing-masing verifikator dalam mendeteksi manipulasi data serta perbandingan performa verifikasi menggunakan Merkle Proof dan verifikasi penuh.

## Dokumentasi
Laporan akhir proyek tersedia pada file LAPORAN AKHIR KID_KEL 6_2025E.pdf.
