# Naskah Demo Praktikum M11

Dipakai sambil menjalankan `02_Colab_Eksplorasi_Dataset_Summarization.ipynb`.
Perkiraan durasi 10 sampai 12 menit. Angka di naskah ini sudah sesuai hasil
eksekusi, jadi aman disebut langsung.

Tanda `>` artinya kalimat yang diucapkan. Teks biasa adalah catatan untuk diri
sendiri, jangan dibaca.

## Pembuka, sekitar 1 menit

> Jadi praktikum kali ini topiknya document summarization, tapi kita belum bikin
> modelnya. Yang kita kerjakan dulu satu pertanyaan yang kelihatannya sepele:
> ringkasan di dataset itu sebenarnya hasil nyalin kalimat dari artikelnya, atau
> memang ditulis ulang dari nol?

> Kenapa ini penting? Karena jawabannya menentukan metode. Kalau ringkasannya
> ternyata cuma salin tempel, metode extractive yang sederhana udah cukup, tinggal
> pilih kalimat mana yang diambil. Tapi kalau ringkasannya ditulis ulang,
> extractive bakal selalu kalah berapa pun kita optimasi, dan kita wajib pakai
> model abstractive.

> Saya pakai tiga dataset: XL-Sum Indonesia, CNN/DailyMail, dan IndoSum. Dua yang
> pertama dari modul, IndoSum tambahan saya buat tugas mandiri.

## Sel 1 dan 2, instalasi dan pemuatan data, sekitar 2 menit

Jalankan sel 1, lalu ngomong sambil nunggu instalasi.

> Sambil nunggu paketnya kepasang, saya jelasin dulu ketiga datasetnya.

> XL-Sum Indonesia isinya berita BBC Indonesia, ringkasannya satu kalimat.
> CNN/DailyMail berita bahasa Inggris, ringkasannya beberapa poin highlight.
> IndoSum berita portal daring Indonesia, ringkasannya disusun manusia.

Jalankan sel 2.

> Nah di sini ada satu hal teknis yang menarik. Perintah muat dataset yang ada di
> modul itu sebenarnya error di versi library sekarang.

> Masalahnya begini. Repo XL-Sum di Hugging Face masih pakai loading script,
> jadi dia ngirim file Python yang dieksekusi di mesin kita. Mulai versi 3,
> library `datasets` nolak itu karena alasan keamanan, masuk akal sih, orang bisa
> nitip kode apa aja di situ. Di lingkungan saya kepasang versi 5.1, jadi langsung
> ditolak.

> Solusinya nggak perlu ganti dataset. Hugging Face otomatis bikin salinan Parquet
> dari tiap dataset dan naruhnya di branch `refs/convert/parquet`. Datanya sama
> persis, cuma jalur bacanya beda. Makanya di kode saya bungkus `try`, baris dari
> modul tetap dicoba duluan, kalau gagal baru lompat ke branch Parquet.

Kalau ditanya kenapa `except Exception` dan bukan tipe spesifik, jawab:

> Karena jenis errornya beda tergantung situasi. Kalau Hub bisa diakses, yang
> keluar `RuntimeError` soal script. Tapi kalau panggilan ke Hub gagal, misalnya
> kena rate limit karena nggak pakai token, `datasets` diam diam lompat ke cache
> lokal lalu ngelempar `ValueError`. Dua duanya harus jatuh ke jalur Parquet.

> Kalau IndoSum beda lagi, dia nggak punya branch Parquet sama sekali, karena
> scriptnya ngambil data dari Google Drive jadi Hugging Face nggak pernah bisa
> konversi. Jadi saya ambil salinan JSONL-nya, isinya identik, dan dibaca langsung
> pakai pandas.

## Sel 3, panjang dan rasio kompresi, sekitar 2 menit

Jalankan sel 3, tunjuk tabelnya.

> Ini statistik dasarnya. Rasio kompresi itu jumlah kata dokumen dibagi jumlah
> kata ringkasan. Makin besar angkanya, makin padat ringkasan yang harus
> dihasilkan, makin berat tugasnya.

> Perhatikan dua kolom pertama. XL-Sum dan CNN/DailyMail rasionya 12,5 dan 11,2,
> praktis sama. Padahal dokumen CNN/DailyMail itu 2,4 kali lebih panjang, 610 kata
> lawan 257 kata. Tapi ringkasannya juga ikut lebih panjang, jadi rasionya ketemu
> di angka yang mirip.

> Ini jebakannya. Kalau cuma lihat rasio kompresi, dua dataset ini kelihatan
> setara. Nanti di bagian metrik kita lihat mereka sebenarnya beda jauh banget.

