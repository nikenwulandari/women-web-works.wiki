## Kenapa HTML?
* HTML (HyperText Markup Language) digunakan untuk membuat dan menyusun konten pada halaman web
* Langkah pertama dalam belajar membuat web page
* HTML menyediakan struktur dan konten dari sebuah halaman web, seperti teks, gambar, tabel, dll

## Document Type dan HTML element

* Deklarasi document-type menentukan tipe dan versi dokumen yang akan dieksekusi oleh browser. Pada contoh ini, kita mendeklarasikan HTML5.
* HTML element adalah root dari sebuah dokumen HTML, dideklarasikan setelah document type.
```
<!DOCTYPE html>

<html>
  <head></head>

  <body></body>
</html>
```

## Struktur File HTML
```
<html>
  <head></head>

  <body>
    <p>Hello World!</p>
  </body>
</html>
```
1. HTML Element:

Bagian dari HTML yang menggunakan syntax: **opening tag + content + closing tag**

2. HTML Tag
* `<p>` is the opening tag.
* Hello World! is the content.
* `</p>` is the closing tag.

### Head Element
Head element berisi informasi-informasi tentang halaman HTML. Informasi-informasi ini disebut metadata. Head element juga berisikan <title> dan link-link pada sumber eksternal.

**Title Element**

Berisi teks yang menunjukkan judul dari halaman web. Title ini akan ditunjukkan di tab pada browser
```
<html>
  <head>
    <title>Title of the HTML Page</title>
  </head>
</html>
```

### Body Element
```
  <body>
    <p>Hello World!</p>
  </body>
```
Body element menunjukkan konten dari sebuah halaman web.
Konten di dalam tag `<body>` inilah yang akan di-render oleh web browser.

### Attribute pada elemen
Attribute digunakan untuk mengkonfigurasi atau menentukan behavior dari suatu elemen.
```
    <img src="path/ke/lokasi/gambar" alt="deskripsi gambar">
```

### HTML Table
Elements:
* Table `<table`>
* Table row `<tr>`
* Table data `<td>`
* Table head `<thead>`
* Table heading `<th>`
* Table body `<tbody>`
* Table footer `<tfoot>`

Attribute:
* rowspan: define span row 
* colspan: define span column

