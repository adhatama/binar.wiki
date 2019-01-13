# **Backend Engineer**

# Pertanyaan

Jawablah 3 pertanyaan dibawah sesuai dengan instruksi!

1. Disebutkan seorang client membutuhkan layanan aplikasi antar makanan. Dan Anda diminta untuk ***membuat desain sistem*** dengan kriteria pelanggan hanya dilayani dengan *mobile apps*.
    1. Desainlah *stack backend dan micro service* layanan tersebut beserta *tools* dan alasan mengapa memilih *design* dan *tools* tersebut.
2. Bagaimana menangani keamanan dalam pengiriman data (*backend* dan *mobile apps*) pada sistem diatas.
    1. Jelaskan solusi tersebut beserta alasannya.
3. Buatlah sebuah *service RESTFul API* berdasarkan dokumentasi apiary berikut.[https://testbinar.docs.apiary.io/](https://testbinar.docs.apiary.io/). Boleh menggunakan bahasa apapun.
    1. Sertakan panduan cara instalasi tools, pengaturan database, penggunaan kode dan cara ujicoba kode dalam file Readme.md
    2. Sertakan tangkapan layar proses ujicoba API menggunakan postman.
    3. Kode yang baik adalah kode yang bisa dibaca dan dipakai oleh orang lain.
4. Dari dokumen [https://testbinar.docs.apiary.io/](https://testbinar.docs.apiary.io/), menurut anda, apakah ada desian API yang kurang maupun keliru? Jika ada, tuliskan kekurangan-kekurangan desain tersebut dan bagaimana seharusnya dokumentasi itu ditulis.

Semua jawaban dan sourcecode diupload ke akun github anda dan kirimkan url repo github ke kami melalui email. Pihak kami hanya menerima url dari github **(gitlab maupuh bitbucket tidak kami terima**).

# Soal 1

Informasi yang didapat dari soal yaitu

- Pembuatan **aplikasi layanan antar makanan**
- Pelanggan **hanya** menggunakan **mobile apps**

Dari informasi tersebut, saya diminta **merancang desain sistem backend dengan micro service.**

# Jawaban soal 1

Untuk membuat desain sistem sebenarnya informasi di atas sangat kurang. Ada banyak pertimbangan yang harus dipikirkan agar pengambilan keputusan mau menggunakan stack dan desain arsitektur seperti apa dapat lebih sesuai dengan keadaan. Maka dari itu, di sini saya akan menggunakan banyak asumsi.

Pembuatan desain sistem ini akan melalui 3 tahap

1. Requirement Gathering
2. Penentuan Stack
3. Desain arsitektur kode

Prinsip yang akan kita gunakan adalah desain sistem harus tidak *over-engineered* agar developer tetap produktif, namun tetap siap untuk di-scale. Dan prefer Boring Stack, yaitu stack yang sudah terbukti stabil dan dukungan komunitas yang baik dan besar, daripada Shiny Stack yang masih kurang stabil dan resource masih jarang.

## Tahap 1: Requirement Gathering

Kita akan skip bagian ini. Requirement yang kita punya hanya dari soal di atas. Beberapa asumsi yang lain adalah 

- Layanan aplikasi antar makanan itu bisa kita bayangkan akan seperti Go Food.
- Client masih tahap punya ide dan riset awal. Maka dari itu, kita akan mentargetkan untuk MVP terlebih dahulu. Anggap saja ini client yang minta dibikinkan aplikasi untuk ide startup dia dengan budget terbatas.

## Tahap 2: Penentuan Stack

## TL;DR

- Backend REST API menggunakan PHP Laravel
- Database Postgres. Mature dan stable support untuk relational database dan JsonB untuk mendukung CQRS dan Event Sourcing. Nice cloud supports in AWS (AWS Athena)
- Redis untuk cache storage
- Server AWS EC2 agar mudah transisi ke ECS dengan Docker untuk scalability dan dukungan service AWS yang lain.
- Microservice adalah optimasi dan kurang cocok untuk development awal. Namun kita bisa mempersiapkan arsitektur kode agar transisi ke microservice lebih mudah, menggunakan DDD, Onion / Hexagonal architecture, CQRS, dan Event Sourcing yang dibuat secara bertahap.

## Penjelasan

- **Backend berupa REST API** yang nantinya akan diakses oleh mobile apps untuk manajemen data. 
Jika suatu saat ternyata kita butuh web apps, maka kita bisa menggunakan REST API tadi dengan modifikasi minimal.
- Bahasa Pemrograman dan framework adalah **PHP Laravel**.
Pertimbangannya adalah
    1. Ketersediaan talent
        - Menurut saya ini paling penting. Jika dalam tim kita sudah ada seorang expert dalam bahasa tertentu, tentu kita akan pakai itu. Namun ternyata jika dia expert pada bahasa yang agak unik, alangkah lebih baik jika kita juga mempertimbangkan apakah talent di sekitar kita juga banyak yang bisa. Ini sangat membantu dalam fase awal. Dan talent PHP Laravel menurut saya mudah dicari dan murah di Indonesia ini, daripada Rails atau Python Django
    2. Komunitas
        - Jika bahasa / framework yang kita gunakan masih sangat baru atau unik, maka kita akan kesulitan saat development. Library masih sedikit, stackoverflow juga masih jarang, atau belum ada blog yang membahas hal itu. Tidak disarankan jika kita ingin mengejar productivity dan sustainability.
        Komunitas Laravel merupakan yang terbesar untuk PHP. Hampir semua permasalahan yang mungkin terjadi untuk pembuatan aplikasi layanan antar makanan sudah ada solusinya di komunitas internet.
    3. Produktivitas
        - Beberapa bahasa pemrograman punya framework yang sangat memudahkan developer. Menurut saya, Laravel punya hal ini. Cepat sekali kita membuat fitur karena Laravel punya banyak built-in package dan tools yang sudah ia sediakan. 
        Prinsip Laravel *beautiful code* merupakan tanda bahwa Laravel mengedepankan produktivitas developer karena kode yang indah akan mudah dibaca dan di*maintain.*
    4. Performance bahasa / framework 
        - Baru yang terakhir adalah performance. Memang PHP terkenal kalah performance ketimbang Java, C, atau Go. Namun untuk tahap development awal, produktivitas developer dan kecepatan development yang lebih penting dan Laravel lebih cocok untuk itu.
- Database **Postgres**
    - Support relational database dan JsonB untuk mendukung CQRS dan Event Sourcing. Nice cloud support in AWS (AWS Athena)
    - Postgres punya dukungan sebagai relational database dan juga JsonB untuk menyimpan Json dalam column yang cukup *mature*. Hal ini sangat menguntungkan kita karena cukup 1 stack database Postgres ini saja untuk dapat menangani relational database dan document data yang sangat cocok untuk implementasi CQRS dan Event Sourcing nantinya.
    - CQRS akan memisahkan database antara Read dan Write. Untuk awal, kita akan gunakan 1 database Postgres untuk menyimpan Write data menggunakan Event Sourcing dengan Postgres JsonB dan Read data menggunakan relational databasenya. Nanti kita bisa memisahkan Read and Write ke database server yang berbeda tergantung kebutuhan.
    - Untuk mempersiapkan scalling server, dukungan cloud AWS sangat baik dengan adanya AWS Athena. Kita bisa dengan mudah menambah server baru dengan Load Balancer.
- **Redis** untuk cache storage
    - Merupakan tehnik scalling pertama yang harus dilakukan
    - Apa yang harus kita cache perlu kita pikirkan dari awal dari sisi kodenya karena ini merupakan tehnik peningkatan performance yang mudah namun peningkatan performance sangat signifikan. Arsitektur kode harus dapat mendukung cache pada bagian-bagian read data yang paling sering diakses
- Server **AWS EC2** agar mudah transisi ke ECS dengan Docker untuk scalability dan dukungan interkoneksi service AWS yang lain.
    - Tidak perlu dibahas terlalu jauh di sini

## Tahap 3: Desain arsitektur kode

- **Microservice adalah optimasi**.
    - Saya sangat tidak menyarankan langsung pakai Microservice saat develop pertama kali. Kita perlu mempertimbangkan ketersediaan talent, budget, dan waktu karena memaintain Microservice itu sangat kompleks. Bahkan seringkali kita tidak sampai butuh scale hingga sampai Microservice untuk dapat menangani ribuan concurrent users per detik misalnya.
    - Namun kita bisa mempersiapkan arsitektur kode monolithic agar transisi ke microservice lebih mudah, jika memang ingin menggunakan microservice.
        - Mulai dengan 1 Git repository dengan memisahkan antar domain, misal bagian user management, bagian pesanan, bagian pengiriman, ke struktur kode seperti aplikasi yang berdiri sendiri. 
        Jadi tiap domain akan punya http server, middleware, routing, repository, dan domain logic masing-masing dalam setiap bagian tadi. DDD dan Onion Architecture dapat membantu hal ini.
        - Komunikasi antar domain hanya menggunakan Event, yaitu kita melakukan suatu aksi (Command) misalkan create sebagai satu Event, lalu event akan mentrigger publish event, dimana bagian atau domain yang lain sudah mempersiapkan subscriber untuk menerima event create tadi untuk dilakukan aksi selanjutnya misalkan mengirim email.
        - Event yang tertrigger tadi dapat kita simpan seperti sebuah log atau Event Store, juga disebut tehnik Event Sourcing. Event yang tersimpan akan digunakan untuk melakukan perubahan data (state mutation). Event di dalam Event Store tadi akan didistribusikan ke subscriber-subscriber secara asyncronous, walaupun kita bisa gunakan syncronous event dulu untuk tahap awal. Itu kegunaan Event Sourcing dalam microservice.
        - Namun kita sulit untuk menggunakan event yang tersimpan tadi untuk query pengambilan data. Maka dari itu, kita menggunakan CQRS, yaitu kita memisahkan database penyimpanan create event dengan database untuk query read. Jadi setelah event tertrigger, maka subscriber akan melakukan insert ke table read. Lalu ketika client membutuhkan data untuk read, kita bisa mengambilnya dari database read, bukan dari database create yang berisi event tadi.
        - Untuk sistem event publish/subscribe awal bisa menggunakan sistem sederhana tanpa server tersendiri, hanya cukup dari bawaan Laravel. Nanti kita bisa pakai server untuk publish/subscribe tersendiri seperti RabbitMQ atau Kafka agar event kita terjamin konsistensinya.
        Dan untuk database create event dan read query juga tidak perlu dipisah, cukup gunakan 1 database dulu dengan pemisahan tabel saja.
    - Masing-masing domain yang terpisah tadi bisa dipindahkan ke server baru ketika dirasa sudah waktunya untuk scale, dengan Git repository sendiri, database tersendiri, bahkan dengan tim tersendiri, dengan effort transisi yang minimal.
    - Perlu diingat bahwa untuk memaintain tahap awal microservice (yang masih monolith) itu sudah cukup kompleks dengan adanya Event Sourcing, CQRS juga komunikasi antar domain yang tidak bisa langsung. Dan ketika sudah masuk microservice, maka tantangan terbesarnya adalah memaintain infrastruktur. Pastikan banyak monitoring tools dan automation pada infrastruktur.
    - **Note:** saya sendiri belum pernah sampai menangani real microservice secara langsung. Hanya baru sampai tahap awal implementasi DDD, Event Sourcing, dan CQRS namun masih monolith, dan itu sudah cukup kompleks dengan resource startup yang terbatas

## Referensi pendukung

- Contoh penerapan desain sistem di atas yang pernah saya kerjakan:
    - Open Source Tania Core [https://github.com/Tanibox/tania-core](https://github.com/Tanibox/tania-core)
    - Blog post yang membahas lebih detail tentang Tania Core backend architecture [https://blog.tanibox.com/intro-to-tania-backend-architecture/](https://blog.tanibox.com/intro-to-tania-backend-architecture/)

# Jawaban soal 2

Bagaimana menangani keamanan dalam pengiriman data (*backend* dan *mobile apps*) pada sistem diatas?

1. Pemanggilan API dari mobile ke backend **harus HTTPS** sehingga komunikasi data akan terenkripsi.
2. Setiap request ke backend pada data-data pribadi harus membawa **token** dimana untuk mendapatkan token tersebut, user mobile apps harus login terlebih dahulu. Tentu hal ini untuk membatasi akses pada API Backend agar tidak semua orang dapat mengaksesnya.
3. Tidak semua endpoint REST API backend dapat diakses oleh request yang punya valid token, atau dengan kata lain, harus ada pengecekan hubungan token tersebut terhadap data yang diminta, apakah data tersebut benar miliknya atau bukan (Authorization)
4. Pastikan backend punya sistem **throttling,** yaitu pembatasan request oleh client dalam satuan waktu tertentu. Misalkan suatu client hanya boleh mengakses 100 endpoint dalam satu detik. Hal ini untuk menanggulangi Brute Force pada backend API kita.
5. Sebisa mungkin untuk tidak menyimpan data sensitif seperti password atau nomor rekening di mobile apps, atau jika harus menyimpan dalam mobile apps, pastikan terenkripsi dengan benar.

# Jawaban soal 4

Berikut beberapa issue dan saran setelah mengamati dan mencoba [https://testbinar.docs.apiary.io/#](https://testbinar.docs.apiary.io/#)

- Tidak bisa mengubah URL pada Apiary console. Ini menjadi issue ketika memanggil endpoint `Show data by ID` dimana ID product di URL selalu `1` padahal ID tersebut tidak ada.
- Tidak ada dokumentasi untuk Request Params, Query String, atau Request Body, sehingga pengguna API bisa bingung saat misal mau `Create Data` , isian tersebut harus diisi integer, string, atau jika isiannya berupa constant juga apa saja constant yang tersedia (Misal kasus mengubah status, pengguna tidak tau ada status apa saja yang tersedia). 
Akan lebih baik jika tiap parameter, terutama inputan yang dapat diisi oleh pengguna, diberikan dokumentasi:
    - Misal di `Create Data` terdapat:
        - Request Body
            - `name` : String, nama produk
            - `price` : String, harga
            - `imageurl` : String, url image produk
    - Atau di `Show Data` terdapat:
        - Query string
            - `page`: Integer, halaman untuk pagination
            - `limit`: Integer, jumlah data dalam satu page / request
    - Atau di `Show Data by ID` terdapat:
        - Request Param
            - `id`: Integer, produk ID
- Endpoint `Create User` tidak konsisten karena menggunakan Form URL Encoded, padahal endpoint lain menggunakan JSON. Sebaiknya pilih 1 jenis saja content type form body di request dan response untuk menjaga konsistensi.
- Tidak ada dokumentasi tentang Error Response. Baik tentang standar error response HTTP code, atau error code yang lain. Pengguna API tidak mengerti isi dari response `errors` apa saja sehingga pengguna harus menebak-nebak.
- HTTP status code untuk error response sebaiknya tidak menggunakan `200`, tapi `400 Bad Request` untuk error akibat inputan pengguna, `500 Internal server error` untuk error akibat kesalahan server,  atau `401 Unauthorized` ketika token tidak valid. Hal ini akan memudahkan pengguna untuk mengetahui jika request yang dia minta error atau tidak dan juga lebih sesuai standar.
Dengan penggunaan HTTP status code dengan tepat, maka kita tidak perlu menggunakan response `status` pada response body lagi.
