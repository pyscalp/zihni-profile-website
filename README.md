# Zihni Profile Website

Website profile untuk Zihni, siswa SMP kelas 2 yang dibuat dengan Vite dan Tailwind CSS.

## Cara Menjalankan

### 1. Install Dependencies
```bash
npm install
```

### 2. Menjalankan Development Server
```bash
npm run dev
```
Website akan berjalan di `http://localhost:5173`

### 3. Build untuk Production
```bash
npm run build
```
File hasil build akan tersimpan di folder `dist/`

### 4. Preview Build
```bash
npm run preview
```

## Deploy ke Netlify

1. Build project terlebih dahulu:
   ```bash
   npm run build
   ```

2. Upload folder `dist/` ke Netlify atau connect repository ke Netlify

3. Set build command di Netlify:
   - Build command: `npm run build`
   - Publish directory: `dist`

## Struktur Project

```
├── public/
│   ├── images/          # Gambar SVG
│   └── favicon.svg      # Favicon
├── index.html           # Halaman utama
├── style.css           # Tailwind CSS
├── package.json        # Dependencies
├── vite.config.js      # Konfigurasi Vite
├── tailwind.config.js  # Konfigurasi Tailwind
└── postcss.config.js   # Konfigurasi PostCSS
```

## Fitur

- ✅ Responsive design (mobile & desktop)
- ✅ Modern UI dengan Tailwind CSS
- ✅ Smooth scrolling animations
- ✅ SVG icons dan illustrations
- ✅ Optimized untuk performance
- ✅ Ready untuk deploy ke Netlify

## Teknologi

- Vite (Build tool)
- Tailwind CSS (Styling)
- Vanilla JavaScript (Interactions)
- SVG (Icons & illustrations)
