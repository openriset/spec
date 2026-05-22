# Dokumen Wacana 05: Peta Jalan Transisi Bertahap (Gradual Migration Path)

## 1. The UX Challenge
Sistem yang sepenuhnya terdesentralisasi memiliki kelemahan di bagian *User Experience* (UX). Pengguna (siswa, guru, dosen, periset independen) **tidak boleh** dibebankan untuk menghafal *seed phrase* atau menyetujui transaksi kripto tiap kali mereka mengubah profil.

## 2. Fase 1: Cloud-Native & Serverless (Current State)
- Arsitektur berjalan pada Vercel/Cloudflare Workers (Edge Computing) dan terhubung dengan PostgreSQL (misal NeonDB).
- Sistem sangat cepat, *developer experience* sangat baik, biaya server terjangkau.
- Skema JSON-LD terstandarisasi, siap pakai, namun belum ditautkan ke IPFS.

## 3. Fase 2: Shadow Mirroring ke IPFS
- UX sama sekali tidak berubah. Pengguna tetap *login* menggunakan email / Google / OAuth tradisional.
- Di sisi *backend* (cron job / background task), sistem akan mengekstrak metadata dari riset yang sudah "terverifikasi" (mendapat reputasi Cendol tinggi atau disetujui kampus) lalu mengunggahnya (*mirroring*) ke jaringan IPFS/Arweave.
- ORID (OpenRiset Identifier) akan mengembalikan tautan lokal dan cadangan tautan desentralisasi (`ipfs://...`).

## 4. Fase 3: Account Abstraction & Smart Contracts
- Mulai menggunakan *Account Abstraction* (ERC-4337) sehingga dompet Blockchain di-generate dan diamankan di balik layar tanpa pengguna menyadarinya.
- Reputasi "Cendol" dan "Bata" mulai di-log ke dalam *Smart Contract* Layer 2 (seperti Polygon) dengan biaya *gas* yang disubsidi (*sponsored transactions*) oleh *paymaster* OpenRiset.
- Reputasi menjadi permanen di blockchain, namun pengguna masih merasakan interaksi web2 biasa.

## 5. Fase 4: Full Sovereign DID Integration
- Pengguna ahli/institusi dapat secara mandiri menghubungkan DID mereka.
- OpenRiset berfungsi sepenuhnya sebagai *gateway/indexer* yang membaca data langsung dari jaringan *peer-to-peer* dan Blockchain, bukan dari database internal milik perusahaan.

**Kesimpulan:** Kita dapat terus memfokuskan pengembangan pada Fase 1 dengan kepastian bahwa seluruh skema kode dan database dirancang untuk kompatibel secara *native* pada perpindahan ke Fase 2 hingga 4 di masa depan.
