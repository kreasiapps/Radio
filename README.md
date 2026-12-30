# Radio Lintas Masa 📻

Siaran radio yang menyeberangi zaman — versi audio
[TV Lintas Masa](https://kreasiapps.github.io/TVLintasMasa/). Pilih
dekadenya, dan semuanya berubah mengikuti masa: perangkatnya, mejanya,
material tombolnya, noise-nya, sampai visualizer-nya. Lagunya tidak
lagi dari playlist manual: tiap dekade dicari dan diacak otomatis dari
**YouTube**, jadi isinya berubah-ubah kayak siaran radio beneran.

**Live:** https://kreasiapps.github.io/RadioLintasMasa/

![1930 · Big Band Swing, Classic Jazz & Blues — gramofon](assets/era-1930.svg)

## Delapan dekade

Nama tampilan cukup tahun dan genre; perangkatnya tampil kecil di
caption foto. Musik saja per dekade — tanpa selingan film, berita,
atau iklan era.

| Dekade | Genre | Perangkat | Noise era | Visualizer |
| --- | --- | --- | --- | --- |
| **1930** | Big Band Swing, Classic Jazz & Blues | Gramofon Mekanis & Elektrik | Kresek piringan shellac | Dial VU analog krem/kuningan |
| **1940** | Wartime Ballad, Bebop & Jump Blues | Tabletop Radio | Desis AM + dengung tabung 50 Hz | Mata kucing hijau (magic eye) |
| **1950** | Rock n Roll, Doo-Wop & Golden Ballad | Pocket Transistor Radio | Desis transistor | Lampu titik pastel |
| **1960** | British Invasion, Soul & Psychedelic Rock | Portable Transistor Radio | Desis AM tipis | Lampu titik krem-teal |
| **1970** | Disco, Funk & Classic Rock | Boombox / Ghetto Blaster | Desis kaset | Bar LED hijau-kuning-merah |
| **1980** | Synth-Pop, City Pop & Power Ballad | Mini Compo Hi-Fi | Desis pita sangat tipis | Bar neon dengan peak cap |
| **1990** | Grunge, Contemporary R&B & Eurodance | Sony Discman ESP | Nyaris tanpa noise | Bar LCD segment |
| **2000** | Pop Funk, Indie Rock & Modern R&B | Apple iPod Click Wheel | Tanpa noise | Gelombang oranye + ring Click Wheel |

Play bar-nya ramping: **Prev / Play / Pause / Next**, toggle **Noise**,
dan slider **volume**. Di bawah foto ada layar kecil pemutar YouTube
beserta judul lagu yang sedang diputar. Pintasan keyboard: `Spasi`
putar/jeda, `←`/`→` lagu sebelum/berikutnya, `1`–`8` ganti dekade.
Dekade, volume, dan pilihan noise tersimpan di browser.

## Sumber lagu: YouTube

Lagu tiap dekade dicari otomatis dengan query yang dijangkar artis
asli zamannya (mis. Benny Goodman/Duke Ellington untuk 1930, city pop
Tatsuro Yamashita/Mariya Takeuchi untuk 1980), disaring durasi
1–12 menit dan dibuang yang karaoke/cover/kompilasi/album penuh,
lalu diacak jadi antrean yang mengisi ulang sendiri. Pencarian memakai
API TV Lintas Masa (`tvlintasmasa.kreasiapp.workers.dev/api/search`)
sebagai sumber pertama, dengan Piped/Invidious publik sebagai cadangan.

Lagu diputar lewat **pemutar resmi YouTube** di layar kecil, kualitas
360p supaya hemat data. Iklan dari YouTube kadang muncul dan tidak
bisa dihilangkan dari halaman ini; tombol Lewati iklan bawaan YouTube
tetap bisa diklik di layar kecil itu. Membuka file HTML langsung dari
disk (`file://`) membuat YouTube menolak embed (Error 153) — buka
lewat alamat web atau server lokal.

Audio YouTube tidak bisa diproses EQ Web Audio, jadi rasa zaman datang
dari **noise era yang ditumpuk lokal** di atas lagunya (kresek, desis,
dengung hasil generate browser, bisa dimatikan lewat toggle Noise)
dan visualizer per dekade yang bergerak mengikuti irama.

## Versi sebelumnya

Konsep lama (lagu hasil create di TREBLO, playlist folder `audio/`
auto-update, Studio + Generator Prompt) dibackup utuh di branch
[`backup-treblo-2026-12-30`](https://github.com/kreasiapps/Radio/tree/backup-treblo-2026-12-30)
sebelum konsep diganti ke YouTube pada 2026-12-30. Folder `audio/`
di branch `main` adalah peninggalan versi itu dan tidak lagi dipakai
halaman radio.

## Menjalankan

Satu file HTML + folder `assets/`, tanpa build dan tanpa dependensi:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

Foto perangkat tiap dekade disimpan sebagai SVG pembungkus WebP base64
(`assets/era-*.svg`) supaya repo tetap berisi file teks. Versi live di
`RadioLintasMasa/` pada repo `kreasiapps.github.io` adalah satu file
HTML dengan foto tertanam sebagai data URI — kedua salinan selalu
disinkronkan.

## Struktur

```
index.html          seluruh aplikasi (UI dekade, pencarian YouTube,
                    noise era, visualizer)
assets/era-1930.svg gramofon 1930
assets/era-1940.svg tabletop radio 1940
assets/era-1950.svg pocket transistor 1950
assets/era-1960.svg portable transistor 1960
assets/era-1970.svg boombox 1970
assets/era-1980.svg mini compo 1980
assets/era-1990.svg Discman 1990
assets/era-2000.svg iPod Click Wheel 2000
audio/              peninggalan versi TREBLO (tidak dipakai lagi)
```

Bagian dari [Kreasi Apps](https://kreasiapps.github.io/) — dibuat oleh
ApahUdi bersama Muse.
