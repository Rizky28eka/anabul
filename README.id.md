<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Anabul: aplikasi klinik kesehatan hewan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Anabul adalah antarmuka klinik hewan. Setelah layar splash, beranda menampilkan hewan peliharaanmu, layanan seperti konsultasi, vaksin, dan operasi, serta dokter hewan beserta jadwalnya.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan data contoh, bukan layanan klinik.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Proyek ini melatih beranda yang ramah dan berilustrasi dengan model sederhana untuk dokter dan layanan, memakai ikon SVG dan Feather.

## Fitur

**Klinik**
- Layar splash.
- Kartu hewan di beranda.
- Layanan seperti Konsultasi, Vaksin, dan Operasi.
- Daftar dokter hewan dengan jadwal dan Lihat detail.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | flutter_svg, Google Fonts |

## Pengujian

Belum ada tes proyek.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/anabul.git
cd anabul
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
