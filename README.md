# Hab Modul Dr. Zulkifli

Laman modul, nota kuliah dan pautan oleh **Ts. Dr. Zulkifli Ahmad**, Fakulti Teknologi Kejuruteraan Mekanikal dan Automotif, Universiti Malaysia Pahang Al-Sultan Abdullah (UMPSA).

## Halaman

| Fail | Kandungan |
|---|---|
| `index.html` | Laman utama: modul pilihan, video, kursus, rak pautan, tentang saya |
| `modul.html` | Modul AutoCAD Pelukisan 2D (Edisi Ke-2); butang muat turun ke laman Google Sites modul |
| `nota.html` | Nota kuliah mengikut kursus (TRIZ, DRM2122 Industrial Design) |
| `manuscript.html` | Manuscript Planner: aplikasi merancang kertas jurnal dan prosiding |
| `assets/` | Imej dan mockup |

Laman ini HTML statik sepenuhnya, tanpa langkah build. Buka `index.html` terus dalam pelayar, atau aktifkan **GitHub Pages** (Settings → Pages → Deploy from a branch → `main` / root).

## Menambah nota baharu

Dalam `nota.html`, salin satu blok `<article>` nota yang sedia ada dalam kumpulan kursus yang sama dan tukar:

- thumbnail (`assets/…`), tajuk dan topik;
- butang kelabu *[Pautan fail akan ditambah]* kepada pautan fail sebenar, contohnya:

```html
<a href="https://drive.google.com/…" target="_blank" rel="noopener" class="pill" style="width:100%;box-sizing:border-box;background:#0071E3;color:#FFFFFF;font-size:16px">Buka nota</a>
```

© 2026 Ts. Dr. Zulkifli Ahmad. Bahan untuk tujuan pembelajaran; sila nyatakan sumber.
