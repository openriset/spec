# Dokumen Wacana 03: Platform Reputation on Smart Contracts

## 1. Gamifikasi Kredibilitas (Cendol & Bata)
Pada **OpenRiset Platform**, kita mengusung sistem interaksi layaknya forum kredibel, lengkap dengan reputasi *Cendol* (Upvote yang menambah kredibilitas) dan *Bata* (Downvote untuk diskusi kurang berkualitas).

## 2. Mengapa Smart Contracts?
Sistem reputasi di dalam database SQL mudah dimanipulasi oleh administrator database. Untuk platform sosial media ilmiah tingkat tinggi, reputasi (*Cendol/Bata*) seharusnya:
- Terbuka dan dapat diaudit secara matematis (*provably fair*).
- Sepenuhnya dimiliki oleh pengguna (*Self-Sovereign Reputation*).

## 3. Desain Arsitektur (Token Non-Transferable / Soulbound)
- Reputasi tidak boleh diperjualbelikan. Oleh karena itu, kita dapat menggunakan konsep **Soulbound Tokens (SBT)**.
- Saat seorang peneliti mempublikasikan riset yang banyak disitasi, ia mendapatkan token reputasi SBT "Cendol" yang melekat pada dompet / identitas akademiknya secara permanen di blockchain.
- *Smart Contract* (misal di jaringan Layer 2 Ethereum seperti Arbitrum atau Polygon untuk efisiensi biaya) mengatur logika distribusi reputasi secara transparan tanpa campur tangan pihak ketiga.

## 4. Manfaat (*Portability*)
Jika di masa depan muncul platform pesaing selain OpenRiset, peneliti tidak perlu membangun reputasinya dari nol (*cold start problem*). Karena reputasinya berada di Blockchain, ia dapat menghubungkan akunnya ke platform manapun dan "membawa" seluruh rekam jejak kredibilitas dan sitasinya.
