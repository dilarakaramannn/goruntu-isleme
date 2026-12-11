# 🎬 Sinematiklik Skoru

Sayısal Görüntü İşleme ödevi. Bir görüntünün **ne kadar "film karesi gibi"** göründüğünü 0–100 arası bir skorla ölçer ve film kareleri ile sıradan telefon fotoğraflarını bu skorla ayırt etmeye çalışır.

Ödevin adı: **Görüntülerde Sinematik Nitelik Analizi.** Saf görüntü işleme teknikleriyle kurulan bir skor, iki hazır derin öğrenme modeliyle (NIMA ve CLIP) karşılaştırılır.

| Dosya | Ne yapar |
|---|---|
| `sinematiklik.py` | Klasik yöntem: tüm veri setini puanlar, `sonuclar.csv` ve `sonuc_grafik.png` üretir. |
| `derin_model.py` | Klasik yöntem + NIMA + CLIP karşılaştırması: `karsilastirma.csv` ve `karsilastirma_grafik.png` üretir. |
| `uygulama.py` | Tek bir görüntü yükleyip skorunu ve her filtrenin çıktısını gösteren web arayüzü (Streamlit). |

---

## 1. Kurulum

**Gereken:** Python 3.9 veya üstü.

```bash
git clone https://github.com/zeynep3349/goruntu-isleme.git
cd goruntu-isleme
```

(İsteğe bağlı ama önerilir) sanal ortam oluştur:

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

# Windows
python -m venv .venv
.venv\Scripts\activate
```

Kütüphaneleri kur:

```bash
python3 -m pip install -r requirements.txt
```

> Windows'ta komutlarda `python3` yerine `python` yaz.

---

## 2. Veri setini puanlamak (`sinematiklik.py`)

Proje klasörünün **içindeyken** çalıştır:

```bash
python3 sinematiklik.py veri
```

Beklenen çıktının sonu şuna benzer:

```
Film ort: 53.9 | Telefon ort: 36.8
Esik 45.4 ile dogruluk: 86%
sonuclar.csv ve sonuc_grafik.png kaydedildi.
```

Sınıf bazında: film karelerinin 106/123'ü (%86), telefon fotoğraflarının 17/20'si (%85) doğru sınıflanıyor.

- `sonuclar.csv` → her görüntünün skoru ve 6 ölçütün ayrı puanları
- `sonuc_grafik.png` → film ve telefon skorlarının kutu grafiği (boxplot)

Bu iki dosya, komutu **hangi klasörden çalıştırdıysan oraya** yazılır (repodaki hazır sürümlerin üzerine yazar).

> Çalışırken `RuntimeWarning: Mean of empty slice` uyarısı görebilirsin; bazı tek renkli karelerden kaynaklanır, sonucu bozmaz.

### Veri klasörü yapısı

```
veri/
├── film/      → film kareleri (123 adet .jpg)
└── telefon/   → telefon fotoğrafları (20 .jpg + aynılarının .HEIC hâli)
```

Kendi görüntülerini denemek istersen aynı yapıda bir klasör oluşturup `python3 sinematiklik.py <klasör_adı>` ile çalıştırabilirsin. Klasör adları mutlaka `film` ve `telefon` olmalı.

> ⚠️ **HEIC dosyaları okunmaz.** OpenCV HEIC desteklemediği için bunlar sessizce atlanır; sadece `.jpg` / `.png` dosyaları puanlanır. iPhone fotoğraflarını önce JPG'ye çevir.

---

## 3. Arayüzü açmak (`uygulama.py`)

```bash
python3 -m streamlit run uygulama.py
```

Tarayıcıda otomatik olarak `http://localhost:8501` açılır (açılmazsa bu adresi elle gir). Sonra:

1. Bir JPG/PNG görüntü yükle (örneğin `veri/film/` içinden bir kare).
2. Sağda skor ve 6 ölçütün puanları görünür:
   - **≥ 60** → 🎬 Çok sinematik
   - **44–60** → 🎞️ Biraz sinematik
   - **< 44** → 📱 Sıradan fotoğraf
3. Soldaki filtre seçicisiyle her yöntemin görüntü üzerindeki etkisini gör.

Kapatmak için terminalde `Ctrl + C`.

> `uygulama.py`, `sinematiklik.py` dosyasını içe aktarır; ikisi aynı klasörde durmalı.

---

## 4. Skor nasıl hesaplanıyor?

Altı ölçüt 0–1 arasında puanlanır, ağırlıklı toplamı 100 ile çarpılır.

