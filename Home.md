Introduction to Algorithms
1)	Binary Search & Simple Search 
        
-	Simple Search
Sebuah Teknik yang cukup sederhana untuk mencari sebuah data dalam urutan elemen karena hanya menebak sesuai urutan saja.

Studi kasus:
      Tebaklah kata yang ada dalam pikiran saya dari angka 1 – 100
Untuk setiap tebakan saya akan beritahu apakah itu terlalu kecil atau besar
A= 1

B= itu kecil

Sehingga anda masih memiliki angka 2-100

A= 2

B = kecil

Anda hanya mengeliminasi angka 1 dan 2 sehingga masih tersisa 98 angka 

Ini merupakan simple search karena proses pencariannya hanya mengeliminasi 1 angka saja
 
-	Binary Search
Sebuah Teknik yang digunakan Ketika sedang melakukan pencarian data dari banyaknya data yang dilakukan secara berulang, sehingga mampu memperkecil lokasi titik data yang ingin dicari tersebut.

Studi kasus
Tebaklah kata yang ada dalam pikiran saya dari angka 1 – 100
Untuk setiap tebakan saya akan beritahu apakah itu terlalu kecil atau besar

A= 50

B= itu kecil

Sehingga anda telah mengeliminasi angka 1-50

A=75

B= itu besar
 
Sehingga anda telah mengeliminasi 75 -100

Dari pernyataan di atas maka lokasi yang ada sekarang hanyalah 50-75 lalu kamu menebak lagi

A= 63

B=itu benarr

Inilah yang dikatakan binary search suatu Teknik penebakan yang mengunakan pengambilan nilai Tengah sehingga mampu memperkecil lokasi data


-	Binary search in python


    
![image](https://github.com/IkfanPutraMaesruDwiPradana/simple-search-binary-search/assets/162271563/17e22b69-fc7c-4275-a7a3-ca26eeee199c)

nah apabila angka yang dicari ada di dalam urutan elemen maka input yang akan dikeluarkan adalah indeks barisannya

![image](https://github.com/IkfanPutraMaesruDwiPradana/simple-search-binary-search/assets/162271563/af0ee865-1a74-4c18-894a-58e7381693d8)

apabila tidak ada maka akan keluar output none/null


