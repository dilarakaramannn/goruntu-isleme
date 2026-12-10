# 🎬 Sinematiklik Skoru

Sayısal Görüntü İşleme ödevi. Bir görüntünün **ne kadar "film karesi gibi"** göründüğünü 0–100 arası bir skorla ölçer ve film kareleri ile sıradan telefon fotoğraflarını bu skorla ayırt etmeye çalışır.

Projede iki parça var:

| Dosya | Ne yapar |
|---|---|
| `sinematiklik.py` | Tüm veri setini puanlar, `sonuclar.csv` ve `sonuc_grafik.png` üretir (komut satırı). |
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

## 5. Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|---|---|
| `ModuleNotFoundError: No module named 'cv2'` | `python3 -m pip install -r requirements.txt` komutunu çalıştır; sanal ortam kullanıyorsan aktif olduğundan emin ol. |
| `streamlit: command not found` | `streamlit run` yerine `python3 -m streamlit run uygulama.py` kullan. |
| `Goruntu bulunamadi!` | Komutu proje klasöründen çalıştırdığından ve `veri/film`, `veri/telefon` klasörlerinin var olduğundan emin ol. |
| Arayüzde "Görüntü okunamadı" | Dosya muhtemelen HEIC; JPG'ye çevirip tekrar yükle. |
| Windows'ta `python3` bulunamıyor | `python` yaz. |
