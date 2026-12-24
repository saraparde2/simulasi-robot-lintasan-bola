# Simulasi Robot Lintasan Bola

Simulasi robot beroda yang berjalan melewati gerbang bola merah dan hijau, lalu menyalakan LED sesuai warna kotak yang dicapainya. Lingkungan robot dibuat di **Gazebo Sim** dan dipantau lewat **RViz** dengan **ROS 2**.

![Denah lapangan](docs/denah-lapangan.svg)

## Misi robot

1. Berangkat dari titik **START**.
2. Melewati gerbang bola di sisi kanan, lorong bola di bagian atas, lalu gerbang di sisi kiri.
3. Sampai di **kotak biru**, LED biru menyala.
4. Sampai di **kotak hijau**, LED hijau menyala.
5. Kembali ke area **FINISH** di dekat kotak biru besar.

Kamera atas mengambil satu foto di setiap kotak sebagai bukti bahwa LED sudah menyala.

## Isi lapangan

| Elemen | Keterangan |
|---|---|
| Ukuran lapangan | 3 m x 1,5 m, dikelilingi dinding |
| Gerbang kanan | 3 pasang bola merah dan hijau |
| Lorong atas | 4 pasang bola merah dan hijau |
| Gerbang kiri | 3 pasang bola merah dan hijau |
| Kotak misi | 1 kotak biru dan 1 kotak hijau |
| Area finish | Kotak biru besar dengan 3 bola di depannya |
| Kamera | Kamera atas dan kamera robot |

## Perangkat lunak

| Software | Fungsi |
|---|---|
| ROS 2 | Menghubungkan robot, kamera, dan program |
| Gazebo Sim | Menjalankan lapangan dan robot secara virtual |
| RViz | Menampilkan peta lapangan, jejak robot, dan gambar kamera |

## Hasil simulasi

### 1. Posisi start

Robot berada di sisi kanan bawah lapangan dan belum bergerak.

![Posisi start di Gazebo](docs/01-posisi-start.jpeg)

### 2. Pemantauan di RViz

RViz menampilkan posisi bola, titik START dan FINISH, zona di sekitar kedua kotak, serta gambar dari kamera atas dan kamera robot.

![Tampilan RViz](docs/02-tampilan-rviz.jpeg)

### 3. LED biru di kotak biru

Foto pertama diambil pukul 06:14:05 saat robot berada di dekat kotak biru.

![LED biru menyala](docs/03-led-biru.jpeg)

### 4. LED hijau di kotak hijau

Foto kedua diambil pukul 06:14:08 saat robot berada di dekat kotak hijau.

![LED hijau menyala](docs/04-led-hijau.jpeg)

## Ringkasan pengujian

| Pengujian | Hasil |
|---|---|
| Lapangan dan robot tampil di Gazebo | Berhasil |
| Lapangan dan kamera tampil di RViz | Berhasil |
| LED biru menyala di kotak biru | Berhasil |
| LED hijau menyala di kotak hijau | Berhasil |
| Penanda ArUco terbaca di foto kamera atas | Belum terdeteksi pada kedua foto |

## Kesimpulan

Simulasi berhasil menampilkan lapangan dan menunjukkan LED biru serta hijau menyala di kotak yang sesuai. Bagian yang masih bisa diperbaiki adalah pembacaan penanda ArUco dari kamera atas.

---

Project ini adalah hasil kerja tim, dan screenshot simulasi merupakan dokumentasi bersama.
