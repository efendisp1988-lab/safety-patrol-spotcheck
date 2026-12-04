# Safety Patrol - Spotcheck

Aplikasi mobile-first untuk pencatatan observasi keselamatan kerja di lapangan.

## Fitur versi awal
- Form temuan spotcheck: tanggal/jam, nama petugas, kebun, divisi, pekerja, kemandoran, kategori, tingkat risiko, APD, keterangan dan rekomendasi.
- Dokumentasi beberapa foto sebelum dan sesudah perbaikan.
- Status tindak lanjut, penanggung jawab dan target penyelesaian.
- Dashboard dan pencarian data.
- Ekspor CSV yang dapat dibuka di Excel.
- Cetak / Simpan sebagai PDF melalui menu cetak browser.
- Cadangkan dan pulihkan data melalui file JSON.
- PWA dengan service worker untuk penggunaan offline setelah aplikasi dibuka pertama kali saat online.

## Penyimpanan dan privasi
Data temuan dan foto disimpan di IndexedDB pada perangkat/browser yang digunakan. Tidak ada API server atau sinkronisasi cloud. Menghapus data browser atau uninstall dapat menghapus data lokal. Gunakan menu **Cadangkan Data** secara berkala dan simpan file backup di tempat aman.

## Menjalankan
Publikasikan repository ini melalui GitHub Pages atau hosting static HTTPS. Buka URL aplikasi sekali saat online agar aset tersimpan, lalu pilih **Tambahkan ke layar utama / Install app** dari browser. Setelah cache selesai, aplikasi dapat digunakan offline.

## Catatan versi awal
- Impor cadangan JSON menggabungkan data ke penyimpanan lokal; ID yang sama akan diperbarui.
- PDF dibuat melalui fungsi cetak browser; pilih "Save as PDF".
- Uji kompatibilitas pada perangkat Android dan iPhone sebelum digunakan sebagai catatan operasional resmi.
