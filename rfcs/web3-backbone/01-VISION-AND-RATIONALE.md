# Dokumen Wacana 01: Visi dan Rasionalisasi Desentralisasi

## 1. Pengantar
Dokumen ini merupakan eksplorasi konseptual (*Request for Comments*) untuk visi jangka panjang ekosistem OpenRiset. Meskipun saat ini arsitektur Cloud-Native / Serverless (Vercel, Edge Workers, NeonDB) sudah sangat mencukupi, stabil, dan jauh lebih efisien untuk kebutuhan jangka pendek/menengah, kita harus memiliki visi bagaimana infrastruktur ini berevolusi untuk mencapai kedaulatan data secara penuh.

## 2. Mengapa Web3 / Desentralisasi?
Tujuan utama dari sains terbuka (*open science*) adalah memastikan bahwa literatur ilmiah dapat diakses, tidak dapat diubah (*immutable*), dan tidak dapat disensor oleh entitas sentral tunggal.
1. **Keabadian (*Permanence*)**: Mengamankan karya ilmiah dari risiko vendor cloud yang bangkrut atau berhentinya pendanaan server.
2. **Kedaulatan Data**: Peneliti dan institusi (termasuk sekolah K-12) sepenuhnya memegang kendali atas data mereka.
3. **Anti-Sensor**: Memastikan kebebasan akademik tidak dibatasi oleh regulasi platform terpusat.

## 3. Trade-offs yang Perlu Dipertimbangkan
Penerapan teknologi Blockchain, IPFS, dan Web3 bukanlah *silver bullet*. Terdapat berbagai tantangan yang membuatnya "overkill" untuk diterapkan saat ini:
- **Biaya Transaksi (*Gas Fees*)**: Setiap penulisan ke blockchain publik membutuhkan biaya.
- **Kompleksitas UX**: Pengguna awam, terutama siswa K-12 dan peneliti senior, tidak terbiasa menggunakan *wallet* kripto (misalnya MetaMask).
- **Kecepatan (*Latency*)**: Jaringan desentralisasi lebih lambat dibanding database relasional terpusat seperti PostgreSQL.

## 4. Konklusi Jangka Panjang
Teknologi Web3 harus diperlakukan sebagai "Backbone Cadangan" (*Immutable Data Layer*) sementara interaksi harian tetap menggunakan arsitektur Web2 (*Edge Native*) yang cepat. Kita menyebutnya sebagai arsitektur hibrida (*Hybrid Architecture*).
