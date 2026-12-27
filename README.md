# Radio Lintas Masa 📻

Siaran radio yang menyeberangi zaman. Pilih dekadenya, dan semuanya
berubah mengikuti masa: perangkatnya, mejanya, material tombolnya,
karakter suaranya — EQ, noise, dengung, sampai lebar stereonya diproses
langsung di browser (Web Audio) — plus visualizer yang mengikuti beat
lagu dengan jenis sesuai zaman.

**Live:** https://kreasiapps.github.io/RadioLintasMasa/

![1930 · Big Band Swing, Classic Jazz & Blues — gramofon](assets/era-1930.svg)

## Delapan dekade

Nama tampilan cukup tahun dan genre; perangkatnya tampil kecil di
caption foto.

| Dekade | Genre | Perangkat | Karakter suara | Visualizer |
| --- | --- | --- | --- | --- |
| **1930** | Big Band Swing, Classic Jazz & Blues | Gramofon Mekanis & Elektrik | Mono sempit 250 Hz–3 kHz, kresek piringan hitam, goyangan pitch, reverb ruang | Dial VU analog krem/kuningan |
| **1940** | Wartime Ballad, Bebop & Jump Blues | Tabletop Radio | Mono 180 Hz–4,5 kHz, kresek halus, dengung 50 Hz | Mata kucing hijau (magic eye) |
| **1950** | Rock n Roll, Doo-Wop & Golden Ballad | Pocket Transistor Radio | 160 Hz–6 kHz, desis AM, stereo sangat sempit | Lampu titik pastel |
| **1960** | British Invasion, Soul & Psychedelic Rock | Portable Transistor Radio | 100 Hz–8 kHz, desis AM, siulan tuning | Lampu titik krem-teal |
| **1970** | Disco, Funk & Classic Rock | Boombox / Ghetto Blaster | 55 Hz–13 kHz, bass hangat, desis pita | Bar LED hijau-kuning-merah |
| **1980** | Synth-Pop, City Pop & Power Ballad | Mini Compo Hi-Fi | 40 Hz–16 kHz, EQ V-shape, desis pita sangat halus | Bar neon dengan peak cap |
| **1990** | Grunge, Contemporary R&B & Eurodance | Sony Discman ESP | 30 Hz–18 kHz, stereo penuh, hiss nyaris tak terdengar | Bar LCD segment |
| **2000** | Pop Funk, Indie Rock & Modern R&B | Apple iPod Click Wheel | 20 Hz–19,5 kHz, flat, tanpa noise | Gelombang oranye + ring Click Wheel |

Tiap dekade punya playlist-nya sendiri. Play bar-nya sengaja ramping:
hanya **Prev / Play / Pause / Next**, toggle **EQ** dan **Noise**, dan
slider **volume** — tanpa judul lagu, seperti radio sungguhan.
Pintasan keyboard: `Spasi` putar/jeda, `←`/`→` lagu sebelum/berikutnya,
`1`–`8` ganti dekade.

## Playlist auto-update dari folder

Lagu untuk semua pendengar cukup di-upload ke folder dekade di repo ini:

```
audio/1930/  audio/1940/  audio/1950/  audio/1960/
audio/1970/  audio/1980/  audio/1990/  audio/2000/
```

File `.ogg`, `.m4a`, `.mp3`, atau `.wav` yang masuk folder itu otomatis
terdeteksi dan masuk playlist dekadenya — judulnya diambil dari nama
file, jadi beri nama yang rapi, misalnya
`1970 - Sepatu Putih di Malam Sabtu - Treblo.ogg`. Lagu diputar lewat
jsDelivr (`cdn.jsdelivr.net/gh/kreasiapps/Radio@main/audio/…`) yang
mengirim CORS, supaya EQ era tetap bekerja. Daftar folder dibaca dari
manifest `audio/playlist.json` yang dibuat ulang otomatis oleh workflow
`.github/workflows/playlist-manifest.yml` setiap ada push ke `audio/`,
dengan GitHub tree API dan listing jsDelivr sebagai cadangan. Folder
lama `audio/1938`, `audio/1968`, `audio/1987`, dan `audio/2026` tetap
terbaca dan dipetakan ke dekade 1930, 1960, 1980, dan 2000.

Selain lagu folder, pengelola bisa menambah lagu manual lewat halaman
**Studio** (beralamat `#studio`, terkunci PIN). Form tambah lagu
menerima:

- Link `treblo.com/song/…` — diurai otomatis menjadi URL audio CDN-nya,
  atau tempel langsung URL `cdn.treblo.com/generations3/audio_…ogg`.
- Link `suno.com/song/…` atau UUID lagu Suno — diputar lewat server
  `mysuno.stb.biz.id`.
