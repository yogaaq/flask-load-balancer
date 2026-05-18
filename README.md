# Langkah-Langkah Membuat Aplikasi dengan Podman dan Load Balancing Menggunakan Nginx

Dilakukan pembuatan aplikasi sederhana menggunakan framework Flask yang dijalankan di dalam container menggunakan Podman. Selain itu, digunakan Nginx sebagai load balancer untuk membagi request ke beberapa container aplikasi agar sistem dapat berjalan lebih optimal dan terdistribusi.

Langkah pertama adalah membuat folder project bernama `flask-lb`. Di dalam folder tersebut dibuat file `app.py` yang berisi program Flask sederhana untuk menampilkan pesan dari container yang sedang berjalan. Setelah itu dibuat file `requirements.txt` yang berisi library `flask` agar dependency dapat diinstall secara otomatis saat proses build container dilakukan.

Selanjutnya dibuat file `Containerfile` yang digunakan sebagai blueprint pembuatan image container. File tersebut berisi konfigurasi image Python, lokasi kerja aplikasi, proses copy file project, instalasi dependency Flask, serta perintah menjalankan aplikasi Flask menggunakan Python.

Setelah seluruh file selesai dibuat, dilakukan proses build image menggunakan perintah:

```bash
podman build -t flask-app .
