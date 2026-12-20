# Model Akumulasi Off-Gas *Thermal Runaway* Sel LFP dalam Kontainer BESS

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prayzz09/BESS-LFP-OffGas-Model/blob/main/BESS_LFP_OffGas_Model.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Data](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey)

**Tugas Pengganti UAS — Analisis Data dalam Keselamatan Proses**
Magister Teknik Kimia (Process Safety Management), Fakultas Teknik Universitas Indonesia
Penulis: Prayudha Nur Alfianto

Repositori ini memuat model komputasi berbasis Python yang menggabungkan **analisis data eksperimen terpublikasi**, **model *first-principle*** (neraca massa kontainer *well-mixed*), dan **simulasi Monte Carlo** untuk menilai bahaya akumulasi gas mudah terbakar ketika sel baterai LFP (LiFePO₄) mengalami *thermal runaway* (TR) di dalam kontainer *Battery Energy Storage System* (BESS).

---

## Daftar isi

1. [Pertanyaan yang dijawab](#1-pertanyaan-yang-dijawab)
2. [Struktur repositori](#2-struktur-repositori)
3. [Cara menjalankan](#3-cara-menjalankan)
4. [Data](#4-data)
5. [Metodologi](#5-metodologi)
6. [Hasil utama](#6-hasil-utama)
7. [Verifikasi](#7-verifikasi)
8. [Asumsi dan keterbatasan](#8-asumsi-dan-keterbatasan)
9. [Referensi](#9-referensi)
10. [Lisensi](#10-lisensi)

---

## 1. Pertanyaan yang dijawab

1. Bagaimana karakteristik TR dan *off-gas* sel LFP menurut data eksperimen terpublikasi, dan apa bedanya dengan sel NMC?
2. Distribusi statistik apa (Lognormal, Weibull, Gamma) yang paling cocok untuk volume *vent gas* ternormalisasi (L/Ah) sel LFP pada SOC 100%?
3. Untuk kontainer BESS, berapa peluang konsentrasi puncak *vent gas* melampaui **25% LFL** (kriteria desain) dan **100% LFL**, sebagai fungsi jumlah sel yang mengalami TR dan laju ventilasi (ACH)?

## 2. Struktur repositori

```
BESS-LFP-OffGas-Model/
├── BESS_LFP_OffGas_Model.ipynb   # Notebook utama (dapat di-Run All di Google Colab)
├── README.md                     # Dokumentasi ini
├── requirements.txt              # Dependensi (sudah tersedia bawaan di Colab)
├── LICENSE                       # Lisensi kode (MIT)
├── data/
│   ├── Thermal_Runaway_Experiments_Database.csv   # Salinan data Zenodo (CC BY 4.0), cadangan
│   └── README.md                                  # Atribusi & keterangan data
├── figures/                      # 13 gambar hasil (dibuat ulang otomatis oleh notebook)
└── outputs/                      # Tabel hasil dalam CSV (dibuat ulang otomatis)
    ├── lfp_subset_clean.csv
    ├── fitting_distribusi_L_per_Ah.csv
    ├── skenario_deterministik.csv
    ├── hasil_monte_carlo.csv
    └── ach_minimum.csv
```

## 3. Cara menjalankan

### Google Colab (disarankan)

1. Klik badge **Open in Colab** di atas, atau buka https://colab.research.google.com → tab **GitHub** → tempel URL repositori ini.
2. Pilih **Runtime → Run all**.
3. Tidak perlu instalasi tambahan. NumPy, pandas, SciPy, dan Matplotlib sudah tersedia di Colab.

Data diunduh otomatis dari Zenodo dan diverifikasi dengan **checksum MD5**. Bila Zenodo tidak dapat diakses, notebook memakai salinan di `data/` pada repositori ini (isi `CONFIG["github_repo"]` dengan `nama-pengguna/nama-repo`). Seluruh proses memakai *random seed* tetap (`2026`), sehingga hasilnya dapat direproduksi. Waktu eksekusi kurang dari satu menit.

### Lokal

```bash
git clone https://github.com/Prayzz09/BESS-LFP-OffGas-Model.git
cd BESS-LFP-OffGas-Model
pip install -r requirements.txt jupyter
jupyter notebook BESS_LFP_OffGas_Model.ipynb
```

### Mengubah skenario

Semua asumsi dikumpulkan di dictionary `CONFIG` pada sel pertama, antara lain volume kontainer, fraksi ruang bebas, kapasitas sel, jumlah sel yang mengalami TR, daftar ACH, jeda aktivasi exhaust, dan jumlah sampel Monte Carlo. Ringkasan di akhir Bagian 7 dibuat otomatis mengikuti `CONFIG` yang dipakai.

## 4. Data

| Item | Keterangan |
|---|---|
| Sumber | Elsner, F. (2026). *Thermal Runaway in Batteries: A Database-Driven Literature Review and Exploratory Statistical Analysis* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.18232447 |
| Paper pendamping | Elsner, F., & Pischinger, S. (2026). *Batteries, 12*(7), 240. https://doi.org/10.3390/batteries12070240 |
| Lisensi | CC BY 4.0 |
| Isi | 1.703 uji TR dari 257 paper; 203 variabel (properti sel, kondisi uji, suhu karakteristik, kuantitas dan komposisi *vent gas*, partikel) |
| Berkas | `Thermal_Runaway_Experiments_Database.csv` (1,09 MB), MD5 `409943189328f5ca1899cced43ccc420` |
| Basis volume gas | per sel, 298,15 K dan 1 atm (komentar penyusun di berkas Excel) |

**Subset yang dianalisis:** 322 uji sel LFP dari 80 studi. Kelengkapan per variabel berbeda-beda: volume gas tersedia untuk 37 uji (25 uji pada SOC 100%), komposisi gas untuk 63 uji (53 lolos QC), dan durasi venting hanya untuk 10 uji.

**Pembersihan data:** pemisah `;` dan UTF-8 BOM; dua baris judul kelompok kolom dibuang; penanda kosong `-` dan galat Excel `#WERT!` diubah menjadi `NaN`. Baris komposisi harus lolos QC: TR terpicu, H₂/CO/CO₂/CH₄ terukur, total fraksi 0,95–1,05. Basis Monte Carlo juga mensyaratkan spesies di luar tabel LFL tidak lebih dari 5%.

## 5. Metodologi

### 5.1 Analisis data (Bagian 2–4 notebook)

- Statistik deskriptif dan uji Mann–Whitney (LFP vs NMC), dihitung pada tingkat uji **dan** tingkat studi untuk menangani pseudo-replikasi.
- Korelasi Spearman, dihitung secara gabungan dan di dalam studi.
- Fitting distribusi Lognormal, Weibull, dan Gamma (MLE, lokasi = 0), dengan pemilihan berdasarkan AIC, uji KS, plot Q–Q, dan ECDF.

### 5.2 LFL campuran *vent gas* (Bagian 5)

Aturan Le Chatelier dengan CO₂ sebagai pengencer:

$$\text{LFL}_\text{vg} = \left(\sum_i \frac{x_i}{\text{LFL}_i}\right)^{-1}$$

Nilai LFL komponen diambil dari Zabetakis (1965), Tabel A-1. Pendekatan ini konservatif karena efek inert CO₂ diabaikan.

### 5.3 Model *first-principle* (Bagian 6)

Neraca volume *vent gas* dalam kontainer bervolume bebas tetap $V$ yang tercampur sempurna:

$$V\frac{dC}{dt} = G(t) - \big(Q(t) + G(t)\big)\,C,\qquad C(0)=0$$

- $G = V_g/t_v$ selama venting $(0 \le t \le t_v)$, dengan $V_g = N\cdot\text{Cap}\cdot v/1000$.
- $Q = \text{ACH}\cdot V/3600$ setelah exhaust aktif $(t \ge t_d)$.
- Indikator bahaya: $\%\text{LFL} = 100\,C/\text{LFL}_\text{vg}$.

Persamaan diselesaikan secara numerik (`scipy.integrate.solve_ivp`, per segmen) dan secara analitik. Konsentrasi puncak memiliki bentuk tertutup, $C_\text{peak} = \max\big(C(t_d), C(t_v)\big)$, yang dipakai untuk Monte Carlo tervektorisasi.

### 5.4 Monte Carlo (Bagian 7)

| Masukan | Distribusi |
|---|---|
| $v$ (L/Ah) | Lognormal hasil fitting (SOC 100%) |
| LFL$_\text{vg}$ | *Bootstrap* hierarkis per studi dari komposisi LFP SOC ≥ 100% |
| $t_v$ (s) | Log-uniform pada rentang data sel LFP ≥ 50 Ah (91–487 s) |

Jumlah sampel 20.000 dengan *common random numbers* untuk semua skenario. Hasilnya berupa peluang melampaui 25% dan 100% LFL, P50/P95, ACH minimum, dan sensitivitas (korelasi peringkat Spearman).

## 6. Hasil utama

*Konfigurasi bawaan: kontainer ISO 20 ft (33 m³, ruang bebas 60% ≈ 19,8 m³), sel LFP 280 Ah, exhaust aktif sejak awal.*

| Temuan | Nilai |
|---|---|
| T3 maksimum (median), LFP vs NMC | ≈394 °C vs ≈647 °C |
| Volume *vent gas* SOC 100% (median), LFP vs NMC | 0,70 vs 2,10 L/Ah |
| Fraksi H₂ (median), LFP vs NMC | ≈44% vs ≈21% |
| LFL *vent gas* (median), LFP vs NMC | ≈5,8% vs ≈8,3% vol |
| Distribusi terbaik untuk L/Ah | Lognormal (μ = −0,157; σ = 0,573), ΔAIC ≈ 7 terhadap Gamma |

**Peluang konsentrasi puncak > 25% LFL (Monte Carlo, n = 20.000)**

| Sel TR (N) | ACH 0 | ACH 6 | ACH 12 | ACH 24 | ACH 48 |
|---|---|---|---|---|---|
| 1 | 0,35 | 0,25 | 0,17 | 0,09 | 0,03 |
| 4 | 0,97 | 0,94 | 0,89 | 0,76 | 0,51 |
| 16 | 1,00 | 1,00 | 1,00 | 1,00 | 0,97 |

**ACH minimum agar P95 konsentrasi puncak ≤ 25% LFL:** ≈35 (1 sel), ≈195 (4 sel), ≈775 (16 sel).

**Interpretasi singkat:** volume gas LFP sekitar sepertiga NMC, tetapi gasnya kaya H₂ dan lebih mudah terbakar. Venting berlangsung cepat dibandingkan konstanta waktu pertukaran udara, sehingga ventilasi saja tidak memadai untuk skenario propagasi multi-sel. Pencegahan propagasi, deteksi dini, dan proteksi ledakan menjadi pengaman yang lebih menentukan. Volume gas per Ah adalah masukan paling sensitif (ρ ≈ +0,92). Pembahasan lengkap ada di Bagian 8 notebook.

<p align="center">
  <img src="figures/05_komposisi_gas_lfp_vs_nmc.png" width="49%">
  <img src="figures/07_fitting_distribusi_L_per_Ah.png" width="49%">
</p>
<p align="center">
  <img src="figures/10_skenario_deterministik.png" width="49%">
  <img src="figures/12_monte_carlo.png" width="49%">
</p>

## 7. Verifikasi

- **Integritas data:** checksum MD5 dibandingkan dengan metadata resmi Zenodo.
- **Implementasi model:** solusi numerik `solve_ivp` dibandingkan dengan solusi analitik pada 25 kombinasi parameter acak. Galat maksimumnya ≈5×10⁻¹² untuk $C(t)$ dan ≈10⁻¹² untuk konsentrasi puncak. Notebook berhenti dengan `AssertionError` bila verifikasi gagal.
- **Temuan dari verifikasi:** rumus puncak awal yang hanya memakai $C(t_v)$ ternyata keliru untuk kasus exhaust yang terlambat. Bila konsentrasi sudah melampaui nilai tunaknya saat exhaust menyala, puncak terjadi di $t_d$. Rumus diperbaiki menjadi $\max(C(t_d), C(t_v))$.
- **Konvergensi Monte Carlo:** galat standar maksimum untuk P(>25% LFL) ≈0,0035.

Verifikasi menunjukkan persamaan diselesaikan dengan benar. **Validasi** terhadap uji skala kontainer tidak termasuk dalam lingkup tugas ini.

## 8. Asumsi dan keterbatasan

1. Data berasal dari uji sel tunggal, sedangkan model bekerja pada tingkat kontainer. Jumlah sel yang mengalami TR adalah asumsi skenario.
2. Kondisi uji antarstudi heterogen (atmosfer, pemicu, waktu sampling gas). Uji di udara dapat mengandung produk pembakaran parsial.
3. Sampel kecil: fitting memakai 25 uji dari 15 studi, dan durasi venting hanya tersedia dari 9 uji sel besar.
4. Asumsi *well-mixed* mengabaikan stratifikasi H₂ di bagian atas kontainer, sehingga konsentrasi lokal bisa lebih tinggi.
5. Le Chatelier dipakai tanpa koreksi inert, suhu, dan tekanan. Uap elektrolit tidak dihitung sebagai bahan bakar.
6. Model isotermal dengan laju venting konstan, tanpa pembakaran.
7. Masukan Monte Carlo diasumsikan saling bebas.
8. Kriteria 25% LFL mengacu pada praktik NFPA 69 yang dirujuk NFPA 855. **Cek edisi standar terbaru dan peraturan setempat** sebelum dipakai untuk desain.

Angka-angka di repositori ini adalah hasil model akademik dengan asumsi ilustratif, **bukan dasar desain fasilitas tertentu**.

## 9. Referensi

**Data dan literatur**

- Elsner, F. (2026). *Thermal Runaway in Batteries: A Database-Driven Literature Review and Exploratory Statistical Analysis* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.18232447
- Elsner, F., & Pischinger, S. (2026). Thermal runaway in batteries: A database-driven literature review and exploratory statistical analysis. *Batteries, 12*(7), 240. https://doi.org/10.3390/batteries12070240
- Golubkov, A. W., Fuchs, D., Wagner, J., Wiltsche, H., Stangl, C., Fauler, G., Voitic, G., Thaler, A., & Hacker, V. (2014). Thermal-runaway experiments on consumer Li-ion batteries with metal-oxide and olivin-type cathodes. *RSC Advances, 4*, 3633–3642. https://doi.org/10.1039/C3RA45748F
- Golubkov, A. W., Scheikl, S., Planteu, R., Voitic, G., Wiltsche, H., Stangl, C., Fauler, G., Thaler, A., & Hacker, V. (2015). Thermal runaway of commercial 18650 Li-ion batteries with LFP and NCA cathodes – impact of state of charge and overcharge. *RSC Advances, 5*, 57171–57186. https://doi.org/10.1039/C5RA05897J
- Baird, A. R., Archibald, E. J., Marr, K. C., & Ezekoye, O. A. (2020). Explosion hazards from lithium-ion battery vent gas. *Journal of Power Sources, 446*, 227257. https://doi.org/10.1016/j.jpowsour.2019.227257
- Bugryniec, P. J., Resendiz, E. G., Nwophoke, S. M., Khanna, S., James, C., & Brown, S. F. (2024). Review of gas emissions from lithium-ion battery thermal runaway failure — Considering toxic and flammable compounds. *Journal of Energy Storage, 87*, 111288. https://doi.org/10.1016/j.est.2024.111288
- Zabetakis, M. G. (1965). *Flammability characteristics of combustible gases and vapors* (Bulletin 627). U.S. Bureau of Mines. https://stacks.cdc.gov/view/cdc/235822

**Metode statistik dan keandalan**

- Akaike, H. (1974). A new look at the statistical model identification. *IEEE Transactions on Automatic Control, 19*(6), 716–723. https://doi.org/10.1109/TAC.1974.1100705
- Rausand, M., & Høyland, A. (2004). *System Reliability Theory: Models, Statistical Methods, and Applications* (2nd ed.). Wiley-Interscience.

**Standar (cek edisi terbaru)**

- NFPA 855, *Standard for the Installation of Stationary Energy Storage Systems*.
- NFPA 69, *Standard on Explosion Prevention Systems*.

**Pustaka perangkat lunak:** [NumPy](https://numpy.org/doc/), [pandas](https://pandas.pydata.org/docs/), [SciPy](https://docs.scipy.org/doc/scipy/) (`scipy.stats`, `scipy.integrate.solve_ivp`), [Matplotlib](https://matplotlib.org/stable/).

## 10. Lisensi

- **Kode** (notebook dan skrip): MIT License, lihat [`LICENSE`](LICENSE).
- **Data** (`data/Thermal_Runaway_Experiments_Database.csv`): © Felix Elsner, RWTH Aachen University, dilisensikan **CC BY 4.0**. Salinan disertakan tanpa perubahan untuk keperluan reproduksi. Lihat [`data/README.md`](data/README.md).