| Ölçüt | Yöntem | Ağırlık | Ne arar |
|---|---|---|---|
| En-boy oranı | Siyah bant (letterbox) tespiti | 0.15 | 1.85:1 / 2.39:1 gibi geniş sinema oranı |
| Alan derinliği | Laplacian varyansı | 0.20 | Merkez keskin, kenarlar bulanık mı |
| Işık | Otsu eşikleme + tonal aralık | 0.20 | Işık/gölge ayrımı güçlü mü (low-key) |
| Renk paleti | k-means (5 renk) + LAB + HSV | 0.15 | Teal-orange ayrımı, orta doygunluk |
| Vinyet | Merkez/köşe parlaklık farkı | 0.10 | Köşeler merkezden karanlık mı |
| Kompozisyon | Gauss + Canny + Otsu + momentler | 0.20 | İlgi bölgesi üçte bir noktalarına yakın mı |

Ağırlıklar `sinematiklik.py` içindeki `AGIRLIK` sözlüğünden değiştirilebilir.

---

## 5. Derin öğrenme karşılaştırması (`derin_model.py`)

Klasik skoru iki hazır (ek eğitim gerektirmeyen) modelle karşılaştırır:

| Model | Ne yapar |
|---|---|
| **NIMA** (Google, AVA veri seti) | Bir fotoğrafa insanların vereceği estetik puanı (1–10) tahmin eder. |
| **CLIP** ViT-L/14 (OpenAI) | Görüntüyü cümlelerle karşılaştırır: *"a cinematic film still"* mi *"a photo taken with a smartphone"* mı? Sonuç: sinematik olma olasılığı (0–100). Aynı yolla karenin animasyon mu canlı çekim mi olduğunu da tahmin eder. |

İki model de görüntüyü kare olarak gördüğünden en-boy oranını bilmez; siyah bantlar da önceden kesilir. Bu yüzden klasik yöntem **en-boy hariç** hâliyle de raporlanır.

### Kurulum ve çalıştırma

Derin öğrenme paketleri büyük olduğu için (PyTorch vb.) ayrı bir dosyada. Python 3.10+ gerekir:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-derin.txt
python derin_model.py veri
```

İlk çalıştırmada model ağırlıkları indirilir (~1.9 GB, `~/.cache` içine). Mac'te Apple GPU (MPS), varsa NVIDIA GPU kullanılır.

### Sonuçlar

Asıl karşılaştırma **canlı çekim film kareleri (60) vs. telefon fotoğrafları (20)**. Animasyonlar adil olmadığı için ayrı tutulur. AUC: rastgele bir film karesinin rastgele bir telefon fotoğrafından yüksek puan alma olasılığı (0.5 = yazı tura, 1.0 = kusursuz).

| Yöntem | Film ort. | Telefon ort. | AUC | Dengeli doğruluk |
|---|---|---|---|---|
| Klasik (6 ölçüt) | 53.7 | 36.8 | 0.92 | %86 |
| Klasik (en-boy hariç) | 46.0 | 43.2 | 0.60 | %56 |
| NIMA (estetik, 1–10) | 4.86 | 4.73 | 0.60 | %60 |
| CLIP (zero-shot) | 98.9 | 10.6 | **1.00** | **%100** |

**Yorum**
- Klasik yöntemin başarısının çoğu **en-boy oranından** geliyor; o çıkarılınca NIMA ile aynı seviyeye düşüyor.
- **NIMA** "güzel fotoğraf" ölçüyor, "sinematik" değil; iki sınıfı zayıf ayırıyor.
- **CLIP** iki sınıfı kusursuz ayırıyor. Ancak dikkat: CLIP internetteki milyonlarca film karesiyle eğitildi, bu ünlü filmleri büyük olasılıkla daha önce görmüş olabilir. Ayrıca telefon fotoğrafları kişisel ve sıradan konular içeriyor; CLIP "konudan" da ayırıyor olabilir.
- Yöntemler arası sıra korelasyonu (Spearman) düşük: klasik–CLIP 0.31, klasik–NIMA 0.06. Üç yöntem farklı şeyleri ölçüyor.
- **Animasyon tespiti:** CLIP 143 görüntünün 129'unu (%90) doğru sınıfladı. Hataların çoğu karakter olmayan çizim manzaralar (Lion King gün doğumu gibi). İlginç not: dosya adına bakıp The Grinch'i animasyon sanmıştık; CLIP onun 2000 yapımı canlı çekim film olduğunu doğru buldu.

---

## 6. Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|---|---|
| `ModuleNotFoundError: No module named 'cv2'` | `python3 -m pip install -r requirements.txt` komutunu çalıştır; sanal ortam kullanıyorsan aktif olduğundan emin ol. |
| `streamlit: command not found` | `streamlit run` yerine `python3 -m streamlit run uygulama.py` kullan. |
| `Goruntu bulunamadi!` | Komutu proje klasöründen çalıştırdığından ve `veri/film`, `veri/telefon` klasörlerinin var olduğundan emin ol. |
| Arayüzde "Görüntü okunamadı" | Dosya muhtemelen HEIC; JPG'ye çevirip tekrar yükle. |
| Windows'ta `python3` bulunamıyor | `python` yaz. |
