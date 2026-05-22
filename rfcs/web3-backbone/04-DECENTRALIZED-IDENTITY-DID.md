# Dokumen Wacana 04: Decentralized Identity (DID) & Verifiable Credentials

## 1. Identitas Peneliti Tanpa Ketergantungan Institusi
Saat ini, peneliti atau mahasiswa sangat bergantung pada email `ac.id` atau `edu` untuk membuktikan bahwa mereka terdaftar di sebuah institusi (SIA/Sistem Informasi Akademik).

## 2. Konsep DID (Decentralized Identifiers)
DID memungkinkan pengguna memiliki pengenal digital yang diamankan oleh kunci publik/privat secara independen, tanpa bergantung pada organisasi sentral mana pun (seperti Google, Microsoft, atau Kampus).
- Format: `did:openriset:123456789abcdefghi`
- Di balik layar, DID didukung oleh sistem kriptografi yang tertaut dengan jaringan terdesentralisasi.

## 3. Verifiable Credentials (VC)
Verifiable Credentials adalah dokumen digital yang buktinya dijamin oleh kriptografi.
- **Kasus Penggunaan**: Sebuah Universitas dapat menerbitkan VC "Ijazah Kelulusan" atau "Telah Lulus Sidang Skripsi" ke dompet DID mahasiswa.
- VC ini dapat dibagikan kepada OpenRiset Index.
- Jaringan akan dapat memvalidasi secara matematis bahwa tugas akhir tersebut benar-benar diverifikasi oleh universitas yang sah (Node Kampus), **tanpa perlu** melakukan *ping* berulang-ulang ke server kampus tersebut.

## 4. Relevansi untuk Pendidikan K-12
Bagi siswa tingkat dasar/menengah, profil DID mereka dapat mengumpulkan *Verifiable Credentials* dari lomba Karya Ilmiah Remaja (KIR) atau validasi dari mentor/guru. Profil ini berkembang terus hingga mereka masuk ke jenjang perguruan tinggi, menjaga kontinuitas sejarah akademik secara utuh.