> Yang menarik justru IndoSum, rasionya cuma 4,7. Artinya ringkasan IndoSum relatif
> panjang, 60 kata dan 4 kalimat. Modelnya cukup buang sekitar 79 persen isi
> dokumen, sementara di dua dataset lain harus buang sekitar 92 persen.

Kalau grafiknya udah muncul:

> Histogramnya bentuknya mirip semua, satu gundukan ringkasan yang rapat di dekat
> nol dan sebaran dokumen yang melebar ke kanan. Yang beda cuma skalanya.

## Sel 4, segmentasi kalimat, sekitar 2 menit

Jalankan sel 4.

> Bagian ini kelihatannya sepele tapi ternyata nggak. Metode extractive kerjanya
> di level kalimat, jadi kalau pemotong kalimatnya ngaco, metode secanggih apa pun
> bakal milih potongan yang nggak utuh.

> Teks ujinya sengaja dibikin menjebak. Isinya empat kalimat, tapi ada banyak titik
> yang bukan akhir kalimat: gelar, singkatan, angka desimal, jam, sama URL.

Tunjuk angkanya.

> Cara naif, potong di tiap titik, hasilnya 13 potongan dari 4 kalimat. Hancur.

> NLTK jauh lebih bagus, 7 kalimat. Dia udah paham angka desimal dan pemisah
> ribuan. Tapi masih salah di tiga tempat, dan ketiganya singkatan Indonesia:
> `Univ.`, `tsb.`, sama `pk.`. Wajar sih, model Punkt bawaan NLTK itu dilatih di
> korpus bahasa Inggris, jadi daftar singkatan yang dia hafal ya singkatan Inggris.

> Setelah dikasih daftar singkatan Indonesia dan URL-nya disamarkan jadi token,
> hasilnya pas 4 kalimat.

Lanjut ke bagian pencarian singkatan.

> Terus daftar singkatan tadi kan saya susun manual, pasti ada yang kelewat.
> Daripada nebak, saya cari dari datanya. Caranya bandingin kedua pemotong di
> 2.000 artikel, ambil yang jumlah kalimatnya beda.

> Ketemu 30 artikel. Dari situ kelihatan dua singkatan yang kelewat, `Jr.` di
> `Gary Clark Jr.` sama `St.` di `Katedral St. Patrick`. Setelah ditambahin,
> selisihnya turun dari 30 jadi 24 artikel.

Kalau ditanya kenapa sisanya masih 24 dan nggak nol:

> Sisanya bukan soal singkatan. Tokenizer yang saya rakit itu belum dilatih di
> korpus apa pun, jadi dia nggak punya pengetahuan Punkt bawaan soal kolokasi dan
> kata pembuka kalimat. Untuk kasus kayak gitu NLTK kadang malah lebih benar.

## Sel 5, preprocessing dan kosakata, sekitar 2 menit

Jalankan sel 5. Bilang duluan soal durasi biar nggak canggung.

> Sel ini agak lama, sekitar 4 sampai 5 menit, karena stemmer Sastrawi lambat.
> Sambil jalan saya jelasin.

> Satu hal yang perlu lurus dulu. Preprocessing di sini dipakai buat ngitung skor,
> bukan buat ditampilkan. Ringkasan extractive kan ngembaliin kalimat asli, jadi
> yang dibaca user harus kalimat aslinya. Teks yang udah distem cuma dipakai di
> balik layar buat ngukur kemiripan antar kalimat.

Kalau hasil `bersihkan` udah kelihatan:

> Nah lihat contohnya. `pemerintah` jadi `perintah`, `pejalan` jadi `pejal`. Ini
> namanya over-stemming, imbuhannya dipotong kelewat agresif sampai maknanya
> berubah. Yang `pejal` itu lebih parah, karena `pejal` beneran ada di bahasa
> Indonesia, artinya padat. Jadi hasilnya bukan cuma salah, tapi salah sambil
> nyamar jadi kata yang sah.

Kalau tabel kosakata udah muncul:

> Hasilnya nggak intuitif. Stopword removal cuma ngecilin kosakata 1,4 persen.
> Kelihatan aneh, tapi logis kalau inget yang diukur kata unik, bukan jumlah token.
> Daftar stopword Sastrawi isinya 123 kata, jadi paling banyak dia cuma bisa
> ngehapus 123 entri dari 9.968. Efek sebenarnya stopword removal itu di jumlah
> token, bukan di kosakata.

> Yang kerja justru stemming, 31,5 persen. Masuk akal, bahasa Indonesia imbuhannya
> produktif banget. Satu kata dasar bisa muncul belasan bentuk, `menyatakan`,
> `dinyatakan`, `pernyataan`, semuanya mengerucut jadi `nyata`.

