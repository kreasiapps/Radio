# Radio Lintas Masa 📻

Siaran radio yang menyeberangi zaman. Pilih eranya, dan semuanya berubah
mengikuti masa: radionya, mejanya, karakter suaranya — EQ, kresek, desis,
dengung, sampai lebar stereonya diproses langsung di browser (Web Audio).

![Gelombang Emas 1938 — radio tabung di atas meja jati](assets/era-1938.svg)

## Empat era

| Era | Siaran | Karakter suara |
| --- | --- | --- |
| **1938** | Gelombang Emas — radio tabung katedral di meja jati | Mono sempit 320 Hz–3,4 kHz, kresek piringan hitam, dengung 50 Hz, goyangan pitch, reverb ruang jauh |
| **1968** | Gelombang Transistor — transistor krem-hijau di meja formika | 140 Hz–5,6 kHz, desis AM, siulan heterodyne, stereo sempit |
| **1987** | Frekuensi Kaset — boombox di meja kaca | EQ V-shape, desis pita kaset, wow/flutter halus |
| **2026** | Sinyal Digital — radio pintar kaca di meja kayu muda | Flat hi-res, stereo lebar, tanpa noise |

Tiap era punya playlist-nya sendiri; era 1938, 1968, dan 1987 sudah
berisi playlist bawaan masing-masing empat lagu Treblo yang ditanam
sekali ke browser baru (tidak menimpa playlist tersimpan pengelola, dan
tidak muncul lagi sesudah dihapus). Play bar-nya sengaja ramping: hanya
**Prev / Play / Pause / Next**, toggle **EQ** dan **Noise**, dan slider
**volume** — tanpa judul lagu, seperti radio sungguhan. Pintasan keyboard:
`Spasi` putar/jeda, `←`/`→` lagu sebelum/berikutnya, `1`–`4` ganti era.

## Sumber lagu: Suno & Treblo

Lagu ditambahkan pengelola lewat halaman **Studio** (beralamat `#studio`,
terkunci PIN). Form tambah lagu menerima:

- Link `suno.com/song/…` atau UUID lagu Suno — diputar lewat server
  `mysuno.stb.biz.id`.
- Link `treblo.com/song/…` — diurai otomatis menjadi URL audio CDN-nya,
  atau tempel langsung URL `cdn.treblo.com/generations3/audio_…ogg`.
- URL audio langsung (mp3/m4a/mp4/wav/ogg).

Supaya EQ era bisa bekerja, lagu diunduh sekali menjadi Blob di browser
(CDN Treblo mengizinkan fetch langsung; untuk Suno dipakai proxy CORS
cadangan berurutan), lalu diputar dari Blob itu dan di-cache selama halaman
terbuka. Bila unduhan gagal, lagu tetap bunyi sebagai streaming langsung
dengan noise era. Playlist tersimpan di `localStorage` browser pengelola,
dan bisa diekspor/diimpor sebagai JSON dari Studio.

> Catatan PIN: PIN Studio hanya pengunci tampilan lokal di browser itu —
> playlist tiap pengunjung tersimpan di browsernya sendiri, jadi tidak ada
> data server yang terlindungi PIN ini. Ganti PIN awalnya dari menu
> **Alat admin** di Studio.

## Generator lirik per era

Studio juga berisi generator lirik yang mengikuti era aktif: genre dan tempo
khas zamannya (keroncong/langgam/swing/waltz untuk 1938, city pop/synth-pop
untuk 1987, dan seterusnya), diksi anti-anakronisme, pilihan mood, vokal
pria/wanita/duet, dan bahasa Indonesia/Inggris. Hasilnya lirik berlabel
bagian + style prompt siap tempel ke Suno/Treblo. Efek radio (kresek/EQ)
sengaja **tidak** diminta ke generator lagu, karena sudah ditambahkan
pemutar ini. Mesinnya Gemini (`gemini-helium`) dengan API key milik
pengguna sendiri yang tersimpan lokal di browser; tanpa key, generator
jatuh ke draf lokal dan melabelinya apa adanya.

## Menjalankan

Satu file HTML + folder `assets/`, tanpa build dan tanpa dependensi:

```bash
# cukup buka index.html, atau sajikan folder ini:
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Foto radio tiap era disimpan sebagai SVG pembungkus WebP base64
(`assets/era-*.svg`) supaya repo tetap berisi file teks; browser
menampilkannya sama seperti gambar biasa.

## Struktur

```
index.html          seluruh aplikasi (UI, EQ/noise era, Studio, generator lirik)
assets/era-1938.svg radio tabung 1938
assets/era-1968.svg radio transistor 1968
assets/era-1987.svg boombox kaset 1987
assets/era-2026.svg radio pintar 2026
audio/              salinan permanen lagu playlist bawaan (lihat audio/README.md)
```

Bagian dari [Kreasi Apps](https://kreasiapps.github.io/) — dibuat oleh
apahudi bersama Muse.
