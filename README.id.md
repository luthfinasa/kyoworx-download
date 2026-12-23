# Unduhan Kyoworx Systems

[English](README.md) | **Bahasa Indonesia**

Aplikasi Windows untuk Anda yang bekerja dengan data mesin dan data bisnis. Semuanya berjalan di komputer Anda sendiri, tanpa menulis kode, dan tidak mengirim apa pun kepada kami.

> **Ini versi beta.** Sudah siap dicoba, tetapi belum terbukti untuk pemakaian produksi sehari-hari. Coba dulu dengan data uji atau sistem yang tidak kritis, dan simpan cadangan data Anda.

| Aplikasi | Kegunaan | Unduh |
|---|---|---|
| **OMNIBUS** 1.0.1 beta | Membaca PLC, meter, dan sensor, lalu mencatat nilainya secara otomatis | [**OMNIBUS-Setup-1.0.1.exe**](https://github.com/luthfinasa/kyoworx-download/releases/download/omnibus-v1.0.1/OMNIBUS-Setup-1.0.1.exe) (73 MB) |
| **EXTRACT!** 1.0.0 beta | Mengambil data yang Anda perlukan dari database atau web API, lalu menyimpannya sebagai berkas yang rapi | [**EXTRACT-Setup-1.0.0.exe**](https://github.com/luthfinasa/kyoworx-download/releases/download/extract-v1.0.0/EXTRACT-Setup-1.0.0.exe) (87 MB) |

Keduanya memerlukan Windows 10 atau 11, 64-bit. Edisi Free langsung bisa dipakai setelah dipasang: tanpa akun, tanpa lisensi, dan tanpa batas waktu. Tampilan aplikasi berbahasa Inggris.

## OMNIBUS

![OMNIBUS menampilkan nilai langsung dan grafik](images/omnibus.png)

Hubungkan alat, pilih nilai yang ingin dicatat, lalu lihat angka dan grafiknya masuk sementara OMNIBUS menyimpannya untuk Anda. Belum punya alatnya? Buka **Help > Open demo project**, lalu tekan **Start all**.

| | Edisi Free |
|---|---|
| Alat | 1 |
| Tag (nilai yang dicatat) | sampai 50 |
| Koneksi | Modbus TCP, Modbus RTU, MQTT, alat contoh bawaan |
| Simpan ke | berkas CSV, SQLite |
| Berjalan | selama jendela OMNIBUS terbuka |

Lisensi Pro atau Enterprise menghapus batas alat dan tag, serta menambah protokol, database, dan pencatatan di latar belakang.

## EXTRACT!

![EXTRACT! dengan tabel yang terhubung dan daftar kolomnya](images/extract.png)

*Gambar menampilkan edisi Pro.*

Hubungkan ke data Anda, centang kolom yang diperlukan, atur rentang tanggal, lalu simpan hasilnya.

| | Edisi Free |
|---|---|
| Baris | sampai 1.000 per ekspor |
| Sumber | MySQL / MariaDB, REST API |
| Cara masuk API | tanpa login, API key, bearer token, basic |
| Simpan ke | CSV, JSON |

Lisensi Pro atau Enterprise menghapus batas baris, serta menambah sumber data, berkas Excel, dan ekspor ke database. Ekspor terjadwal termasuk edisi Enterprise.

## Cara memasang

1. Unduh installer dari tabel di atas, lalu buka.
2. Windows mungkin menampilkan jendela biru **"Windows protected your PC"**. Jendela itu muncul karena installer ini masih baru dan belum memakai sertifikat tanda tangan berbayar. Klik **More info**, lalu **Run anyway**.
3. Ikuti langkahnya. OMNIBUS meminta izin administrator. EXTRACT! bisa dipasang untuk Anda saja, tanpa izin itu.
4. Tekan **F1** di dalam aplikasi untuk membuka panduan lengkap (berbahasa Inggris, bisa dibuka tanpa internet).

Untuk memastikan berkas yang Anda unduh asli, buka PowerShell di folder unduhan, jalankan baris berikut, lalu cocokkan hasilnya dengan SHA-256 di [halaman rilis](https://github.com/luthfinasa/kyoworx-download/releases):

```powershell
Get-FileHash .\OMNIBUS-Setup-1.0.1.exe
```

Untuk mencopot aplikasi, buka **Settings > Apps** di Windows.

## Menemukan masalah?

Tulis ke **contact@kyoworx.my.id**. Sebutkan aplikasi dan versinya (**Help > About**), versi Windows Anda, apa yang Anda lakukan, dan apa yang terjadi. Tangkapan layar sangat membantu. Jangan sertakan kata sandi atau data rahasia.

## Lisensi

- Untuk bertanya soal lisensi Pro atau Enterprise, buka [kyoworx.my.id](https://kyoworx.my.id) atau tulis ke alamat di atas.
- Aplikasi ini perangkat lunak milik Kyoworx Systems. Perjanjian lisensinya tampil saat pemasangan; isinya masih bisa berubah sebelum rilis final.
- Di dalamnya ada pustaka open source. Lisensi, kode sumber, dan cara menggantinya ada di tiap [halaman rilis](https://github.com/luthfinasa/kyoworx-download/releases).

© 2026 Kyoworx Systems
