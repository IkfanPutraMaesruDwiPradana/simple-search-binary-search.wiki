-	Running Time

Running Time ialah berapa lama waktu yang digunakan suatu program untuk dijalankan
Sebagai contoh:
Apabila kita diberi 100 item maka jumlah tebakan yang digunaka oleh simple search adalah 100, tetapi bila ditebak mengunakan binary search jumlah tebakannya paling banyak ialah 7.
Nah seberapa banyak jumlah tebakan itulah yang dinamakan running time.

-	Big O Notation
Apa yang dimaksud big o notation ialah sebuah alat untuk membandingkan running time mana yang efisien untuk sebuah algoritma.

Studi kasus

Gambarkan 16 kotak pada satu lembar

Dengan  mengunakan big o notation kita akan misalkan 1 kotak ialah 1 operasi maka dalam studi kasus ini big o notation akan melakukan 16 operasi untuk mengambar 16 kotak.

Apa running time yang harus digunakan jika ingin membuat Langkah yang tepat? Ya, jawabannya ialah nengunakan binary search.

Dengan cara ditekuk 1 kali maka kertas sudah mendapatkan 2  kotak, lalu sekarang tekuk lagi,lagi dan lagi anda akan menekuknya sebanyak 4 kali dan Ketika kamu buka, kotak yang akan dikertas akan terbentuk sebanyak 16 kotak.

Mengenal 5 Big O Notation :
Ini diurutkan dari yang tercepat hinga ke yang terlama.
-	O(log n) binary search
-	O(n) simple search
-	O(n*log n)quicksort
-	O(n^2) selection sort
-	O(n!) traveling sales person

Rangkuman Big O notation
-	Kecepatan algoritma tidak diukur satuan detik melainkan berdasarkan dari pertumbuhan jumlah operasinya
-	Dengan kata lain, mencari tahu seberapa cepat running time dari suatu algoritma dari peningkatan sebuah input
-	Run time dari algoritma di ekspresikan dengan mengunakan big o notation 
