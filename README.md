# Warkop Horror v2 (addon untuk Pocong Horror, Fabric 1.21.1)

Warkop sekarang **muncul otomatis di world** seperti village (struktur worldgen), tanpa perlu command.
NPC sementara memakai villager (NoAI, kebal, nama di atas kepala).

## Jenis warkop
| Struktur | Isi | Biome |
|---|---|---|
| `warkop:warkop_road`    | Ibu Warkop + Bang Ojek + Anak Muda, lampu biasa | dataran, hutan, savana, gurun, dll |
| `warkop:warkop_ronda`   | Ibu Warkop + Pak Hansip + 2 Bapak Catur, lampu biasa | sama |
| `warkop:warkop_kuburan` | Ibu Warkop + Anak Muda diam, soul lantern, nisan di belakang, kopi tengah malam jam 23-05 | hutan gelap, rawa, taiga, hutan, dataran |
| `warkop:warkop_palsu`   | Cuma Ibu Warkop, **tanpa lampu** (ibu berubah jadi pocong kalau pesan) | sama dengan road |

## Cari warkop
`/locate structure warkop:warkop_road` (ganti nama sesuai tabel). Jarak antar warkop sekitar 200 blok.

## Pakai
Klik kanan Ibu Warkop -> menu -> klik item (bayar 25 coal).
Warkop palsu: klik kanan pakai kembang atau gula (garam) untuk membongkar, hadiah: 2 wol putih + 1 emerald.

## Command (op) untuk testing
- `/warkop build 1|2|3|palsu` bangun versi lama (7x5) di depanmu.
- `/place template warkop:road ~ ~ ~` pasang template baru (road, ronda, kuburan, palsu).

## Build
`./gradlew build` atau lewat GitHub Actions. Hasil: `build/libs/warkop-2.0.0.jar`.
Taruh di folder mods bareng `pocong-horror-1_0_0.jar` + Fabric API.
Catatan: struktur hanya muncul di **chunk baru** (world baru atau area yang belum pernah dijelajahi).
