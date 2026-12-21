<p align="center"><img src="logo.png" width="140" alt="Logo OrcaSonic"></p>

<h1 align="center">OrcaSonic</h1>

<p align="center">
  Rekam suaramu sekali di HP, lalu ubah teks apa pun menjadi suaramu sendiri.<br>
  <b>OrcaSonic by ORCA STUDIO</b>
</p>

Repo ini hanya berisi **file rilis** aplikasi Android OrcaSonic.

## Unduh dan pasang

1. Buka **[Rilis terbaru](../../releases/latest)** dan unduh `OrcaSonic.apk` di HP Android (8.0 atau lebih baru).
2. Buka file itu, izinkan "Instal aplikasi tak dikenal" bila diminta.
3. Buka OrcaSonic, masuk dengan akun Google-mu sendiri. Rekaman dan modelmu tersimpan di Google Drive milikmu, bukan milik orang lain.

Sudah terpasang? Aplikasi menampilkan tombol **Perbarui** sendiri saat ada versi baru.

Cek keaslian file: bandingkan SHA-256 `OrcaSonic.apk` dengan yang tertulis di catatan rilis.

```powershell
Get-FileHash OrcaSonic.apk -Algorithm SHA256
```

## Yang perlu diketahui

- Untuk melatih model suaramu dibutuhkan PC Windows dengan GPU NVIDIA dan Google Drive untuk desktop.
- Saat login mungkin muncul "Google hasn't verified this app". Ini proyek pribadi; pilih **Continue** bila kamu percaya.
- Rekam **hanya suaramu sendiri** atau suara orang yang memberi izin. Hasil suara diberi label "suara sintetis" dan penanda samar.

## Tentang ORCA STUDIO

<img src="orca-studio.svg" width="72" alt="Logo ORCA STUDIO" align="left" hspace="12">

ORCA STUDIO adalah proyek iseng-iseng hasil *vibe coding* dari **Stefanus Galih**: ide, konsep, dan identitas
aplikasinya dari Galih, kodenya dibangun bersama AI. OrcaSonic adalah karya pertamanya.

Kontak: [stefanusgalihpro@gmail.com](mailto:stefanusgalihpro@gmail.com) · GitHub: [@stefanusgalihpro](https://github.com/stefanusgalihpro)

## Lisensi

OrcaSonic dirilis dengan lisensi GNU GPL v3.0. **Kode sumber tersedia atas permintaan** lewat email di atas.
Nama "OrcaSonic" dan logo orca adalah identitas ORCA STUDIO dan tidak termasuk dalam lisensi kode.
Aplikasi memakai Piper (MIT), sherpa-onnx (Apache-2.0), espeak-ng (GPL-3.0), dan ONNX Runtime (MIT).
