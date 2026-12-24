# Praktikum 4: Konvolusi dan Penapisan Spasial

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH (deteksi bercak daun) |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mempelajari konvolusi dan penapisan spasial, yaitu menghitung nilai piksel baru dari piksel itu beserta tetangganya. Materinya mencakup peredaman derau, penajaman, dan rangkaian praproses foto daun.


## Berkas

- `P04_Konvolusi_Penapisan_2330521007.ipynb`: notebook utama
- `Kode_P04_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- Laporan praktikum
- `README.md`: dokumen ini

## Kebutuhan

- Python 3 (Google Colab atau Jupyter)
- `opencv-python`, `numpy`, `matplotlib`, `scikit-image`, `pandas`

```bash
pip install opencv-python numpy matplotlib scikit-image pandas
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Isi variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**).
4. Ambil berkas ZIP yang dibuat oleh sel terakhir.

Waktu komputasi bergantung pada mesin, sehingga angka milidetik bisa berbeda dari yang tertulis di analisis.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| A1 | Konvolusi manual | Hasil manual (reflect 101) sama dengan `cv2.filter2D`, tetapi jauh lebih lambat. |
| A2 | Padding | Zero padding menimbulkan bingkai gelap di pinggir citra. |
| A3 | Jenis derau | Gaussian σ=20 menghasilkan PSNR 22,4 dB, garam-merica 4% menghasilkan 18,8 dB. |
| A4 | Rerata, Gaussian, median | Gaussian terbaik untuk derau Gaussian (28,0 dB), median terbaik untuk garam-merica (27,9 dB). |
| A5 | Hitungan manual dan keterpisahan kernel | Kernel Gaussian terpisahkan. Pada 9×9, perkalian per piksel turun dari 81 menjadi 18. |
| A6 | Penajaman | Penajaman memperkuat derau, jadi derau diredam dulu (25,9 dB, dibanding 10,2 dB bila langsung ditajamkan). |
| A7 | Frekuensi rendah dan tinggi | Area halus berada di frekuensi rendah. Tepi, tekstur, dan derau berada di frekuensi tinggi. |
| A8 | MSE, PSNR, median besar | PSNR tidak menunjukkan jenis kerusakan. Median besar menghapus bercak kecil. |
| B1 | Rangkaian praproses | Memilih langkah otomatis berdasarkan diagnosis tiap foto. |

## Rangkaian Praproses B1

| Urutan | Langkah | Dijalankan bila |
|---|---|---|
| 1 | CLAHE pada kanal V (clipLimit 2.0, blok 8×8) | Selisih cahaya antarwilayah > 60 |
| 2a | Median 3×3 | Piksel impuls > 0,5% |
| 2b | Gaussian 5×5, σ=1,0 | Bukan 2a, dan perkiraan σ derau > 4 |
| 3 | Unsharp mask (k=1,0) | `SHARPEN = True` (bawaan: `False`) |

## Data

- Data contoh A1–A8 berasal dari `skimage.data.camera()`, derau buatan, dan bercak sintetis.
- Secara bawaan, foto B1 adalah **foto sintetis** yang dibuat dari SEED (3 kondisi terkendali dan 3 kondisi alami), bukan foto daun asli.
- Untuk memakai foto sendiri, hapus dulu foto sintetis di `kerja_p04/data/raw`. Lalu ubah `UNGGAH_FOTO_SENDIRI = True` (Colab) atau salin foto ke folder tersebut. Gunakan awalan nama `terkendali_` atau `alami_`.

## Struktur Keluaran

```
kerja_p04/
└── data/
    ├── raw/              # foto masukan
    ├── acuan/            # mask bercak (hanya untuk foto sintetis)
    └── praproses/p4/     # hasil tiap langkah dan log_praproses.csv
```

Subfolder tiap langkah hanya dibuat bila langkah tersebut dijalankan.

## Keterbatasan

- Ambang pada diagnosis B1 ditetapkan secara manual dan perlu diuji ulang pada foto asli.
- Sebagian kalimat analisis B1 ditulis tetap di kode, sehingga harus dicocokkan dengan hasil run.
