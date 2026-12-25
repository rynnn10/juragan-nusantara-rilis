# Nusapoli

Game papan jual-beli properti bertema kota Indonesia. Android, 3D low-poly, 2-12 pemain: bergantian di 1 HP (bisa lawan bot), online, atau Wi-Fi/hotspot.

**Unduh:** https://github.com/rynnn10/juragan-nusantara-rilis/releases/latest/download/Nusapoli.apk

## Cara bermain

Tujuan: jadi juragan terakhir yang tidak bangkrut. Bila host memilih batas 20, 30, atau 50 putaran, pemenangnya yang paling kaya (uang + tanah + bangunan).

### Modal awal

| Pemain | Modal tiap orang |
|---|---|
| 2 | Rp2.000.000 |
| 3-4 | Rp1.500.000 |
| 5-6 | Rp1.300.000 |
| 7-8 | Rp1.100.000 |
| 9-10 | Rp1.000.000 |
| 11-12 | Rp900.000 |

### Giliran

1. Sebelum mulai, roda menentukan urutan bermain (tekan **PUTAR** sekali per urutan).
2. Tekan **LEMPAR DADU**, karakter melangkah sebanyak jumlah dua dadu.
3. Urus petaknya: beli, bayar sewa, atau ambil kartu. Giliran lalu berpindah sendiri.

- Dadu kembar: lempar lagi. Tiga kali berturut-turut: masuk Penjara.
- Melewati START: gaji Rp200.000. Berhenti tepat di START: tanpa bonus.
- Putaran pertama aman: belum bisa membeli, dan belum kena pajak, sewa, kartu, atau penangkapan.

### Beli, bangun, jual

- Setelah keliling 1 putaran, petak tanpa pemilik bisa dibeli. Tidak ada lelang.
- Bangun hanya saat berhenti **lagi** di tanah sendiri, satu bangunan tiap kunjungan: 4 rumah lalu hotel. Tidak perlu punya satu warna penuh. Persediaan 48 rumah, 16 hotel.
- Butuh uang: jual bangunan setengah harga, lalu gadaikan tanahnya (dapat setengah harga, tanpa sewa). Tebus: uang gadai + 10%, hanya oleh pemiliknya. Kartu bebas Penjara bisa dijual Rp150.000.
- Bangkrut dengan tanah tergadai: utang ke pemain, tanah pindah ke penagih tetap tergadai. Utang ke bank, kembali ke bank.
- Tidak sanggup bayar: bangkrut, aset pindah ke penagih atau kembali ke bank.

### Sewa

- Kota: naik mengikuti jumlah rumah dan hotel. Punya semua kota sewarna: sewa tanah 2x.
- Transportasi: Rp25.000 / 50.000 / 100.000 / 200.000 (punya 1 sampai 4).
- Utilitas: jumlah dadu x Rp5.000 / 10.000 / 12.000 (punya 1 sampai 3).

### Penjara

Masuk lewat petak Ditangkap, kartu tertentu, atau tiga kali dobel. Keluar dengan membayar Rp50.000, memakai kartu bebas, atau melempar dadu kembar. Gagal tiga kali: wajib bayar. Sekadar mampir tidak kena apa-apa.

## Fitur

**Papan dan tampilan**
- Papan 48 petak: 28 kota (10 warna), 4 transportasi, 3 utilitas, 2 pajak, 7 petak kartu, 4 sudut. Foto asli tiap kota.
- Petak membesar bila pemainnya banyak.
- 20 karakter 3D beranimasi: Pak Pejabat, Abang Ojol, Komodo, Orangutan, Bu Polwan, Penari, Badak Jawa, Cendrawasih, Si Robot, dan lainnya.
- 10 tema Nusantara (Kawung, Parang, Megamendung, Songket, Toraja, Ceplok, Sasirangan, Tenun Ikat, Poleng, Laut Nusantara), tema aplikasi dan papan bisa dipilih terpisah.
- 7 sudut kamera dengan pratinjau, bisa fokus ke karakter sendiri; geser, cubit, dan ketuk petak untuk zoom.

**Animasi**
- Mobil polisi menjemput ke Penjara, pintu penjara terbuka saat bebas, bangku di Parkir Bebas, rumah dan gedung hotel, karakter bangkrut dan menang.
- Kartu Kesempatan / Dana Umum muncul dulu di semua HP, baru karakter bergerak.