## Sel 6, coverage, density, novel n-gram, sekitar 3 menit

Ini bagian intinya, pelan pelan.

> Ketiga metrik ini dari paper Grusky dkk. tahun 2018, dan semuanya berangkat dari
> satu konsep: fragmen extractive. Itu urutan kata terpanjang yang muncul sama
> persis di ringkasan dan di dokumen.

> Coverage itu porsi kata ringkasan yang bisa ditemukan di dokumen, nilainya nol
> sampai satu.

> Density agak beda, dia pakai kuadrat panjang fragmen. Jadi dia nggak ngukur
> berapa banyak yang disalin, tapi seberapa panjang potongan yang disalin
> sekaligus.

Ini bagian yang paling sering ditanya, jelasin pakai contoh angka.

> Bedanya kelihatan dari contoh ini. Misal ada ringkasan 20 kata. Kalau dia mungut
> 20 kata satu satu dari seluruh dokumen, coverage-nya satu, tapi density-nya cuma
> satu juga, karena semua fragmennya panjang satu. Tapi kalau dia nyalin satu
> kalimat 20 kata utuh, coverage-nya sama sama satu, tapi density-nya jadi 20.
> Jadi density itu yang ngebedain nyalin beneran sama cuma kebetulan pakai kata
> yang sama.

Setelah uji contoh muncul:

> Sebelum dipakai ke ribuan pasangan, fungsinya saya uji dulu di contoh dari slide.
> Ringkasan extractive buatan dapat coverage 1,00 dan density 9,11, yang abstractive
> dapat 0,71 dan 1,86. Cocok sama tabel di modul, jadi implementasinya benar.

Kalau ada waktu, tambahin ini:

> Satu hal yang menarik, novel bigram ringkasan extractive-nya nggak nol tapi 0,06,
> padahal semua kalimatnya disalin utuh. Penyebabnya bigram di titik sambungan,
> karena kalimat 1 dan kalimat 3 didempetin padahal aslinya dipisah kalimat 2. Jadi
> novel n-gram selalu punya nilai dasar kecil yang bukan berarti ada kata baru.

Setelah tabel tiga dataset muncul, ini klimaksnya.

> Nah ini hasilnya, dan angkanya ekstrem.

| Metrik | IndoSum | XL-Sum | CNN/DM |
|:-|-:|-:|-:|
| coverage | 1,00 | 0,68 | 0,90 |
| density | 25,02 | 1,18 | 2,84 |
| novel bigram | 0,05 | 0,78 | 0,51 |

> Coverage IndoSum 1,00, dan itu nilai median ya, bukan maksimum. Artinya di lebih
> dari separuh pasangan, tiap kata di ringkasan memang ada di dokumen. Density-nya
> 25, berarti fragmen salinannya sekitar 25 kata sekaligus, kira kira satu kalimat
> utuh. Jadi ringkasan IndoSum itu pada dasarnya kalimat yang disalin utuh dari
> artikelnya.

> Bandingin sama XL-Sum yang density-nya 1,18. Density 1,0 itu artinya semua
> fragmennya cuma satu kata. Jadi 1,18 itu nempel banget ke batas bawah, ringkasan
> XL-Sum praktis nggak nyalin frasa sama sekali.

> Dan CNN/DailyMail yang tadi di praktikum kelihatan paling extractive, ternyata
> density-nya cuma 2,84, sepersepuluhnya IndoSum. Jadi skala extractive itu jauh
> lebih lebar daripada yang kelihatan kalau cuma bandingin dua dataset.

## Sel 7, visual dan penutup, sekitar 2 menit

Jalankan sel 7.

> Panel kiri ini gaya plot dari paper Grusky. Tiga awannya hampir nggak
> bertumpang tindih. IndoSum nempel di dinding kanan di coverage 1,0 dan melayang
> tinggi, CNN/DailyMail di tengah, XL-Sum ngumpul di kiri bawah nempel garis
> density satu.

> Panel kanan boxplot, ini buat mastiin pemisahannya bukan efek pencilan. Ketiga
> kotaknya nggak ada yang beririsan, jadi bedanya berlaku buat sebagian besar data.

Penutup, ini yang paling penting buat diingat.

> Kesimpulan saya ada tiga.

> Pertama, rasio kompresi nggak cukup buat ngenalin karakter dataset. XL-Sum dan
> CNN/DailyMail rasionya nyaris sama tapi karakternya beda jauh. IndoSum rasionya
> paling rendah tapi malah paling extractive.

