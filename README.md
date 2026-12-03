**EnviroWatch**, kayıtlı video görüntülerinden araç ve çöp tespitine dayalı olarak araçtan çöp atma olaylarını yakalayan, olay anında kırpılan araç bölgesinde plaka tespiti ve OCR uygulayan, sonuçları tarih ve saat bilgisiyle Excel'e kaydeden prototip bir sistemdir[cite: 1, 2].

## 🌟 Amaç

* Çevre kirliliğiyle mücadele
* Trafik kurallarının ihlallerini azaltma
* Yerel yönetimlerin denetim gücünü artırma
* Toplumsal çevre bilincini geliştirme

## 🧠 Kullanılan Teknolojiler

* **YOLO11s (Ultralytics)** – Araç/çöp tespiti (`car`, `trash`) ve kırpılmış araç bölgesinde plaka tespiti (cascade)
* **Tesseract OCR** – Ön işlem sonrası (`gri ton → 2× büyütme → Gaussian blur → --psm 7`, `eng+tur`) plaka okuma
* **OpenCV (`cv2`)** – Video okuma, kırpma ve görüntü işleme
* **PyTorch** – Model eğitimi ve çıkarım (inference)
* **openpyxl / pandas** – Excel raporlama
* **Python** – Tüm hattın entegrasyonu

## 🔍 Sistem Özellikleri

* **Araç + Çöp Dedektörü (YOLO11s):** 24.487 eğitim ve 5.661 doğrulama görüntüsü (`640 px`, `20 epoch`, `batch 16`, RTX 2060 6 GB'de ~2,3 saat) ile eğitilmiş model; doğrulama setinde `mAP@0.5 = 0.925`, `mAP@0.5:0.95 = 0.691` (Araç: `0.95 mAP@0.5`, P `0.96`, R `0.90`; Çöp: `0.90 mAP@0.5`, P `0.90`, R `0.82`)
* **Plaka Dedektörü (YOLO11s):** 10.022 eğitim ve 2.506 doğrulama görüntüsü (`15 epoch`, ~45 dk) ile eğitilmiş tek sınıflı model; doğrulama setinde `mAP@0.5 = 0.994`, `mAP@0.5:0.95 = 0.905` (P `0.99`, R `0.98`)
* **Çıkarım Hızı (Prototip):** RTX 2060 üzerinde doğrulamada ~3,8 ms inference, kayıtlı videoda (`640×384`) dedektör tarafında ~7 ms/kare (tek thread / senkron prototip)
* **Etkin Etiketleme ve Veri Hazırlığı:** Kaggle ve Roboflow kaynaklı veri setinde CVAT ile etiket düzeltmeleri ve koordinat görselleştirme kontrolleri
* **Excel Kayıt:** Olay anı için tarih, saat, okunan plaka ile olay ve plaka görseli dosya yollarının Excel'e yazılması

## 📁 Veri Hazırlığı

* Kaggle ve Roboflow üzerinden veri toplandı (~24,5 bin eğitim görüntüsü; bozuk 12 görüntü eğitimde atlandı).
* Doğrulama setinde 5.661 görüntüde 17.164 nesne (10.228 araç, 6.936 çöp) bulundu.
* CVAT ile eksik, yanlış ve etiketsiz nesneler düzeltildi; etiket koordinatları görselleştirilerek kontrol edildi.

## 📸 Çalışma Mantığı

1. Video kare kare okunur (`cv2.VideoCapture`) ve YOLO11s modeli `car` / `trash` kutularını tespit eder.
2. Aynı karede çöp ve araç kutusu merkezleri arasındaki Öklid mesafesi eşik değerin (varsayılan `< 300 px`; `175 px` de denenmiştir) altındaysa olay sayılır.
3. Olay karesi kaydedilir, araç kutusu kırpılır ve ikinci YOLO11s modeli yalnızca bu kırpıntıda plakayı arar.
4. Plaka kutusu 10 px genişletilip kırpılır, ön işlemden geçirilir ve Tesseract ile okunur.
5. Tarih/saat (`datetime.now()`), plaka ve görüntü yolları Excel'e kaydedilir.

## ⚠️ Prototip Sınırları ve Üretime Geçiş Notları

* **Metrik Tanımı:** Yukarıdaki oranlar doğrulama setindeki `mAP@0.5` değerleridir; olay düzeyinde precision/recall ve uçtan uca OCR doğruluğu ayrıca ölçülmelidir.
* **Olay Kararı:** Mevcut kural tek kare piksel mesafesine dayanır; üretim için ByteTrack ile nesne takibi, hareket/ayrılma mantığı ve çok kareli doğrulama hedeflenmektedir.
* **OCR ve Zaman Damgası:** Tesseract yerine plaka odaklı derin OCR / format doğrulama ve kayıtlı video işleme zamanı (`datetime.now()`) yerine kamera/NTP zaman damgası üretime geçişte ele alınmalıdır.

## 📊 Örnek Çıktı

| Plaka    | Tarih      | Saat  | Açıklama               |
| -------- | ---------- | ----- | ---------------------- |
| 34ABC123 | 2025-05-31 | 14:32 | Çöp atma tespit edildi |

## 👥 Ekip

* **Cihat Erensoy**
* **Muhammet Cerrahoğlu**

## 📬 İletişim

- **Cihat Erensoy** - [LinkedIn](https://www.linkedin.com/in/cihat-erensoy-852935253/)
- **Muhammet Cerrahoglu** - [LinkedIn](https://www.linkedin.com/in/muhammet-cerrahoglu/)
