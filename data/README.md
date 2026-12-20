# Data

## `Thermal_Runaway_Experiments_Database.csv`

- **Judul:** Thermal Runaway in Batteries: A Database-Driven Literature Review and Exploratory Statistical Analysis
- **Penyusun:** Felix Elsner (RWTH Aachen University)
- **Penerbit:** Zenodo, versi 9 Februari 2026
- **DOI:** https://doi.org/10.5281/zenodo.18232447
- **Lisensi:** Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
- **MD5:** `409943189328f5ca1899cced43ccc420` (sama dengan metadata Zenodo)
- **Perubahan:** tidak ada. Berkas disalin apa adanya sebagai cadangan bila Zenodo tidak dapat diakses saat notebook dijalankan.

Pembahasan database: Elsner, F., & Pischinger, S. (2026). Thermal runaway in batteries: A database-driven literature review and exploratory statistical analysis. *Batteries, 12*(7), 240. https://doi.org/10.3390/batteries12070240

### Catatan format

- Pemisah kolom `;`, encoding UTF-8 dengan BOM, akhir baris CRLF.
- Dua baris pertama setelah header adalah judul kelompok kolom (bukan data uji).
- `-` berarti tidak dilaporkan; `#WERT!` adalah galat formula Excel versi Jerman (setara `#VALUE!`), diperlakukan sebagai kosong.
- Komposisi gas dinyatakan sebagai fraksi mol.
- Volume gas dinyatakan per sel pada 298,15 K dan 1 atm (komentar penyusun di berkas Excel).
