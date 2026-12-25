# Folder audio — lagu playlist bawaan Radio Lintas Masa

Folder ini tempat menyimpan salinan permanen lagu-lagu playlist bawaan
(era 1938, 1968, 1987, dan nanti 2026), supaya radio tidak bergantung
pada umur file di CDN Treblo. Sesudah file-file di bawah ter-upload,
playlist bawaan di `index.html` diarahkan ke salinan di sini lewat
jsDelivr, contohnya:

```
https://cdn.jsdelivr.net/gh/kreasiapps/Radio@main/audio/1938-dandy-surprise-1.ogg
```

jsDelivr menyajikan file repo ini dengan CORS terbuka, jadi unduhan
Blob untuk EQ era tetap bekerja penuh, dan kedua salinan situs
(repo ini dan folder live `RadioLintasMasa/`) memakai URL yang sama.

## Daftar file yang perlu di-upload

Unduh tiap lagu dari kolom **Sumber sekarang**, lalu simpan/upload
dengan nama persis kolom **Nama file di folder ini** (huruf kecil,
tanpa spasi). Jangan di-encode ulang — file ogg aslinya saja.

| Era | Judul sementara | Nama file di folder ini | Sumber sekarang |
| --- | --- | --- | --- |
| 1938 | Dandy Surprise | `1938-dandy-surprise-0.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_97817a41-017c-438e-aa50-b45f4cb11872_0.ogg) |
| 1938 | Dandy Surprise | `1938-dandy-surprise-1.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_97817a41-017c-438e-aa50-b45f4cb11872_1.ogg) |
| 1938 | Lagu Treblo fe9a34 | `1938-fe9a34-0.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_fe9a3488-28fe-41da-a3af-8fea82ae83ba_0.ogg) |
| 1938 | Lagu Treblo fe9a34 | `1938-fe9a34-1.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_fe9a3488-28fe-41da-a3af-8fea82ae83ba_1.ogg) |
| 1968 | Lagu Treblo ce460d | `1968-ce460d-0.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_ce460d3d-13b0-4922-889c-5c4c690eda0f_0.ogg) |
| 1968 | Lagu Treblo ce460d | `1968-ce460d-1.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_ce460d3d-13b0-4922-889c-5c4c690eda0f_1.ogg) |
| 1968 | Lagu Treblo 6c27b6 | `1968-6c27b6-0.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_6c27b6e1-1ceb-4c78-bbd7-8cebf75f8dfa_0.ogg) |
| 1968 | Lagu Treblo 6c27b6 | `1968-6c27b6-1.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_6c27b6e1-1ceb-4c78-bbd7-8cebf75f8dfa_1.ogg) |
| 1987 | Lagu Treblo 980f3a | `1987-980f3a-0.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_980f3a09-1174-4f42-ba0f-c5e0997b602f_0.ogg) |
| 1987 | Lagu Treblo 980f3a | `1987-980f3a-1.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_980f3a09-1174-4f42-ba0f-c5e0997b602f_1.ogg) |
| 1987 | Lagu Treblo 8ce218 | `1987-8ce218-0.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_8ce218e3-966b-4374-a61e-de80218f56e0_0.ogg) |
| 1987 | Lagu Treblo 8ce218 | `1987-8ce218-1.ogg` | [unduh](https://cdn.treblo.com/generations3/audio_8ce218e3-966b-4374-a61e-de80218f56e0_1.ogg) |

Untuk era 2026 nanti polanya sama: `2026-<judul-atau-id>-0.ogg` dan
`-1.ogg` untuk dua variannya.

## Cara upload lewat web GitHub (paling gampang)

1. Unduh 12 file dari tabel di atas, ganti namanya persis seperti
   kolom nama file.
2. Buka repo ini, masuk folder `audio/`, klik **Add file → Upload
   files**.
3. Seret 12 file ogg-nya, tulis pesan commit misalnya
   `Audio playlist bawaan 1938/1968/1987`, klik **Commit changes**.
   Batas upload web 25 MB per file — file ogg lagu jauh di bawah itu.
4. Kabari Muse; playlist bawaan akan dialihkan dari CDN Treblo ke
   folder ini dan diverifikasi live.

Jangan memakai Git LFS: file LFS tidak disajikan sebagai file biasa
oleh jsDelivr/Pages.

## Cara lewat terminal Linux Mint (sekali tempel)

Kalau repo ini sudah ter-clone, perintah berikut mengunduh dan
menamai 12 file-nya sekaligus, lalu commit + push:

```bash
cd Radio   # folder clone repo kreasiapps/Radio
curl -L -o audio/1938-dandy-surprise-0.ogg "https://cdn.treblo.com/generations3/audio_97817a41-017c-438e-aa50-b45f4cb11872_0.ogg"
curl -L -o audio/1938-dandy-surprise-1.ogg "https://cdn.treblo.com/generations3/audio_97817a41-017c-438e-aa50-b45f4cb11872_1.ogg"
curl -L -o audio/1938-fe9a34-0.ogg "https://cdn.treblo.com/generations3/audio_fe9a3488-28fe-41da-a3af-8fea82ae83ba_0.ogg"
curl -L -o audio/1938-fe9a34-1.ogg "https://cdn.treblo.com/generations3/audio_fe9a3488-28fe-41da-a3af-8fea82ae83ba_1.ogg"
curl -L -o audio/1968-ce460d-0.ogg "https://cdn.treblo.com/generations3/audio_ce460d3d-13b0-4922-889c-5c4c690eda0f_0.ogg"
curl -L -o audio/1968-ce460d-1.ogg "https://cdn.treblo.com/generations3/audio_ce460d3d-13b0-4922-889c-5c4c690eda0f_1.ogg"
curl -L -o audio/1968-6c27b6-0.ogg "https://cdn.treblo.com/generations3/audio_6c27b6e1-1ceb-4c78-bbd7-8cebf75f8dfa_0.ogg"
curl -L -o audio/1968-6c27b6-1.ogg "https://cdn.treblo.com/generations3/audio_6c27b6e1-1ceb-4c78-bbd7-8cebf75f8dfa_1.ogg"
curl -L -o audio/1987-980f3a-0.ogg "https://cdn.treblo.com/generations3/audio_980f3a09-1174-4f42-ba0f-c5e0997b602f_0.ogg"
curl -L -o audio/1987-980f3a-1.ogg "https://cdn.treblo.com/generations3/audio_980f3a09-1174-4f42-ba0f-c5e0997b602f_1.ogg"
curl -L -o audio/1987-8ce218-0.ogg "https://cdn.treblo.com/generations3/audio_8ce218e3-966b-4374-a61e-de80218f56e0_0.ogg"
curl -L -o audio/1987-8ce218-1.ogg "https://cdn.treblo.com/generations3/audio_8ce218e3-966b-4374-a61e-de80218f56e0_1.ogg"
git add audio/
git commit -m "Audio playlist bawaan 1938/1968/1987"
git push
```

## Catatan ukuran

Satu file ogg lagu kira-kira 3–5 MB; 12 file sekarang ±40–60 MB.
Repo GitHub masih nyaman sampai ratusan MB dan jsDelivr melayani file
sampai 20 MB per file, jadi pola ini aman untuk puluhan lagu. Kalau
koleksinya kelak ratusan lagu, pindah ke Cloudflare R2 di domain
sendiri lebih tepat.
