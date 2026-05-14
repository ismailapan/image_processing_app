# 🖼️ Görüntü İşleme Projesi

Bu proje, görüntü işleme algoritmalarını **hazır kütüphane fonksiyonları kullanmadan**, yalnızca `NumPy` dizileri, döngüler ve matematiksel formüller kullanarak sıfırdan geliştirmeyi amaçlamaktadır.

---

## 📌 Proje Hakkında

Selçuk Üniversitesi Teknoloji Fakültesi Bilgisayar Mühendisliği bölümü kapsamında hazırlanmış bir görüntü işleme ödevidir. Proje, temel görüntü işleme tekniklerinin matematiksel altyapısını anlamak ve uygulamak amacıyla geliştirilmiştir.

---

## 🚀 Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|-----------|---------------|
| `Python` | Ana programlama dili |
| `NumPy` | Matris ve piksel işlemleri |
| `PIL (Pillow)` | Görüntü yükleme ve RGB dönüşümü (altyapı) |
| `Matplotlib` | Görselleştirme |
| `Tkinter` | Masaüstü arayüzü |

---

## 📁 Proje Yapısı

```
image_process/
│
├── images/              # Test görüntüleri
│   ├── bird.jpg
│   ├── building.jpg
│   ├── lemons.jpg
│   └── stork.jpg
│
├── main.py              # Tüm görüntü işleme fonksiyonları
├── utility.py           # Yardımcı fonksiyonlar
├── app.py               # Tkinter masaüstü arayüzü
└── README.md
```

---

## ⚙️ Kurulum

**Gerekli kütüphaneleri yükle:**

```bash
pip install numpy pillow matplotlib
```

**Uygulamayı çalıştır:**

```bash
python app.py
```

---

## 🔧 Uygulanan Görüntü İşleme Teknikleri

### 🎨 Dönüşümler
- **Gri Dönüşüm** → `Gray = 0.299*R + 0.587*G + 0.114*B` (ITU-R BT.601)
- **Binary Dönüşüm** → Eşik değerine göre piksel değerlerini 0 veya 255'e atama
- **Parlaklık Artırma** → Her piksele sabit beta değeri ekleme/çıkarma

### 🌈 Renk Uzayı Dönüşümleri
- **RGB → CMYK** → Baskı tabanlı renk uzayına dönüşüm
- **RGB → YIQ** → NTSC televizyon sistemi renk uzayına dönüşüm

### 📐 Geometrik İşlemler
- **Görüntü Döndürme** → Sin/Cos trigonometrik formülleri + Bilinear Enterpolasyon
- **Görüntü Kırpma** → Koordinat tabanlı piksel kopyalama
- **Görüntü Yakınlaştırma/Uzaklaştırma** → En Yakın Komşu Enterpolasyonu

### 📊 Histogram
- **Histogram Germe** → `output = (piksel - min) / (max - min) * 255`

### ➕ Aritmetik İşlemler
- **Görüntü Toplama** → `output = clip(image1 + image2, 0, 255)`
- **Görüntü Çarpma** → `output = clip((image1 * image2) / 255, 0, 255)`

### 🔇 Gürültü İşlemleri
- **Salt & Pepper Gürültü Ekleme** → Rastgele piksellere 0 veya 255 atama
- **Mean Filtre** → k×k penceredeki piksel değerlerinin ortalaması
- **Median Filtre** → k×k penceredeki piksel değerlerinin ortancası

### 🌫️ Bulanıklaştırma
- **Gaussian Blur** → Gaussian kernel oluşturma + Manuel konvolüsyon
  ```
  G(x,y) = e^(-(x²+y²) / (2σ²))
  ```

### 🔲 Eşikleme
- **Adaptif Eşikleme** → Her piksel için komşuluk ortalaması - C değeri ile dinamik eşik

### 🔍 Kenar Tespiti
- **Sobel Operatörü** → Yatay (Gx) ve Dikey (Gy) kernel ile Gradient hesaplama
  ```
  Gradient = sqrt(Gx² + Gy²)
  ```

### 🔷 Morfolojik İşlemler
- **Genişleme (Dilation)** → Yapı elemanı ile MAX işlemi
- **Aşınma (Erosion)** → Yapı elemanı ile MIN işlemi
- **Açma (Opening)** → Erosion → Dilation
- **Kapama (Closing)** → Dilation → Erosion

---

## 📏 Kurallar

Bu projede aşağıdaki hazır fonksiyonların kullanımı **yasaktır:**

```
resize, rotate, warpAffine, warpPerspective,
filter2D, blur, GaussianBlur, medianBlur,
Canny, Sobel, Laplacian,
threshold, adaptiveThreshold, equalizeHist,
erode, dilate, renk uzay dönüşümleri (rgb2hsv vb.)
```

Tüm işlemler yalnızca şunlarla gerçekleştirilmiştir:
- ✅ NumPy dizileri
- ✅ Döngüler
- ✅ Matematiksel formüller
- ✅ `cv2.imread` / `cv2.imwrite` (altyapı)
- ✅ `PIL.Image.open` (altyapı)
- ✅ Matplotlib

---

## 🖥️ Arayüz

Proje, **Tkinter** ile geliştirilmiş modern bir masaüstü arayüzüne sahiptir:

- Bilgisayardan görüntü yükleme
- Kategori ve işlem seçimi
- Dinamik parametre ayarları (slider, combobox)
- Orijinal ve işlenmiş görüntüyü yan yana karşılaştırma
- İşlem süresi gösterimi (ms)
- Sonucu kaydetme

---

## 👨‍💻 Geliştirici

**İsmail** — Selçuk Üniversitesi, Bilgisayar Mühendisliği  
GitHub: [github.com/ismailapan](https://github.com/ismailapan)