> Kedua, dan ini temuan yang paling bikin saya kaget, bahasa itu bukan penentu.
> IndoSum sama XL-Sum dua duanya berita bahasa Indonesia, panjang dokumennya mirip,
> 276 lawan 257 kata. Tapi density-nya beda lebih dari dua puluh kali. Yang
> nentuin ternyata cara ringkasan acuannya dibikin. IndoSum pakai anotator yang
> milih kalimat dari artikel, sementara ringkasan XL-Sum itu paragraf pembuka BBC
> yang justru dibuang dari kolom dokumen. Jadi secara definisi kalimatnya emang
> nggak tersedia buat disalin.

> Ketiga, implikasinya ke pemilihan metode beda beda. Di IndoSum, metode extractive
> kayak TextRank atau bahkan lead-3 batas atasnya tinggi, karena jawabannya memang
> ada di dokumen sebagai kalimat utuh. Di CNN/DailyMail extractive masih
> kompetitif tapi perlu pemangkasan. Di XL-Sum extractive murni batas atasnya
> rendah, jadi arahnya ke abstractive.

> Satu catatan tambahan, di ketiganya baseline lead-3 wajib jadi pembanding. Kalau
> datasetnya extractive, skor ROUGE bisa kelihatan tinggi padahal modelnya nggak
> ngapa ngapain.

## Antisipasi pertanyaan

**Kenapa milih IndoSum, bukan dataset lain?**

> Dua alasan. Pertama, IndoSum bahasa Indonesia sama kayak XL-Sum, jadi kalau
> hasilnya beda jauh, pembedanya pasti bukan bahasa. Kedua, IndoSum itu dirancang
> sebagai benchmark extractive, jadi bisa dipakai nguji apakah metrik Grusky
> beneran bisa ngenalin dataset yang memang dibuat buat disalin. Ternyata bisa,
> density-nya 25.

**Kenapa sampel IndoSum cuma 749, nggak 2.000 kayak yang lain?**

> Karena memang segitu ukuran fold validasinya, jadi saya pakai semuanya tanpa
> sampling. Median dari 749 sampel udah cukup stabil, tapi buat bandingin jumlah
> pencilan antar dataset memang harus hati hati.

**Kenapa nggak sekalian hitung ROUGE?**

> Karena modul nggak minta itu di praktikum ini, fokusnya karakterisasi dataset
> dulu. Tapi di laporan saya singgung angka lead-3 dari literatur sebagai
> pembanding, dan saya tandai jelas itu kutipan, bukan hasil pengukuran saya.

**Teks IndoSum kok ada spasi aneh kayak `8 / 9 / 2017`?**

> Itu artefak. Teks asli IndoSum disimpan sebagai token, dan salinan yang saya
> pakai menggabungkannya lagi pakai spasi. Pengaruhnya ke metrik bisa diabaikan,
> karena tokenisasi saya pakai pola `\w+` yang memang buang tanda baca.

**Kenapa stopword removal efeknya kecil banget?**

> Karena yang diukur kata unik, bukan jumlah token. Daftar stopword Sastrawi cuma
> 123 kata, jadi maksimal dia cuma bisa hapus 123 entri kosakata. Kalau yang
> diukur jumlah token, efeknya gede, karena kata kayak `yang` sama `dan` muncul
> ribuan kali.

**Kenapa stemming berisiko buat summarization?**

> Karena over-stemming bikin dua kata yang nggak berhubungan jadi satu token.
> Contohnya `pengadilan` jadi `adil`, `keterangan` jadi `terang`. Di metode kayak
> TextRank yang bangun graf kemiripan antar kalimat, kalimat yang sebenarnya nggak
> nyambung bisa keliatan mirip, terus nilai sentralitasnya naik tanpa alasan yang
> benar, dan akhirnya kepilih masuk ringkasan.

## Catatan teknis kalau ada yang error saat demo

| Gejala | Penyebab | Yang dilakukan |
|:-|:-|:-|
| `RuntimeError: Dataset scripts are no longer supported` | versi `datasets` nolak loading script | sudah ditangani `try`, biarkan lanjut ke branch Parquet |
| `ValueError: Couldn't find cache for ...` | panggilan Hub gagal, kena rate limit | ulangi selnya, atau jalankan ulang setelah beberapa saat |
| `boxplot() got an unexpected keyword 'tick_labels'` | matplotlib di bawah 3.9 | ganti `tick_labels` jadi `labels` |
| Sel 5 kelamaan | Sastrawi lambat, sekitar 39 kata baru per detik | wajar, 4 sampai 5 menit, jangan di-interrupt |
