# Latihan-OOP-Easy

### Soal 1: Class dan Object Dasar
Buat sebuah class bernama Mobil yang memiliki atribut:
- merk
- warna
- tahun
Tambahkan method:
- info() → menampilkan informasi lengkap mobil dalam format string.
Buatlah 3 objek dari class tersebut dan panggil method info() untuk masing-masing objek.

### Soal 2: Method dengan Parameter
Buat class bernama Lingkaran dengan atribut:
- jari_jari
Tambahkan method:
- luas() → menghitung luas lingkaran (rumus: π × r²).
- keliling() → menghitung keliling lingkaran (rumus: 2 × π × r).
Instansiasikan sebuah objek dengan jari-jari 7 dan tampilkan hasil luas dan kelilingnya.

### Soal 3: Inheritance (Pewarisan)
Buat class induk Karyawan dengan atribut:
- nama
- gaji
Tambahkan method:
- info() → menampilkan nama dan gaji.
Lalu buat class turunan Manager yang memiliki tambahan atribut:
- departemen
Override method info() sehingga menampilkan nama, gaji, dan departemen.

### Soal 4: Function di dalam Class
Buat class Matematika dengan method:
- tambah(a, b) → mengembalikan hasil penjumlahan.
- kali(a, b) → mengembalikan hasil perkalian.
- pangkat(a, b) → mengembalikan hasil a pangkat b.
Buat objek dari class tersebut dan gunakan ketiga method di atas.

### Soal 5: Encapsulation (Private Attribute)
Buat class BankAccount dengan atribut privat:
- saldo
Tambahkan method:
1. deposit(jumlah) → menambah saldo.
2.  tarik(jumlah) → mengurangi saldo jika mencukupi, jika tidak tampilkan pesan "Saldo tidak cukup".
3.  cek_saldo() → menampilkan saldo saat ini.
4. transfer(jumlah, rekening_tujuan) → mengirim uang ke objek BankAccount lain:
    - Kurangi saldo pengirim jika saldo mencukupi.
    - Tambahkan saldo ke rekening tujuan.
    - Jika saldo tidak mencukupi, tampilkan pesan "Saldo tidak cukup untuk transfer".
  
### Soal 6: Daftar Belanja
Buat sebuah class bernama DaftarBelanja dengan ketentuan berikut:
1. Class memiliki atribut:
- items berupa list untuk menyimpan barang belanja.
2. Class memiliki method:
- tambah_barang(nama, harga) → menambahkan barang ke dalam list sebagai dictionary dengan kunci "nama" dan "harga".
- total_belanja() → menghitung total harga seluruh barang yang ada di daftar.
- tampilkan_belanja() → menampilkan semua barang dalam daftar dengan format:
- Jika daftar kosong, tampilkan pesan "Daftar belanja kosong.".
3. Buatlah contoh penggunaan class tersebut:
- Tambahkan minimal 2 barang ke dalam daftar belanja.
- Tampilkan daftar belanja.
- Cetak total belanja.
