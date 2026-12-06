# JoiVis v.2 — Audio Visualizer Studio

Aplikasi web **Audio Visualizer Studio** berbasis HTML5 Canvas & Web Audio API yang berjalan langsung di browser tanpa memerlukan backend.

## ✨ Fitur Utama
- **Multi-Layer Visualizer**: 11 gaya visualisasi (*Round Bars, LED Classic, Mirror, Radial, NCS Pulse, DNA Helix, Wave, Starburst, Play Bar*) + efek partikel.
- **Multi-Layer Teks**: Mendukung banyak layer teks dengan 16 pilihan Google Fonts, efek (*Shadow, Glow, Neon, Outline*), dan animasi (*Pulse, Float, Shake, Glitch*).
- **Background & Overlay Kustom**: Unggah gambar latar dan logo/overlay dengan pengaturan *blur, dim, blending mode*, serta animasi reaktif terhadap bass.
- **Lirik & Deteksi AI**: Dukungan file `.lrc`, mode karaoke (*Normal, Per Kata, Per Huruf*), editor sinkronisasi per baris, serta deteksi lirik otomatis menggunakan **Gemini API**.
- **Export Video**: Rekam dan unduh hasil visualisasi beserta audionya dalam format **WebM / MP4** (720p atau 1080p).

---

## 📁 Struktur Folder untuk Cloudflare Workers

Pastikan struktur folder proyek Anda tersusun seperti berikut sebelum di-deploy:

```text
vizualizer/
├── public/
│   └── index.html       <-- Rename file audio-visualizer-studio.html menjadi index.html
├── package.json
├── wrangler.jsonc
└── README.md
```

---

## 🚀 Cara Menjalankan & Deploy ke Cloudflare Workers

### 1. Persiapan
Pastikan [Node.js](https://nodejs.org/) sudah terinstal, lalu jalankan perintah berikut di terminal:

```bash
# Buat folder public dan pindahkan file HTML utama
mkdir -p public
mv audio-visualizer-studio.html public/index.html

# Instal Wrangler CLI
npm install
```

### 2. Uji Coba Lokal
Jalankan server lokal Cloudflare Workers:
```bash
npm run dev
```

### 3. Deploy via CLI
Login ke akun Cloudflare Anda lalu deploy:
```bash
npx wrangler login
npm run deploy
```

### 4. Deploy Otomatis via GitHub (Cloudflare Dashboard)
1. Push seluruh file ke repositori GitHub:
   ```bash
   git init
   git add .
   git commit -m "Setup JoiVis v.2 for Cloudflare Workers"
   git branch -M main
   git remote add origin https://github.com/joibudiman/vizualizer.git
   git push -u origin main
   ```
2. Buka **Cloudflare Dashboard** > **Workers & Pages** > **Create** > **Workers** > **Connect to Git**.
3. Pilih repositori `joibudiman/vizualizer`.
4. Biarkan *Build command* kosong dan klik **Save and Deploy**.

---

## ☕ Dukungan
Created by **Budijoi © 2026**  
Gratis digunakan. Jika ingin traktir kopi, bisa top-up ke **DANA: 085323073037**.
