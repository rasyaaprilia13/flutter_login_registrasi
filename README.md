# wireframe
A new Flutter project.

## Pembuatan Form Login dan Registrasi Interaktif
Wireframe halaman login awal :
<img width="1920" height="1080" alt="Screenshot (39)" src="https://github.com/user-attachments/assets/47735b38-6e9c-4fda-9df8-828d3c331081" />

Wireframe halaman sign up :
<img width="1920" height="1080" alt="Screenshot (41)" src="https://github.com/user-attachments/assets/5e00cc7a-3172-4ca8-b0a6-13cb56ca57fb" />

Wireframe halaman setelah login/sign in :
<img width="1920" height="1080" alt="Screenshot (40)" src="https://github.com/user-attachments/assets/c55852d3-3b77-4852-bd91-8f9ffd9452e3" />

## Latihan Eksplorasi lanjut :

# 1. Validasi Input: Tambahkan validasi yang lebih baik. Misalnya, cek apakah email memiliki format yang benar (mengandung ’@’) atau password memiliki panjang minimal 6 karakter.
menambahkan kode yang melakukan validasi saat input an email tidak mengandung "@" dan password kurang dari 6 karakter, ada di bagian kode berikut di file register :
<img width="910" height="461" alt="image" src="https://github.com/user-attachments/assets/4ae69e6d-c3b0-4949-b4cb-47e93d360e50" />

hasilnya :
jika tidak mengandung "@" :
=> <img width="1920" height="1080" alt="Screenshot (42)" src="https://github.com/user-attachments/assets/7a071141-7e48-47a0-8c61-93b72fa5eb52" />
jika password kurang dari 6 karakter :
=> <img width="1920" height="1080" alt="Screenshot (43)" src="https://github.com/user-attachments/assets/e7c9b018-34c4-4e5c-bde7-e45207542229" />
jika hasilnya sesuai dengan validasi nya :
=> <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1d22674a-689f-4ddd-a4ea-27d875aad1ae" />

## 2. Tampilkan/Sembunyikan Password: Tambahkan ikon mata pada TextField password yang bisa ditekan untuk menampilkan atau menyembunyikan teks password.
memberikan icon mata untuk password yang bisa dibuka tutup password yang dimasukkan, ada di bagian kode berikut di file login :
<img width="1099" height="457" alt="image" src="https://github.com/user-attachments/assets/bfb163ea-70ff-49a8-b7ea-8d76bb6b8390" />

hasilnya :
=> <img width="1920" height="1080" alt="Screenshot (44)" src="https://github.com/user-attachments/assets/1c8c6f92-ccba-4aaa-b6fd-ee66407de065" />

## 3. Animasi Sederhana: Tambahkan Hero widget pada ikon di halaman login dan registrasi agar ada transisi animasi yang halus.
menambahkan kode hero widget, saat mengklik button nya ada transisi halusnya dibagian halaman login dan register di file login dan registernya, ada di bagian kode beriku :
di file register :
<img width="743" height="291" alt="image" src="https://github.com/user-attachments/assets/00898864-6166-48b6-a3ea-0c06a2fa400f" />
di file login :
<img width="691" height="255" alt="image" src="https://github.com/user-attachments/assets/d626e590-98ad-46d2-912b-ecd2fce9fbe1" />

hasil : seperti ada pergerakan seperti bayangan saat dibuka

## 4. Simpan Sesi Login: Coba gunakan package shared_preferences untuk menyimpan status login. Jadi, saat aplikasi ditutup dan dibuka lagi, pengguna tidak perlu login ulang jika sesinya masih aktif.
sebelumnya, menambahkan package shared_preferences di file pubspec.yml, lalu import di beberapa file login, home dan main, ada di bagian kode berikut :
<img width="403" height="158" alt="image" src="https://github.com/user-attachments/assets/fbb0ba6c-5d27-43e2-aab7-330677da83a3" />

kode untuk menyimpan status login, untuk di chrome saat merefresh web nya tidak akan mengulang atau login ulang, tetap dalam keadaan sudah login :
<img width="891" height="146" alt="image" src="https://github.com/user-attachments/assets/4d9b4b8a-6810-4a19-a1d1-01757eda0502" />

hasil :
=> <img width="1920" height="1080" alt="Screenshot (45)" src="https://github.com/user-attachments/assets/e5962dca-ca67-41e1-b375-e3e60a1b93d6" />
