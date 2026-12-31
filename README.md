# NJKB Indonesia

Data **Nilai Jual Kendaraan Bermotor (NJKB)** dalam format CSV dan SQLite. Bisa langsung dibuka di Excel, di-query, atau dipakai di aplikasi.

Saat ini wilayah yang tersedia baru **DKI Jakarta**.

<!-- auto:ringkasan -->
| | |
|---|---|
| Snapshot | **2027-01** (diambil 25 November 2026 – 31 Desember 2026) |
| Jumlah baris | 56.554 |
| Merek | 500 merek berisi data (dari 600 merek di daftar sumber) |
| Tahun | 1978–2026 |
| Sumber | [samsat-pkb.jakarta.go.id/INFO_NJKB](https://samsat-pkb.jakarta.go.id/INFO_NJKB) |
| Lisensi | [CC BY 4.0](LICENSE) |
<!-- /auto:ringkasan -->

> [!WARNING]
> **Ini bukan data resmi.** Data ini salinan dari website Samsat DKI pada tanggal snapshot di atas, dan nilainya bisa berubah sewaktu-waktu. Untuk urusan pajak atau transaksi, tetap cek ke sumber resmi atau langsung ke Samsat.

## Kenapa repo ini ada

As you know, the government's official website is a dipshit assh*le. Mau cari atau bandingin NJKB susahnya setengah mampus, ditambah tampilannya berasa naik time machine ke tahun 2000-an.

For my own (other) insane purposes, I built this repo for anyone who wants to use NJKB data (DKI Jakarta only, for now). Feel free to use it, share it, or contribute.

## Isi repo

```
data/
└── dki-jakarta/
    ├── njkb.csv          data utama
    ├── jenis.csv         daftar kode jenis kendaraan
    └── merek-gagal.csv   merek yang datanya tidak bisa diambil dari sumber
```

File **SQLite** (`njkb-dki.sqlite`) tidak disimpan di repo, tapi dilampirkan di halaman [Releases](../../releases). Satu release = satu snapshot.

Data diperbarui otomatis tiap awal bulan. Kalau ada yang berubah, ringkasannya dicatat di [CHANGELOG](CHANGELOG.md), dan detail per baris bisa dilihat lewat `git diff` antar tag.

### Kolom `njkb.csv`

| Kolom | Contoh | Keterangan |
|---|---|---|
| `jenis_kode` | `32` | Kode jenis kendaraan dari sumber (lihat `jenis.csv`) |
| `jenis` | `Minibus` | Nama jenis kendaraan |
| `merek` | `FORD` | Merek, persis seperti di sumber |
| `tahun` | `2007` | Tahun pembuatan |
| `tipe` | `ESCAPE 2.3L XLT AT` | Tipe/varian, persis seperti di sumber |
| `urut_sumber` | `4` | Urutan baris di sumber dalam satu kombinasi jenis + tahun + merek |
| `nilai_jual` | `81000000` | NJKB dalam rupiah (angka bulat, tanpa titik) |

Format file: UTF-8, pemisah koma, diurutkan berdasarkan `merek`, `jenis_kode`, `tahun`, `urut_sumber`.

### Jenis kendaraan

<!-- auto:jenis -->
| Kode | Jenis | Baris |
|---|---|---|
| 10 | Sedan | 9.838 |
| 20 | Jeep | 5.576 |
| 31 | Bus | 856 |
| 32 | Minibus | 10.910 |
| 33 | Ambulance | 1.012 |
| 34 | Micro Bus | 1.170 |
| 41 | Pick Up | 3.037 |
| 42 | Light Truck | 2.152 |
| 43 | Truck | 8.817 |
| 44 | Dobel Cabin | 52 |
| 48 | Alat-alat Berat | 344 |
| 60 | Kend. Roda Tiga | 420 |
| 70 | Sepeda Motor | 12.370 |
<!-- /auto:jenis -->

## Catatan kualitas data

- **Nama tipe dipotong maksimal 20 karakter oleh sistem sumber.** Karena itu dua varian berbeda kadang punya nama `tipe` yang sama persis. Gunakan `urut_sumber` untuk membedakannya. Kunci unik satu baris adalah `jenis_kode + tahun + merek + urut_sumber`.
- **Ada baris yang muncul dobel di sumber**, biasanya di batas halaman. Baris-baris ini disimpan apa adanya, tidak dibuang.
- **Beberapa merek tidak bisa diambil** karena server sumber selalu membalas error untuk merek tersebut. Daftarnya ada di [`merek-gagal.csv`](data/dki-jakarta/merek-gagal.csv).
- Nama merek dan tipe ditulis persis seperti di sumber, termasuk singkatan dan kodenya. Contohnya `MERC BENZ`, bukan Mercedes-Benz.

## Contoh pakai

**Python + pandas**

```python
import pandas as pd

url = "https://raw.githubusercontent.com/ayenz/njkb-indonesia/main/data/dki-jakarta/njkb.csv"
df = pd.read_csv(url, dtype={"jenis_kode": str})

df[(df.merek == "TOYOTA") & df.tipe.str.contains("AVANZA")]
```

**SQLite** (download `njkb-dki.sqlite` dari Releases)

```sql
-- tabel: njkb, jenis, merek_gagal, meta; view v_njkb = njkb + nama jenis
SELECT tahun, tipe, nilai_jual
FROM v_njkb
WHERE merek = 'HONDA' AND tipe LIKE 'JAZZ%'
ORDER BY tipe, tahun;
```

**Excel / Google Sheets**: buka `njkb.csv` langsung, atau import sebagai CSV UTF-8.

## TODO

- [ ] **Terjemahan kode tipe ke nama yang manusiawi.** Contoh: `FK 115 F` atau `TBR 54F TURBO H ADV` itu sebenarnya mobil apa? Rencananya bikin tabel pemetaan kode → nama model/varian yang umum dipakai orang.
- [ ] **Daerah lain.** Tambah data NJKB dari provinsi lain di folder `data/<provinsi>/` dengan format yang sama.

Punya data atau pemetaan kode yang bisa membantu? Silakan buka issue atau pull request.

## Lisensi

Data dirilis dengan lisensi [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE). Bebas dipakai, diolah, dan dibagikan, termasuk untuk keperluan komersial, asal mencantumkan sumber:

> Data NJKB dari github.com/ayenz/njkb-indonesia, bersumber dari Samsat DKI Jakarta.

---

## English summary

**NJKB Indonesia** is a machine-readable copy of Indonesia's official *Nilai Jual Kendaraan Bermotor* (NJKB, the government-assessed vehicle value used to calculate annual vehicle tax), currently covering **DKI Jakarta**.

- **Data:** `data/dki-jakarta/njkb.csv` (current size and model years are in the table at the top). A SQLite build is attached to each [release](../../releases).
- **Columns:** vehicle category code and name, brand (`merek`), year (`tahun`), type/variant (`tipe`), order on the source page (`urut_sumber`), and the value in Indonesian rupiah (`nilai_jual`).
- **Source:** [samsat-pkb.jakarta.go.id/INFO_NJKB](https://samsat-pkb.jakarta.go.id/INFO_NJKB), refreshed monthly. The official site is slow and only lets you look up one combination at a time, so this repo makes the full dataset easy to download and use.
- **Caveats:** this is not an official dataset. Type names are truncated to 20 characters by the source system, and a few brands could not be retrieved (see `merek-gagal.csv`).
- **License:** CC BY 4.0.