**Permainan**
- Setiap update punya gambar sebelum dan sesudah (popup update dan Riwayat versi).
- Tiga peta dengan aturan khas: Nusantara (klasik), Dunia (Bank Sitaan), Wisata (gaji dua kali bila pas di START). Ada pratinjau 3D, dipilih lewat voting, seri diundi.
- Angka 1, 2, 3 muncul di petak yang dilewati sesuai dadu; tombol keputusan muncul sebagai popup.
- Gadai dan tebus tanah, jual kartu bebas Penjara, 62 kartu dengan keterangan jelas membayar atau menerima.
- Emoji animasi di atas karakter.
- Bot untuk mengisi kursi kosong.
- Roda urutan bermain yang sinkron di semua HP.
- Jeda (pemain lain boleh melanjutkan sesudah 20 detik), replay 3 langkah terakhir, lihat aset semua pemain, mutasi bank, riwayat kartu.
- Video penjelasan semua kondisi permainan, panduan bergambar di dalam game.
- 18 backsound ciptaan sendiri, efek suara, getar.
- Profil pemain (nama, karakter, kota asal, semboyan) yang bisa dipulihkan dengan kode.

**Mabar**
- Obrolan suara lewat tombol Mic dengan peredam kebisingan (tertinggal sekitar 1 detik).
- Permainan yang sudah berjalan tidak bisa dimasuki pemain baru.
- Online lewat kode room 6 angka atau **link undangan** (WhatsApp, medsos). Yang belum punya game ditawari unduhan.
- Wi-Fi / hotspot tanpa internet.
- Karakter di room tidak boleh sama; MULAI terkunci sampai salah satu mengganti.
- Pemain keluar atau diam lebih dari 1 menit: yang lain memilih **ganti bot** atau **eliminasi** (30 detik, seri berarti bot). Yang kembali mengambil alih lagi dari bot.

**Aplikasi**
- Donasi sukarela: tombol hati di menu membuka Saweria (ada QR dan salin link).
- Update otomatis di dalam aplikasi: saat dibuka, membaca rilis terbaru di GitHub, mengunduh APK, mencocokkan SHA-256, lalu membuka pemasang Android. Ada video cara update dan gambar sebelum/sesudah.
- Play Protect: aplikasi di luar Play Store bisa diberi peringatan "aplikasi tidak dikenal". Pilih "Tetap instal". Peringatan tidak bisa dihindari tanpa terbit di Play Store.
- Update hanya terpasang bila `versionCode` naik dan ditandatangani kunci yang sama.
- Mabar: Wi-Fi/Hotspot (pilih host dari daftar atau ketik IP) dan online (kode room atau link undangan), obrolan suara dengan peredam kebisingan, emoji animasi.
- Batas waktu: giliran 90 detik, voting pemain keluar 30 detik. Lewat batas, dijalankan bot.
- Bagikan APK ke teman, kirim pengaduan lewat WhatsApp.

## Main di browser

https://rynnn10.github.io/juragan-nusantara-rilis/main/ , tanpa memasang apa pun. Versinya selalu sama dengan APK.

- Bisa mabar online dengan pemain aplikasi, juga lewat link undangan.
- Tidak ada mabar Wi-Fi/Hotspot (browser tidak mengizinkan). Obrolan suara di browser belum dicoba.
- Unduhan pertama sekitar 58 MB.

## Cara mabar

**Online:** satu orang tekan **Mabar Online**, **Buat Room**, lalu **Bagikan link**. Teman mengetuk link itu atau mengisi kodenya di **Gabung**. HP host harus tetap membuka game.

**Hotspot:** HP host menyalakan hotspot (atau semua di satu Wi-Fi), host membuat game, yang lain tekan Gabung.

## Pasang

1. Unduh APK dari tautan di atas, lalu ketuk berkasnya.
2. Android akan meminta izin "pasang dari sumber ini": aktifkan sekali saja.
3. Kalau Play Protect memperingatkan, ketuk **Detail** lalu **Tetap instal** (aplikasi dipasang di luar Play Store).

Update berikutnya ditawarkan otomatis di dalam game. Jangan uninstall, supaya pengaturan tetap ada.

Dibuat dengan Godot 4. Daftar perubahan tiap versi ada di halaman [Releases](https://github.com/rynnn10/juragan-nusantara-rilis/releases).

(c) @riyan 2026
