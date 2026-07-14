# Deteksi Anjing dan Kucing Menggunakan YOLOv8

## Deskripsi
Proyek ini merupakan implementasi **Computer Vision** menggunakan model **YOLOv8 (You Only Look Once)** untuk mendeteksi objek **anjing (dog)** dan **kucing (cat)** dari gambar yang diunggah oleh pengguna.

Model yang digunakan adalah **YOLOv8 Pre-trained (yolov8n.pt)** yang telah dilatih menggunakan dataset **COCO**, sehingga tidak memerlukan proses training tambahan.

---

## Tujuan

- Mendeteksi objek anjing dan kucing dari sebuah gambar.
- Menampilkan bounding box pada objek yang terdeteksi.
- Menampilkan label objek.
- Menampilkan nilai confidence dari hasil deteksi.

---

## Teknologi yang Digunakan

- Python
- Google Colab
- Ultralytics YOLOv8
- OpenCV
- Matplotlib

---

## Library

Install library berikut sebelum menjalankan program.

```python
!pip install ultralytics
```

---

## Struktur Program

```
Project
│
├── Notebook Google Colab
├── README.md
└── yolov8n.pt (diunduh otomatis oleh Ultralytics)
```

---

## Cara Menjalankan Program

### 1. Install Library

Jalankan cell:

```python
!pip install ultralytics
```

### 2. Import Library

Program akan mengimpor library yang dibutuhkan seperti:

- ultralytics
- OpenCV
- matplotlib
- google.colab.files

### 3. Load Model

```python
model = YOLO("yolov8n.pt")
```

Model YOLOv8 akan otomatis diunduh jika belum tersedia.

### 4. Upload Gambar

Jalankan:

```python
uploaded = files.upload()
```

Kemudian pilih gambar dari komputer.

### 5. Proses Deteksi

Program akan membaca gambar dan menjalankan proses deteksi menggunakan YOLOv8.

### 6. Menampilkan Hasil

Program akan menampilkan:

- Bounding Box
- Label (Dog atau Cat)
- Confidence Score

---

## Alur Sistem

```
Mulai
   │
   ▼
Install Library
   │
   ▼
Load Model YOLOv8
   │
   ▼
Upload Gambar
   │
   ▼
Deteksi Objek
   │
   ▼
Filter Dog dan Cat
   │
   ▼
Menampilkan Bounding Box
   │
   ▼
Menampilkan Label dan Confidence
   │
   ▼
Selesai
```

---

## Contoh Hasil

### Input

```
dog.jpg
```

Output

```
Label : dog
Confidence : 98.53%
```

---

### Input

```
cat.jpg
```

Output

```
Label : cat
Confidence : 97.84%
```

---

### Input

```
dog_cat.jpg
```

Output

```
Dog 98%

Cat 96%
```

---

## Cara Kerja

1. Pengguna mengunggah gambar melalui Google Colab.
2. Program membaca gambar menggunakan OpenCV.
3. Model YOLOv8 melakukan deteksi objek pada gambar.
4. Program hanya menampilkan objek dengan label **dog** dan **cat**.
5. Bounding box digambar pada objek yang terdeteksi.
6. Program menampilkan label beserta confidence score.

---

## Dataset

Proyek ini **tidak menggunakan dataset untuk training**.

Model yang digunakan merupakan **YOLOv8 Pre-trained** yang telah dilatih menggunakan **COCO Dataset**, sehingga mampu mengenali lebih dari 80 kelas objek termasuk:

- Dog
- Cat
- Person
- Car
- Bicycle
- Bird
- dan lain-lain.

Pada proyek ini hanya kelas **dog** dan **cat** yang ditampilkan.

---

## Kelebihan

- Mudah dijalankan di Google Colab.
- Tidak memerlukan proses training.
- Akurasi deteksi cukup tinggi.
- Mampu mendeteksi lebih dari satu objek dalam satu gambar.
- Menampilkan bounding box dan confidence score secara otomatis.

---

## Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan pada proyek ini:

- Menggunakan dataset khusus anjing dan kucing untuk melatih model sendiri.
- Menambahkan deteksi video secara real-time.
- Mengembangkan aplikasi berbasis Streamlit atau Flask.
- Menambahkan fitur penyimpanan hasil deteksi.

---

## Kesimpulan

Program ini berhasil mengimplementasikan metode Object Detection menggunakan YOLOv8 untuk mendeteksi objek anjing dan kucing pada gambar yang diunggah pengguna. Hasil deteksi ditampilkan dalam bentuk bounding box, label objek, dan confidence score sehingga pengguna dapat mengetahui objek yang terdapat pada gambar dengan cepat dan akurat.
