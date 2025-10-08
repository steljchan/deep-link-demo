# Reflection 
**1. Perbedaan antara route di Flutter dan deep link di level Android**
Route di Flutter adalah jalur navigasi di dalam aplikasi, misalnya berpindah dari halaman Home ke halaman Detail menggunakan Navigator.push(). Sedangkan, deep link di Android adalah tautan eksternal (seperti URL) yang bisa membuka aplikasi langsung ke halaman tertentu, bahkan ketika aplikasi belum berjalan. Jadi sederhananya, route itu navigasi internal, sedangkan deep link itu navigasi eksternal dari luar aplikasi.

**2. Menapa Android membutuhkan intent filter**
Android perlu tahu aplikasi mana yang bisa menangani tautan tertentu (misalnya myapp://details/42). Intent filter di AndroidManifest.xml memberi tahu sistem Android bahwa aplikasi ini bisa membuka link dengan scheme dan host tertentu. Tanpa intent filter, Android tidak akan tahu aplikasi kamu harus dijalankan ketika link tersebut diklik.

**3. Peran paket uni_links (yang saya ganti dengan app_links)**
Paket uni_links dulunya digunakan untuk membaca dan mendeteksi deep links di Flutter (baik saat aplikasi dibuka dari link maupun ketika sudah berjalan). Namun, uni_links sudah tidak dikembangkan lagi (discontinued), sehingga digantikan oleh app_links yang lebih baru dan kompatibel dengan versi Flutter serta Android modern. App_links sendiri memiliki fitur sama, tetapi lebih stabil dan mendukung lebih banyak platform.

**4. Apa yang terjadi jika deep link dibuka saat aplikasi sudah berjalan**
Aplikasi tidak akan dimulai ulang, tetapi akan menerima event baru melalui stream (uriLinkStream) dari app_links. Fungsi _handleIncomingLink() akan dijalankan, dan aplikasi akan langsung berpindah halaman (navigate) ke halaman yang sesuai dengan isi link.

**5. Jika perintah adb berhasil membuka aplikasi tapi tidak berpindah ke halaman detail, apa yang harus dicek dulu? dan kenapa?**
Pertama cek bagian _handleIncomingLink() di kode Flutter, apakah logika untuk membaca uri.host dan uri.pathSegments sudah benar. Lalu cek AndroidManifest.xml, apakah intent filter sudah sesuai (android:scheme dan android:host). Karena dua hal itu yang menentukan apakah link dikenali dan diteruskan ke Flutter untuk diproses.

## Summary
Selama pengerjaan project ini, saya belajar bagaimana deep linking menghubungkan navigasi Flutter dengan sistem Android intent filter, sehingga aplikasi dapat terbuka langsung ke halaman tertentu melalui tautan khusus (misalnya myapp://details/1 atau myapp://profile/alex). Hal ini bekerja karena intent filter di Android memberi tahu sistem bahwa aplikasi saya dapat menangani URL dengan skema tertentu, sementara di sisi Flutter, logika navigasi menangani bagian dalam aplikasi (misalnya, memutuskan ke halaman mana pengguna akan diarahkan). Dengan begitu, deep link menjadi jembatan antara sistem operasi Android dan routing internal aplikasi Flutter.

Dalam praktiknya, deep linking sangat berguna untuk berbagai practical scenario — misalnya ketika user mengklik link di notifikasi, membuka link yang dibagikan oleh teman, atau diarahkan kembali ke aplikasi setelah login melalui browser. Semua ini meningkatkan pengalaman pengguna karena mereka bisa langsung ke halaman yang relevan tanpa perlu menavigasi ulang dari halaman utama.

Tantangan utama yang saya hadapi adalah penggunaan uni_links, yang seharusnya sudah diganti dengan app_links karena uni_links memiliki beberapa keterbatasan dan masalah kompatibilitas pada Android versi terbaru. app_links lebih stabil dan mendukung integrasi otomatis dengan intent filter Android, sehingga proses membaca dan menangani tautan masuk menjadi lebih lancar. Setelah mengganti ke app_links dan memperbarui konfigurasi manifest pada file AndroidManifest.xml, deep link akhirnya berfungsi dengan baik.
