KONTEKS PROYEK & ATURAN KODE:
1. Paradigma Wajib: Pure Procedural Programming di Python (Jupyter Notebook). Seluruh kode harus ditulis berurutan dari atas ke bawah hanya menggunakan variabel global, `if/elif/else`, dan `for`. DILARANG keras menggunakan fungsi (`def`), `lambda`, maupun `class`.
2. Domain & Dataset: Eksperimen kuantisasi kedalaman bit (uniform mid-riser quantization) pada dataset RDD2022 Czech Republic (`./Czech`), mencakup 750 sampel citra uji (maks. 200/kelas, seed=42, resize maks. 512 px) dalam 5 kategori: `D00` (Retak memanjang), `D10` (Retak melintang), `D20` (Retak buaya), `D40` (Lubang/pothole), dan `Tanpa kerusakan`.
3. Struktur Output (`./works/kuantisasi/`):
   - `01_gambar_visual/`: Grid perbandingan 8 level bit (L = 256, 128, 64, 32, 16, 8, 4, 2) per kategori.
   - `02_grafik_analisis/`: Grafik kurva degradasi PSNR, lonjakan MSE (log), laju penurunan dB/bit, dan boxplot distribusi PSNR.
   - `03_data_csv/`: `02_verifikasi_gradien_sintetis.csv` serta data pengukuran mentah & agregasi.
   - `04_laporan_excel/`: Laporan Excel multi-sheet terformat.
4. Variabel Global yang Sudah Tersedia: `DATASET_DIR`, `DIR_WORKS`, `DIR_OUT_VISUAL`, `DIR_OUT_GRAFIK`, `DIR_OUT_CSV`, `DIR_OUT_EXCEL`, `MODE_DATASET`, `MAX_SIDE`, `LEVELS_VISUAL`, `LEVELS_METRIC`, `PSNR_OPTIMAL` (40.0), `PSNR_MINIMUM` (34.0), `PSNR_BURUK` (30.0), `URUTAN_KELAS`, `NAMA_KELAS`, `indeks`, `dataset` (dict 750 sampel), dan `df_gradien`.
5. Hasil Empiris Utama: Laju penurunan PSNR ~ -6,0 dB/bit; L=32 (5-bit) mencapai 40,59 dB (optimal); L=16 (4-bit) mencapai 34,54 dB (ambang minimum layak); L<=8 (<=3-bit) turun ke <=28,45 dB dengan false contouring berat yang menyamarkan retak halus.
```[cite: 1]