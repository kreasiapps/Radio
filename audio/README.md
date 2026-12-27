# Folder audio — playlist Radio Lintas Masa

Folder ini adalah sumber lagu untuk semua pendengar
[Radio Lintas Masa](https://kreasiapps.github.io/RadioLintasMasa/).
Upload file lagu ke folder dekadenya, dan lagu itu otomatis masuk
playlist dekade tersebut — tidak perlu mengubah kode.

```
audio/1930/  audio/1940/  audio/1950/  audio/1960/
audio/1970/  audio/1980/  audio/1990/  audio/2000/
```

## Cara menambah lagu

1. Generate lagunya (semua lagu Radio Lintas Masa hasil create di
   [TREBLO](https://treblo.com)), lalu unduh file audionya.
2. Upload file `.ogg`, `.m4a`, `.mp3`, atau `.wav` ke folder dekade
   yang sesuai. Beri nama yang rapi karena judul di playlist diambil
   dari nama file, contoh pola yang dipakai:

   ```
   1930 - Lantai Dansa Kenangan - Treblo.ogg
   1970 - Sepatu Putih di Malam Sabtu - Treblo.ogg
   ```

   Akhiran `-0`/`_0` dan `-1`/`_1` dibaca sebagai varian 1 dan 2.
3. Selesai. Workflow `.github/workflows/playlist-manifest.yml` membuat
   ulang `audio/playlist.json`, dan halaman radio membaca manifest itu
   (dengan GitHub tree API dan listing jsDelivr sebagai cadangan), jadi
   lagu baru tampil untuk semua pendengar tanpa deploy ulang.

Lagu diputar lewat jsDelivr:

```
https://cdn.jsdelivr.net/gh/kreasiapps/Radio@main/audio/1930/<nama-file>
```

jsDelivr menyajikan file repo ini dengan CORS terbuka, jadi unduhan
Blob untuk EQ/noise dekade tetap bekerja penuh. Jangan encode ulang
file-nya — file asli dari generator saja.

Menghapus file dari folder ini menghapus lagunya dari playlist semua
pendengar. File non-audio (mis. `info.txt`) diabaikan.

## Folder lama

Folder era lama tetap terbaca dan dipetakan ke dekade terdekatnya:
`audio/1938` → 1930, `audio/1968` → 1960, `audio/1987` → 1980, dan
`audio/2026` → 2000. Lagu baru sebaiknya masuk folder dekade di atas.
File lagu bawaan lama di root folder ini (mis.
`1938-dandy-surprise-0.ogg`) adalah salinan permanen playlist bawaan
dan tetap dipakai halaman radio lewat jsDelivr.
