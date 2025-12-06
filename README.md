Polymorphism in Java

Polimorfisme dalam Java ditunjukkan melalui empat latihan utama yang mencakup inheritance, abstract class, interface, serta perbedaan antara overriding dan overloading. Setiap latihan menunjukkan bagaimana satu referensi dapat merepresentasikan berbagai bentuk objek dan bagaimana Java menentukan method mana yang dijalankan.

Latihan 1 — Polimorfisme melalui Inheritance

Tujuan: Memahami runtime polymorphism menggunakan method overriding.

Konsep yang ditunjukkan:

1. Class Animal, Dog, dan Bird

2. Method speak() di-override oleh subclass

3. Pemanggilan method secara dinamis berdasarkan objek sebenarnya (runtime)

4. Penggunaan instanceof dan casting untuk perilaku khusus seperti fetch()

Latihan 2 — Polimorfisme dengan Abstract Class

Tujuan: Menggunakan abstraksi untuk menyatukan perilaku umum.

Konsep yang ditunjukkan:

1. Abstract class Shape

2. Implementasi Circle dan Rectangle sebagai bentuk konkret

Latihan 3 — Polimorfisme dengan Interface

Tujuan: Menunjukkan fleksibilitas desain melalui penggunaan interface.

Konsep yang ditunjukkan:

1. Interface Payable sebagai kontrak pembayaran

2. Implementasi:

   . Employee → gaji tetap

   . Contractor → dibayar per jam

3. Objek berbeda dapat diproses dalam satu sistem pembayaran menggunakan List<Payable>

4. Desain lebih fleksibel dan mudah diperluas

Latihan 4 — Overriding vs Overloading

Tujuan: Memahami perbedaan mekanisme runtime dan compile-time.

Konsep yang ditunjukkan:

1. Overriding → ditentukan saat runtime oleh tipe objek sebenarnya

2. Overloading → diputuskan saat compile-time berdasarkan parameter

Pemanggilan tersebut mengeksekusi Base.f(Number) karena method di Sub merupakan overloading, bukan overriding → sehingga tidak termasuk runtime polymorphism.
