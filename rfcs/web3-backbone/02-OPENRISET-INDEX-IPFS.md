# Dokumen Wacana 02: OpenRiset Index pada IPFS & Arweave

## 1. Konsep Dasar
**OpenRiset Index** dirancang sebagai alternatif dari sistem indeksasi sitasi tradisional (SINTA/Scopus) yang lebih ramah bagi segala jenjang pendidikan (K-12 hingga profesor). Dalam wacana desentralisasi, seluruh metadata JSON-LD (berisi abstrak, penulis, institusi, dan referensi) tidak hanya disimpan di database PostgreSQL, namun juga didistribusikan ke jaringan penyimpanan terdesentralisasi seperti **IPFS** (InterPlanetary File System) atau **Arweave**.

## 2. IPFS dan Content Identifiers (CID)
Dalam sistem terdesentralisasi, lokasi data ditentukan oleh konten itu sendiri (Content-based addressing) bukan oleh server (Location-based addressing).
- Setiap *paper* atau tugas akhir akan di-hash dan menghasilkan sebuah CID (contoh: `QmYwAPJzv5CZsnA625s3Xf2nemtYgPpHdWEz79ojWnPbdG`).
- CID ini dapat berfungsi secara permanen sebagai pengganti/pelengkap DOI (Digital Object Identifier).
- ORID (OpenRiset Identifier) dapat dirancang untuk memetakan langsung ke CID pada IPFS.

## 3. Implementasi Arweave untuk Keabadian (Permaweb)
Meskipun IPFS hebat, data di IPFS bisa hilang jika tidak di-*pin* (disimpan oleh node).
- **Arweave** menawarkan sistem *pay-once, store-forever*. Dengan membayar biaya di awal yang sangat murah untuk file JSON/teks, metadata karya ilmiah K-12 akan hidup selamanya secara kriptografis (*Permaweb*).

## 4. Keuntungan bagi K-12 dan BRIDA
- Karya tulis siswa SMP/SMA tidak akan lenyap ketika web sekolah *down* atau terkena peretasan.
- BRIDA (Badan Riset dan Inovasi Daerah) tidak perlu dipusingkan dengan biaya langganan server arsip jangka panjang; setiap dokumen yang di-hash telah didistribusikan ke jaringan *peer-to-peer* global.
