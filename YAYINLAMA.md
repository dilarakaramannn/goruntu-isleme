# Sinematikölçer — yayınlama

## GitHub'a gönderilecekler

- `uygulama_dilara.py`
- `renk_paleti_dilara.py`
- `assets/sinematograf.png`
- `requirements.txt`
- `.streamlit/config.toml`
- `YAYINLAMA.md`

Mevcut `sinematiklik.py` ve örnek görüntüler de aynı dalda bulunmalı.

GitHub Desktop'ta `dilara-denemeler` dalını seç. Dosyaları kontrol edip kendi hesabınla commit oluştur ve **Push origin** düğmesine bas.

## Streamlit Community Cloud

1. https://share.streamlit.io/ adresinde giriş yap.
2. Yeni uygulama oluştur; repo olarak `zeynep3349/goruntu-isleme`, dal olarak `dilara-denemeler`, başlangıç dosyası olarak `uygulama_dilara.py` seç.
3. Gelişmiş ayarlarda Python **3.12** seç.
4. İstediğin, müsait bir `streamlit.app` alt alanını seçip yayınla.
5. Paylaşım ayarında uygulamayı bağlantıyı bilen herkesin erişebileceği şekilde aç; gizli sekmede giriş yapmadan açıldığını doğrula.

Repo üzerinde yönetici yetkisi gerekir. Yalnızca ortak çalışan yetkisi varsa repo sahibi yayınlayabilir veya GitHub'da kendi hesabına fork oluşturup o kopyadan yayınlayabilirsin. Bunun için eski commit geçmişini silmek gerekmez.

## Yayın kontrolü ve QR

- Açılış ekranı ve sinematograf görseli yükleniyor mu?
- JPG/PNG yükleyince analiz penceresi otomatik açılıyor mu?
- Sekiz renkli kartela, renk kodları ve PNG indirme çalışıyor mu?
- Telefondan, bilgisayardan ve gizli tarayıcıdan bağlantı açılıyor mu?

Bu kontrollerden sonra doğrulanmış site bağlantısından QR oluşturulmalı. `localhost` veya `127.0.0.1` adresinden QR oluşturma; bu adresler hocanın cihazında çalışmaz.

Sunumda aynı site QR'ı tüm slaytlarda kullanılabilir. PNG/JPG görüntü kullan; HEIC yüklemesi desteklenmiyor.
