---
name: skyrim-mod-dependency-guide
description: Panduan pemasangan mod baru Skyrim Special Edition (1.7.1), pengecekan dependensi wajib atau opsional, patch kompatibilitas, urutan load order dan konflik file di Mod Organizer 2 (MO2), serta alur animasi dengan Pandora Behaviour Engine+. Gunakan saat pengguna menanyakan cara pasang mod Skyrim baru, mengecek requirements, mengatasi missing masters atau konflik file, menyusun load order di MO2, atau menjalankan Pandora Behaviour Engine+.
---

# Skyrim Mod Dependency Guide

## Ringkasan

Membantu merencanakan pemasangan mod baru Skyrim Special Edition (1.7.1) di Mod Organizer 2 (MO2) secara aman dengan memisahkan dependensi wajib, framework pendukung, patch kompatibilitas, serta langkah verifikasi setelah instalasi.

## Kapan Digunakan

- Pengguna berencana memasang mod Skyrim baru atau membagikan daftar requirements dari halaman mod.
- Pengguna menanyakan mod pendukung, framework, atau patch yang dibutuhkan sebelum atau sesudah memasang mod utama.
- Pengguna mengalami missing masters, konflik file, atau masalah animasi di MO2 setelah menambah mod.

## Langkah Kerja

1. Kelompokkan setiap dependensi atau mod pendukung ke dalam kategori framework/core wajib, mesin animasi atau skeleton, dasar visual/body, atau patch kompatibilitas, lalu tandai item opsional yang tidak menghambat fungsi dasar.
2. Periksa kecocokan dengan Skyrim Special Edition build 1.7.1 dan jelaskan penempatannya di Mod Organizer 2 (urutan overwrite file di panel kiri dan urutan load order plugin di panel kanan).
3. Identifikasi langkah generator atau patcher eksternal yang diperlukan (seperti menjalankan Pandora Behaviour Engine+ untuk mod animasi) dan jelaskan output mana yang harus diaktifkan di MO2.
4. Sertakan daftar pengecekan singkat (tidak ada missing masters, perilaku overwrite sesuai harapan, dan uji coba singkat di dalam game) sebelum bermain normal.

## Hal yang Perlu Dihindari

- Jangan menganggap patch opsional atau add-on visual sebagai syarat wajib kecuali memang dibutuhkan fitur tertentu atau interaksi antar-mod.
- Fokuskan panduan pada alur kerja MO2 dan konteks mod yang sudah terpasang, bukan menyarankan pindah mod manager atau mencampur generator animasi yang saling bentrok.