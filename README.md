## Reflection
### 1. What are the key differences between unary, server streaming, and bi-directional streaming RPC (Remote Procedure Call) methods, and in what scenarios would each be most suitable?
Perbedaan RPC dan Skenario Penggunaannya:
- Unary: Pola satu permintaan, satu respons. Cocok untuk operasi sederhana seperti login atau ambil data profil.
- Server Streaming: Client mengirim satu permintaan, server mengirim aliran data. Cocok untuk laporan besar atau log real-time.
- Bi-directional Streaming: Kedua belah pihak mengirim data kapan saja. Sangat cocok untuk aplikasi obrolan (chat) atau game online.

### 2. What are the potential security considerations involved in implementing a gRPC service in Rust, particularly regarding authentication, authorization, and data encryption?
- Data Encryption: gRPC secara default menggunakan TLS (mTLS) untuk enkripsi data saat transit di atas HTTP/2.
- Authentication & Authorization: Biasanya diimplementasikan menggunakan Interceptor di Tonic untuk memeriksa token di dalam metadata request. Rust menjamin keamanan memori, yang meminimalkan risiko serangan buffer overflow.
- Keamanan Bahasa: Penggunaan Rust memberikan keuntungan keamanan memori, yang mencegah kerentanan sistem yang sering terjadi pada komunikasi jaringan seperti buffer overflow.

### 3. What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?
- Manajemen Koneksi: Mengelola banyak koneksi yang tetap terbuka (long-lived) membutuhkan penanganan resource yang efisien.
- Konkurensi: Harus dipastikan pesan dari client tidak memblokir server. Dalam kode tutorial, hal ini ditangani dengan tokio::spawn agar server bisa terus menerima pesan lain sambil memproses balasan.
- Sinkronisasi: Menjamin urutan pesan tetap terjaga meskipun dikirim secara asinkron.

### 4. What are the advantages and disadvantages of using the tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?
- Kelebihan: Memudahkan konversi kanal asinkron (mpsc::Receiver) menjadi aliran data yang bisa dikirim melalui gRPC secara efisien.
- Kekurangan: Memerlukan manajemen kapasitas buffer yang tepat (misalnya mpsc::channel(10)). Jika klien lambat menerima data sementara buffer penuh, hal ini bisa menyebabkan hambatan performa pada server.

### 5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity, promoting maintainability and extensibility over time?
- Pemisahan Kontrak: Definisi layanan diletakkan dalam berkas .proto yang terpisah dari logika bisnis.
- Abstraksi Trait: Mengimplementasikan trait layanan (seperti PaymentService) pada struct khusus agar logika antar layanan tidak tercampur.
- Automasi: Menggunakan tonic-build untuk menghasilkan kode Rust secara otomatis dari .proto, memastikan konsistensi antara kontrak dan implementasi.

### 6. In the MyPaymentService implementation, what additional steps might be necessary to handle more complex payment processing logic?
- Integrasi dengan basis data untuk memvalidasi saldo pengguna.
- Komunikasi dengan payment gateway pihak ketiga melalui API eksternal.
- Penanganan kegagalan seperti retry logic atau circuit breaker jika koneksi ke bank terputus.

### 7. What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems, particularly in terms of interoperability with other technologies and platforms?
- Interoperabilitas: gRPC mendukung banyak bahasa pemrograman, sehingga layanan dalam Java, Python, atau Go dapat saling berkomunikasi dengan server Rust.
- Microservices: gRPC sangat populer untuk koneksi antar layanan (service-to-service) karena kinerjanya yang tinggi dan definisi fungsi yang eksplisit.

### 8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?
- HTTP/2 (gRPC): Mendukung multiplexing (banyak permintaan dalam satu koneksi), kompresi header (HPACK), dan transmisi biner.HTTP/2 (gRPC): Mendukung multiplexing (banyak permintaan dalam satu koneksi), kompresi header (HPACK), dan transmisi biner.
- HTTP/1.1 (REST): Mengirim data dalam bentuk teks (JSON/XML) yang lebih berat dan memproses permintaan secara berurutan (sequential), yang bisa menyebabkan keterlambatan jika ada satu proses yang lambat (head-of-line blocking).

### 9. How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?
- REST: Menggunakan model request-response biner yang seringkali membutuhkan polling untuk mendapatkan data baru.
- gRPC: Mendukung streaming dua arah yang memungkinkan responsivitas instan karena server bisa langsung mendorong data ke klien segera setelah tersedia.

### 10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?
- Protobuf (gRPC): Memiliki skema yang kaku, biner (lebih ringan), dan melakukan validasi pesan secara otomatis terhadap kontrak API. Ini mengurangi kesalahan tipe data di sisi klien maupun server.
- JSON (REST): Lebih fleksibel dan mudah dibaca manusia, namun membutuhkan langkah validasi tambahan secara manual karena sifatnya yang schema-less.