- URL audio langsung (mp3/m4a/mp4/wav/ogg).

URL streaming player Treblo (`slopspout.treblo.com/stream/…`) ditolak
dengan penjelasan, karena itu bukan file audio. Playlist manual
tersimpan di `localStorage` browser pengelola dan bisa diekspor/diimpor
sebagai JSON dari Studio; lagu bawaan ditanam sekali ke browser baru
(tidak menimpa playlist tersimpan, dan tidak muncul lagi sesudah
dihapus).

Supaya EQ dekade bisa bekerja, lagu diunduh sekali menjadi Blob di
browser (CDN Treblo dan jsDelivr mengizinkan fetch langsung; untuk Suno
dipakai proxy CORS cadangan berurutan), lalu diputar dari Blob itu dan
di-cache selama halaman terbuka, lagu berikutnya di-prefetch. Bila
unduhan gagal, lagu tetap bunyi sebagai streaming langsung dengan noise
era.

> Catatan PIN: PIN Studio hanya pengunci tampilan lokal di browser itu —
> playlist manual tiap pengunjung tersimpan di browsernya sendiri, jadi
> tidak ada data server yang terlindungi PIN ini. Ganti PIN awalnya dari
> menu **Alat admin** di Studio.

## Generator Prompt Lintas Masa

Studio juga berisi **Generator Prompt** (tanpa lirik) yang mengikuti
dekade aktif:

- **Referensi artis sesuai zaman** — 6 artis per dekade, total 48.
  Nama artis **tidak** ditulis di hasil prompt; yang ditulis hanya
  cirinya (warna vokal, instrumentasi, groove khasnya).
- **Genre, mood, dan tempo** menyesuaikan artis dan zaman yang dipilih:
  memilih artis mempersempit genre ke yang khas artis itu, mood ke yang
  cocok, dan tempo ke lima pilihan dalam rentang BPM khasnya.
- Pilihan vokal dan bahasa lirik nanti.
- Hasilnya style prompt siap tempel ke Suno/Treblo, maksimal 500
  karakter untuk bagian musik, ditambah blok Writing Style anti-klise
  (dilewati untuk instrumental). Bisa diedit, disalin, diunduh `.txt`,
  dan tersimpan di riwayat prompt browser ini.
- Efek radio (kresek/EQ) sengaja **tidak** diminta ke generator lagu,
  karena sudah ditambahkan pemutar ini; yang diminta hanya karakter
  rekaman zamannya.

Mesinnya Gemini dengan API key milik pengguna sendiri yang tersimpan
lokal di browser dan berbagi dengan aplikasi Kreasi lain
(`GEMINI_CUSTOM_API_KEY`). Modelnya bisa dipilih — `gemini-helium`
(bawaan, ada tier gratis), `gemini-4-neon`, `gemini-4-carbon`,
`gemini-4-hydrogen`, atau `gemini-3.5-flash-lite` — tersimpan berbagi
`LK_GEMINI_MODEL`; model berbayar yang ditolak key gratis otomatis
turun ke Helium. Tanpa key, prompt dibuat lokal dari data artis/genre
dan dilabeli apa adanya.

Semua lagu adalah hasil create di [TREBLO](https://treblo.com).

## Menjalankan

Satu file HTML + folder `assets/`, tanpa build dan tanpa dependensi:

```bash
# cukup buka index.html, atau sajikan folder ini:
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Foto perangkat tiap dekade disimpan sebagai SVG pembungkus WebP base64
(`assets/era-*.svg`) supaya repo tetap berisi file teks; browser
menampilkannya sama seperti gambar biasa. Versi live di
`RadioLintasMasa/` pada repo `kreasiapps.github.io` adalah satu file
HTML dengan foto tertanam sebagai data URI — kedua salinan selalu
disinkronkan.

## Struktur

```
index.html          seluruh aplikasi (UI, EQ/noise/visualizer dekade,
                    Studio, Generator Prompt)
assets/era-1930.svg gramofon 1930
assets/era-1940.svg tabletop radio 1940
assets/era-1950.svg pocket transistor 1950
assets/era-1960.svg portable transistor 1960
assets/era-1970.svg boombox 1970
assets/era-1980.svg mini compo 1980
assets/era-1990.svg Discman 1990
assets/era-2000.svg iPod Click Wheel 2000
audio/1930/ … audio/2000/  lagu per dekade (auto-update, lihat audio/README.md)
audio/playlist.json        manifest lagu folder (dibuat workflow)
```

Bagian dari [Kreasi Apps](https://kreasiapps.github.io/) — dibuat oleh
ApahUdi bersama Muse.
