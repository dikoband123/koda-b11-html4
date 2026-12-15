# Mengatur Layout Menggunakan `<div>` dan `position` di CSS

Layout dibuat dari elemen `<div>` untuk setiap bagian (`header`, `nav`, `section`, `article`, `aside`, `footer`) di dalam satu `<div class="container">`, lalu posisinya diatur dengan `position` di CSS.

![Hasil akhir layout](preview.png)

Container diberi `position: relative` sebagai acuan, dan semua bagiannya `position: absolute` dengan tinggi 40px (kecuali `aside`):

```css
.container {
  margin: 50px;
  height: 206px;
  position: relative;
}

.header, .nav, .section, .article, .aside, .footer {
  position: absolute;
  border: 1px solid;
  text-align: center;
}
```

Bagian yang memenuhi lebar (`header`, `nav`, `footer`) diatur `left: 0; right: 0`, sedangkan `section` dan `article` diberi `right: 210px` untuk menyisakan ruang bagi `aside` di kanan. Posisi vertikalnya diatur dengan `top` yang naik 41px per baris, dan `footer` cukup diberi `bottom: 0`:

`aside` sejajar dengan `section` di atas, berakhir tepat di atas `footer`, dan lebarnya pas dengan ruang 210px yang ditinggalkan `section` dan `article`, sehingga terlihat mengisi dua baris di sebelah kanan.
