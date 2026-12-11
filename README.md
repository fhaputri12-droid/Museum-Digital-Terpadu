# Museum Digital Terpadu

Platform prototipe museum digital terpadu yang menggabungkan **klasifikasi citra koleksi berbasis CNN (MobileNetV2)**, **pemandu dialog katalog berbasis LLM (Gemini API) yang terikat metadata resmi**, serta **penerbitan sertifikat edisi katalog berbasis IPFS dan Smart Contract ERC-721 (`MuseumCatalogNFT`)**.

> **Catatan Ruang Lingkup:** Keberhasilan klasifikasi citra, respons pemandu dialog, maupun transaksi pencatatan sertifikat ERC-721 membuktikan alur kerja sistem digital dan integritas pencatatan kriptografis. Hal tersebut **tidak** menyimpulkan keaslian fisik artefak ataupun akurasi sejarahnya.

---

## Arsitektur & Alur Kerja Utama

1. **Klasifikasi Citra Koleksi (`ai-backend/`, `POST /predict`)**
   - Backend Python FastAPI memvalidasi berkas gambar, melakukan pra-pemrosesan (`224x224` RGB), dan menjalankan inferensi model **MobileNetV2** (`model_museum.pth`) untuk memprediksi 3 kategori: `Patung / Arca`, `Keramik / Gerabah`, dan `Manuskrip / Prasasti`.
   - Kurator tetap memiliki kendali penuh (*human-in-the-loop*) untuk meninjau atau mengubah kategori prediksi AI sebelum pencetakan sertifikat.
2. **Pemandu Dialog Katalog Berkonteks (`ai-backend/`, `POST /chat`)**
   - Mengirimkan judul, kategori, dan deskripsi katalog resmi koleksi aktif bersama pertanyaan pengunjung ke Gemini API dengan *system prompt* pembatas konteks (plus *fallback* katalog deterministik).
   - Dirancang untuk menjawab hanya berdasarkan metadata katalog yang tercatat serta menolak pertanyaan yang detailnya tidak tersedia atau di luar topik museum tanpa mengarang fakta.
3. **Penerbitan Sertifikat IPFS & ERC-721 (`blockchain/`, `frontend/`)**
   - Mengunggah gambar koleksi dan metadata JSON ke **IPFS (Pinata)** untuk memperoleh `tokenURI` (`ipfs://<CID>`), menghitung hash SHA-256 berkas citra (`catalogHash`), lalu memanggil fungsi `mintEdition` pada kontrak `MuseumCatalogNFT.sol` melalui **MetaMask**.
   - Kontrak mendukung kontrol akses `CURATOR_ROLE` (`AccessControl`), pencegahan duplikasi `editionId`, pelacakan versi revisi melalui `previousTokenId`, dan event `EditionMinted`.

---

## Tangkapan Layar Demo

### 1. Halaman Utama & Koneksi Dompet
![Halaman Utama Museum Digital Terpadu](./docs/screenshots/01-home.png)
*Antarmuka utama aplikasi web yang menampilkan koneksi dompet MetaMask (akun demo lokal Hardhat), panel unggah dan klasifikasi AI, panel Pemandu Dialog Katalog (LLM), serta Galeri Koleksi Terverifikasi.*

### 2. Klasifikasi Citra Koleksi (MobileNetV2)
![Klasifikasi Citra Koleksi dengan MobileNetV2](./docs/screenshots/02-classification-guide.png)
*Alur klasifikasi citra koleksi yang menampilkan pratinjau gambar demo (`test_arca_06.jpg`), hasil prediksi kategori `Patung / Arca`, skor confidence model, dan draf deskripsi katalog yang dapat disunting kurator.*

### 3. Penerbitan Sertifikat NFT, Dialog Pemandu & Galeri Terverifikasi
![Penerbitan Sertifikat ERC-721, Pemandu Dialog LLM, dan Galeri Terverifikasi](./docs/screenshots/03-certificate.png)
*Tampilan terpadu pasca-minting yang memperlihatkan notifikasi keberhasilan transaksi ERC-721 (`Token #3`), sesi tanya jawab Pemandu Dialog Katalog berbasis metadata aktif, serta Galeri Koleksi Terverifikasi yang memuat item terbit dari blockchain dan IPFS.*

---

## Ringkasan Hasil Pengujian yang Tercatat

- **Klasifikasi Citra (`ai-backend/eval_report.json`, 30 citra uji seimbang):** MobileNetV2 (*Frozen Backbone* dan *Fine-Tuned*) mencapai akurasi **96,67%** (`Macro-F1: 0,9666`, waktu inferensi rata-rata `< 18 ms` di CPU), dibandingkan baseline **SVM (Histogram HSV + GLCM)** dengan akurasi **33,33%** (`Macro-F1: 0,3226`).
- **Pemandu Dialog LLM:** Pada uji 10 skenario terhadap koleksi *Arca Ganesha Berdiri* (8 pertanyaan seputar koleksi dan 2 pertanyaan di luar topik), sistem menjawab fakta yang tersedia di katalog dan menolak detail yang tidak tercatat maupun kueri di luar topik tanpa halusinasi.
- **Smart Contract (`blockchain/`):** **28/28 unit test** lulus (`npx hardhat test`), cakupan kode **100%** pada statement, branch, function, dan line (`npx hardhat coverage`), serta terverifikasi aktif di **Ethereum Sepolia Testnet** (`0x1aC80A7b59dED92195DB92521F018Be40281609A`).
- **Integrasi & Usability:** Seluruh **6 skenario** pengujian integrasi end-to-end berjalan sesuai rancangan, dengan skor usability awal dari 3 penguji sebesar **4,67/5** (kemudahan alur), **5,00/5** (kejelasan pesan status/galat), dan **4,67/5** (kegunaan pemandu dialog).

---

## Struktur Direktori

```text
Museum-Digital-Terpadu/
├── ai-backend/          # Layanan FastAPI (/predict, /chat), pelatihan & eval_report.json
├── blockchain/          # Kontrak MuseumCatalogNFT.sol, unit test Hardhat, bukti deploy Sepolia
├── docs/
│   ├── screenshots/     # Tangkapan layar demo yang bersih untuk dokumentasi & artikel
│   └── JICTRA_Draft_Article.docx
└── frontend/            # Antarmuka web React + Vite + Ethers.js
```

---

## Dokumentasi Artikel Ilmiah

Draf artikel ilmiah berbahasa Inggris berformat templat **JICTRA ITB** tersedia di [`./docs/JICTRA_Draft_Article.docx`](./docs/JICTRA_Draft_Article.docx).
