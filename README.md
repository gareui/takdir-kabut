# Takdir Kabut — Spin Ramalan

Prototipe browser orisinal terinspirasi mekanik slot-summon (bukan aset/nama game lain), bertema takdir & kabut ala Pathway Fool: Seer → Clown → Magician → Faceless → Marionettist → Bizarro Sorcerer.

## Cara main
- **Spin Ramalan** (gold; kalau gold kurang, dibayar sanity): 3 simbol sama segaris (8 garis) memanggil unit. Tanpa garis dapat hiburan gold kecil.
- Unit duplikat otomatis **absorb** naik ★. Tombol ABSORB mengorbankan unit terlemah ke terkuat.
- **Mulai Wave**: unit auto-battle musuh yang datang dari kanan; jaga Altar di kiri. Boss tiap wave 5, menang di wave 10 lalu endless.
- Selesai wave pilih 1 dari 3 **Core** yang mengubah odds/kekuatan.
- Sanity rendah = peluang unit langka naik, tapi musuh menguat.
- Layar HP landscape disarankan; portrait tetap bisa.

Satu file `index.html`, tanpa dependensi.

## v3 (17 Des 2026)
- Jarak serang dinaikkan terasa: Clown 70→135, Faceless 80→150, Magician 170→275, Seer 190→300, Bizarro Sorcerer 200→320, Marionettist 210→330. Musuh berhenti 58px dari unit (dulu 30) dan lebih jauh dari altar.
- UI/art overhaul pixel + pseudo-3D: lantai perspektif, menara parallax, altar 3D, bayangan, sprite per-Sequence dengan animasi idle/serang/kena, efek tebasan melee, jejak proyektil, angka damage melayang, panel/tombol gothic 3D. Mesin spin tetap kecil.

## v4 (17 Des 2026)
Tampilan dirombak mengikuti referensi Slotbound yang dikirim Klein (layout saja, semua aset orisinal): panel slot kiri gelap berornamen tengkorak dengan sel krem ikon senjata, arena terang berbingkai krem (padang rumput, pohon, matahari besar, awan, benteng kiri, gua musuh kanan), HUD resource di atas, wave counter angka di tengah atas, slot core/item di bar bawah, dan SHOP antar-wave (beli 1 dari 3 core/item pakai gold, atau lanjut). Tone cerah, tema fantasi lucu (Knight/Archer/Mage/Guard/Elf/Dragon vs Goblin/Slime/Skeleton/Orc/Raja Goblin), tidak lagi LOTM. Jarak serang v3 dipertahankan.
