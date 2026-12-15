# Mengatur Layout Menggunakan `<table>` di HTML

```html
<table></table>
```

Digunakan sebagai induk dari seluruh bagian-bagian dari tabel lalu diisi dengan:

```html
<thead>
  <tr>
    <td colspan="2" align="center" height="40px">header</td>
  </tr>
  <tr>
    <td colspan="2" align="center" height="40px">nav</td>
  </tr>
</thead>
```

Membuat header menjadi menjadi 2 baris, kemudian buatkan body nya

```html
<tbody>
  <tr>
    <td align="center" height="40px">section</td>
    <td rowspan="2" align="center" height="40px">aside</td>
  </tr>
  <tr>
    <td align="center" height="40px">article</td>
  </tr>
</tbody>
```

Membuat body dengan 2 baris di sebelah kiri dan 1 baris di sebelah kanan tetapi yang di bagian kanan memakan tempat untuk baris yang di bawahnya.

```html
<tfoot>
  <tr>
    <td colspan="2" align="center" height="40px">footer</td>
  </tr>
</tfoot>
```

Yang terakhir adalah menambahkan footer dengan 1 baris dan satu colom dengan memakan 1 kolom lagi.

Untuk hasih akhir adalah seperti berikut:

![alt text](preview.png)
