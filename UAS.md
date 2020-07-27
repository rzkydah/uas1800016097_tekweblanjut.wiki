1. Membuat projek Aplikasi, saya akan membuat aplikasi Perpustakaan

![1](https://user-images.githubusercontent.com/62318365/88526941-c7582a00-d026-11ea-8142-3f11775c2c3d.PNG)

2.  Membuat component login dan buku

![2](https://user-images.githubusercontent.com/62318365/88527215-2ddd4800-d027-11ea-9862-b633f79dbc0a.PNG)

3. Meng-install material desain

![3](https://user-images.githubusercontent.com/62318365/88527378-5ebd7d00-d027-11ea-85bd-783d18f0f43c.PNG)

4.  Buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, seperti berikut : 

![4](https://user-images.githubusercontent.com/62318365/88527756-e60af080-d027-11ea-837b-90a16c85195b.PNG)

![5](https://user-images.githubusercontent.com/62318365/88527774-ec00d180-d027-11ea-97e7-7b27b1a03dc9.PNG)

5.  Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

![6](https://user-images.githubusercontent.com/62318365/88527998-3a15d500-d028-11ea-87a6-9f76a6a86fa1.PNG)

6. Mengatur routing, Buka app-routing.module.ts kemudian import LoginComponent dan BukuComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti berikut : 

![7](https://user-images.githubusercontent.com/62318365/88528495-e3f56180-d028-11ea-924c-80313a59634a.PNG)

7. Membuat desain UI halaman utama,  membuat desain tampilan untuk halaman utama, login, dan juga buku.

Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.

![8](https://user-images.githubusercontent.com/62318365/88528762-3cc4fa00-d029-11ea-919b-c8047874cce4.PNG)

8. Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut : 

![9](https://user-images.githubusercontent.com/62318365/88528915-75fd6a00-d029-11ea-9180-c2e51b07838f.PNG)

9.  Tambahkan css pada login.component.css dengan kode css berikut : 

![10](https://user-images.githubusercontent.com/62318365/88529126-c07ee680-d029-11ea-9788-4844ef4d742f.PNG)

10.  Selanjutnya buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi app-perpus, sesuaikan kodenya seperti berikut : 

![11](https://user-images.githubusercontent.com/62318365/88530708-fe7d0a00-d02b-11ea-956a-ba941103e966.PNG)

11. Tampilan login sebagai berikut : 

![12](https://user-images.githubusercontent.com/62318365/88530779-16548e00-d02c-11ea-835c-3505275994b0.PNG)

12.  Mengatur tampilan halaman app-perpus, buka buku.component.html kemudian tambahkan kode html berikut : 

![13](https://user-images.githubusercontent.com/62318365/88532088-25d4d680-d02e-11ea-8c7c-3d425e7672d7.PNG)

13. Tambahkan css pada buku.component.css

![13 1](https://user-images.githubusercontent.com/62318365/88532439-ce833600-d02e-11ea-9782-d61f32bf6b82.PNG)

14. Tampilan buku 

![14](https://user-images.githubusercontent.com/62318365/88532464-d80c9e00-d02e-11ea-9066-506e37367451.PNG)

15. Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Saya menggunakan komponen dialog material desain. Sebelumnya buat dulu komponen baru untuk tambah data, ketikkan perintah berikut : 

![15](https://user-images.githubusercontent.com/62318365/88532607-1ace7600-d02f-11ea-9f39-9a02c3924595.PNG)

16. Buka tambah-buku.component.html dan tambahkan kode berikut untuk mengatur tampilannya.

![16](https://user-images.githubusercontent.com/62318365/88532882-8b759280-d02f-11ea-915f-f8026addf8dd.PNG)

17. Akan menampilkan dialog, maka buka app.module.ts dan tambahkan entryComponents berikut : 

![17](https://user-images.githubusercontent.com/62318365/88533158-fde67280-d02f-11ea-82ed-f239a42e9e79.PNG)

18. Pada buku.component.ts tambahkan kode berikut : 

![18](https://user-images.githubusercontent.com/62318365/88533994-62ee9800-d031-11ea-8111-8bd58b98528a.PNG)

19. Tampilan Tambah Buku : 

![19](https://user-images.githubusercontent.com/62318365/88534082-887ba180-d031-11ea-8873-b0cde3d7179b.PNG)

20. Install CI4 , kemudianmenjalankan project codeigniter, masuk dulu ke folder projectnya lalu klik kanan open terminal or cmd dan ketikkan perintah php spark serve.

![20](https://user-images.githubusercontent.com/62318365/88536685-73edd800-d036-11ea-9d35-9249316a3708.PNG)

21. Koneksi ke database

![21](https://user-images.githubusercontent.com/62318365/88537259-6f75ef00-d037-11ea-8f7b-4c0736a4f7c0.PNG)

22. Buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini : 

![22](https://user-images.githubusercontent.com/62318365/88537409-bb289880-d037-11ea-9454-368a1d3f64ce.PNG)

23. Membuat Model, folder Models silahkan buat file baru dengan nama Mbuku.php kemudian isi dengan kode berikut.

![23](https://user-images.githubusercontent.com/62318365/88537777-5d488080-d038-11ea-8bad-57f2bc0a86d2.PNG)

24. Membuat controller, Pada folder Controllers buat sebuah file dengan nama Buku.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.

![24](https://user-images.githubusercontent.com/62318365/88539441-7272de80-d03b-11ea-92b2-a5bb808e33a1.PNG)

25. Mengatur resources todo, Buka file Routes.php kemdudian tambahkan kode berikut ini dibawah : 

![25](https://user-images.githubusercontent.com/62318365/88538754-1c516b80-d03a-11ea-9c91-33d3e6c83283.PNG)

26. Membuat fungsi tambah buku, Buka file Mbuku.php dan tambahkan fungsi berikut ini : 

![26](https://user-images.githubusercontent.com/62318365/88538933-72beaa00-d03a-11ea-9415-4db697f42770.PNG)

27. Kemudian buka controller Buku.php dan tambahkan juga fungsi create untuk memanggil fungsi yang ada pada model sehingga bisa menambah data.

![27](https://user-images.githubusercontent.com/62318365/88539351-48212100-d03b-11ea-9ac3-26af0e1a735f.PNG)

28.  Menambahkan fungsi show dan edit, Masih di controller Buku.php tambahkan kode berikut : 

![28](https://user-images.githubusercontent.com/62318365/88539900-44da6500-d03c-11ea-9a17-7c3efcd91331.PNG)

![28 1](https://user-images.githubusercontent.com/62318365/88539917-4b68dc80-d03c-11ea-9b21-b11a56581fb6.PNG)

29. Menambah fungsi update, Buka file model Mbuku.php kemudian tambahkan fungsi updateBuku untuk melakukan update pada data.

![29](https://user-images.githubusercontent.com/62318365/88540045-866b1000-d03c-11ea-95d0-428aaf2bdc07.PNG)

30. Kemudian bukan file Buku.php dan tambahkan fungsi update berikut.

![30](https://user-images.githubusercontent.com/62318365/88540450-29238e80-d03d-11ea-9674-328788d11e83.PNG)

31. Menambahkan fungsi delete,  tambahkan fungsi untuk menghapus data, buka Mbuku.php dan tambahkan fungsi deleteBuku berikut.

![31](https://user-images.githubusercontent.com/62318365/88540994-3db45680-d03e-11ea-8e0e-4831486e1e98.PNG)

32. Testing

![32](https://user-images.githubusercontent.com/62318365/88541950-c67fc200-d03f-11ea-97b0-c5368a557ee4.PNG)

33. Koneksi ke rest api, Kemudian pindahkan projek rest api yang sudah dibuat ke dalam folder htdocs di xampp kalian dan ganti namanya menjadi rest-api sehingga menjadi seperti ini.

![33](https://user-images.githubusercontent.com/62318365/88542226-44dc6400-d040-11ea-8d4b-d89772c3a9c3.PNG)

34. Tambahkan module http client ke dalam app.module.ts.

![34](https://user-images.githubusercontent.com/62318365/88542346-7a814d00-d040-11ea-9981-411b89c79cc0.PNG)

35. Selanjutnya buat api service pada angular dengan perintah berikut.

![35](https://user-images.githubusercontent.com/62318365/88542489-b5838080-d040-11ea-9b44-07b0197ec07b.PNG)

36. Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.

![36](https://user-images.githubusercontent.com/62318365/88542660-f8455880-d040-11ea-9262-ef701064e37b.PNG)

37. Kemudian buka file buku.component.ts dan tambah dan sesauikan kodenya menjadi seperti ini.

![37](https://user-images.githubusercontent.com/62318365/88542962-77d32780-d041-11ea-9d9b-17760c54c91a.PNG)

38. Cek konsole (f12) dan pada menu network kemudian todo dan seharusnya data sudah berhasil ditampilkan seperti berikut ini.

![38](https://user-images.githubusercontent.com/62318365/88543308-f9c35080-d041-11ea-90d0-4084a14aaf46.PNG)

39. Menampilkan data ke user interface, Setelah front end dan backend berhasil kita integrasikan, sekarang kita tinggal menampilkan datanya ke dalam user interface yang sudah kita buat.

Buka file buku.component.html dan sesuaikan kode yang ada menjadi seperti berikut.

![39](https://user-images.githubusercontent.com/62318365/88543649-7b1ae300-d042-11ea-9fce-057e489920b2.PNG)

40. Membuat fungsi insert data, Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.

![40](https://user-images.githubusercontent.com/62318365/88544729-08ab0280-d044-11ea-95cf-de410b44e18a.PNG)

41.  Buka tambah-buku.component.ts dan sesuaikan kodenya menjadi seperti berikut.

![41](https://user-images.githubusercontent.com/62318365/88545108-b9b19d00-d044-11ea-8a44-eca2e7037abd.PNG)

42. buka tambah-buku.component.html kemudian tambahkan ngModel dan juga onclick sehingga menjadi seperti ini.

![42](https://user-images.githubusercontent.com/62318365/88545405-29278c80-d045-11ea-8a68-4507dd71e886.PNG)

43. Membuat fungsi edit data, Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.

![43](https://user-images.githubusercontent.com/62318365/88545817-b2d75a00-d045-11ea-875a-04d3999b2b37.PNG)

44. Tambahkan fungsi editBuku pada file buku.component.ts untuk memunculkan dialog edit.

![44](https://user-images.githubusercontent.com/62318365/88545974-e7e3ac80-d045-11ea-8c76-04d6112eaf33.PNG)

45. Buka tambah-buku.component.ts dan sesuaikan fungsi insert menjadi seperti berikut.

![45](https://user-images.githubusercontent.com/62318365/88546203-3d1fbe00-d046-11ea-84e8-61372aff6a2d.PNG)

46. Membuat fungsi hapus data
Buka lagi file api.service.ts dan tambahkan fungs hapus dengan method delete seperti berikut.

![46](https://user-images.githubusercontent.com/62318365/88546423-8ff97580-d046-11ea-908f-60f04b0ce287.PNG)

47. Terakhir di buku.component.ts tambahkan fungsi hapusBuku sehingga seperti ini.

![47](https://user-images.githubusercontent.com/62318365/88546575-c9ca7c00-d046-11ea-9ea9-93852e5a7bf5.PNG)

48. Hasil bila klik edit

![48](https://user-images.githubusercontent.com/62318365/88550199-79095200-d04b-11ea-955c-cedcf200a43e.PNG)

49. Klik Tambah Buku

![49](https://user-images.githubusercontent.com/62318365/88550350-b1109500-d04b-11ea-93e7-654382091100.PNG)

==Selesai==
