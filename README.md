# Lumière Élegance - Salon Landing Page

Website landing page untuk salon premium **Lumière Élegance** dengan desain ultra-luxury minimalist.

## 🎨 Fitur

- ✅ **Responsive Design** - Tampil sempurna di semua perangkat
- ✅ **Sticky Navbar** - Navigasi tetap terlihat saat scroll
- ✅ **Smooth Scrolling** - Transisi halus antar section
- ✅ **SEO Optimized** - Meta tags lengkap untuk SEO
- ✅ **WhatsApp Integration** - Tombol booking langsung ke WhatsApp
- ✅ **Google Maps Embed** - Peta lokasi salon
- ✅ **Mobile Menu** - Menu hamburger untuk mobile
- ✅ **Modern UI/UX** - Desain luxury dengan animasi halus

## 🚀 Teknologi

- **HTML5** - Struktur semantik
- **TailwindCSS** - Styling dengan utility classes (CDN)
- **Alpine.js** - Interaktivitas ringan (CDN)
- **Google Fonts** - Playfair Display & Montserrat

## 📦 Instalasi & Penggunaan

### Lokal Development

1. Clone atau download repository ini
2. Buka file `index.html` di browser
3. Atau gunakan live server:
   ```bash
   # Dengan Python
   python -m http.server 8000
   
   # Dengan Node.js (http-server)
   npx http-server
   ```

### Deployment

Website ini bisa langsung di-deploy ke:

#### **Vercel** (Recommended)
1. Install Vercel CLI: `npm i -g vercel`
2. Di folder project, jalankan: `vercel`
3. Atau drag & drop folder ke [vercel.com](https://vercel.com)

#### **Netlify**
1. Drag & drop folder ke [netlify.com](https://netlify.com)
2. Atau gunakan Netlify CLI: `netlify deploy`

#### **Cloudflare Pages**
1. Upload folder ke [pages.cloudflare.com](https://pages.cloudflare.com)
2. Atau connect dengan GitHub repository

## ⚙️ Kustomisasi

### Mengubah Konten
Edit file `index.html` dan cari section yang ingin diubah:
- **Logo**: Line 50 - `LUMIÈRE`
- **Hero Text**: Line 82-88
- **Services**: Line 133-203
- **Contact Info**: Line 256-257 (WhatsApp & Phone)
- **Address**: Line 280 (Footer) & Line 265 (Maps)

### Mengubah Warna
Warna menggunakan TailwindCSS custom colors. Cari dan ganti:
- `#D4AF37` - Gold accent
- `#B59020` - Gold hover
- `#2C2C2C` - Text primary
- `#666666` - Text secondary
- `#F9F9F9` - Background
- `#FFFFFF` - White

### Google Maps
1. Buka [Google Maps](https://www.google.com/maps)
2. Cari alamat salon
3. Klik "Share" → "Embed a map"
4. Copy iframe code
5. Ganti iframe di line 265-273

### WhatsApp Link
Format: `https://wa.me/[NOMOR]?text=[PESAN]`
- Ganti `6281234567890` dengan nomor WhatsApp yang benar
- Pesan default bisa diubah di line 256

## 📱 Sections

1. **Navbar** - Sticky navigation dengan mobile menu
2. **Hero** - Headline utama dengan CTA button
3. **Our Philosophy** - Features dengan icons
4. **Treatments** - 3 service cards (Hair, Facial, Spa)
5. **Testimonial** - Quote dari customer
6. **Book Now** - CTA section dengan WhatsApp & Phone
7. **Google Maps** - Lokasi salon
8. **Footer** - Contact info & social media

## 🎯 Performance

- **Lighthouse Score**: 90+ (Target)
- **No Build Step**: Langsung HTML, siap deploy
- **CDN Assets**: TailwindCSS & Alpine.js via CDN
- **Optimized Images**: Placeholder untuk production (ganti dengan gambar asli)

## 📝 Notes

- Ganti placeholder images dengan gambar asli untuk production
- Update Google Maps embed dengan koordinat yang benar
- Pastikan nomor WhatsApp dan telepon sudah benar
- Test semua link sebelum deploy

## 📄 License

Free to use for your salon business.

---

**Made with ❤️ for Lumière Élegance**