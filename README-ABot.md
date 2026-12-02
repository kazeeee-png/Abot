# ABot Client

ABot Client adalah antarmuka chatbot sederhana berbasis HTML, CSS,
JavaScript, dan PHP. Pengguna dapat mengirim pesan melalui tampilan
chat, kemudian server mencocokkan pesan dengan basis pengetahuan yang
tersimpan di `data.json` dan mengembalikan salah satu jawaban yang
tersedia.

Proyek ini dikembangkan dari repository
[abot](https://github.com/bayusetiaji/abot) dengan penambahan antarmuka
web.

## Fitur

-   Tampilan chatbot sederhana dan responsif.
-   Mengirim pesan dengan tombol atau tombol `Enter`.
-   Mengambil jawaban dari API PHP.
-   Pencocokan pertanyaan berdasarkan tingkat kemiripan teks.
-   Memilih variasi jawaban secara acak.
-   Mengubah jenis font pada antarmuka.
-   Mengubah warna teks, termasuk memilih warna kustom.
-   Menyimpan preferensi font dan warna teks di `localStorage` browser.

## Teknologi

-   **HTML** untuk struktur halaman.
-   **CSS** untuk tampilan antarmuka.
-   **JavaScript** untuk interaksi chat dan komunikasi API.
-   **PHP** untuk backend dan pemrosesan pesan.
-   **JSON** untuk menyimpan basis pengetahuan.

## Struktur Proyek

``` text
abot/
├── abot-client.html   # Antarmuka chatbot
├── index.php          # Endpoint API chatbot
├── funcs.php          # Fungsi pemrosesan dan pencocokan teks
├── data.json          # Basis pengetahuan pertanyaan dan jawaban
├── test.php           # Pengujian chatbot melalui terminal
├── .gitignore         # Daftar file yang diabaikan Git
└── README.md          # Dokumentasi proyek
```

## Persyaratan

-   PHP 7 atau versi lebih baru.
-   Browser modern seperti Chrome, Firefox, atau Edge.
-   Terminal atau Command Prompt untuk menjalankan server PHP.

Pastikan PHP sudah terpasang. Periksa melalui terminal:

``` bash
php -v
```

## Cara Menjalankan

1.  Clone repository:

    ``` bash
    git clone https://github.com/bayusetiaji/abot.git
    ```

2.  Masuk ke folder proyek:

    ``` bash
    cd abot
    ```

3.  Jalankan server PHP pada port `3000`:

    ``` bash
    php -S 127.0.0.1:3000
    ```

4.  Buka file `abot-client.html` menggunakan browser.

5.  Kirim pesan melalui kolom chat. Pastikan server PHP tetap berjalan
    selama chatbot digunakan.

> **Catatan:** File HTML menggunakan alamat API `http://127.0.0.1:3000/`
> dan API key `qna-st407`. Jika alamat server atau API key diubah,
> sesuaikan juga konfigurasi pada `abot-client.html` dan `index.php`.

## Cara Kerja

1.  Pengguna mengetik pesan pada antarmuka `abot-client.html`.
2.  JavaScript mengirim permintaan `GET` ke server PHP dengan parameter
    `key` dan `input`.
3.  `index.php` memeriksa metode request, parameter, dan API key.
4.  Server membaca basis pengetahuan dari `data.json`.
5.  `funcs.php` menormalisasi teks pertanyaan dan membandingkannya
    dengan setiap pertanyaan yang tersedia menggunakan `similar_text()`.
6.  Sistem mengambil jawaban dari entri dengan skor kemiripan tertinggi.
7.  Jika satu entri memiliki beberapa variasi jawaban, sistem memilih
    salah satunya secara acak.
8.  Server mengirim hasil dalam format JSON, lalu antarmuka menampilkan
    jawaban chatbot.

## Format Basis Pengetahuan

Data chatbot disimpan dalam file `data.json`. Setiap entri memiliki
`input` sebagai pola pertanyaan dan `response` sebagai kumpulan variasi
jawaban.

Contoh:

``` json
[
  {
    "input": "halo",
    "response": [
      "Halo! Ada yang bisa aku bantu?",
      "Hai!",
      "Halo, senang bertemu denganmu."
    ]
  }
]
```

Untuk menambahkan pengetahuan baru, tambahkan objek dengan format yang
sama ke dalam array JSON. Pastikan format JSON valid.

## Endpoint API

Endpoint yang digunakan:

``` text
GET http://127.0.0.1:3000/?key=qna-st407&input=halo
```

  Parameter   Keterangan
  ----------- --------------------------------
  `key`       API key untuk validasi request
  `input`     Pesan atau pertanyaan pengguna

Contoh respons berhasil:

``` json
{
  "timestamp": "2026-12-02 10:00:00",
  "message": "OK",
  "input": "halo",
  "response": "Hai!"
}
```

Beberapa kode status yang dapat dikembalikan server:

  HTTP    Kondisi
  ------- ---------------------------------------------
  `200`   Request berhasil diproses
  `400`   Parameter `key` atau `input` tidak tersedia
  `401`   API key tidak valid
  `405`   Metode request bukan `GET`
  `500`   Basis pengetahuan gagal dimuat

## Pengujian Melalui Terminal

Selain melalui antarmuka web, logika chatbot dapat diuji langsung
menggunakan `test.php`.

Jalankan:

``` bash
php test.php
```

Ketik pesan setelah prompt `Me:`. Untuk mengakhiri sesi, ketik:

``` text
/exit
```

## Catatan Pengembangan

-   `data.json` merupakan basis pengetahuan statis. Chatbot tidak
    menggunakan model AI generatif.
-   Jawaban bergantung pada pertanyaan yang tersedia dan hasil
    pencocokan teks.
-   API key yang ditulis di sisi frontend dapat dilihat pengguna melalui
    browser. Karena itu, API key tersebut hanya cocok untuk kebutuhan
    pembelajaran atau demonstrasi, bukan sebagai mekanisme keamanan
    untuk aplikasi publik.
-   Endpoint saat ini menerima parameter melalui metode `GET`.

## Lisensi

Silakan tambahkan informasi lisensi sesuai ketentuan repository dan
pemilik proyek.
